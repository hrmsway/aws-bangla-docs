# 10 — Monitoring and Logging (মনিটরিং ও লগিং)

> AWS Zero to Advanced Course — বাংলা টিউটোরিয়াল

এই অধ্যায়ে আমরা শিখব কীভাবে AWS-এ আমাদের application ও infrastructure-এর স্বাস্থ্য (health) নজরে রাখতে হয়, সমস্যা হওয়ার আগেই ধরতে হয়, এবং কিছু খারাপ হলে দ্রুত root cause খুঁজে বের করতে হয়।

---

## সূচিপত্র

1. [Observability ধারণা](#1-observability-ধারণা)
2. [Amazon CloudWatch](#2-amazon-cloudwatch)
3. [CloudWatch Logs ও Logs Insights](#3-cloudwatch-logs-ও-logs-insights)
4. [CloudWatch Agent](#4-cloudwatch-agent)
5. [AWS CloudTrail](#5-aws-cloudtrail-api-audit-logs)
6. [AWS Config](#6-aws-config-compliance)
7. [AWS X-Ray (Tracing)](#7-aws-x-ray-distributed-tracing)
8. [EventBridge + CloudWatch](#8-eventbridge--cloudwatch)
9. [SNS Notification on Alarm](#9-sns-notification-on-alarm)
10. [Full Monitoring Setup উদাহরণ](#10-full-monitoring-setup-উদাহরণ)
11. [Best Practices](#11-best-practices)
12. [Common Mistakes](#12-common-mistakes)
13. [ইন্টারভিউ / এক্সাম টিপস](#13-ইন্টারভিউ--এক্সাম-টিপস)

---

## 1. Observability ধারণা

**Observability** মানে হলো — একটি system-কে বাইরে থেকে কতটা "বোঝা" যায়, তার ভেতরে কী ঘটছে তা output দেখে কতটা নির্ণয় করা যায়।

Monitoring আর Observability এক জিনিস নয়:

| বিষয় | Monitoring | Observability |
|------|-----------|---------------|
| প্রশ্ন | "system কি কাজ করছে?" (known questions) | "কেন কাজ করছে না?" (unknown questions) |
| ফোকাস | পূর্বনির্ধারিত metric/alarm | যেকোনো নতুন প্রশ্নের উত্তর খোঁজা |
| ডেটা | মূলত metrics | metrics + logs + traces সব মিলিয়ে |

### Three Pillars of Observability (তিনটি স্তম্ভ)

1. **Metrics** — সংখ্যাভিত্তিক সময়ভিত্তিক ডেটা (যেমন CPU 70%, request count 1200/min)। হালকা ও সস্তা।
2. **Logs** — ঘটনার text record (যেমন "User 42 login failed at 10:03")। বিস্তারিত কিন্তু ভারী।
3. **Traces** — একটি request কোন কোন service-এর ভেতর দিয়ে গেল তার পুরো যাত্রাপথ। distributed system-এ অপরিহার্য।

### কেন দরকার

- **Downtime কমানো** — সমস্যা ব্যবহারকারী টের পাওয়ার আগেই ধরা।
- **Performance** — কোথায় bottleneck তা বোঝা।
- **Security & Audit** — কে কী করেছে তার রেকর্ড।
- **Cost** — অব্যবহৃত resource ও over-provisioning ধরা।
- **Compliance** — GDPR, SOC2 ইত্যাদির জন্য প্রমাণযোগ্য লগ রাখা।

AWS-এ এই তিন স্তম্ভ মূলত সামলায় **CloudWatch** (metrics + logs), **X-Ray** (traces), আর audit-এর জন্য **CloudTrail**।

---

## 2. Amazon CloudWatch

**CloudWatch** হলো AWS-এর কেন্দ্রীয় monitoring সেবা। এটি প্রায় সব AWS service থেকে স্বয়ংক্রিয়ভাবে metric সংগ্রহ করে এবং আপনাকে alarm, dashboard, ও log রাখার সুবিধা দেয়।

### 2.1 Metrics

Metric হলো নির্দিষ্ট সময়ে একটি মানের পরিমাপ। প্রতিটি metric থাকে একটি **Namespace** (যেমন `AWS/EC2`), একটি **Metric Name** (যেমন `CPUUtilization`), এবং কিছু **Dimensions** (যেমন `InstanceId=i-0abc...`)।

- **Standard metrics** — ৫ মিনিট অন্তর, ফ্রি।
- **Detailed monitoring** — ১ মিনিট অন্তর, সামান্য খরচ।
- **High-resolution custom metrics** — ১ সেকেন্ড পর্যন্ত।

#### CLI উদাহরণ — custom metric পাঠানো

```bash
aws cloudwatch put-metric-data \
  --namespace "AUREV/Luna" \
  --metric-name "WhatsAppMessagesProcessed" \
  --value 128 \
  --unit Count \
  --dimensions Tenant=OTL,Channel=whatsapp
```

#### CLI উদাহরণ — metric statistics পড়া

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0abc1234 \
  --start-time 2026-06-29T00:00:00Z \
  --end-time 2026-06-29T01:00:00Z \
  --period 300 \
  --statistics Average Maximum
```

### 2.2 Alarms

Alarm একটি metric-কে watch করে এবং threshold ছাড়ালে action নেয় (SNS notify, Auto Scaling, EC2 stop ইত্যাদি)।

Alarm-এর তিনটি state: `OK`, `ALARM`, `INSUFFICIENT_DATA`।

#### Console step-by-step (Alarm তৈরি)

1. **CloudWatch Console** → বাঁ দিকে **Alarms** → **All alarms** → **Create alarm**।
2. **Select metric** → namespace বেছে নিন (যেমন `EC2 > Per-Instance Metrics > CPUUtilization`)।
3. **Conditions**: `Static`, `Greater than`, threshold `80`।
4. পরবর্তী ধাপে **Notification** → একটি SNS topic বেছে নিন (অথবা নতুন তৈরি করুন)।
5. Alarm-এর নাম দিন → **Create alarm**।

#### CLI উদাহরণ — alarm তৈরি

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "high-cpu-luna-api" \
  --alarm-description "Luna API EC2 CPU > 80% for 10 min" \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0abc1234 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:eu-south-1:111122223333:ops-alerts
```

> **Composite alarm**: একাধিক alarm-কে AND/OR দিয়ে যুক্ত করে noise কমানো যায়। যেমন "CPU high AND latency high হলে তবেই page করো"।

### 2.3 Dashboards

Dashboard হলো একাধিক metric/graph একসাথে দেখার একটি custom screen। team-এর সবাই এক জায়গায় system-এর অবস্থা দেখতে পারে।

#### CLI উদাহরণ — dashboard তৈরি

```bash
aws cloudwatch put-dashboard \
  --dashboard-name "Luna-Prod-Overview" \
  --dashboard-body '{
    "widgets": [
      {
        "type": "metric",
        "x": 0, "y": 0, "width": 12, "height": 6,
        "properties": {
          "title": "EC2 CPU",
          "region": "eu-south-1",
          "metrics": [["AWS/EC2","CPUUtilization","InstanceId","i-0abc1234"]],
          "period": 300,
          "stat": "Average"
        }
      }
    ]
  }'
```

---

## 3. CloudWatch Logs ও Logs Insights

### 3.1 Logs ধারণা

- **Log Group** — একটি application/service-এর সব লগের ধারক (যেমন `/aws/lambda/luna-webhook`)।
- **Log Stream** — একটি নির্দিষ্ট source (instance/container) থেকে আসা লগ লাইনের ধারা।
- **Retention** — ডিফল্টে লগ চিরকাল থাকে (খরচ বাড়ে!)। অবশ্যই retention সেট করুন।

#### CLI উদাহরণ — log group ও retention

```bash
aws logs create-log-group --log-group-name /aurev/luna/api
aws logs put-retention-policy \
  --log-group-name /aurev/luna/api \
  --retention-in-days 30
```

#### CLI উদাহরণ — লগ লাইভ দেখা (tail)

```bash
aws logs tail /aurev/luna/api --follow --since 10m --format short
```

### 3.2 Metric Filter (লগ থেকে metric বানানো)

লগে কোনো pattern (যেমন `ERROR`) কতবার এলো তা গুনে metric বানানো যায়, তারপর তার ওপর alarm দেওয়া যায়।

```bash
aws logs put-metric-filter \
  --log-group-name /aurev/luna/api \
  --filter-name ErrorCount \
  --filter-pattern '"ERROR"' \
  --metric-transformations \
      metricName=LunaApiErrors,metricNamespace=AUREV/Luna,metricValue=1
```

### 3.3 Logs Insights (কুয়েরি ভাষা)

Logs Insights দিয়ে SQL-এর মতো করে লগ অনুসন্ধান করা যায়।

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

আরেকটি উদাহরণ — slowest requests:

```sql
fields @timestamp, route, duration_ms
| filter ispresent(duration_ms)
| sort duration_ms desc
| limit 20
```

#### CLI দিয়ে Logs Insights query চালানো

```bash
QUERY_ID=$(aws logs start-query \
  --log-group-name /aurev/luna/api \
  --start-time $(date -d '1 hour ago' +%s) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | limit 20' \
  --query 'queryId' --output text)

aws logs get-query-results --query-id "$QUERY_ID"
```

---

## 4. CloudWatch Agent

ডিফল্টভাবে CloudWatch EC2-এর CPU, network ইত্যাদি hypervisor-level metric পায়, কিন্তু **memory usage, disk usage, ও application log file** পায় না। এগুলোর জন্য EC2/on-prem সার্ভারে **CloudWatch Agent** ইনস্টল করতে হয়।

### কেন দরকার

- Memory ও disk metric (যা ডিফল্টে পাওয়া যায় না)।
- nginx/app লগ ফাইলকে CloudWatch Logs-এ পাঠানো।
- on-premises সার্ভার মনিটর করা।

#### Install ও config (Amazon Linux উদাহরণ)

```bash
# install
sudo yum install -y amazon-cloudwatch-agent

# interactive wizard দিয়ে config বানান
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

# config দিয়ে চালু করুন (config SSM Parameter Store-এ রাখা হয়েছিল)
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c ssm:AmazonCloudWatch-linux -s
```

> Agent চালানোর জন্য EC2 instance-এ `CloudWatchAgentServerPolicy` IAM role attach করতে হবে।

---

## 5. AWS CloudTrail (API Audit Logs)

**CloudTrail** রেকর্ড করে — আপনার AWS account-এ **কে, কখন, কোন API call** করেছে। এটি security ও compliance-এর জন্য অপরিহার্য।

### CloudWatch vs CloudTrail (বহুল জিজ্ঞাসিত পার্থক্য)

| | CloudWatch | CloudTrail |
|---|-----------|-----------|
| কী মনিটর করে | performance/health (CPU, logs) | API activity (কে কী করল) |
| প্রশ্ন | "system ভালো আছে?" | "কে এটা করল?" |
| উদাহরণ | "CPU 90%" | "User X deleted bucket Y at 3pm" |

### Event types

- **Management events** — control plane (যেমন `RunInstances`, `CreateBucket`)। ডিফল্টে ৯০ দিন free Event history।
- **Data events** — data plane (যেমন S3 `GetObject`, Lambda invoke)। আলাদা enable করতে হয়, বেশি volume।
- **Insights events** — অস্বাভাবিক API activity pattern শনাক্ত করে।

### কেন দরকার

- Security investigation ("কে এই IAM role মুছল?")।
- Compliance audit trail।
- Unauthorized activity শনাক্ত।

#### Console step-by-step (Trail তৈরি)

1. **CloudTrail Console** → **Trails** → **Create trail**।
2. নাম দিন, একটি **S3 bucket** বেছে নিন (লগ এখানে জমবে)।
3. ঐচ্ছিক: **CloudWatch Logs**-এ ফরোয়ার্ড করুন (real-time alert-এর জন্য)।
4. **Log file SSE-KMS encryption** চালু রাখুন।
5. event types বেছে নিন → **Create**।

#### CLI উদাহরণ

```bash
aws cloudtrail create-trail \
  --name org-audit-trail \
  --s3-bucket-name aurev-cloudtrail-logs \
  --is-multi-region-trail \
  --kms-key-id arn:aws:kms:eu-south-1:111122223333:key/abcd-1234

aws cloudtrail start-logging --name org-audit-trail
```

> **Best practice**: multi-region trail + log file validation চালু করুন যাতে কেউ লগ টেম্পার করলে ধরা পড়ে (`--enable-log-file-validation`)।

---

## 6. AWS Config (Compliance)

**AWS Config** আপনার resource-গুলোর configuration-এর ইতিহাস রাখে এবং নিয়ম (rules) দিয়ে পরীক্ষা করে সেগুলো compliant কিনা।

CloudTrail বলে "কে পরিবর্তন করল", AWS Config বলে "এখন configuration কী এবং তা নিয়ম মানছে কিনা"।

### কেন দরকার

- "সব S3 bucket কি encrypted?" — এক ক্লিকে উত্তর।
- "এই security group-টি গত সপ্তাহে কেমন ছিল?" — configuration timeline।
- Auto-remediation — non-compliant resource স্বয়ংক্রিয়ভাবে ঠিক করা।

### উদাহরণ rules

- `s3-bucket-server-side-encryption-enabled`
- `restricted-ssh` (port 22 কি 0.0.0.0/0 থেকে খোলা?)
- `iam-user-mfa-enabled`

#### Console step-by-step

1. **AWS Config Console** → **Get started**।
2. কোন resource record করবে বাছুন (all resources সুপারিশকৃত)।
3. একটি S3 bucket ও SNS topic দিন।
4. **Rules** → AWS managed rule যেমন `encrypted-volumes` যোগ করুন।
5. Compliance dashboard-এ non-compliant resource দেখুন।

#### CLI উদাহরণ — managed rule যোগ

```bash
aws configservice put-config-rule --config-rule '{
  "ConfigRuleName": "s3-encryption-check",
  "Source": {
    "Owner": "AWS",
    "SourceIdentifier": "S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED"
  },
  "Scope": { "ComplianceResourceTypes": ["AWS::S3::Bucket"] }
}'
```

---

## 7. AWS X-Ray (Distributed Tracing)

**X-Ray** একটি request-এর microservice/Lambda/database জুড়ে পুরো যাত্রাপথ ট্রেস করে এবং দেখায় কোথায় সময় নষ্ট হচ্ছে বা error হচ্ছে।

### মূল ধারণা

- **Trace** — একটি end-to-end request।
- **Segment** — একটি service-এ ব্যয়িত সময়।
- **Subsegment** — segment-এর ভেতরের অংশ (যেমন DB call)।
- **Service Map** — service-গুলোর গ্রাফিক্যাল সম্পর্ক ও latency/error।

### কেন দরকার

- distributed system-এ "কোন service ধীর?" তা বোঝা।
- error-এর exact source খুঁজে বের করা।
- bottleneck analysis।

#### Python উদাহরণ (FastAPI-তে instrument)

```python
from aws_xray_sdk.core import xray_recorder, patch_all
from aws_xray_sdk.ext.fastapi.middleware import XRayMiddleware

patch_all()  # boto3, requests, sqlalchemy ইত্যাদি auto-instrument
app.add_middleware(XRayMiddleware, recorder=xray_recorder)

@xray_recorder.capture("rag_lookup")
def rag_lookup(query: str):
    ...
```

> Lambda-তে X-Ray চালু করতে শুধু **Active tracing** toggle অন করলেই হয়। ECS/EC2-তে X-Ray daemon (বা CloudWatch agent-এর built-in OTel collector) চালাতে হয়।

---

## 8. EventBridge + CloudWatch

**Amazon EventBridge** হলো একটি serverless event bus। CloudWatch-এর সাথে মিলিয়ে এটি দুইভাবে শক্তিশালী:

1. **Scheduled rules (cron)** — নির্দিষ্ট সময়ে Lambda/task চালানো (পুরোনো "CloudWatch Events" এখন EventBridge)।
2. **Event-driven actions** — কোনো AWS event (যেমন EC2 state change, GuardDuty finding) এলে স্বয়ংক্রিয় action।

### কেন দরকার

- প্রতি রাতে DB backup চালানো (cron)।
- কোনো alarm/finding এলে সাথে সাথে Lambda বা SNS trigger করা।

#### CLI উদাহরণ — প্রতি ৫ মিনিটে Lambda

```bash
aws events put-rule \
  --name luna-health-check \
  --schedule-expression "rate(5 minutes)"

aws events put-targets \
  --rule luna-health-check \
  --targets "Id=1,Arn=arn:aws:lambda:eu-south-1:111122223333:function:health-check"
```

#### Event pattern উদাহরণ — EC2 stopped হলে notify

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped", "terminated"] }
}
```

---

## 9. SNS Notification on Alarm

**Amazon SNS** (Simple Notification Service) হলো pub/sub messaging। CloudWatch alarm-এর সাথে এটি যুক্ত করে email/SMS/Slack/PagerDuty-তে notification পাঠানো যায়।

### Flow

```
Metric → CloudWatch Alarm (ALARM state) → SNS Topic → Subscribers (email/SMS/Lambda/HTTPS)
```

#### CLI উদাহরণ — topic, subscription, alarm যুক্ত করা

```bash
# 1) topic তৈরি
TOPIC_ARN=$(aws sns create-topic --name ops-alerts --query TopicArn --output text)

# 2) email subscribe (inbox-এ confirm করতে হবে)
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol email \
  --notification-endpoint ops@aurev.ai

# 3) alarm-এ topic যুক্ত করা
aws cloudwatch put-metric-alarm \
  --alarm-name billing-alert \
  --namespace AWS/Billing \
  --metric-name EstimatedCharges \
  --dimensions Name=Currency,Value=USD \
  --statistic Maximum --period 21600 \
  --evaluation-periods 1 --threshold 500 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions "$TOPIC_ARN"
```

> **টিপ**: alarm `OK` state-এও notify করতে `--ok-actions` ব্যবহার করুন, যাতে recovery বার্তাও পাওয়া যায়।

---

## 10. Full Monitoring Setup উদাহরণ

ধরা যাক আমরা একটি production web API (EC2 + ALB + RDS) মনিটর করব। নিচে একটি বাস্তবসম্মত পরিকল্পনা:

### লক্ষ্য

- API latency বা error বাড়লে on-call team জানবে।
- লগ ৩০ দিন রাখা হবে, error হলে count metric + alarm।
- সব API call audit (CloudTrail)।
- একটি dashboard-এ সবকিছু।

### ধাপসমূহ

1. **SNS topic** (`ops-alerts`) তৈরি করে on-call email/Slack subscribe।
2. **CloudWatch Agent** EC2-তে — memory, disk, app log পাঠানো।
3. **Log groups** + 30-day retention + `ERROR` metric filter।
4. **Alarms**:
   - ALB `HTTPCode_Target_5XX_Count` > 10 / 5min
   - ALB `TargetResponseTime` p95 > 1.5s
   - RDS `CPUUtilization` > 80%
   - RDS `FreeStorageSpace` < 10 GB
   - Lambda `Errors` > 0
   - সব alarm → `ops-alerts` SNS।
5. **Composite alarm** — "5XX high AND latency high" হলে তবেই page (noise কমাতে)।
6. **CloudTrail** multi-region trail → S3 + CloudWatch Logs।
7. **X-Ray** active tracing → bottleneck দেখা।
8. **Dashboard** `Prod-Overview` — সব মূল graph এক জায়গায়।
9. **EventBridge** scheduled rule — প্রতি ৫ মিনিটে synthetic health-check Lambda।

### একটি ছোট bash দিয়ে কয়েকটি ধাপ একসাথে

```bash
TOPIC=$(aws sns create-topic --name ops-alerts --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC" --protocol email \
  --notification-endpoint ops@aurev.ai

aws logs create-log-group --log-group-name /aurev/api
aws logs put-retention-policy --log-group-name /aurev/api --retention-in-days 30

aws cloudwatch put-metric-alarm \
  --alarm-name api-5xx-high \
  --namespace AWS/ApplicationELB --metric-name HTTPCode_Target_5XX_Count \
  --dimensions Name=LoadBalancer,Value=app/luna-alb/abc123 \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC"
```

---

## 11. Best Practices

- ✅ প্রতিটি log group-এ **retention** সেট করুন (নাহলে খরচ অসীম বাড়ে)।
- ✅ Alarm-এ সবসময় `treat-missing-data` ঠিকভাবে সেট করুন।
- ✅ Symptom-based alert দিন (latency, error rate) — শুধু resource metric নয়।
- ✅ **Composite alarm** দিয়ে alert fatigue/noise কমান।
- ✅ Multi-region **CloudTrail** + log file validation + KMS encryption।
- ✅ Metric, alarm, dashboard সব **IaC**-এ (CloudFormation/Terraform) রাখুন।
- ✅ Billing alarm দিন যাতে খরচ হঠাৎ লাফ দিলে জানা যায়।
- ✅ Structured (JSON) logging করুন — Logs Insights-এ query সহজ হয়।
- ✅ Tag দিয়ে resource organize করুন; dimension-এও tag ব্যবহার করুন।
- ✅ Dashboard team-wide শেয়ার করুন, একক ব্যক্তির ওপর নির্ভরতা কমান।

---

## 12. Common Mistakes

- ❌ **Retention সেট না করা** — লগ চিরকাল জমে বিল বাড়ে।
- ❌ **শুধু CPU monitor করা** — memory/disk CloudWatch agent ছাড়া পাওয়া যায় না, অনেকে ভুলে যায়।
- ❌ **`treat-missing-data` ভুল** — instance বন্ধ হলে alarm `INSUFFICIENT_DATA`-তে আটকে যায়, alert আসে না।
- ❌ **Alarm আছে কিন্তু action নেই** — alarm trigger হয় কিন্তু কেউ জানে না।
- ❌ **SNS subscription confirm না করা** — email link ক্লিক না করলে notification আসে না।
- ❌ **Alert fatigue** — অতিরিক্ত alarm-এ টিম alert উপেক্ষা করতে শুরু করে।
- ❌ **CloudTrail data events ভুলে যাওয়া** — S3 object-level access default-এ লগ হয় না।
- ❌ **X-Ray sampling না বোঝা** — 100% sample করলে খরচ বাড়ে; default sampling rule ব্যবহার করুন।
- ❌ **CloudWatch ও CloudTrail গুলিয়ে ফেলা** — পরীক্ষায় ও বাস্তবে দুটোর কাজ আলাদা।
- ❌ **Cross-region লগ ভুলে যাওয়া** — শুধু এক region মনিটর করা।

---

## 13. ইন্টারভিউ / এক্সাম টিপস

> এই অংশটি AWS Certified (SAA, SysOps, Developer) ও চাকরির ইন্টারভিউয়ের জন্য।

- **CloudWatch vs CloudTrail**: CloudWatch = performance/health; CloudTrail = কে কোন API call করল। এটি প্রায় সব পরীক্ষায় আসে।
- **AWS Config vs CloudTrail**: Config = "configuration এখন কী ও compliant কিনা"; CloudTrail = "কে পরিবর্তন করল"।
- **Memory metric** EC2-তে default নেই → **CloudWatch Agent** লাগে। (খুব common প্রশ্ন)
- **Detailed monitoring** = 1-minute; basic = 5-minute।
- **Alarm states**: OK / ALARM / INSUFFICIENT_DATA।
- **Composite alarm** = noise কমানোর সমাধান।
- **Metric filter** = লগ থেকে metric বানিয়ে তার ওপর alarm (যেমন error count)।
- **EventBridge** পুরোনো নাম "CloudWatch Events"; cron/scheduled task-এর জন্য ব্যবহার করুন।
- **X-Ray** = distributed tracing, service map, bottleneck খোঁজা।
- **Cross-account logging**: CloudWatch Logs subscription বা central logging account ব্যবহার।
- "Real-time alert on a specific API call (e.g., root login)" → CloudTrail → CloudWatch Logs → metric filter → alarm → SNS। এই pipeline মুখস্থ রাখুন।
- **Standard vs high-resolution metric**: high-res = 1-second পর্যন্ত, custom metric-এ।
- **SNS** = alarm থেকে human-কে জানানোর সাধারণ উপায় (email/SMS/Lambda/HTTPS)।

---

### সংক্ষেপে

| টুল | কাজ |
|-----|-----|
| CloudWatch | metrics, alarms, dashboards, logs |
| CloudWatch Agent | memory/disk metric, app logs |
| Logs Insights | লগ query করা |
| CloudTrail | API audit ("কে কী করল") |
| AWS Config | configuration compliance |
| X-Ray | distributed tracing |
| EventBridge | scheduled/event-driven actions |
| SNS | alarm থেকে notification |

পরবর্তী অধ্যায়: **11 — Security**। Monitoring ছাড়া security অসম্পূর্ণ — দুটো একসাথে শিখুন।
