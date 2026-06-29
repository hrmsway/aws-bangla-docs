# ০৬ — Serverless (AWS Lambda, API Gateway, EventBridge, SQS, SNS, Step Functions)

এই অধ্যায়ে আমরা AWS-এর **Serverless** জগৎ শিখব। Zero থেকে Advanced — ধারণা, প্রতিটি সার্ভিসের কাজ, Console step, AWS CLI উদাহরণ, real-world ব্যবহার, best practices, common mistakes এবং ইন্টারভিউ টিপস সব থাকছে।

---

## ১. Serverless ধারণা (সহজ ব্যাখ্যা)

**Serverless** মানে এই নয় যে কোনো server নেই। মানে হলো — **আপনাকে server manage করতে হয় না**। AWS নিজে server provision করে, scale করে, patch করে, monitor করে। আপনি শুধু **code** লেখেন আর AWS সেটা run করে।

সাধারণ server (EC2) আর Serverless-এর পার্থক্য:

| বিষয় | EC2 (traditional) | Serverless (Lambda) |
|------|-------------------|---------------------|
| Server management | আপনার দায়িত্ব | AWS-এর দায়িত্ব |
| Scaling | manual / Auto Scaling Group সেটআপ লাগে | automatic, instant |
| Billing | চালু থাকলেই টাকা (per hour) | শুধু run হলে টাকা (per ms) |
| Idle cost | আছে (বসে থাকলেও টাকা) | নেই (request না এলে $0) |
| Patching/OS | আপনি করেন | AWS করে |
| Cold start | নেই | আছে (নিচে আলোচনা) |

### কেন দরকার?
- **Cost-efficient**: traffic না থাকলে টাকা লাগে না। স্পাইকি workload-এর জন্য আদর্শ।
- **Auto-scaling**: ১ request হোক বা ১০,০০০ — AWS নিজে handle করে।
- **Fast development**: infrastructure নিয়ে চিন্তা কমে, business logic-এ ফোকাস বাড়ে।
- **Event-driven**: কোনো event ঘটলে (file upload, message, schedule) code আপনাআপনি চলে।

### কখন Serverless ব্যবহার করবেন না?
- Long-running job (Lambda-এর max timeout ১৫ মিনিট)।
- খুব uniform, ২৪/৭ high traffic (তখন EC2/Fargate সস্তা হতে পারে)।
- খুব low-latency দরকার যেখানে cold start মানা যায় না (বা provisioned concurrency দরকার)।

---

## ২. AWS Lambda

Lambda হলো serverless **compute** সার্ভিস। আপনি একটি **function** আপলোড করেন, AWS সেটা একটি **event** এলে run করে।

### মূল ধারণাগুলো

#### Function
আপনার code-এর একক একক। প্রতিটি function-এর নাম, runtime, memory, timeout, IAM role থাকে।

#### Runtime
কোন ভাষায় আপনার code চলবে। যেমন: `python3.12`, `nodejs20.x`, `java21`, `go` (custom), `dotnet8`, অথবা custom runtime (container image)।

#### Handler
যে function AWS call করবে। Python-এ format: `file_name.function_name`। যেমন handler = `app.lambda_handler` মানে `app.py` ফাইলের `lambda_handler` function।

Handler দুটি argument পায়:
- `event` — trigger থেকে আসা data (dict)।
- `context` — runtime তথ্য (request id, remaining time ইত্যাদি)।

```python
# app.py — সবচেয়ে সাধারণ Lambda handler
import json

def lambda_handler(event, context):
    print("Received event:", json.dumps(event))
    name = event.get("name", "World")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello, {name}!"})
    }
```

#### Triggers (যা function-কে চালু করে)
- API Gateway (HTTP request)
- S3 (file upload/delete)
- EventBridge (schedule বা event pattern)
- SQS / SNS (message)
- DynamoDB Streams
- Kinesis ইত্যাদি

