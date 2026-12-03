# Serverless-Notifier-Application

A fully serverless reminder app on AWS. A user opens a static website, enters a **wait time**, a **message** and an **email address**, and clicks a button. After the wait time passes, an email with the message is sent automatically. No servers to manage.

---

## Architecture

```
 Browser (S3 static website)
        |
        |  POST (JSON: waitSeconds, message, email)
        v
 API Gateway (REST API, CORS enabled)
        |
        v
 API Lambda  --->  Step Functions (state machine)
                        |
                        |  1. Wait state (waitSeconds)
                        v
                   Email Lambda  --->  Amazon SES  --->  User's inbox
```

**Services used:** Amazon S3, API Gateway, AWS Lambda, AWS Step Functions, Amazon SES, IAM, CloudWatch Logs.

---

## Build Stages

### Stage 1: Amazon SES (email sending)
- Verified the sender email identity in SES.
- SES starts in **sandbox mode**, so the receiver address must be verified too.
- Result: SES can send emails from my verified address.

### Stage 2: Email Lambda (the worker)
- Created a Lambda function (Python) that takes `email` and `message` from its input and sends the email using the SES API (`boto3`).
- Created an **IAM execution role** with permission to send email through SES and write logs to CloudWatch.
- Tested it manually with a test event to confirm the email arrives.
- **Execution Role** for lambda to access AWS resourses
  ```{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Action": [
				"ses:*",
				"sns:*",
				"states:*"
			],
			"Resource": "*",
			"Effect": "Allow"
		}
	]
  }```

**Lambda Function Code**
```import boto3, os, json

FROM_EMAIL_ADDRESS = 'REPLACE_it'

ses = boto3.client('ses')

def lambda_handler(event, context):
    # Print event data to logs .. 
    print("Received event: " + json.dumps(event))
    # Publish message directly to email, provided by EmailOnly or EmailPar TASK
    ses.send_email( Source=FROM_EMAIL_ADDRESS,
        Destination={ 'ToAddresses': [ event['Input']['email'] ] }, 
        Message={ 'Subject': {'Data': 'Whiskers Commands You to attend!'},
            'Body': {'Text': {'Data': event['Input']['message']}}
        }
    )
    return 'Success!'
  ```

### Stage 3: Step Functions state machine (the timer and flow)
- Created a state machine with two states:
  1. **Wait**: pauses for the number of seconds sent by the user (`waitSeconds`).
  2. **Task**: invokes the Email Lambda after the wait is over.
- Created a role that lets Step Functions invoke the Email Lambda.
- Why Step Functions: it can wait for long periods without paying for a running server or a Lambda that sits idle.
- <img width="1920" height="673" alt="Screenshot (266)" src="https://github.com/user-attachments/assets/8f1ead8a-d860-4ce0-9b8d-c2e9f48bf5a3" />


### Stage 4: API Gateway + API Lambda (the front door)
- Created an **API Lambda** that receives the request and starts a state machine execution with the user's input (`StartExecution`).
- Gave the API Lambda an IAM role with permission to start the state machine.
- Created a **REST API** in API Gateway with a **POST** method connected to the API Lambda.
- **Enabled CORS** on the resource that holds the POST method (including OPTIONS, Default 4XX and Default 5XX).
- **Deployed the API** to a stage (`prod`) and copied the invoke URL.
- <img width="1920" height="964" alt="Screenshot (269)" src="https://github.com/user-attachments/assets/7b0cdccb-903b-4b4e-9285-9a2083a18b7f" />
-**Lambda Execution Role**
  ```{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Action": [
				"lambda:InvokeFunction",
				"sns:*"
			],
			"Resource": "*",
			"Effect": "Allow"
		}
	]
}```

-**Lambda Function Code**
```
# This code is a bit ...messy and includes some workarounds
# It functions fine, but needs some cleanup
# Checked the DecimalEncoder and Checks workarounds 20200402 and no progression towards fix

import boto3, json, os, decimal

SM_ARN = 'YOUR_STATEMACHINE_ARN'

sm = boto3.client('stepfunctions')

def lambda_handler(event, context):
    # Print event data to logs .. 
    print("Received event: " + json.dumps(event))

    # Load data coming from APIGateway
    data = json.loads(event['body'])
    data['waitSeconds'] = int(data['waitSeconds'])
    
    # Sanity check that all of the parameters we need have come through from API gateway
    # Mixture of optional and mandatory ones
    checks = []
    checks.append('waitSeconds' in data)
    checks.append(type(data['waitSeconds']) == int)
    checks.append('message' in data)

    # if any checks fail, return error to API Gateway to return to client
    if False in checks:
        response = {
            "statusCode": 400,
            "headers": {"Access-Control-Allow-Origin":"*"},
            "body": json.dumps( { "Status": "Success", "Reason": "Input failed validation" }, cls=DecimalEncoder )
        }
    # If none, start the state machine execution and inform client of 2XX success :)
    else: 
        sm.start_execution( stateMachineArn=SM_ARN, input=json.dumps(data, cls=DecimalEncoder) )
        response = {
            "statusCode": 200,
            "headers": {"Access-Control-Allow-Origin":"*"},
            "body": json.dumps( {"Status": "Success"}, cls=DecimalEncoder )
        }
    return response

# This is a workaround for: http://bugs.python.org/issue16535
# Solution discussed on this thread https://stackoverflow.com/questions/11942364/typeerror-integer-is-not-json-serializable-when-serializing-json-in-python
# https://stackoverflow.com/questions/1960516/python-json-serialize-a-decimal-object
# Credit goes to the group :)
class DecimalEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, decimal.Decimal):
            return int(obj)
        return super(DecimalEncoder, self).default(obj)

```


### Stage 5: Frontend on S3 (the website)
- Created an S3 bucket with **static website hosting** enabled.
- Added a bucket policy so the site can be read publicly.
- Uploaded `index.html`, the CSS, the images and the JavaScript file.
- Put the API Gateway invoke URL (including stage and resource path) into the JavaScript file.
- Result: clicking the button on the website triggers the whole chain and an email arrives after the wait time.
<img width="1920" height="1080" alt="Screenshot (270)" src="https://github.com/user-attachments/assets/934bba30-f285-4f2a-957a-8dcecc447b26" />
**Bucket Policy** to make it public accessable.
  ```{
    "Version":"2012-10-17",
    "Statement":[
      {
        "Sid":"PublicRead",
        "Effect":"Allow",
        "Principal": "*",
        "Action":["s3:GetObject"],
        "Resource":["REPLACEME_PET_CUDDLE_O_TRON_BUCKET_ARN/*"]
      }
    ]
  }
```

---

## What I Learned (Bug I Hit)

**Error:** the website showed `TypeError: Failed to fetch`.

**Cause:** CORS. I had enabled CORS on the **root `/` resource**, but my POST method lived on a **different resource**. The browser's preflight (OPTIONS) check for the real resource failed, so it blocked the request before it reached the API.

**Fix:**
1. Enabled CORS on the correct resource (the one with POST).
2. Ticked POST in Allow-Methods and set Allow-Origin.
3. **Redeployed the API.** CORS changes do nothing until you redeploy.
4. Hard refreshed the website.

**Lesson:** "Failed to fetch" from an S3 site calling an API almost always means CORS: check the resource, the allowed methods, and whether the API was redeployed.

---

## Other Lessons
- SES sandbox mode limits sending to verified addresses.
- Each service needs its own IAM role with only the permissions it needs (least privilege).
- Step Functions makes waiting and sequencing simple compared to coding timers.
- CloudWatch Logs is the first place to look when a Lambda fails.

---

