# ০০ - পরিচিতি: ক্লাউড কম্পিউটিং ও AWS

> এই অধ্যায়টি "zero to advanced" AWS কোর্সের প্রথম ধাপ। এখানে আমরা একদম শূন্য থেকে শুরু করব — ক্লাউড কম্পিউটিং আসলে কী, কেন দরকার, AWS কোথা থেকে এলো এবং কীভাবে আপনি নিজের যাত্রা শুরু করবেন। কোনো পূর্ব অভিজ্ঞতা লাগবে না।

---

## সূচিপত্র

1. [ক্লাউড কম্পিউটিং কী?](#১-ক্লাউড-কম্পিউটিং-কী)
2. [On-premise vs Cloud](#২-on-premise-vs-cloud)
3. [IaaS, PaaS, SaaS](#৩-iaas-paas-saas)
4. [AWS কী এবং কেন?](#৪-aws-কী-এবং-কেন)
5. [AWS Global Infrastructure](#৫-aws-global-infrastructure)
6. [AWS এর প্রধান সার্ভিস ক্যাটাগরি](#৬-aws-এর-প্রধান-সার্ভিস-ক্যাটাগরি)
7. [Pricing Model (Pay-as-you-go)](#৭-pricing-model-pay-as-you-go)
8. [AWS Free Tier](#৮-aws-free-tier)
9. [কীভাবে শুরু করবেন](#৯-কীভাবে-শুরু-করবেন)
10. [Best Practices](#১০-best-practices)
11. [Common Mistakes](#১১-common-mistakes)
12. [ইন্টারভিউ/এক্সাম টিপস](#১২-ইন্টারভিউএক্সাম-টিপস)

---

## ১. ক্লাউড কম্পিউটিং কী?

### সহজ ব্যাখ্যা

কল্পনা করুন আপনি একটা ওয়েবসাইট বানাতে চান। পুরোনো দিনে আপনাকে নিজের একটা কম্পিউটার (server) কিনতে হতো, সেটাকে একটা ঠান্ডা ঘরে রাখতে হতো, electricity দিতে হতো, internet connection দিতে হতো, এবং সবসময় চালু রাখতে হতো। এটা ব্যয়বহুল এবং ঝামেলার।

**Cloud computing** মানে হলো — এই সব computing resource (server, storage, database, networking ইত্যাদি) আপনি internet এর মাধ্যমে অন্য কারো (যেমন Amazon) কাছ থেকে ভাড়া নেবেন এবং যতটুকু ব্যবহার করবেন ততটুকুর টাকা দেবেন।

> সহজ উপমা: বিদ্যুৎ যেমন আপনি নিজের ঘরে generator বসিয়ে বানান না, বরং বিদ্যুৎ কোম্পানি থেকে নেন এবং মিটার অনুযায়ী বিল দেন — cloud computing ঠিক তেমনই। আপনি computing power "মিটার" অনুযায়ী ভাড়া নেন।

### কেন দরকার?

| সমস্যা (পুরোনো পদ্ধতি) | সমাধান (cloud) |
|------------------------|----------------|
| Server কিনতে অনেক টাকা (CapEx) | শুধু ব্যবহারের টাকা (OpEx) |
| Server বসাতে সপ্তাহ-মাস লাগে | কয়েক মিনিটে server চালু |
| ব্যবহার কম থাকলেও পুরো খরচ | যতটুকু লাগে ততটুকু খরচ |
| হঠাৎ বেশি traffic হলে সামলানো কঠিন | স্বয়ংক্রিয়ভাবে scale করা যায় |
| Hardware fail করলে নিজে ঠিক করতে হয় | provider সামলায় |

### ক্লাউড কম্পিউটিং এর মূল বৈশিষ্ট্য

- **On-demand self-service** — দরকার হলেই নিজে নিজে resource নিতে পারবেন, কাউকে ফোন করতে হবে না।
- **Broad network access** — internet দিয়ে যেকোনো জায়গা থেকে access।
- **Resource pooling** — একই বিশাল pool থেকে অনেক গ্রাহক resource পায়।
- **Rapid elasticity** — দ্রুত বাড়ানো-কমানো যায়।
- **Measured service** — ঠিক যতটুকু ব্যবহার, ততটুকু মাপা ও বিল হয়।

---

## ২. On-premise vs Cloud

### On-premise কী?

**On-premise** (সংক্ষেপে "on-prem") মানে হলো আপনার নিজের প্রতিষ্ঠানের ভেতরে নিজের কেনা server ও hardware দিয়ে সবকিছু চালানো। সবকিছুর দায়িত্ব আপনার — কেনা, বসানো, নিরাপত্তা, রক্ষণাবেক্ষণ।

### তুলনা টেবিল

| বিষয় | On-premise | Cloud (AWS) |
|------|-----------|-------------|
| প্রাথমিক খরচ | অনেক বেশি (hardware কিনতে হয়) | প্রায় শূন্য |
| খরচের ধরন | CapEx (Capital Expenditure) | OpEx (Operational Expenditure) |
| Setup সময় | সপ্তাহ/মাস | মিনিট |
| Scaling | কঠিন, hardware কিনতে হয় | কয়েক ক্লিকে |
| রক্ষণাবেক্ষণ | আপনার দায়িত্ব | provider এর দায়িত্ব |
| Disaster recovery | নিজে ব্যবস্থা করতে হয় | সহজে multi-region |
| নিয়ন্ত্রণ | পূর্ণ নিয়ন্ত্রণ | কিছুটা provider নির্ভর |
| উদাহরণ ব্যবহার | কড়া regulatory/data residency প্রয়োজন | startup, scaling app, MVP |

### Hybrid ও Multi-cloud

- **Hybrid cloud** — কিছু কাজ নিজের data center এ, কিছু cloud এ।
- **Multi-cloud** — একাধিক provider (AWS + Azure + GCP) একসাথে ব্যবহার।

### Real-world উদাহরণ

ধরুন একটি luxury travel platform (যেমন একটি AI concierge চালায়)। শুরুতে যদি তারা on-premise server কিনত, তাহলে কয়েক লক্ষ টাকা লাগত এবং বুকিং কম থাকা মৌসুমেও পুরো খরচ দিতে হতো। কিন্তু cloud এ তারা peak season এ বেশি server নেয়, off-season এ কমিয়ে দেয় — খরচ ঠিক চাহিদা অনুযায়ী।

---

## ৩. IaaS, PaaS, SaaS

Cloud service তিনটি প্রধান মডেলে আসে। মূল পার্থক্য হলো — **আপনি কতটুকু manage করেন আর provider কতটুকু করে।**

### সহজ উপমা: পিৎজা খাওয়া 🍕

| মডেল | উপমা | আপনি করেন | provider করে |
|------|------|-----------|--------------|
| On-premise | বাড়িতে সব বানানো | সব (ময়দা, চুলা, সব) | কিছুই না |
| **IaaS** | বাজার থেকে কাঁচামাল কিনে রান্না | OS, app, data manage | hardware, networking |
| **PaaS** | রেডিমেড পিৎজা base কিনে নিজে টপিং | শুধু app ও data | OS, runtime, scaling |
| **SaaS** | রেস্টুরেন্টে গিয়ে খাওয়া | কিছুই না, শুধু ব্যবহার | সব |

### IaaS (Infrastructure as a Service)

আপনি virtual server, storage, networking ভাড়া নেন। OS থেকে শুরু করে সব আপনি manage করেন। সবচেয়ে নমনীয় কিন্তু সবচেয়ে বেশি দায়িত্ব।

- **AWS উদাহরণ:** EC2 (virtual server), EBS (disk), VPC (networking)
- **কখন:** যখন পূর্ণ নিয়ন্ত্রণ দরকার।

### PaaS (Platform as a Service)

আপনি শুধু code দেন, বাকি (OS, scaling, patching) provider সামলায়।

- **AWS উদাহরণ:** Elastic Beanstalk, AWS Lambda, RDS (managed database)
- **কখন:** developer দ্রুত app deploy করতে চায়, infrastructure নিয়ে মাথা ঘামাতে চায় না।

### SaaS (Software as a Service)

পুরো software ready, আপনি শুধু ব্যবহার করেন।

- **উদাহরণ:** Gmail, Dropbox, Salesforce, Zoom
- **AWS উদাহরণ:** Amazon WorkMail, Amazon Chime
- **কখন:** software বানানোর দরকার নেই, শুধু ব্যবহার দরকার।

> **মনে রাখার সূত্র:** যত নিচে নামবেন (IaaS → SaaS) তত কম control কিন্তু তত কম দায়িত্ব।

---

## ৪. AWS কী এবং কেন?

### AWS কী?

**AWS (Amazon Web Services)** হলো Amazon এর cloud computing platform। ২০০৬ সালে চালু হয়, এবং এখন এটি পৃথিবীর সবচেয়ে বড় cloud provider। ২০০+ এর বেশি service আছে — compute, storage, database, AI/ML, networking, security সবকিছু।

### কেন AWS?

| কারণ | ব্যাখ্যা |
|------|---------|
| **Market leader** | বৃহত্তম market share, সবচেয়ে পরিণত platform |
| **বিশাল service catalog** | ২০০+ service, প্রায় সব দরকার মেটে |
| **Global reach** | পৃথিবীজুড়ে data center |
| **Mature ecosystem** | বিশাল community, documentation, tutorial |
| **Job market** | AWS skill এর প্রচুর চাহিদা |
| **Pay-as-you-go** | আগাম বিনিয়োগ নেই |
| **Security & compliance** | অনেক certification (ISO, SOC, GDPR ইত্যাদি) |

### Real-world উদাহরণ

Netflix, Airbnb, NASA, এমনকি অনেক ব্যাংক ও সরকারি প্রতিষ্ঠান AWS ব্যবহার করে। একটি AI travel concierge platform যেমন তাদের backend (FastAPI), database (PostgreSQL), background worker, এবং AI inference — সবকিছু AWS এর উপর চালাতে পারে, এবং data নির্দিষ্ট region (যেমন EU) এর মধ্যে রাখতে পারে compliance এর জন্য।

---

## ৫. AWS Global Infrastructure

AWS এর পুরো পৃথিবীতে ছড়ানো physical infrastructure। এটি বোঝা খুব গুরুত্বপূর্ণ কারণ এটি দিয়েই latency, availability, এবং compliance নির্ধারিত হয়।

### Regions

**Region** হলো পৃথিবীর একটি ভৌগোলিক এলাকা যেখানে AWS এর data center আছে। প্রতিটি region সম্পূর্ণ স্বাধীন।

- উদাহরণ: `us-east-1` (N. Virginia), `eu-south-1` (Milan), `ap-southeast-1` (Singapore)
- প্রতিটি region এর একটি কোড আছে।
- **কেন গুরুত্বপূর্ণ:**
  - **Latency** — user এর কাছাকাছি region নিলে দ্রুত।
  - **Compliance/Data residency** — কিছু আইনে data নির্দিষ্ট দেশে রাখতে হয় (যেমন EU data EU-তে)।
  - **Pricing** — region ভেদে দাম ভিন্ন।

### Availability Zones (AZ)

প্রতিটি Region এর ভেতরে একাধিক **Availability Zone** থাকে। প্রতিটি AZ হলো এক বা একাধিক আলাদা data center, যাদের নিজস্ব power, cooling, networking আছে এবং একে অপর থেকে ভৌগোলিকভাবে কিছুটা দূরে।

- উদাহরণ: `eu-south-1a`, `eu-south-1b`, `eu-south-1c`
- **কেন গুরুত্বপূর্ণ:** একটি AZ এ সমস্যা হলে (বন্যা, power failure) অন্য AZ এ আপনার app চালু থাকে। তাই **high availability** এর জন্য একাধিক AZ তে deploy করা হয়।

### Edge Locations

**Edge Location** হলো ছোট ছোট data center যা content user এর কাছাকাছি পৌঁছে দেয় (caching)। এগুলো Region এর চেয়ে অনেক বেশি সংখ্যায় থাকে।

- **ব্যবহার:** Amazon CloudFront (CDN), Route 53 (DNS)
- **কেন গুরুত্বপূর্ণ:** user যদি ঢাকায় থাকে, তাহলে কাছের edge location থেকে image/video পেলে অনেক দ্রুত load হয়।

### সম্পর্ক বোঝার চিত্র

```
Globe (পুরো পৃথিবী)
│
├── Region (যেমন eu-south-1 / Milan)
│     ├── Availability Zone A  ── এক বা একাধিক data center
│     ├── Availability Zone B
│     └── Availability Zone C
│
└── Edge Locations (শত শত, user এর কাছাকাছি — caching/CDN)
```

### Region নির্বাচনের সময় বিবেচনা

| বিবেচনা | প্রশ্ন |
|---------|-------|
| Latency | আমার user কোথায়? |
| Compliance | data কোন দেশে রাখতে হবে? |
| Pricing | কোন region সস্তা? |
| Service availability | আমার দরকারি service কি এই region এ আছে? |

---

## ৬. AWS এর প্রধান সার্ভিস ক্যাটাগরি

AWS এর ২০০+ service, কিন্তু শুরুতে এই প্রধান ক্যাটাগরিগুলো জানলেই হবে।

| ক্যাটাগরি | কাজ | জনপ্রিয় সার্ভিস |
|----------|-----|------------------|
| **Compute** | program/code চালানো | EC2, Lambda, ECS, Fargate, Elastic Beanstalk |
| **Storage** | file/data রাখা | S3, EBS, EFS, Glacier |
| **Database** | structured data | RDS, DynamoDB, Aurora, ElastiCache |
| **Networking** | যোগাযোগ ও নিরাপত্তা | VPC, Route 53, CloudFront, ELB, API Gateway |
| **Security & Identity** | অ্যাক্সেস নিয়ন্ত্রণ | IAM, KMS, Secrets Manager, Cognito, WAF |
| **Monitoring/Mgmt** | নজরদারি | CloudWatch, CloudTrail, Config |
| **Developer Tools** | CI/CD | CodeCommit, CodeBuild, CodePipeline |
| **Analytics** | data বিশ্লেষণ | Athena, Redshift, Kinesis, EMR |
| **AI/ML** | কৃত্রিম বুদ্ধিমত্তা | SageMaker, Bedrock, Rekognition, Comprehend |
| **Application Integration** | service সংযোগ | SQS, SNS, EventBridge, Step Functions |

### সংক্ষিপ্ত পরিচয় (সবচেয়ে গুরুত্বপূর্ণ ৫টি)

- **EC2 (Elastic Compute Cloud):** virtual server। যেকোনো OS চালানো যায়।
- **S3 (Simple Storage Service):** যেকোনো file রাখার object storage। প্রায় সীমাহীন।
- **RDS (Relational Database Service):** managed SQL database (PostgreSQL, MySQL ইত্যাদি)।
- **Lambda:** server ছাড়াই code চালানো (serverless)। শুধু run হলে টাকা।
- **IAM (Identity and Access Management):** কে কী করতে পারবে তার নিয়ন্ত্রণ (পরের অধ্যায়ে বিস্তারিত)।

> এই কোর্সে আমরা ধাপে ধাপে এদের গভীরে যাব। এখন শুধু "কোনটা কী কাজ করে" মনে রাখুন।

---

## ৭. Pricing Model (Pay-as-you-go)

### মূল ধারণা

AWS এর মূল pricing দর্শন: **"যতটুকু ব্যবহার করবেন, ততটুকুর টাকা দেবেন।"** কোনো আগাম চুক্তি বা hardware কেনা নেই (যদি না আপনি চান)।

### প্রধান pricing মডেল

| মডেল | ব্যাখ্যা | উদাহরণ |
|------|---------|--------|
| **On-Demand** | যখন ব্যবহার তখন বিল, কোনো commitment নেই | EC2 ঘণ্টা/সেকেন্ড অনুযায়ী |
| **Reserved Instances** | ১-৩ বছরের commitment, বড় ছাড় (৭২% পর্যন্ত) | নিয়মিত workload |
| **Savings Plans** | নির্দিষ্ট ব্যবহারের commitment, ছাড় | নমনীয় compute |
| **Spot Instances** | unused capacity, ৯০% পর্যন্ত সস্তা, কিন্তু যেকোনো সময় বন্ধ হতে পারে | batch job, fault-tolerant কাজ |

### খরচ কীসের উপর নির্ভর করে?

1. **Compute** — কত সময় server চলল।
2. **Storage** — কত GB data রাখলেন।
3. **Data transfer** — কত data AWS এর বাইরে গেল (inbound সাধারণত ফ্রি, outbound এ টাকা)।
4. **Requests** — কত API call/request হলো।

> ⚠️ **গুরুত্বপূর্ণ:** Data transfer OUT (internet এ যাওয়া) প্রায়ই লুকানো খরচ। শিক্ষানবিশরা এটা ভুলে যায়।

### খরচ নিয়ন্ত্রণের টুল

- **AWS Pricing Calculator** — আগেই খরচ হিসাব করুন: https://calculator.aws
- **AWS Cost Explorer** — খরচ বিশ্লেষণ।
- **AWS Budgets** — সীমা ছাড়ালে alert (পরের অধ্যায়ে setup দেখানো হবে)।

### CLI উদাহরণ: খরচ দেখা

```bash
# গত মাসের মোট খরচ দেখা (Cost Explorer API)
aws ce get-cost-and-usage \
  --time-period Start=2026-05-01,End=2026-06-01 \
  --granularity MONTHLY \
  --metrics "UnblendedCost"
```

---

## ৮. AWS Free Tier

শেখার জন্য AWS এর **Free Tier** অসাধারণ — অনেক কিছু বিনামূল্যে চেষ্টা করা যায়।

### তিন ধরনের Free Tier

| ধরন | ব্যাখ্যা | উদাহরণ |
|-----|---------|--------|
| **12 months free** | account খোলার পর ১২ মাস ফ্রি | EC2 t2.micro/t3.micro ৭৫০ ঘণ্টা/মাস, S3 ৫ GB, RDS ৭৫০ ঘণ্টা |
| **Always free** | সবসময় ফ্রি (সীমার মধ্যে) | Lambda ১M request/মাস, DynamoDB ২৫ GB |
| **Trials** | নির্দিষ্ট সময়ের জন্য | কিছু নির্দিষ্ট service এর short trial |

### জনপ্রিয় Free Tier সীমা (আনুমানিক — সবসময় বর্তমান সীমা যাচাই করুন)

| Service | Free Tier |
|---------|-----------|
| EC2 | ৭৫০ ঘণ্টা/মাস t2.micro বা t3.micro (১২ মাস) |
| S3 | ৫ GB storage, ২০,০০০ GET, ২,০০০ PUT (১২ মাস) |
| RDS | ৭৫০ ঘণ্টা/মাস db.t2/t3.micro (১২ মাস) |
| Lambda | ১M request + ৪০০,০০০ GB-সেকেন্ড/মাস (always free) |
| DynamoDB | ২৫ GB storage (always free) |
| CloudFront | ১ TB data transfer out/মাস (always free) |

> 📌 Free Tier এর বর্তমান সীমা পরিবর্তন হতে পারে। সবসময় অফিসিয়াল পেজ দেখুন: https://aws.amazon.com/free

### ⚠️ Free Tier এর ফাঁদ

- Free Tier সীমা **পার হলে স্বয়ংক্রিয়ভাবে বিল হয়** — কোনো warning ছাড়া।
- ভুল করে বড় instance চালু করলে (যেমন t2.micro এর বদলে m5.large) বিল আসবে।
- **তাই অবশ্যই Budget alarm সেট করুন** (পরের অধ্যায়ে দেখানো হয়েছে)।

---

## ৯. কীভাবে শুরু করবেন

### ধাপে ধাপে রোডম্যাপ

```
ধাপ ১: AWS account তৈরি (পরের অধ্যায়)
ধাপ ২: Billing alert ও Budget সেট করা
ধাপ ৩: Root user নিরাপদ করা + IAM user তৈরি
ধাপ ৪: AWS CLI ইনস্টল ও configure
ধাপ ৫: প্রথম service চেষ্টা (S3 bucket / EC2 instance)
ধাপ ৬: ধীরে ধীরে আরও service শেখা
```

### শেখার দুই উপায়

1. **AWS Console** — browser-ভিত্তিক graphical interface। শুরুর জন্য সহজ, click করে কাজ।
2. **AWS CLI** — command line দিয়ে। দ্রুত, স্বয়ংক্রিয় করা যায়, পেশাদাররা এটি ব্যবহার করে।

> এই কোর্সে আমরা **দুটোই** শেখাব — প্রতিটি কাজ Console এবং CLI দুইভাবে দেখানো হবে।

### প্রথম CLI পরীক্ষা (account খোলার পর)

```bash
# আপনি কোন account/user হিসেবে আছেন তা দেখা
aws sts get-caller-identity

# সব S3 bucket তালিকা
aws s3 ls

# কোন region সেট করা আছে
aws configure get region
```

### Real-world শেখার প্রজেক্ট আইডিয়া

- একটি static website S3 + CloudFront দিয়ে host করা।
- একটি ছোট API Lambda + API Gateway দিয়ে বানানো।
- একটি database RDS তে চালানো এবং EC2 থেকে connect করা।

---

## ১০. Best Practices

- ✅ **প্রথমেই Budget alarm সেট করুন** — অপ্রত্যাশিত বিল থেকে বাঁচতে।
- ✅ **সঠিক Region বাছুন** — user, compliance, এবং দামের ভিত্তিতে।
- ✅ **Free Tier ব্যবহার করুন** শেখার সময়, কিন্তু সীমা খেয়াল রাখুন।
- ✅ **ছোট দিয়ে শুরু করুন** — সবচেয়ে ছোট instance/service দিয়ে।
- ✅ **ব্যবহার শেষে resource বন্ধ/delete করুন** — না হলে বিল চলতেই থাকবে।
- ✅ **Console + CLI দুটোই শিখুন।**
- ✅ **AWS এর অফিসিয়াল documentation পড়ুন** — সবচেয়ে নির্ভরযোগ্য।
- ✅ **Well-Architected Framework** সম্পর্কে জানুন (৬টি pillar: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability)।

---

## ১১. Common Mistakes

- ❌ **Budget alarm না সেট করা** → মাস শেষে বড় বিল।
- ❌ **Resource চালু রেখে ভুলে যাওয়া** → EC2/RDS চলতেই থাকে, বিল আসে।
- ❌ **ভুল Region এ resource তৈরি** → পরে খুঁজে পান না, ভাবেন হারিয়ে গেছে।
- ❌ **Free Tier মানে সব ফ্রি ভাবা** → সীমা পার হলে বিল।
- ❌ **Data transfer খরচ উপেক্ষা করা** → outbound traffic এ বড় বিল।
- ❌ **Region আর AZ গুলিয়ে ফেলা** → Region = ভৌগোলিক এলাকা, AZ = তার ভেতরের data center।
- ❌ **Edge Location কে Region ভাবা** → edge হলো caching, compute নয়।

---

## ১২. ইন্টারভিউ/এক্সাম টিপস

> AWS Certified Cloud Practitioner (CLF-C02) এবং junior interview এর জন্য এই অধ্যায়ের মূল পয়েন্ট।

**ধারণাগত প্রশ্ন:**

1. **IaaS, PaaS, SaaS এর পার্থক্য কী?** — "shared responsibility" এর পরিমাণ দিয়ে উত্তর দিন। IaaS = বেশি control, SaaS = কম control।
2. **Region vs Availability Zone vs Edge Location?**
   - Region = ভৌগোলিক এলাকা (multiple AZ ধারণ করে)।
   - AZ = এক/একাধিক আলাদা data center, isolated power/cooling।
   - Edge Location = CloudFront/Route 53 এর জন্য caching point, Region এর চেয়ে অনেক বেশি সংখ্যায়।
3. **High availability কীভাবে অর্জন করবেন?** — একাধিক **AZ** তে deploy করে।
4. **CapEx vs OpEx?** — On-prem = CapEx (আগাম পুঁজি), Cloud = OpEx (চলমান খরচ)।
5. **Cloud এর ৫টি বৈশিষ্ট্য** (NIST) — on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service।

**মনে রাখার ট্রিক:**

- **"Multi-AZ = High Availability, Multi-Region = Disaster Recovery + low latency globally।"**
- **EC2 pricing:** On-Demand (নমনীয়) → Reserved/Savings (commitment, ছাড়) → Spot (সস্তা কিন্তু interrupt হতে পারে)।
- **Free Tier ৩ ধরন:** 12-months free, Always free, Trials।
- Data transfer **IN** সাধারণত free, **OUT** এ খরচ — মনে রাখুন।

**পরবর্তী ধাপ:** [01-account-and-iam](../01-account-and-iam/README.md) — AWS account তৈরি ও IAM নিয়ে গভীর আলোচনা।

---

> 📝 এই অধ্যায় শেষ। এখন আপনি ক্লাউড কম্পিউটিং এবং AWS এর মূল ধারণা বুঝে গেছেন। পরের অধ্যায়ে আমরা হাতে-কলমে account তৈরি করব এবং নিরাপত্তা (IAM) শিখব।