#### Environment variables (env vars)
Config বা secret-এর reference রাখার জায়গা। Code-এ hard-code না করে env var ব্যবহার করুন।

```python
import os
TABLE_NAME = os.environ["TABLE_NAME"]   # Console/CLI থেকে সেট করা
```

> Secret (password, API key) সরাসরি env var-এ না রেখে **AWS Secrets Manager** বা **SSM Parameter Store** ব্যবহার করা best practice।

#### Layers
শেয়ার করা code/dependency-র package। যেমন একই `requests` library অনেক function-এ লাগলে, একবার Layer বানিয়ে সব function-এ attach করা যায়। এতে deployment package ছোট থাকে।

#### Concurrency
একই সময়ে কতগুলো function instance চলছে।
- **Reserved concurrency**: একটি function-এর জন্য নির্দিষ্ট সংখ্যা reserve করা (অন্যরা সেটা নিতে পারে না)।
- **Provisioned concurrency**: আগে থেকে warm instance রেডি রাখা → cold start এড়ানো।
- Account-wide default soft limit সাধারণত ১০০০ concurrent execution (region-ভেদে, বাড়ানো যায়)।

#### Cold start
যখন কোনো function অনেকক্ষণ idle থাকার পর নতুন request আসে, AWS-কে নতুন execution environment বানাতে হয় (container init + runtime load + আপনার init code)। এই বাড়তি দেরিটাই **cold start**। 

Cold start কমানোর উপায়:
- ছোট package রাখুন।
- Provisioned concurrency ব্যবহার করুন (latency-sensitive হলে)।
- Init code (handler-এর বাইরে) হালকা রাখুন; DB connection reuse করুন।
- হালকা runtime (Python, Node) সাধারণত Java/.NET-এর চেয়ে দ্রুত start হয়।

### Lambda Console step-by-step
1. AWS Console → **Lambda** → **Create function**।
2. **Author from scratch** সিলেক্ট করুন।
3. Function name দিন, Runtime = `Python 3.12`, Architecture = `x86_64` (বা `arm64` সস্তা)।
4. **Create function** ক্লিক করুন।
5. Code editor-এ handler কোড paste করুন → **Deploy**।
6. **Test** ট্যাবে গিয়ে একটি test event বানান → **Test** → output দেখুন।
7. **Configuration** ট্যাবে Memory, Timeout, Environment variables, IAM role সেট করুন।

### Lambda AWS CLI উদাহরণ

```bash
# ১) IAM role (Lambda-র execution role) ধরে নিচ্ছি আগেই বানানো: lambda-basic-role

# ২) কোড zip করা
zip function.zip app.py

# ৩) Function create করা
aws lambda create-function \
  --function-name hello-bangla \
  --runtime python3.12 \
  --handler app.lambda_handler \
  --role arn:aws:iam::111122223333:role/lambda-basic-role \
  --zip-file fileb://function.zip \
  --timeout 15 \
  --memory-size 256 \
  --environment "Variables={TABLE_NAME=Users,ENV=prod}"

# ৪) Function update (নতুন কোড)
aws lambda update-function-code \
  --function-name hello-bangla \
  --zip-file fileb://function.zip

# ৫) Invoke (run) করা
aws lambda invoke \
  --function-name hello-bangla \
  --payload '{"name":"Hojayfa"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
cat response.json

# ৬) Provisioned concurrency সেট করা (cold start কমাতে)
aws lambda put-provisioned-concurrency-config \
  --function-name hello-bangla \
  --qualifier prod \
  --provisioned-concurrent-executions 5
```

---

## ৩. API Gateway

API Gateway দিয়ে আপনি Lambda (বা অন্য backend)-কে একটি **HTTPS endpoint** হিসেবে প্রকাশ করেন। ক্লায়েন্ট HTTP request পাঠায়, API Gateway সেটা Lambda-তে route করে।

### REST API vs HTTP API

