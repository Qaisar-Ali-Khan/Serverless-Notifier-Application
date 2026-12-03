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
- **Execution Role**
  '''{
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
  }
  '''

### Stage 3: Step Functions state machine (the timer and flow)
- Created a state machine with two states:
  1. **Wait**: pauses for the number of seconds sent by the user (`waitSeconds`).
  2. **Task**: invokes the Email Lambda after the wait is over.
- Created a role that lets Step Functions invoke the Email Lambda.
- Why Step Functions: it can wait for long periods without paying for a running server or a Lambda that sits idle.

### Stage 4: API Gateway + API Lambda (the front door)
- Created an **API Lambda** that receives the request and starts a state machine execution with the user's input (`StartExecution`).
- Gave the API Lambda an IAM role with permission to start the state machine.
- Created a **REST API** in API Gateway with a **POST** method connected to the API Lambda.
- **Enabled CORS** on the resource that holds the POST method (including OPTIONS, Default 4XX and Default 5XX).
- **Deployed the API** to a stage (`prod`) and copied the invoke URL.

### Stage 5: Frontend on S3 (the website)
- Created an S3 bucket with **static website hosting** enabled.
- Added a bucket policy so the site can be read publicly.
- Uploaded `index.html`, the CSS, the images and the JavaScript file.
- Put the API Gateway invoke URL (including stage and resource path) into the JavaScript file.
- Result: clicking the button on the website triggers the whole chain and an email arrives after the wait time.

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

