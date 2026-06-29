# 11 — Security (নিরাপত্তা)

> AWS Zero to Advanced Course — বাংলা টিউটোরিয়াল

এই অধ্যায়ে আমরা শিখব কীভাবে AWS-এ ডেটা, পরিচয় (identity), নেটওয়ার্ক ও application-কে সুরক্ষিত রাখতে হয়। Security কোনো একক টুল নয় — এটি একটি layered approach (defense in depth)।

---

## সূচিপত্র

1. [AWS Security ধারণা ও Shared Responsibility Model](#1-aws-security-ধারণা-ও-shared-responsibility-model)
2. [AWS KMS — Encryption Keys ও CMK](#2-aws-kms--encryption-keys-ও-cmk)
3. [Secrets Manager vs Parameter Store](#3-secrets-manager-vs-parameter-store)
4. [IAM Policy Deep Dive](#4-iam-policy-deep-dive)
5. [AWS WAF](#5-aws-waf-web-application-firewall)
6. [AWS Shield (DDoS)](#6-aws-shield-ddos-protection)
7. [Amazon GuardDuty](#7-amazon-guardduty)
8. [Amazon Inspector](#8-amazon-inspector)
9. [Amazon Macie](#9-amazon-macie)
10. [Amazon Cognito](#10-amazon-cognito-user-pool-vs-identity-pool)
11. [Security Best Practices Checklist](#11-security-best-practices-checklist)
12. [Common Mistakes](#12-common-mistakes)
13. [ইন্টারভিউ / এক্সাম টিপস](#13-ইন্টারভিউ--এক্সাম-টিপস)

---

## 1. AWS Security ধারণা ও Shared Responsibility Model

Cloud security-তে দায়িত্ব ভাগাভাগি হয় AWS আর আপনার (customer) মধ্যে। এটিই **Shared Responsibility Model**।

| | AWS-এর দায়িত্ব ("Security **of** the Cloud") | আপনার দায়িত্ব ("Security **in** the Cloud") |
|---|---|---|
| কী | hardware, data center, networking, hypervisor, managed service-এর infra | আপনার ডেটা, IAM, OS patch (EC2), encryption config, network rules, app code |
| উদাহরণ | physical security, S3 service uptime | S3 bucket public না রাখা, IAM least privilege, data encryption চালু রাখা |

> মনে রাখার সহজ উপায়: **AWS দেয় security tool ও secure infra; আপনি সেগুলো ঠিকমতো ব্যবহার করেন।** বেশিরভাগ breach হয় customer-side ভুল configuration থেকে (যেমন public S3 bucket)।

### Defense in Depth (স্তরে স্তরে নিরাপত্তা)

```
Edge (Shield/WAF) → Network (VPC, SG, NACL) → Identity (IAM) →
Application → Data (KMS encryption) → Detection (GuardDuty, CloudTrail)
```

### কেন দরকার

- ডেটা চুরি/leak প্রতিরোধ।
- Compliance (GDPR, PCI-DSS, SOC2 — EU-only data residency ইত্যাদি)।
- Reputation ও আর্থিক ক্ষতি এড়ানো।
- Least privilege নিশ্চিত করা — কেউ যেন প্রয়োজনের বেশি access না পায়।

---

## 2. AWS KMS — Encryption Keys ও CMK

**AWS KMS** (Key Management Service) হলো encryption key তৈরি, সংরক্ষণ ও ব্যবস্থাপনার কেন্দ্রীয় সেবা। প্রায় সব AWS service (S3, EBS, RDS, Secrets Manager) KMS দিয়ে data encrypt করে।

### মূল ধারণা

- **CMK / KMS key** — Customer Managed Key। আপনি তৈরি ও control করেন।
- **AWS Managed Key** — service-এর হয়ে AWS তৈরি করে (যেমন `aws/s3`)।
- **AWS Owned Key** — সম্পূর্ণ AWS-এর, আপনি দেখতে পান না।
- **Envelope Encryption** — KMS data key দিয়ে ডেটা encrypt হয়, আর data key নিজে CMK দিয়ে encrypt হয়। বড় ডেটার জন্য efficient।

| Key type | কে manage করে | key rotation | key policy |
|----------|---------------|--------------|------------|
| Customer Managed (CMK) | আপনি | নিয়ন্ত্রণযোগ্য (auto/manual) | আপনি লেখেন |
| AWS Managed | AWS | বছরে একবার auto | দেখা যায়, সম্পাদনা নয় |
| AWS Owned | AWS | AWS | অদৃশ্য |

### কেন দরকার

- Data at rest encryption (compliance বাধ্যতামূলক করে)।
- Key access centrally control ও audit (CloudTrail-এ প্রতিটি key use লগ হয়)।
- Key rotation দিয়ে compromise-এর প্রভাব কমানো।

#### Console step-by-step (CMK তৈরি)

1. **KMS Console** → **Customer managed keys** → **Create key**।
2. **Symmetric** (সাধারণ encryption) বেছে নিন → Next।
3. alias দিন (যেমন `alias/aurev-app`) ও description।
4. **Key administrators** ও **Key users** (যারা encrypt/decrypt করবে) বেছে নিন।
5. Key policy review করে **Finish**।

#### CLI উদাহরণ

```bash
# key তৈরি + alias
KEY_ID=$(aws kms create-key \
  --description "AUREV app data key" \
  --query 'KeyMetadata.KeyId' --output text)

aws kms create-alias \
  --alias-name alias/aurev-app \
  --target-key-id "$KEY_ID"

# automatic yearly rotation চালু
aws kms enable-key-rotation --key-id "$KEY_ID"

# কিছু encrypt করা
aws kms encrypt \
  --key-id alias/aurev-app \
  --plaintext fileb://secret.txt \
  --output text --query CiphertextBlob
```

> **Best practice**: production-এ AWS managed key-এর বদলে CMK ব্যবহার করুন — তাতে key policy ও rotation আপনার নিয়ন্ত্রণে থাকে। KMS multi-region key cross-region DR-এ কাজে লাগে।

---

## 3. Secrets Manager vs Parameter Store

দুটোই sensitive config রাখে, কিন্তু কাজ আলাদা।

| বৈশিষ্ট্য | Secrets Manager | SSM Parameter Store |
|---------|-----------------|---------------------|
| মূল কাজ | secrets (DB password, API key) | config + secrets উভয়ই |
| **Automatic rotation** | ✅ হ্যাঁ (built-in, Lambda দিয়ে) | ❌ নেই (নিজে করতে হয়) |
| খরচ | প্রতি secret-এ মাসিক চার্জ + API call | Standard **ফ্রি**, Advanced paid |
| Encryption | সবসময় KMS | SecureString-এ KMS |
| Size limit | 64 KB | Standard 4 KB, Advanced 8 KB |
| Cross-account | সহজ (resource policy) | সীমিত |

### কখন কোনটা

- **Secrets Manager** — যখন automatic rotation দরকar (RDS/Aurora credential), অথবা cross-account secret sharing।
- **Parameter Store** — সাধারণ config, feature flag, বা সস্তায় secret রাখা (SecureString)।

#### CLI উদাহরণ — Secrets Manager

```bash
aws secretsmanager create-secret \
  --name prod/luna/db \
  --secret-string '{"username":"luna","password":"S3cur3!"}'

# পড়া (application runtime-এ)
aws secretsmanager get-secret-value \
  --secret-id prod/luna/db \
  --query SecretString --output text
```

#### CLI উদাহরণ — Parameter Store (SecureString)

```bash
aws ssm put-parameter \
  --name /aurev/luna/api-key \
  --value "sk-xxxx" \
  --type SecureString \
  --key-id alias/aurev-app

aws ssm get-parameter \
  --name /aurev/luna/api-key \
  --with-decryption \
  --query Parameter.Value --output text
```

> **নিয়ম**: কখনোই কোডে বা environment variable-এ plaintext secret রাখবেন না। runtime-এ Secrets Manager/Parameter Store থেকে fetch করুন, IAM দিয়ে access নিয়ন্ত্রণ করুন।

---

## 4. IAM Policy Deep Dive

**IAM** (Identity and Access Management) ঠিক করে — কে (principal) কী (action) কোন resource-এ করতে পারবে কোন শর্তে (condition)।

### Policy-এর গঠন

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadOnlyS3",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::aurev-data",
        "arn:aws:s3:::aurev-data/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

### Identity Policy vs Resource Policy

| | Identity-based policy | Resource-based policy |
|---|----------------------|------------------------|
| কোথায় attach হয় | user/group/role-এ | resource-এ (S3 bucket, SQS, KMS) |
| Principal লাগে? | না (যাকে attach করা সেই principal) | হ্যাঁ (`Principal` field বাধ্যতামূলক) |
| উদাহরণ | "এই role S3 পড়তে পারবে" | "এই account-কে আমার bucket-এ লিখতে দাও" |
| Cross-account | role assume দরকার | সরাসরি সম্ভব |

### Policy evaluation logic (গুরুত্বপূর্ণ)

1. ডিফল্টে সবকিছু **Deny** (implicit deny)।
2. কোথাও **Allow** থাকলে অনুমতি (যদি না...)।
3. কোথাও **explicit Deny** থাকলে — সেটি সবকিছুকে override করে। **Explicit Deny সবসময় জেতে।**

### Conditions

`Condition` দিয়ে fine-grained control:

- `aws:SourceIp` — নির্দিষ্ট IP থেকে।
- `aws:MultiFactorAuthPresent` — MFA থাকলে।
- `aws:RequestedRegion` — নির্দিষ্ট region (যেমন `eu-south-1` data residency)।
- `aws:PrincipalTag/...` — tag-based (ABAC)।
- `s3:prefix` — নির্দিষ্ট folder।

উদাহরণ — MFA ছাড়া sensitive action deny:

```json
{
  "Effect": "Deny",
  "Action": "iam:*",
  "Resource": "*",
  "Condition": {
    "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
  }
}
```

### কেন দরকার

- **Least privilege** — শুধু যতটুকু দরকার ততটুকু access।
- Credential leak হলে blast radius ছোট রাখা।
- Compliance ও audit।

#### CLI উদাহরণ — policy তৈরি ও role-এ attach

```bash
aws iam create-policy \
  --policy-name LunaS3ReadOnly \
  --policy-document file://s3-readonly.json

aws iam attach-role-policy \
  --role-name luna-app-role \
  --policy-arn arn:aws:iam::111122223333:policy/LunaS3ReadOnly
```

> **Best practice**: user-কে long-term access key না দিয়ে **IAM Role** ব্যবহার করুন (EC2/ECS/Lambda-তে)। মানুষের জন্য **IAM Identity Center (SSO)** + temporary credential। সর্বদা **MFA** root ও privileged user-এ।

---

## 5. AWS WAF (Web Application Firewall)

**WAF** layer-7 (HTTP/S) এ আপনার application-কে common web attack থেকে রক্ষা করে — SQL injection, XSS, bad bots ইত্যাদি। এটি **CloudFront, ALB, API Gateway, AppSync**-এর সাথে যুক্ত হয়।

### মূল উপাদান

- **Web ACL** — rule-এর সংগ্রহ।
- **Rules** — কী match করলে কী হবে (Allow/Block/Count/CAPTCHA)।
- **Rule Groups** — AWS Managed Rules (যেমন `Common Rule Set`, `SQLi Rule Set`) বা custom।
- **Rate-based rule** — একই IP থেকে অতিরিক্ত request block (basic DDoS/brute-force মোকাবিলা)।

### কেন দরকার

- OWASP Top 10 আক্রমণ ঠেকানো।
- নির্দিষ্ট country/IP block বা allow।
- Rate limiting দিয়ে scraping/brute-force ঠেকানো।

#### CLI উদাহরণ — rate-based Web ACL (সরলীকৃত)

```bash
aws wafv2 create-web-acl \
  --name luna-acl \
  --scope REGIONAL \
  --default-action Allow={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=lunaAcl \
  --rules '[{
    "Name":"RateLimit","Priority":1,
    "Statement":{"RateBasedStatement":{"Limit":2000,"AggregateKeyType":"IP"}},
    "Action":{"Block":{}},
    "VisibilityConfig":{"SampledRequestsEnabled":true,"CloudWatchMetricsEnabled":true,"MetricName":"rateLimit"}
  }]'
```

> **Real-world**: একটি public booking funnel-এ AWS Managed `Common Rule Set` + `Known Bad Inputs` + একটি rate-based rule দিলেই বেশিরভাগ স্বয়ংক্রিয় আক্রমণ আটকে যায়।

---

## 6. AWS Shield (DDoS Protection)

**AWS Shield** DDoS (Distributed Denial of Service) আক্রমণ থেকে রক্ষা করে।

| | Shield Standard | Shield Advanced |
|---|----------------|-----------------|
| খরচ | **ফ্রি** (সবার জন্য, automatic) | paid (মাসিক subscription) |
| সুরক্ষা | layer 3/4 (SYN flood, UDP reflection) | layer 3/4/7, বড় আক্রমণ |
| সুবিধা | automatic | 24/7 DDoS Response Team (DRT), cost protection, WAF সহ |

### কেন দরকার

- বড় volumetric আক্রমণে service down হওয়া ঠেকানো।
- Shield Advanced — আক্রমণজনিত scaling খরচের জন্য credit (cost protection)।

> Shield Standard স্বয়ংক্রিয়ভাবে চালু থাকে — আলাদা কিছু করতে হয় না। High-profile/critical app-এ Shield Advanced + WAF একসাথে recommended। CloudFront + Shield + WAF একটি শক্তিশালী edge defense।

---

## 7. Amazon GuardDuty

**GuardDuty** একটি intelligent **threat detection** সেবা। এটি CloudTrail logs, VPC Flow Logs, DNS logs বিশ্লেষণ করে (ML + threat intelligence) সন্দেহজনক কার্যকলাপ ধরে।

### কী ধরে

- Compromised EC2 (যেমন crypto-mining, C2 communication)।
- অস্বাভাবিক API call (যেমন অপরিচিত দেশ থেকে root login)।
- Recon/port scanning।
- S3 থেকে অস্বাভাবিক ডেটা exfiltration।

### কেন দরকার

- নিজে log বিশ্লেষণ না করেই active threat detection।
- agentless — শুধু এক ক্লিকে enable, কোনো software install নয়।

#### CLI উদাহরণ — enable

```bash
aws guardduty create-detector --enable
```

> Finding-গুলো EventBridge দিয়ে SNS/Lambda-তে পাঠিয়ে auto-response (যেমন compromised instance isolate) করা যায়।

---

## 8. Amazon Inspector

**Inspector** একটি স্বয়ংক্রিয় **vulnerability management** সেবা। এটি EC2, ECR container image, ও Lambda function স্ক্যান করে known CVE (vulnerability) ও unintended network exposure খোঁজে।

### কেন দরকার

- Software vulnerability (CVE) আগে থেকে শনাক্ত।
- CI/CD-তে container image push হলেই auto-scan।
- patch priority ঠিক করতে risk score।

#### CLI উদাহরণ — enable

```bash
aws inspector2 enable \
  --resource-types EC2 ECR LAMBDA
```

> GuardDuty বনাম Inspector: **GuardDuty = active threat/behavior detection** (এখন কি কেউ আক্রমণ করছে?), **Inspector = vulnerability scanning** (আমার software-এ কি দুর্বলতা আছে?)।

---

## 9. Amazon Macie

**Macie** ML ব্যবহার করে **S3-এ sensitive data** (PII, credit card, credential, health data) আবিষ্কার ও শ্রেণিবদ্ধ করে।

### কেন দরকার

- "কোন bucket-এ অজান্তে PII আছে?" — GDPR/HNWI client data-র জন্য গুরুত্বপূর্ণ।
- Public বা unencrypted bucket-এ sensitive data থাকলে সতর্ক করে।

#### CLI উদাহরণ — enable

```bash
aws macie2 enable-macie
```

> মনে রাখুন: **Macie = S3 + sensitive data discovery**। পরীক্ষায় "discover PII in S3" দেখলেই Macie।

---

## 10. Amazon Cognito — User Pool vs Identity Pool

**Cognito** application-এর জন্য authentication ও authorization দেয়। দুটি প্রধান অংশ — এবং এদের পার্থক্য পরীক্ষায় ও বাস্তবে খুব গুরুত্বপূর্ণ।

| | User Pool | Identity Pool (Federated Identities) |
|---|-----------|--------------------------------------|
| কাজ | **Authentication** (কে আপনি?) | **Authorization** (কোন AWS resource-এ access?) |
| দেয় | sign-up/sign-in, JWT token, user directory | temporary AWS credentials (via STS) |
| উদাহরণ | "user login করল, token পেল" | "ঐ token দিয়ে সরাসরি S3-তে upload করো" |
| social login | হ্যাঁ (Google/Facebook/SAML/OIDC) | হ্যাঁ (federated থেকে AWS access) |

### একসাথে কীভাবে

```
User → [User Pool] login → JWT token →
[Identity Pool] token exchange → temporary AWS credentials →
সরাসরি S3/DynamoDB access
```

### কেন দরকার

- নিজের auth system না বানিয়ে secure, scalable login।
- MFA, password policy, account recovery built-in।
- Mobile/web app থেকে নিরাপদে AWS resource access।

#### CLI উদাহরণ — user pool তৈরি

```bash
aws cognito-idp create-user-pool \
  --pool-name aurev-clients \
  --policies '{"PasswordPolicy":{"MinimumLength":12,"RequireNumbers":true,"RequireSymbols":true}}' \
  --mfa-configuration OPTIONAL
```

> মনে রাখার সহজ সূত্র: **User Pool = authentication (login)**, **Identity Pool = authorization (AWS access)**।

---

## 11. Security Best Practices Checklist

### Identity & Access

- ✅ Root account: MFA চালু, daily কাজে ব্যবহার বন্ধ, access key মুছে ফেলা।
- ✅ Least privilege — wildcard (`*`) action/resource এড়ান।
- ✅ মানুষের জন্য IAM Identity Center (SSO) + temporary credential।
- ✅ Service-এর জন্য IAM Role, long-term access key নয়।
- ✅ সব privileged user-এ MFA বাধ্যতামূলক।
- ✅ নিয়মিত IAM Access Analyzer চালিয়ে unused/over-permissive access ধরা।

### Data

- ✅ Encryption at rest (KMS/CMK) সব service-এ চালু।
- ✅ Encryption in transit (TLS/HTTPS) বাধ্যতামূলক।
- ✅ Secret কখনো কোডে নয় — Secrets Manager/Parameter Store।
- ✅ S3 Block Public Access account-wide চালু।
- ✅ Macie দিয়ে sensitive data খোঁজা।

### Network & Edge

- ✅ Security Group least privilege; 0.0.0.0/0 শুধু প্রয়োজনে (যেমন public ALB 443)।
- ✅ WAF + Shield public endpoint-এ।
- ✅ Private subnet-এ database; public-এ নয়।

### Detection & Audit

- ✅ CloudTrail সব region-এ চালু + log file validation।
- ✅ GuardDuty + Inspector enable।
- ✅ AWS Config compliance rule।
- ✅ Security alert → SNS → on-call।

---

## 12. Common Mistakes

- ❌ **Root account daily ব্যবহার** ও access key তৈরি রাখা।
- ❌ **`"Action": "*"` / `"Resource": "*"`** দিয়ে over-permissive policy।
- ❌ **Public S3 bucket** — সবচেয়ে common breach উৎস।
- ❌ **Secret কোডে/Git-এ hardcode** করা।
- ❌ **MFA না দেওয়া** privileged user-এ।
- ❌ **Encryption at rest বন্ধ রাখা** sensitive data-তে।
- ❌ **KMS key policy ভুল** — key access হারানো (lockout)।
- ❌ **Security group-এ port 22/3389 0.0.0.0/0-তে খোলা**।
- ❌ **GuardDuty/Config enable না করা** — threat অগোচরে থাকে।
- ❌ **User Pool ও Identity Pool গুলিয়ে ফেলা**।
- ❌ **CloudTrail এক region-এ সীমিত** — multi-region নয়।
- ❌ **explicit Deny ভুলে যাওয়া** — policy evaluation-এ Deny সবসময় জেতে, এটি না বোঝা।

---

## 13. ইন্টারভিউ / এক্সাম টিপস

> AWS Certified (SAA, Security Specialty, SysOps) ও ইন্টারভিউয়ের জন্য।

- **Shared Responsibility**: AWS = security *of* cloud; customer = security *in* cloud। EC2-তে OS patch customer-এর, RDS-এ AWS-এর — managed service-এ লাইন কোথায় তা বুঝুন।
- **IAM policy evaluation**: implicit deny → Allow → **explicit Deny override করে সব**। মুখস্থ রাখুন।
- **Identity vs Resource policy**: resource policy-তে `Principal` থাকে, cross-account-এ কাজে লাগে।
- **Secrets Manager vs Parameter Store**: rotation দরকার? → Secrets Manager। সস্তা/সাধারণ config? → Parameter Store।
- **KMS key types**: Customer Managed (full control + custom policy + rotation) vs AWS Managed vs AWS Owned।
- **Envelope encryption** — KMS কীভাবে বড় ডেটা handle করে (data key + master key)।
- **WAF** = layer 7 (web attack), **Shield** = layer 3/4 (DDoS)। গুলিয়ে ফেলবেন না।
- **GuardDuty** = threat detection (behavior), **Inspector** = vulnerability scanning (CVE), **Macie** = S3 PII discovery। তিনটির আলাদা কাজ প্রায়ই প্রশ্নে আসে।
- **Cognito**: User Pool = authentication, Identity Pool = AWS authorization (temp credentials via STS)।
- **MFA condition**: `aws:MultiFactorAuthPresent` দিয়ে sensitive action gate করা।
- **Data residency**: `aws:RequestedRegion` condition দিয়ে নির্দিষ্ট region-এ access সীমাবদ্ধ (EU-only compliance)।
- "Detect root login from unusual location" → GuardDuty (বা CloudTrail + metric filter + alarm)।
- **Shield Advanced cost protection** — DDoS-জনিত scaling খরচের credit।
- **IAM Access Analyzer** — external access ও unused permission খোঁজে।

---

### সংক্ষেপে

| টুল | কাজ |
|-----|-----|
| KMS | encryption key management |
| Secrets Manager | secret + auto rotation |
| Parameter Store | config/secret (সস্তা) |
| IAM | কে কী করতে পারবে |
| WAF | layer-7 web attack |
| Shield | layer 3/4 DDoS |
| GuardDuty | threat detection |
| Inspector | vulnerability (CVE) scan |
| Macie | S3 sensitive data (PII) |
| Cognito | app authentication/authorization |

Security একটি চলমান প্রক্রিয়া — একবার সেট করে ভুলে যাওয়ার জিনিস নয়। নিয়মিত audit, least privilege, এবং automated detection — এই তিনটি মনে রাখুন।