| বৈশিষ্ট্য | REST API | HTTP API |
|----------|----------|----------|
| Price | বেশি | ~70% সস্তা |
| Latency | বেশি | কম |
| Features | অনেক বেশি (API keys, usage plans, request validation, WAF, caching) | কম (lean) |
| Auth | IAM, Cognito, Lambda authorizer | JWT, Lambda authorizer |
| কখন | enterprise, fine-grained control | simple, modern, cost-sensitive |

> সাধারণ নিয়ম: নতুন simple API → **HTTP API**। জটিল feature দরকার (API key, usage plan, request validation, caching) → **REST API**।

### Integration types
- **Lambda proxy integration**: পুরো request Lambda-তে পাঠানো হয়, response Lambda format করে। সবচেয়ে কমন।
- **Lambda non-proxy**: mapping template দিয়ে request/response transform করা হয়।
- **HTTP integration**: অন্য HTTP backend-এ proxy।
- **AWS service integration**: সরাসরি AWS সার্ভিস কল (যেমন Lambda ছাড়াই DynamoDB-তে লেখা)।

### Console step-by-step (HTTP API)
1. Console → **API Gateway** → **Create API** → **HTTP API** → **Build**।
2. **Add integration** → Lambda → আপনার function সিলেক্ট করুন।
3. **Configure routes**: যেমন `GET /users`, `POST /users`।
4. **Stages**: যেমন `$default` বা `prod`।
5. **Create** → Invoke URL কপি করুন → browser/curl দিয়ে টেস্ট।

### AWS CLI উদাহরণ (HTTP API + Lambda)

```bash
# HTTP API বানানো
API_ID=$(aws apigatewayv2 create-api \
  --name bangla-http-api \
  --protocol-type HTTP \
  --query 'ApiId' --output text)

# Lambda integration বানানো
INTEG_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri arn:aws:lambda:ap-south-1:111122223333:function:hello-bangla \
  --payload-format-version 2.0 \
  --query 'IntegrationId' --output text)

# Route বানানো
aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key 'GET /hello' \
  --target integrations/$INTEG_ID

# Stage বানানো (auto-deploy সহ)
aws apigatewayv2 create-stage \
  --api-id $API_ID --stage-name prod --auto-deploy

# Lambda-কে API Gateway থেকে invoke করার permission দেওয়া
aws lambda add-permission \
  --function-name hello-bangla \
  --statement-id apigw-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:ap-south-1:111122223333:$API_ID/*/*/hello"
```

---

## ৪. EventBridge

EventBridge হলো একটি **event bus** — বিভিন্ন সার্ভিস ও অ্যাপ থেকে event নেয় এবং rule অনুযায়ী target-এ route করে।

দুই প্রধান ব্যবহার:
1. **Scheduled rule (cron)** — নির্দিষ্ট সময়ে Lambda চালানো (cron job-এর serverless বিকল্প)।
2. **Event pattern** — যেমন "EC2 instance stopped হলে notify করো"।

```bash
# প্রতি ৫ মিনিটে Lambda চালানোর rule
aws events put-rule \
  --name every-5-min \
  --schedule-expression "rate(5 minutes)"

# Target হিসেবে Lambda যুক্ত করা
aws events put-targets \
  --rule every-5-min \
  --targets "Id"="1","Arn"="arn:aws:lambda:ap-south-1:111122223333:function:hello-bangla"

# EventBridge-কে Lambda invoke-এর permission
aws lambda add-permission \
  --function-name hello-bangla \
  --statement-id eventbridge-invoke \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn arn:aws:events:ap-south-1:111122223333:rule/every-5-min
```

cron expression উদাহরণ: `cron(0 9 * * ? *)` = প্রতিদিন সকাল ৯টা UTC।

---

## ৫. SQS (Simple Queue Service)

