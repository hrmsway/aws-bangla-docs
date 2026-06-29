# ১৪. Advanced Architecture on AWS (অ্যাডভান্সড আর্কিটেকচার)

> এই সেকশনটি কোর্সের সবচেয়ে অ্যাডভান্সড অংশ। এখানে আমরা শিখব কীভাবে একটি **production-grade, scalable, resilient এবং cost-efficient** আর্কিটেকচার AWS-এ ডিজাইন করতে হয়। শুধু "কোন সার্ভিস কী করে" তা নয় — বরং "কখন, কেন এবং কীভাবে" সেগুলো একসাথে ব্যবহার করতে হয় সেটাই এখানে মূল ফোকাস।

---

## সূচিপত্র (Table of Contents)

1. [AWS Well-Architected Framework — ৬টি Pillar](#১-aws-well-architected-framework)
2. [High Availability ও Disaster Recovery](#২-high-availability-ও-disaster-recovery)
3. [Multi-Region ও Multi-Account Architecture](#৩-multi-region-ও-multi-account-architecture)
4. [Microservices Architecture on AWS](#৪-microservices-architecture-on-aws)
5. [Event-Driven Architecture](#৫-event-driven-architecture)
6. [Caching Strategies](#৬-caching-strategies)
7. [Cost Optimization কৌশল](#৭-cost-optimization-কৌশল)
8. [Performance Optimization](#৮-performance-optimization)
9. [Case Study — Scalable E-Commerce Platform](#৯-case-study-scalable-e-commerce-platform)
10. [Common Mistakes ও Anti-Patterns](#১০-common-mistakes-ও-anti-patterns)
11. [ইন্টারভিউ / এক্সাম টিপস](#১১-ইন্টারভিউ--এক্সাম-টিপস)

---

## ১. AWS Well-Architected Framework

**Well-Architected Framework** হলো AWS-এর একটা official guideline বা "চেকলিস্ট", যা দিয়ে তুমি তোমার আর্কিটেকচার কতটা ভালো ডিজাইন করা হয়েছে সেটা যাচাই করতে পারো। ভাবো এটা একটা বাড়ি বানানোর সময় structural engineer-এর checklist — ভিত মজবুত কিনা, আগুন লাগলে কী হবে, বিদ্যুৎ খরচ কেমন হবে ইত্যাদি।

এটি **৬টি pillar** (স্তম্ভ) এর উপর দাঁড়িয়ে আছে। আগে ৫টি ছিল, ২০২১ সালে **Sustainability** যোগ হয়ে এখন ৬টি।

### সংক্ষিপ্ত টেবিল

| Pillar (স্তম্ভ) | মূল প্রশ্ন | প্রধান AWS সার্ভিস |
|---|---|---|
| Operational Excellence | আমরা কি কাজগুলো ঠিকভাবে চালাতে ও উন্নত করতে পারছি? | CloudWatch, CloudFormation, Systems Manager, X-Ray |
| Security | আমাদের data ও system কি সুরক্ষিত? | IAM, KMS, GuardDuty, WAF, Security Hub |
| Reliability | system fail করলে কি সেরে উঠতে পারে? | Multi-AZ, Auto Scaling, Route 53, backups |
| Performance Efficiency | আমরা কি সঠিক resource দক্ষভাবে ব্যবহার করছি? | Auto Scaling, ElastiCache, CloudFront, right instance types |
| Cost Optimization | আমরা কি অপ্রয়োজনীয় টাকা খরচ করছি? | Cost Explorer, Savings Plans, Spot, S3 lifecycle |
| Sustainability | আমাদের কাজের carbon footprint কেমন? | right-sizing, Graviton, serverless, region choice |

### 1.1 Operational Excellence (অপারেশনাল এক্সিলেন্স)

কীভাবে তুমি সিস্টেম **চালাও, মনিটর করো এবং ক্রমাগত উন্নত করো** — সেটাই এই pillar।

**মূল নীতিগুলো:**
- **Operations as code** — সবকিছু Infrastructure as Code (IaC) দিয়ে করো (CloudFormation/Terraform/CDK)। হাতে console-এ click করে সার্ভার বানানো মানে ভুল হওয়ার সম্ভাবনা বেশি এবং repeat করা কঠিন।
- **ছোট ছোট, reversible পরিবর্তন** করো — যাতে কিছু ভাঙলে দ্রুত rollback করা যায়।
- **Failure থেকে শেখো** — postmortem করো, কিন্তু ব্যক্তিকে দোষারোপ না করে process ঠিক করো (blameless culture)।

**বাস্তব উদাহরণ:** একটা deployment fail করলে CodeDeploy automatically আগের stable version-এ rollback করে দেয়। আর সব error CloudWatch Logs-এ যায়, যেখান থেকে alarm তৈরি হয়।

### 1.2 Security (সিকিউরিটি)

Data ও সিস্টেমকে রক্ষা করা। সবচেয়ে গুরুত্বপূর্ণ pillar — একটি breach পুরো ব্যবসা ধ্বংস করতে পারে।

**মূল নীতিগুলো:**
- **Least privilege** — প্রতিটি user/service-কে ঠিক যতটুকু দরকার ততটুকুই access দাও, এক বিন্দু বেশি নয়।
- **Defense in depth** — একটার পর একটা স্তর: network (VPC/Security Group), application (WAF), data (encryption)।
- **সব জায়গায় encryption** — at-rest (KMS, S3 encryption) এবং in-transit (TLS)।
- **Traceability** — কে কী করল সব log করো (CloudTrail)।

```bash
# উদাহরণ: একটি IAM policy যেখানে শুধু একটি নির্দিষ্ট S3 bucket-এ read access আছে
aws iam create-policy --policy-name ReadOnlyOneBucket \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::my-company-reports/*"
    }]
  }'
```

### 1.3 Reliability (রিলায়াবিলিটি)

সিস্টেম fail করলেও যাতে কাজ চালিয়ে যেতে পারে এবং নিজে থেকে recover করতে পারে।

**মূল নীতিগুলো:**
- **Automatic recovery** — health check fail করলে Auto Scaling নতুন instance বসিয়ে দেবে।
- **Horizontal scaling** — একটা বড় সার্ভারের বদলে অনেকগুলো ছোট সার্ভার ব্যবহার করো (single point of failure এড়াও)।
- **Capacity guess করো না** — Auto Scaling দিয়ে demand অনুযায়ী scale করো।
- **Multi-AZ** — কমপক্ষে দুটি Availability Zone-এ deploy করো।

**বাস্তব উদাহরণ:** RDS Multi-AZ চালু থাকলে primary database crash করলে standby replica-তে automatically failover হয়, downtime থাকে মাত্র কয়েক সেকেন্ড।

### 1.4 Performance Efficiency (পারফরম্যান্স এফিসিয়েন্সি)

সঠিক resource নির্বাচন করা এবং চাহিদা বদলালে দক্ষভাবে adapt করা।

**মূল নীতিগুলো:**
- **Democratize advanced tech** — নিজে সব না বানিয়ে managed service ব্যবহার করো (যেমন database নিজে চালানোর বদলে RDS/Aurora)।
- **Serverless ব্যবহার করো** যেখানে সম্ভব (Lambda, Fargate) — সার্ভার ম্যানেজ করার ঝামেলা নেই।
- **Experiment করো** — বিভিন্ন instance type, storage type test করে দেখো কোনটা ভালো।

**বাস্তব উদাহরণ:** static ছবি/CSS/JS CloudFront (CDN) দিয়ে serve করলে user-এর কাছে দ্রুত পৌঁছায় কারণ data তার নিকটতম edge location থেকে আসে।

### 1.5 Cost Optimization (কস্ট অপটিমাইজেশন)

সবচেয়ে কম খরচে business value তৈরি করা।

**মূল নীতিগুলো:**
- **Consumption model** — যতটুকু ব্যবহার করো ততটুকুই দাও।
- **Right-sizing** — অপ্রয়োজনীয় বড় instance বন্ধ করো।
- **Managed service** ব্যবহার করে operational খরচ কমাও।
- খরচ measure করো এবং কাকে কত খরচ হচ্ছে তা track করো (cost allocation tags)।

(বিস্তারিত [সেকশন ৭](#৭-cost-optimization-কৌশল)-এ আছে।)

### 1.6 Sustainability (সাসটেইনেবিলিটি)

পরিবেশের উপর প্রভাব (carbon footprint) কমানো — সবচেয়ে নতুন pillar।

**মূল নীতিগুলো:**
- কম resource ব্যবহার করো (right-sizing-ই sustainability-ও বটে)।
- **Graviton (ARM) processor** ব্যবহার করো — একই কাজে কম বিদ্যুৎ খরচ এবং কম দাম।
- **Serverless** ব্যবহার করো — idle সার্ভার মানে অপচয়।
- যেসব region-এ renewable energy বেশি সেখানে deploy করার কথা ভাবো।

> **মনে রাখো:** এই ৬টি pillar প্রায়ই একে অপরের সাথে **trade-off** তৈরি করে। যেমন বেশি reliability (Multi-Region) মানে বেশি cost। ভালো architect সেই balance খুঁজে বের করেন।

---

## ২. High Availability ও Disaster Recovery

দুটি আলাদা কিন্তু সম্পর্কিত ধারণা:

- **High Availability (HA):** সিস্টেম যাতে প্রায় সবসময় চালু থাকে (একটা সার্ভার বা AZ গেলেও কাজ চলে)। এটি দৈনন্দিন ছোটখাটো failure সামলায়।
- **Disaster Recovery (DR):** বড় বিপর্যয় (পুরো region down, প্রাকৃতিক দুর্যোগ, cyber attack) হলে কীভাবে অন্য জায়গায় সিস্টেম ফিরিয়ে আনা যায়।

### দুটি গুরুত্বপূর্ণ মেট্রিক

- **RTO (Recovery Time Objective):** বিপর্যয়ের পর কত দ্রুত সিস্টেম আবার চালু করতে হবে। অর্থাৎ কত downtime মেনে নেওয়া যায়।
- **RPO (Recovery Point Objective):** কতটুকু data হারানো মেনে নেওয়া যায়। অর্থাৎ সর্বশেষ backup কত পুরোনো হতে পারে।

> সহজ উদাহরণ: RTO = "দোকান আবার খুলতে কত সময়", RPO = "শেষ কত সময়ের বিক্রির হিসাব হারালাম"।

### DR Strategy তুলনা টেবিল

| Strategy | RTO (কত দ্রুত চালু) | RPO (কত data loss) | খরচ | বর্ণনা |
|---|---|---|---|---|
| **Backup & Restore** | ঘণ্টা (hours) | ঘণ্টা | সবচেয়ে কম | শুধু backup রাখা হয়, বিপর্যয়ে নতুন করে সব তৈরি করা হয় |
| **Pilot Light** | ১০ মিনিট – ঘণ্টা | মিনিট | কম | core component (যেমন DB replica) সবসময় চালু, বাকিটা দরকারে on |
| **Warm Standby** | মিনিট | সেকেন্ড–মিনিট | মাঝারি | পুরো সিস্টেমের একটা ছোট scaled-down কপি সবসময় চালু |
| **Multi-Site Active/Active** | প্রায় শূন্য (seconds) | প্রায় শূন্য | সবচেয়ে বেশি | দুটি region-ই একসাথে live traffic নেয় |

### বিস্তারিত

**১) Backup & Restore**
সবচেয়ে সহজ ও সস্তা। নিয়মিত EBS snapshot, RDS automated backup, এবং S3-তে data রাখা হয় (cross-region replication সহ)। বিপর্যয় হলে এই backup থেকে নতুন region-এ infrastructure (CloudFormation/Terraform দিয়ে) তৈরি করে data restore করা হয়।
- *উপযুক্ত:* অ-critical workload, যেখানে কয়েক ঘণ্টা downtime মেনে নেওয়া যায়।

**২) Pilot Light**
পাইলট লাইট মানে গ্যাস স্টোভের ছোট আগুন যা সবসময় জ্বলে। এখানে শুধু সবচেয়ে গুরুত্বপূর্ণ অংশ (যেমন database, একটি cross-region replica) সবসময় চালু থাকে। App server বন্ধ থাকে, বিপর্যয় হলে দ্রুত চালু করা হয়।
- *উপযুক্ত:* RTO কয়েক মিনিট থেকে এক ঘণ্টা চাইলে।

**৩) Warm Standby**
পুরো সিস্টেমের একটা ছোট সংস্করণ অন্য region-এ সবসময় চালু থাকে (কম capacity-তে)। বিপর্যয় হলে শুধু scale up করতে হয় এবং Route 53 দিয়ে traffic ঘুরিয়ে দিতে হয়।
- *উপযুক্ত:* business-critical app, মিনিটে recovery দরকার।

**৪) Multi-Site Active/Active**
দুই বা ততোধিক region একসাথে সব সময় production traffic হ্যান্ডেল করে। একটা region গেলে user টেরও পায় না।
- *উপযুক্ত:* mission-critical (ব্যাংক, বড় e-commerce), যেখানে কোনো downtime চলবে না — কিন্তু খরচ ও complexity সর্বোচ্চ।

```text
HA (single region):
  [ALB] -> AZ-a [EC2, RDS-primary]
        -> AZ-b [EC2, RDS-standby]   <- AZ fail হলেও চলে

DR (multi region):
  Region eu-south-1 (Milan)  <--replication-->  Region eu-west-1 (Ireland)
       (primary)                                    (standby/active)
```

---

## ৩. Multi-Region ও Multi-Account Architecture

### কেন একাধিক Account?

একটা বড় কোম্পানিতে সব কিছু একটা AWS account-এ রাখা বিপজ্জনক। আলাদা account দিলে:
- **Blast radius** কমে — একটা account-এ সমস্যা হলে অন্যগুলো নিরাপদ।
- **Billing আলাদা** হয় — কোন টিম কত খরচ করছে স্পষ্ট বোঝা যায়।
- **Security boundary** শক্ত হয় — dev টিম production database ছুঁতে পারবে না।

### AWS Organizations

একাধিক account-কে একসাথে কেন্দ্রীয়ভাবে ম্যানেজ করার সার্ভিস।

- **Organizational Units (OU):** account-গুলোকে গ্রুপে ভাগ করা (যেমন `Prod OU`, `Dev OU`, `Security OU`)।
- **Service Control Policies (SCP):** পুরো OU বা account-এর জন্য সর্বোচ্চ permission সীমা ঠিক করে দেয়। যেমন SCP দিয়ে বলা যায় "কোনো account কখনো `us-east-1` ছাড়া অন্য region ব্যবহার করতে পারবে না" — এমনকি admin-ও পারবে না।
- **Consolidated Billing:** সব account-এর বিল একসাথে আসে এবং volume discount পাওয়া যায়।

### AWS Control Tower

Organizations-এর উপরে একটা automated setup tool। নতুন কোম্পানির জন্য best-practice অনুযায়ী **multi-account environment** কয়েক ক্লিকে তৈরি করে দেয়। এটি **guardrails** (preventive ও detective rules) সেট করে দেয়।

### Landing Zone

"Landing Zone" হলো একটি pre-configured, secure, multi-account AWS environment — যেখানে নতুন application এসে "ল্যান্ড" করতে পারে। Control Tower মূলত একটা landing zone তৈরি করে দেয়, যাতে থাকে:
- একটি **management account** (billing, organization root)
- একটি **Log Archive account** (সব CloudTrail/Config log কেন্দ্রীয়ভাবে রাখা)
- একটি **Audit/Security account** (নিরাপত্তা টিমের read access)

```text
Management Account (Organizations root)
│
├── Security OU
│     ├── Log Archive Account
│     └── Audit Account
├── Infrastructure OU
│     ├── Networking Account (shared VPC, Transit Gateway)
│     └── Shared Services Account
└── Workloads OU
      ├── Prod OU  -> prod-app-1, prod-app-2
      └── Dev OU   -> dev-app-1, sandbox
```

### Multi-Region কেন?

- **Latency** কমাতে — user-এর কাছাকাছি region।
- **DR** — পুরো region down হলেও কাজ চলবে।
- **Data residency / compliance** — যেমন GDPR অনুযায়ী EU user-এর data EU region-এ রাখা।

**গুরুত্বপূর্ণ সার্ভিস:** Route 53 (DNS routing, latency/geo-based), CloudFront (global CDN), DynamoDB Global Tables, Aurora Global Database, S3 Cross-Region Replication।

---

## ৪. Microservices Architecture on AWS

### Monolith বনাম Microservices

| বিষয় | Monolith | Microservices |
|---|---|---|
| গঠন | এক বিশাল application | অনেক ছোট স্বাধীন service |
| Deploy | পুরোটা একসাথে | প্রতিটি আলাদা |
| Scaling | পুরোটা scale করতে হয় | শুধু যে service-এর দরকার তা scale |
| Failure | একটা bug পুরো app ফেলে দিতে পারে | একটা service গেলে বাকিরা চলে |
| Complexity | শুরুতে সহজ | distributed system জটিলতা বেশি |

> **Best practice:** ছোট প্রজেক্টে monolith দিয়ে শুরু করো। প্রয়োজন হলে তারপর microservices-এ ভাগ করো। শুরুতেই over-engineer করো না।

### AWS-এ microservices বানানোর উপায়

- **Compute:** ECS (Fargate), EKS (Kubernetes), অথবা Lambda।
- **API layer:** API Gateway অথবা Application Load Balancer।
- **Service discovery:** AWS Cloud Map।
- **Communication:**
  - *Synchronous:* REST/gRPC over API Gateway/ALB।
  - *Asynchronous:* SQS, SNS, EventBridge (নিচে আছে)।
- **Database per service:** প্রতিটি microservice-এর নিজের database থাকা উচিত (shared DB anti-pattern)।
- **Observability:** X-Ray দিয়ে distributed tracing (একটা request কোন কোন service-এর মধ্য দিয়ে গেল তা ট্র্যাক করা)।

```text
              ┌────────────┐
  Client ───> │ API Gateway│
              └─────┬──────┘
        ┌───────────┼────────────┐
        ▼           ▼            ▼
   [Orders svc] [Payment svc] [Inventory svc]
        │           │            │
   Orders-DB   Payment-DB   Inventory-DB
        └────► SQS / EventBridge ◄───┘   (async events)
```

**Best practices:** প্রতিটি service stateless রাখো (state DB/cache-এ রাখো), circuit breaker ব্যবহার করো (একটা service slow হলে পুরো সিস্টেম যাতে আটকে না যায়), এবং API version করো।

---

## ৫. Event-Driven Architecture

Event-driven মানে — সিস্টেমের একটা অংশ "একটা ঘটনা ঘটেছে" (event) বলে জানায়, আর অন্য অংশগুলো সেই খবর শুনে নিজেদের কাজ করে। এতে component-গুলো **loosely coupled** (একে অপরের উপর কম নির্ভরশীল) হয়।

**বাস্তব উদাহরণ:** একজন user অর্ডার দিল → "OrderPlaced" event তৈরি হলো → এই একই event শুনে (১) inventory কমালো, (২) confirmation email পাঠালো, (৩) analytics আপডেট হলো। Order service-কে জানতেও হয় না কে কে শুনছে।

### মূল সার্ভিসগুলো

| সার্ভিস | কাজ | কখন ব্যবহার |
|---|---|---|
| **SQS** | Queue — message জমা রাখে, এক consumer একটা করে নেয় | কাজ buffer করা, ধীরে process করা |
| **SNS** | Pub/Sub — এক message অনেক subscriber-কে পাঠায় (fan-out) | এক event, অনেক receiver |
| **EventBridge** | Event bus — rule দিয়ে event filter ও route করে | জটিল routing, SaaS/AWS service integration |
| **Kinesis** | Real-time data streaming, বিশাল volume | log/click stream, real-time analytics |

### SQS-এর দুই ধরন

- **Standard Queue:** প্রায় unlimited throughput, কিন্তু order guarantee নেই, message কখনো একাধিকবার আসতে পারে (at-least-once)।
- **FIFO Queue:** কড়া order বজায় রাখে এবং exactly-once delivery দেয়, কিন্তু throughput সীমিত।

> **Best practice:** সবসময় একটি **Dead Letter Queue (DLQ)** রাখো — যেসব message বারবার process করতে fail করে সেগুলো এখানে জমা হয়, যাতে পরে investigate করা যায়।

```text
                 ┌─────────────┐
 OrderPlaced ──> │ EventBridge │
                 └──────┬──────┘
       rule-match ──────┼──────────────┐
            ▼           ▼              ▼
       [Inventory]  [Email-SNS]   [Analytics-Kinesis]
                        │
                 (fan-out to SMS, push, log)
```

---

## ৬. Caching Strategies

Caching মানে — যে data বারবার লাগে তা দ্রুত-access করা যায় এমন জায়গায় রেখে দেওয়া, যাতে প্রতিবার মূল source (database) থেকে আনতে না হয়। এতে latency কমে এবং খরচ কমে।

### তিনটি প্রধান caching সার্ভিস

| সার্ভিস | কোথায় cache হয় | কী cache করে |
|---|---|---|
| **CloudFront** | Edge location (user-এর কাছে) | static content (ছবি, CSS, JS, video), এমনকি API response |
| **ElastiCache** | Application ও DB-এর মাঝে | database query result, session, leaderboard |
| **DAX** | DynamoDB-এর সামনে | DynamoDB read (microsecond latency) |

### 6.1 CloudFront (CDN)

বিশ্বজুড়ে edge location-এ content cache করে। বাংলাদেশের user যদি Milan-এর সার্ভার থেকে data চায়, তা ধীর হবে। কিন্তু CloudFront সেই content ঢাকার কাছের edge-এ cache করে রাখে → অনেক দ্রুত।
- **TTL (Time To Live):** কত সময় cache রাখা হবে।
- **Cache invalidation:** নতুন version দিলে পুরোনো cache মুছতে হয়।

### 6.2 ElastiCache (Redis / Memcached)

In-memory cache। সবচেয়ে কমন pattern:
- **Cache-aside (lazy loading):** App আগে cache দেখে; না থাকলে DB থেকে এনে cache-এ রাখে। সবচেয়ে বেশি ব্যবহৃত।
- **Write-through:** DB-তে লেখার সময় একই সাথে cache-ও update হয়।

| বিষয় | Redis | Memcached |
|---|---|---|
| Data structure | rich (list, set, sorted set) | শুধু simple key-value |
| Persistence | আছে | নেই |
| Replication / HA | আছে | নেই |
| ব্যবহার | leaderboard, pub/sub, session | সহজ caching, multi-thread |

### 6.3 DAX (DynamoDB Accelerator)

শুধু DynamoDB-এর জন্য একটি বিশেষ cache। DynamoDB-এর read latency মিলিসেকেন্ড থেকে **মাইক্রোসেকেন্ডে** নামিয়ে আনে, কোনো app code পরিবর্তন প্রায় ছাড়াই (DynamoDB-compatible API)।

> **মনে রাখো:** Cache invalidation হলো computer science-এর সবচেয়ে কঠিন সমস্যাগুলোর একটি। ভুল TTL মানে user পুরোনো data দেখবে। সঠিক balance দরকার।

---

## ৭. Cost Optimization কৌশল

AWS-এ টাকা নষ্ট করা খুব সহজ। নিচের কৌশলগুলো খরচ ৩০-৭০% পর্যন্ত কমাতে পারে।

### 7.1 Compute Pricing Model তুলনা

| মডেল | ছাড় | commitment | কখন ব্যবহার |
|---|---|---|---|
| **On-Demand** | নেই (পূর্ণ দাম) | নেই | অনিয়মিত/স্বল্পমেয়াদী workload |
| **Savings Plans** | ~৭২% পর্যন্ত | ১ বা ৩ বছর ($/hour commit) | স্থির, predictable workload (নমনীয়) |
| **Reserved Instances (RI)** | ~৭২% পর্যন্ত | ১ বা ৩ বছর (নির্দিষ্ট instance) | স্থির workload, নির্দিষ্ট type |
| **Spot Instances** | ~৯০% পর্যন্ত | নেই (যেকোনো সময় বন্ধ হতে পারে) | fault-tolerant, batch, CI, big data |

> **Savings Plans vs RI:** Savings Plans বেশি নমনীয় (instance family/region পরিবর্তন করা যায়), তাই বেশিরভাগ ক্ষেত্রে এখন এটাই recommended। RI পুরোনো কিন্তু এখনো কাজে লাগে যখন নির্দিষ্ট capacity reservation দরকার।

### 7.2 Right-Sizing

অনেক সময় একটি `m5.4xlarge` instance চলে যেখানে `m5.large`-ই যথেষ্ট। CloudWatch metrics (CPU, memory, network) দেখে **AWS Compute Optimizer** সুপারিশ করে কোন instance ছোট করা যায়।

### 7.3 S3 Lifecycle Policies

পুরোনো data যা কম access হয় তা সস্তা storage class-এ সরিয়ে দাও:

```text
S3 Standard (0-30 দিন, ঘন ঘন access)
   └─> S3 Standard-IA (30-90 দিন, কম access)
         └─> S3 Glacier Flexible (90-365 দিন, archive)
               └─> S3 Glacier Deep Archive (1 বছর+, খুব সস্তা, ঘণ্টায় retrieve)
                     └─> Delete (অপ্রয়োজনীয় হলে)
```

> অথবা **S3 Intelligent-Tiering** ব্যবহার করো — এটি access pattern দেখে নিজে নিজেই tier পরিবর্তন করে, তোমাকে rule লিখতে হয় না।

### 7.4 মনিটরিং ও কন্ট্রোল টুল

- **Cost Explorer:** খরচের visualize, trend ও forecast দেখা।
- **AWS Budgets:** নির্দিষ্ট সীমা অতিক্রম করলে alert (যেমন "মাসে $৫০০ ছাড়ালে email")।
- **Cost Anomaly Detection:** ML দিয়ে হঠাৎ অস্বাভাবিক খরচ ধরে।
- **Cost Allocation Tags:** প্রতিটি resource-এ tag (যেমন `team=luna`, `env=prod`) দিয়ে কে কত খরচ করছে track করা।

### 7.5 আরও কৌশল

- **Graviton (ARM)** instance — একই performance-এ ~২০% কম দাম + কম বিদ্যুৎ।
- **Serverless** (Lambda, Fargate Spot) — idle সময়ে টাকা লাগে না।
- অপ্রয়োজনীয় resource মুছো — unattached EBS volume, পুরোনো snapshot, idle Elastic IP, পুরোনো load balancer।
- **NAT Gateway** খরচ বেশি — VPC Endpoint দিয়ে S3/DynamoDB traffic NAT এড়িয়ে সরাসরি পাঠাও।

---

## ৮. Performance Optimization

### মূল লক্ষ্য: latency কমানো এবং throughput বাড়ানো।

**১) Compute**
- সঠিক instance family বেছে নাও (compute-optimized `c`, memory-optimized `r`, general `m`)।
- Auto Scaling দিয়ে চাহিদা অনুযায়ী scale করো।

**২) Storage**
- IOPS দরকার হলে `gp3` বা `io2` EBS volume; বড় sequential read-এ throughput-optimized।
- ঘন ঘন read হওয়া S3 object-এ CloudFront বসাও।

**৩) Database**
- **Read replica** ব্যবহার করো — read traffic কে replica-তে পাঠিয়ে primary-র load কমাও।
- ধীর query-র জন্য সঠিক **index** দাও।
- Connection pooling করো (RDS Proxy)।
- ElastiCache/DAX দিয়ে repeated query cache করো।

**৪) Network**
- CloudFront + Route 53 latency-based routing।
- **Global Accelerator** — TCP/UDP traffic-কে AWS-এর backbone network দিয়ে দ্রুত গন্তব্যে পাঠায়।

**৫) Application**
- Asynchronous processing — ভারী কাজ (image resize, email) queue-তে পাঠিয়ে user-কে দ্রুত response দাও।

> **Best practice:** আগে **measure** করো (CloudWatch, X-Ray), তারপর optimize করো। অনুমানে optimize করা সময়ের অপচয়।

---

## ৯. Case Study — Scalable E-Commerce Platform

ধরা যাক আমরা একটা বড় e-commerce platform বানাচ্ছি যা millions user হ্যান্ডেল করবে, Black Friday-তে ১০ গুণ traffic আসবে, এবং কখনো down হওয়া যাবে না।

### আর্কিটেকচার ডায়াগ্রাম (বর্ণনা)

```text
                          [ Route 53 (DNS, health check, latency routing) ]
                                            │
                                  [ CloudFront (CDN + WAF) ]
                                            │
                          ┌─────────────────┴──────────────────┐
                          ▼                                     ▼
                 [ S3 (static site,                    [ Application Load Balancer ]
                   product images) ]                            │
                                                ┌───────────────┼───────────────┐
                                                ▼               ▼               ▼
                                          [ ECS Fargate ]  [ ECS Fargate ]  [ ECS Fargate ]
                                          Catalog svc      Cart svc         Order svc
                                                │               │               │
                                                ▼               ▼               ▼
                                      [Aurora read    ] [ElastiCache Redis] [Aurora primary]
                                      [ replicas      ]  (cart/session)     (orders, Multi-AZ)
                                                │
                          DynamoDB (+DAX) — product catalog, high read
                                                │
        Order placed ─> EventBridge ─> SQS ─> [ Lambda: email, invoice, inventory update ]
                                                │
                          OpenSearch — product search & filtering
                          Kinesis ─> analytics / recommendation pipeline
```

### Layer-by-layer ব্যাখ্যা

1. **Edge (Route 53 + CloudFront + WAF):** DNS routing, static content cache করে দ্রুত serve, এবং WAF malicious request (SQL injection, DDoS) আটকায়।
2. **Static layer (S3):** product image, CSS, JS, এমনকি পুরো frontend (React) S3 + CloudFront থেকে serve হয় — সস্তা ও দ্রুত।
3. **Compute layer (ECS Fargate + ALB):** প্রতিটি domain (catalog, cart, order) আলাদা microservice, Auto Scaling দিয়ে demand অনুযায়ী scale করে। Fargate বলে সার্ভার ম্যানেজ করতে হয় না।
4. **Data layer:**
   - **Aurora (Multi-AZ + read replica):** order ও transactional data — reliable ও scalable।
   - **DynamoDB + DAX:** product catalog — বিশাল read volume microsecond latency-তে।
   - **ElastiCache Redis:** shopping cart ও session — দ্রুত, ephemeral data।
   - **OpenSearch:** product search ও filter।
5. **Async / event layer:** অর্ডার হলে EventBridge → SQS → Lambda। ইনভেন্টরি আপডেট, email, invoice সব background-এ — checkout দ্রুত থাকে।
6. **Analytics:** Kinesis দিয়ে clickstream/order event stream করে recommendation engine ও dashboard চালানো হয়।

### এটি কীভাবে Well-Architected pillar মেলায়

| Pillar | এই ডিজাইনে কীভাবে |
|---|---|
| Reliability | Multi-AZ Aurora, Auto Scaling, multi-AZ ECS, SQS DLQ |
| Performance | CloudFront, DAX, ElastiCache, read replica, async |
| Security | WAF, IAM least-privilege, KMS encryption, VPC private subnet |
| Cost | Fargate Spot for batch, Savings Plans, S3 lifecycle, DynamoDB on-demand |
| Operational Excellence | IaC (CDK), CloudWatch dashboards, X-Ray tracing |
| Sustainability | Graviton, serverless, right-sizing |

### DR পরিকল্পনা
- Aurora Global Database দিয়ে দ্বিতীয় region-এ replica (Warm Standby)।
- S3 Cross-Region Replication।
- Route 53 health check fail করলে দ্বিতীয় region-এ failover। লক্ষ্য: RTO < ৫ মিনিট, RPO < ১ মিনিট।

---

## ১০. Common Mistakes ও Anti-Patterns

| ভুল / Anti-pattern | কেন খারাপ | সঠিক পথ |
|---|---|---|
| Root account দিয়ে দৈনন্দিন কাজ | root হ্যাক হলে সব শেষ | IAM user/role, root-এ MFA, root তালাবন্ধ |
| Single AZ-তে সব deploy | AZ গেলে পুরো app down | কমপক্ষে দুই AZ (Multi-AZ) |
| Security Group-এ `0.0.0.0/0` সব port খোলা | পুরো ইন্টারনেট ঢুকতে পারে | least-privilege rule, নির্দিষ্ট IP/port |
| হাতে console-এ infra বানানো | repeat করা/audit করা কঠিন, drift হয় | Infrastructure as Code (CloudFormation/Terraform/CDK) |
| Microservices দিয়ে শুরু (ছোট দল) | অকারণ complexity | আগে monolith, পরে দরকারে ভাগ |
| সব microservice একটি shared database | coupling, একসাথে fail | database per service |
| Capacity আগে থেকে guess করা | হয় কম পড়ে নয় টাকা নষ্ট | Auto Scaling |
| Cache ছাড়া সরাসরি DB-তে সব read | DB overload, ধীর, ব্যয়বহুল | ElastiCache/DAX/CloudFront |
| Backup আছে কিন্তু কখনো restore test হয়নি | বিপর্যয়ের সময় backup কাজ না-ও করতে পারে | নিয়মিত DR drill |
| সব On-Demand instance | অপ্রয়োজনে ৭০% বেশি খরচ | Savings Plans / Spot |
| Logging/monitoring ছাড়া deploy | সমস্যা হলে অন্ধকারে থাকতে হয় | CloudWatch, CloudTrail, X-Ray প্রথম থেকেই |
| Hard-coded secret কোডে/AMI-তে | leak হলে বিপদ | Secrets Manager / Parameter Store + KMS |
| Stateful application server | scale ও recovery কঠিন | stateless app, state DB/cache-এ |

---

## ১১. ইন্টারভিউ / এক্সাম টিপস

> AWS Solutions Architect Associate/Professional এবং চাকরির ইন্টারভিউতে এই অংশ থেকে প্রচুর প্রশ্ন আসে।

**মনে রাখার সূত্র:**
- **RTO = সময়** (কত দ্রুত ফিরবে), **RPO = data** (কতটা হারাবে)। DR strategy-র order সস্তা→দামি: **Backup & Restore → Pilot Light → Warm Standby → Active/Active**।
- **Multi-AZ = HA** (একই region, high availability), **Multi-Region = DR** (ভিন্ন region, disaster recovery)। RDS-এ Multi-AZ = failover/HA, Read Replica = scaling/performance।
- **SQS = decouple/queue (1-to-1), SNS = fan-out (1-to-many), EventBridge = filter/route**, Kinesis = real-time streaming (big volume)।
- **Savings Plans/RI = predictable workload, Spot = fault-tolerant/batch, On-Demand = unpredictable**।
- **CloudFront = global static/edge cache, ElastiCache = DB query/session cache, DAX = শুধু DynamoDB।**
- **SCP** কাউকে permission *দেয় না*, শুধু সর্বোচ্চ সীমা *বেঁধে দেয়*।
- **Control Tower** = automated landing zone; **Organizations** = তার ভিত্তি (account + SCP + consolidated billing)।

**প্রশ্ন এলে যেভাবে ভাববে:**
1. প্রশ্নে keyword খোঁজো — "lowest cost" (Spot/S3 Glacier), "highest availability" (Multi-Region active/active), "minimal downtime" (Warm Standby/failover), "real-time" (Kinesis), "decouple" (SQS), "least operational overhead" (serverless/managed)।
2. দুটি উত্তর সঠিক মনে হলে — যেটি **cost + operational overhead কম** এবং **AWS-managed**, সেটিই সাধারণত সঠিক।
3. "managed service" সবসময় "নিজে চালানোর" চেয়ে ভালো উত্তর (ব্যতিক্রম: specific control দরকার হলে)।

**দ্রুত রিভিশন চেকলিস্ট:**
- [ ] ৬টি pillar নাম ও এক-লাইন ব্যাখ্যা বলতে পারি
- [ ] ৪টি DR strategy RTO/RPO/cost সহ তুলনা করতে পারি
- [ ] SQS vs SNS vs EventBridge vs Kinesis পার্থক্য পরিষ্কার
- [ ] Savings Plans vs RI vs Spot কখন কোনটা
- [ ] CloudFront vs ElastiCache vs DAX
- [ ] Organizations + Control Tower + Landing Zone সম্পর্ক
- [ ] Multi-AZ (HA) vs Multi-Region (DR) পার্থক্য
- [ ] অন্তত ৫টি common anti-pattern ও তাদের সমাধান

---

### আরও পড়াশোনা
- AWS Well-Architected Framework whitepaper (aws.amazon.com/architecture/well-architected)
- AWS Architecture Center — reference architecture diagram
- "AWS Disaster Recovery Workloads on AWS" whitepaper

> **শেষ কথা:** ভালো architect হওয়ার মূল মন্ত্র — **"It depends"**। কোনো একটিমাত্র সঠিক উত্তর নেই; প্রতিটি সিদ্ধান্ত cost, performance, reliability ও complexity-র মধ্যে একটা trade-off। এই trade-off গুলো বুঝে সিদ্ধান্ত নিতে পারাই হলো advanced architecture-এর আসল দক্ষতা।