SQS হলো একটি **message queue** — producer message পাঠায়, consumer (যেমন Lambda) পরে সেটা process করে। এতে সার্ভিসগুলো **decoupled** থাকে; producer fast থাকলেও consumer ধীরে process করতে পারে।

### কেন দরকার?
- Spike absorb করা (buffer)।
- Failure হলে message হারায় না (retry + Dead Letter Queue)।
- সার্ভিসগুলোকে আলাদা করে রাখা।

### Standard vs FIFO

| বৈশিষ্ট্য | Standard | FIFO |
|----------|----------|------|
| Order | best-effort (গ্যারান্টি নেই) | strict order |
| Delivery | at-least-once (duplicate সম্ভব) | exactly-once |
| Throughput | প্রায় unlimited | সীমিত (3000/s batch সহ) |
| নাম শেষ | যেকোনো | অবশ্যই `.fifo` |
| কখন | high throughput, order জরুরি না | order/no-duplicate জরুরি (payment ইত্যাদি) |

```bash
# Standard queue
aws sqs create-queue --queue-name orders-queue

# FIFO queue
aws sqs create-queue --queue-name payments.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true

# Message পাঠানো
aws sqs send-message \
  --queue-url https://sqs.ap-south-1.amazonaws.com/111122223333/orders-queue \
  --message-body '{"orderId":123,"amount":50}'

# Message পড়া
aws sqs receive-message \
  --queue-url https://sqs.ap-south-1.amazonaws.com/111122223333/orders-queue \
  --max-number-of-messages 5
```

Lambda যখন SQS consume করে, প্রতিটি batch handler-এর `event["Records"]`-এ আসে:

```python
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        body = json.loads(record["body"])
        print("Processing order:", body["orderId"])
        # process logic এখানে
    return {"batchItemFailures": []}   # partial failure report করা যায়
```

---

## ৬. SNS (Simple Notification Service)

SNS হলো **pub/sub** (publish/subscribe) সার্ভিস। একটি **topic**-এ message publish করলে, সব **subscriber** সেটা পায় — fan-out pattern।

Subscriber হতে পারে: Lambda, SQS, HTTP endpoint, Email, SMS।

### SQS vs SNS — পার্থক্য
- **SQS**: এক message → এক consumer process করে (pull-based queue)।
- **SNS**: এক message → অনেক subscriber পায় (push-based broadcast)।
- প্রায়ই একসাথে **SNS → একাধিক SQS** (fan-out) pattern ব্যবহৃত হয়।

```bash
# Topic বানানো
TOPIC_ARN=$(aws sns create-topic --name order-events --query 'TopicArn' --output text)

# Email subscribe (confirm করতে হবে inbox থেকে)
aws sns subscribe --topic-arn $TOPIC_ARN \
  --protocol email --notification-endpoint you@example.com

# Publish
aws sns publish --topic-arn $TOPIC_ARN \
  --subject "New Order" --message "Order #123 placed"
```

---

## ৭. Step Functions

Step Functions হলো **workflow orchestration** সার্ভিস। একাধিক Lambda/সার্ভিসকে একটি state machine হিসেবে ধাপে ধাপে চালায় — retry, branching (Choice), parallel, error handling সব built-in।

### কেন দরকার?
- একটি Lambda আরেকটিকে call করে "spaghetti" বানানোর বদলে, visual workflow।
- Long-running process (দিন/সপ্তাহ ধরে চলতে পারে — Standard workflow)।
- Built-in retry/catch — error handling code লিখতে হয় না।

দুই ধরন: **Standard** (long, exactly-once, audit) ও **Express** (short, high-volume, সস্তা)।

```json
{
  "Comment": "Order processing workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-south-1:111122223333:function:validate",
      "Next": "ChargePayment"
    },
    "ChargePayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-south-1:111122223333:function:charge",
      "Retry": [{ "ErrorEquals": ["States.ALL"], "MaxAttempts": 3 }],
      "End": true
    }
  }
}
```

---

## ৮. Real-world উদাহরণ: Serverless REST API (Lambda + API Gateway + DynamoDB)

ধরা যাক আমরা একটি **Users API** বানাচ্ছি — user create ও get করা যাবে। এটি একটি ক্লাসিক serverless প্যাটার্ন।

```
Client → API Gateway (HTTP API) → Lambda → DynamoDB
```

### আর্কিটেকচার
| Component | কাজ |
|-----------|------|
| API Gateway | HTTPS endpoint, routing |
| Lambda | business logic |
| DynamoDB | serverless NoSQL database |
| IAM role | Lambda-কে DynamoDB access permission |

### DynamoDB table বানানো (CLI)

```bash
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=userId,AttributeType=S \
  --key-schema AttributeName=userId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

### Lambda function কোড (Python)

```python
# app.py — Users API handler (Lambda proxy integration)
import json
import os
import uuid
import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["TABLE_NAME"])


def _response(status, body):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(body),
    }


def lambda_handler(event, context):
    method = event["requestContext"]["http"]["method"]
    path = event["rawPath"]

    try:
        # POST /users → নতুন user create
        if method == "POST" and path == "/users":
            data = json.loads(event.get("body") or "{}")
            if "name" not in data:
                return _response(400, {"error": "name is required"})

            user = {
                "userId": str(uuid.uuid4()),
                "name": data["name"],
                "email": data.get("email", ""),
            }
            table.put_item(Item=user)
            return _response(201, user)

        # GET /users/{id} → একটি user পড়া
        if method == "GET" and path.startswith("/users/"):
            user_id = path.split("/")[-1]
            result = table.get_item(Key={"userId": user_id})
            item = result.get("Item")
            if not item:
                return _response(404, {"error": "user not found"})
            return _response(200, item)

        return _response(404, {"error": "route not found"})

    except Exception as e:
        print("Error:", str(e))
        return _response(500, {"error": "internal server error"})
```

### IAM permission (Lambda → DynamoDB)
Lambda-র execution role-এ এই policy যুক্ত করুন (least privilege):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:PutItem", "dynamodb:GetItem"],
    "Resource": "arn:aws:dynamodb:ap-south-1:111122223333:table/Users"
  }]
}
```

### Deploy ধাপগুলো
1. `zip function.zip app.py` → `aws lambda create-function ...` (env var `TABLE_NAME=Users`)।
2. HTTP API বানান, route `POST /users` ও `GET /users/{id}` → Lambda integration।
3. Lambda-কে API Gateway invoke permission দিন (`add-permission`)।
4. Invoke URL-এ test:

```bash
# Create
curl -X POST https://abc123.execute-api.ap-south-1.amazonaws.com/users \
  -d '{"name":"Hojayfa","email":"h@example.com"}'

# Get
curl https://abc123.execute-api.ap-south-1.amazonaws.com/users/<userId>
```

> বাস্তবে এই পুরো stack **AWS SAM** বা **Serverless Framework** বা **Terraform/CDK** দিয়ে এক কমান্ডে deploy করা হয় — manual CLI শুধু শেখার জন্য।

---

## ৯. Best Practices

- **One function, one responsibility** — ছোট, ফোকাসড function।
- **Env var ব্যবহার করুন**, কিন্তু secret-এর জন্য **Secrets Manager / SSM**।
- **Least privilege IAM** — function শুধু যা দরকার তাই access পাক।
- **Connection reuse** — DB client handler-এর বাইরে init করুন (cold start-এ একবার)।
- **Timeout ও memory tune করুন** — memory বাড়ালে CPU-ও বাড়ে; কখনো বেশি memory দ্রুত ও সস্তা পড়ে।
- **Dead Letter Queue (DLQ)** সেট করুন async invocation/SQS-এর জন্য।
- **Idempotency** — SQS/SNS at-least-once, তাই duplicate handle করুন।
- **CloudWatch Logs + X-Ray** দিয়ে observability।
- **Provisioned concurrency** শুধু latency-critical path-এ (খরচ বাড়ে)।
- **IaC (SAM/CDK/Terraform)** দিয়ে deploy করুন, manual click নয়।

---

## ১০. Common Mistakes (সাধারণ ভুল)

| ভুল | কেন সমস্যা | সমাধান |
|-----|-----------|--------|
| Secret env var-এ plaintext রাখা | leak হতে পারে | Secrets Manager/SSM |
| Lambda timeout খুব কম | কাজ শেষ হওয়ার আগেই কেটে যায় | timeout বাড়ান, max 15 min |
| DB connection handler-এর ভেতরে বানানো | প্রতি invoke-এ নতুন connection, ধীর | handler-এর বাইরে init |
| IAM `*` (full) permission | নিরাপত্তা ঝুঁকি | least privilege |
| Cold start উপেক্ষা করা | latency spike | provisioned concurrency / ছোট package |
| SQS message process শেষে delete না করা (manual) | message বারবার ফিরে আসে | Lambda trigger ব্যবহার (auto), নয়তো delete |
| FIFO না নিয়ে order ধরে রাখা | duplicate/out-of-order | FIFO queue |
| Lambda-কে invoke permission না দেওয়া | API Gateway/EventBridge fail | `add-permission` |
| বড় deployment package | cold start বাড়ে | Layer / dependency কমান |
| Synchronous chain (Lambda → Lambda → Lambda) | brittle, timeout | Step Functions ব্যবহার |

---

## ১১. ইন্টারভিউ / এক্সাম টিপস

- **Lambda max timeout = ১৫ মিনিট**, max memory ~১০ GB, `/tmp` ~৫১২ MB–১০ GB।
- **Cold start** কী, কখন হয়, কীভাবে কমানো যায় — খুব কমন প্রশ্ন। উত্তরে provisioned concurrency বলুন।
- **REST API vs HTTP API**: HTTP API সস্তা ও দ্রুত; REST API বেশি feature (API key, usage plan, caching, request validation)।
- **SQS Standard vs FIFO**: Standard = at-least-once + best-effort order; FIFO = exactly-once + strict order, নাম `.fifo`।
- **SQS vs SNS**: SQS = queue (one consumer pulls), SNS = pub/sub (many subscribers, push)। Fan-out = SNS → multiple SQS।
- **EventBridge** = event bus + cron scheduler (serverless cron)।
- **Step Functions** = workflow orchestration; Standard (long, exactly-once) vs Express (short, high-volume)।
- **Lambda triggers** কোন কোন সার্ভিস থেকে আসে তা মুখস্থ রাখুন (S3, API Gateway, SQS, SNS, DynamoDB Streams, EventBridge, Kinesis)।
- **Reserved vs Provisioned concurrency** পার্থক্য জানুন: Reserved = limit/guarantee, Provisioned = pre-warmed।
- **Serverless billing** = per request + per GB-second (duration × memory)।
- **Idempotency** ও **DLQ** — distributed system প্রশ্নে এগুলো বলতে পারলে নম্বর বাড়ে।
- **Layer** = shared code/dependency; deployment package ছোট রাখে।
- API Gateway → Lambda-তে **`AWS_PROXY`** integration type মনে রাখুন।

---

## সারসংক্ষেপ

Serverless দিয়ে আপনি server manage না করেই scalable, cost-efficient, event-driven অ্যাপ বানাতে পারেন। Lambda হলো compute-এর কেন্দ্র, API Gateway দিয়ে HTTP exposure, EventBridge দিয়ে scheduling/events, SQS/SNS দিয়ে messaging ও decoupling, এবং Step Functions দিয়ে workflow orchestration। পরবর্তী অধ্যায়ে আমরা **Containers (ECR, ECS, EKS, Fargate)** শিখব।
