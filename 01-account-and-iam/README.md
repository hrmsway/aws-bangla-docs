# ০১ - AWS Account ও IAM (Identity and Access Management)

> এই অধ্যায়ে আমরা হাতে-কলমে একটি AWS account তৈরি করব, সেটিকে নিরাপদ করব, খরচ নিয়ন্ত্রণের জন্য budget alarm বসাব, এবং AWS এর সবচেয়ে গুরুত্বপূর্ণ নিরাপত্তা সার্ভিস **IAM** গভীরভাবে শিখব। নিরাপত্তা ভুল করলে বড় ক্ষতি হতে পারে, তাই এই অধ্যায় খুব মনোযোগ দিয়ে পড়ুন।

---

## সূচিপত্র

1. [AWS Account তৈরি (step-by-step)](#১-aws-account-তৈরি-step-by-step)
2. [Root User vs IAM User](#২-root-user-vs-iam-user)
3. [Billing Setup ও Budget Alarm](#৩-billing-setup-ও-budget-alarm)
4. [IAM এর মূল উপাদান: Users, Groups, Roles, Policies](#৪-iam-এর-মূল-উপাদান)
5. [IAM Policy (JSON উদাহরণসহ)](#৫-iam-policy-json-উদাহরণসহ)
6. [MFA (Multi-Factor Authentication)](#৬-mfa-multi-factor-authentication)
7. [Least Privilege Principle](#৭-least-privilege-principle)
8. [AWS CLI ইনস্টল ও Configure](#৮-aws-cli-ইনস্টল-ও-configure)
9. [Real-world উদাহরণ](#৯-real-world-উদাহরণ)
10. [IAM Best Practices](#১০-iam-best-practices)
11. [Common Mistakes](#১১-common-mistakes)
12. [ইন্টারভিউ/এক্সাম টিপস](#১২-ইন্টারভিউএক্সাম-টিপস)

---

## ১. AWS Account তৈরি (step-by-step)

### কেন দরকার?

AWS এর যেকোনো কিছু ব্যবহার করতে হলে প্রথমে একটি account লাগবে। এই account টিই আপনার সব resource, billing, এবং identity এর কেন্দ্র।

### যা যা লাগবে

- একটি বৈধ **email address** (যেটি আপনি নিয়ন্ত্রণ করেন)।
- একটি **credit/debit card** (যাচাইয়ের জন্য — সাধারণত $1 hold করে ফেরত দেয়)।
- একটি **phone number** (OTP যাচাইয়ের জন্য)।

### ধাপে ধাপে Console এ account তৈরি

1. ব্রাউজারে যান: **https://aws.amazon.com** → **Create an AWS Account**।
2. **Root user email address** ও **AWS account name** দিন।
   - 💡 টিপ: ব্যক্তিগত email নয়, একটি **dedicated email** (যেমন `aws-root@yourcompany.com`) ব্যবহার করুন।
3. Email এ আসা **verification code** দিন।
4. **Root user password** সেট করুন (শক্তিশালী, unique)।
5. **Contact information** দিন — Personal বা Business।
6. **Payment information** (card) দিন।
7. **Phone verification** — OTP/call দিয়ে যাচাই।
8. একটি **Support plan** বাছুন — শুরুতে **Basic (free)** ঠিক আছে।
9. ✅ Account তৈরি! Console এ sign in করুন।

> ⚠️ এখন আপনি যে email/password দিয়ে login করছেন, এটি **root user** — সবচেয়ে শক্তিশালী account। এটি দিয়ে প্রতিদিন কাজ করবেন না (নিচে কেন তা ব্যাখ্যা আছে)।

---

## ২. Root User vs IAM User

### Root User কী?

**Root user** হলো account তৈরির সময় যে email দিয়ে খোলা হয়েছিল সেই সর্বশক্তিমান account। এটি **সবকিছু** করতে পারে — কোনো সীমা নেই। এমনকি পুরো account বন্ধও করতে পারে।

### IAM User কী?

**IAM user** হলো root এর অধীনে তৈরি করা সীমিত-ক্ষমতার user, যাদের আপনি নির্দিষ্ট permission দেন। দৈনন্দিন কাজের জন্য এগুলোই ব্যবহার করা হয়।

### তুলনা

| বিষয় | Root User | IAM User |
|------|-----------|----------|
| ক্ষমতা | সীমাহীন | আপনি যতটুকু দেন |
| সংখ্যা | একটিই | যত খুশি |
| দৈনন্দিন ব্যবহার | ❌ না | ✅ হ্যাঁ |
| MFA দরকার | অবশ্যই | অবশ্যই (recommended) |
| তৈরি হয় | account খোলার সময় | আপনি বানান |

### Root user দিয়ে শুধুই যে কাজগুলো করতে হয়

কিছু কাজ **শুধু** root user করতে পারে:

- Account এর email/root password পরিবর্তন।
- Support plan পরিবর্তন।
- Account বন্ধ করা।
- Billing এর কিছু সেটিং।
- IAM user দের billing access দেওয়া।

> **নিয়ম:** Root user দিয়ে প্রথমে শুধু MFA চালু করুন এবং একটি admin IAM user বানান। তারপর root user "তালাবন্দি" করে রাখুন — খুব দরকার ছাড়া আর ব্যবহার করবেন না।

### প্রথম দিনের নিরাপত্তা চেকলিস্ট (root দিয়ে করুন)

1. ✅ Root user এ **MFA** চালু করুন।
2. ✅ Root user এর কোনো **access key** থাকলে delete করুন (থাকা উচিত নয়)।
3. ✅ একটি **admin IAM user** তৈরি করুন।
4. ✅ **Budget alarm** সেট করুন।
5. ✅ এরপর root থেকে log out, IAM user দিয়ে কাজ শুরু।

---

## ৩. Billing Setup ও Budget Alarm

### কেন দরকার?

AWS pay-as-you-go। যদি ভুলে কোনো resource চালু থাকে বা কেউ আপনার key চুরি করে crypto mining চালায়, বিল হাজার ডলার হয়ে যেতে পারে। **Budget alarm** আপনাকে আগেই সতর্ক করে।

### ধাপ ১: IAM Billing access চালু করা (root দিয়ে)

ডিফল্টভাবে IAM user রা billing দেখতে পারে না। চালু করতে:

1. Root user দিয়ে login → উপরে ডানে account name → **Account**।
2. **IAM User and Role Access to Billing Information** → **Edit** → **Activate IAM Access** → Save।

### ধাপ ২: Budget তৈরি (Console)

1. Console এ যান: **Billing and Cost Management** → **Budgets** → **Create budget**।
2. **Cost budget** বাছুন।
3. একটি নাম দিন (যেমন `monthly-10-usd`)।
4. **Budgeted amount** সেট করুন (যেমন `$10`)।
5. **Alert threshold** সেট করুন (যেমন ৮০% হলে email)।
6. আপনার email দিন → **Create budget**।

এখন খরচ $8 (৮০%) ছাড়ালে আপনি email পাবেন।

### ধাপ ৩: CLI দিয়ে Budget তৈরি

প্রথমে একটি JSON file বানান `budget.json`:

```json
{
  "BudgetName": "monthly-10-usd",
  "BudgetLimit": { "Amount": "10", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
```

আর notification config `notifications.json`:

```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [
      { "SubscriptionType": "EMAIL", "Address": "you@example.com" }
    ]
  }
]
```

তারপর:

```bash
# নিজের account ID বের করুন
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# budget তৈরি
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

### Billing Alarm vs Budget

| Feature | Budgets | CloudWatch Billing Alarm |
|---------|---------|--------------------------|
| Setup | সহজ | একটু জটিল |
| Granularity | বেশি (service ভিত্তিক) | মূলত মোট খরচ |
| Recommended | ✅ নতুনদের জন্য | পুরোনো পদ্ধতি |

> 💡 শুরুতে অন্তত একটি Budget অবশ্যই বানান। এটিই সবচেয়ে গুরুত্বপূর্ণ "প্রথম দিন" কাজ।

---

## ৪. IAM এর মূল উপাদান

IAM এর চারটি মূল ধারণা: **Users, Groups, Roles, Policies**।

### সহজ উপমা: একটি অফিস ভবন 🏢

- **User** = একজন কর্মচারী (নির্দিষ্ট পরিচয়)।
- **Group** = একটি বিভাগ (যেমন "Developers")। একই permission দরকার এমন user দের রাখার জায়গা।
- **Policy** = একটি অনুমতিপত্র (কে কোন ঘরে ঢুকতে পারবে তার নিয়ম)।
- **Role** = একটি অস্থায়ী badge যা যে কেউ (এমনকি অন্য service) ধার নিতে পারে নির্দিষ্ট সময়ের জন্য।

### User

একজন ব্যক্তি বা application এর স্থায়ী পরিচয়। দুই ধরনের credential:
- **Console access** — username + password (browser login)।
- **Programmatic access** — access key ID + secret key (CLI/SDK)।

### Group

একাধিক user কে একসাথে manage করার উপায়। Group এ policy attach করলে সব member সেই permission পায়।

> ✅ Best practice: permission সরাসরি user এ না দিয়ে **group এ দিন**, তারপর user কে group এ রাখুন।

### Role

একটি **অস্থায়ী** identity যা কেউ "assume" (ধার) করতে পারে। স্থায়ী credential থাকে না — অস্থায়ী credential দেয়।

**কখন role ব্যবহার:**
- একটি EC2 instance কে S3 access দিতে (key না রেখে)।
- একটি Lambda function কে DynamoDB access দিতে।
- Cross-account access।
- একজন user কে সাময়িকভাবে বাড়তি permission দিতে।

> 🔑 মূল পার্থক্য: **User এর স্থায়ী credential থাকে; Role এর অস্থায়ী credential**। Application/service এর জন্য সবসময় **Role** ব্যবহার করুন, hardcoded key নয়।

### Policy

JSON document যা permission নির্ধারণ করে — কী allow/deny করা। Policy দুই ধরনের:
- **Managed policy** — AWS এর তৈরি বা আপনার তৈরি, পুনর্ব্যবহারযোগ্য।
- **Inline policy** — সরাসরি একটি user/role/group এ embedded।

### সম্পর্কের চিত্র

```
Policy (JSON: কী allow/deny)
   │ attach
   ├──> User
   ├──> Group ──> (এর সব User permission পায়)
   └──> Role  ──> (User/Service "assume" করে অস্থায়ীভাবে পায়)
```

---

## ৫. IAM Policy (JSON উদাহরণসহ)

### Policy এর গঠন

প্রতিটি policy এর মূল অংশ:

| Field | মানে |
|-------|------|
| `Version` | policy ভাষার সংস্করণ (সবসময় `2012-10-17`) |
| `Statement` | এক বা একাধিক permission নিয়ম |
| `Effect` | `Allow` বা `Deny` |
| `Action` | কোন কাজ (যেমন `s3:GetObject`) |
| `Resource` | কোন resource এর উপর (ARN) |
| `Condition` | (ঐচ্ছিক) শর্ত |

### উদাহরণ ১: একটি নির্দিষ্ট S3 bucket এ read-only access

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadMyBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-company-bucket",
        "arn:aws:s3:::my-company-bucket/*"
      ]
    }
  ]
}
```

> ব্যাখ্যা: এই policy শুধু `my-company-bucket` থেকে file পড়তে ও তালিকা দেখতে দেয়। লিখতে বা মুছতে পারবে না। লক্ষ্য করুন bucket এর জন্য `arn:aws:s3:::bucket` আর object এর জন্য `.../*` — দুটোই লাগে।

### উদাহরণ ২: EC2 শুধু দেখা যাবে, পরিবর্তন করা যাবে না

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeTags"
      ],
      "Resource": "*"
    }
  ]
}
```

### উদাহরণ ৩: Condition সহ — শুধু নির্দিষ্ট region এ অনুমতি

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "eu-south-1"
        }
      }
    }
  ]
}
```

> ব্যাখ্যা: শুধু Milan (`eu-south-1`) region এ EC2 চালানো যাবে — অন্য region এ চেষ্টা করলে আটকে যাবে। এটি data residency/compliance এর জন্য কাজে লাগে।

### উদাহরণ ৪: Explicit Deny (সবচেয়ে শক্তিশালী)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "*"
    }
  ]
}
```

> ⚠️ **গুরুত্বপূর্ণ নিয়ম:** IAM এ **explicit Deny সবসময় Allow কে হারায়।** কোনো policy যদি allow করে কিন্তু আরেকটি deny করে, তাহলে চূড়ান্ত ফল = **Deny**।

### Policy মূল্যায়নের যুক্তি (evaluation logic)

```
১. ডিফল্ট = সবকিছু Deny (implicit deny)
২. কোনো Allow আছে? → তাহলে Allow
৩. কিন্তু কোনো explicit Deny আছে? → তাহলে Deny (সবার উপরে)
```

### CLI দিয়ে policy তৈরি ও attach

```bash
# একটি customer-managed policy তৈরি
aws iam create-policy \
  --policy-name S3ReadOnlyMyBucket \
  --policy-document file://s3-read-policy.json

# একটি user এ policy attach
aws iam attach-user-policy \
  --user-name developer1 \
  --policy-arn arn:aws:iam::123456789012:policy/S3ReadOnlyMyBucket

# একটি group এ attach (recommended)
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::123456789012:policy/S3ReadOnlyMyBucket
```

---

## ৬. MFA (Multi-Factor Authentication)

### MFA কী?

**MFA** মানে login এর সময় password ছাড়াও আরেকটি প্রমাণ লাগবে — সাধারণত আপনার ফোনের একটি app এর ৬-সংখ্যার কোড। এতে password চুরি হলেও account নিরাপদ থাকে।

### দুই factor এর অর্থ

1. **কিছু আপনি জানেন** — password।
2. **কিছু আপনার কাছে আছে** — ফোনের authenticator app বা hardware key।

### MFA এর ধরন

| ধরন | উদাহরণ |
|-----|--------|
| Virtual MFA app | Google Authenticator, Authy, Microsoft Authenticator |
| Hardware token | YubiKey |
| FIDO2 security key | YubiKey, biometric |

### Root user এ MFA চালু করা (Console)

1. Root দিয়ে login → উপরে ডানে account name → **Security credentials**।
2. **Multi-factor authentication (MFA)** → **Assign MFA device**।
3. **Authenticator app** বাছুন।
4. ফোনের app দিয়ে QR code স্ক্যান করুন।
5. পরপর দুটি কোড দিন → **Add MFA**।

### IAM user এ MFA চালু (CLI - virtual device)

```bash
# একটি virtual MFA device তৈরি
aws iam create-virtual-mfa-device \
  --virtual-mfa-device-name developer1-mfa \
  --outfile /tmp/qrcode.png \
  --bootstrap-method QRCodePNG

# QR স্ক্যান করার পর app থেকে পাওয়া দুটি পরপর কোড দিয়ে enable
aws iam enable-mfa-device \
  --user-name developer1 \
  --serial-number arn:aws:iam::123456789012:mfa/developer1-mfa \
  --authentication-code1 123456 \
  --authentication-code2 789012
```

> ✅ **নিয়ম:** Root user এবং সব privileged IAM user এ MFA বাধ্যতামূলক করুন। একটি policy দিয়ে MFA ছাড়া কোনো কাজ না করতে দেওয়াও সম্ভব।

---

## ৭. Least Privilege Principle

### ধারণা

**Least privilege** মানে — প্রতিটি user/role কে শুধু **ঠিক যতটুকু permission দরকার ততটুকুই** দিন, এক চুলও বেশি নয়।

### কেন গুরুত্বপূর্ণ?

- কারো credential চুরি হলে ক্ষতি সীমিত থাকে।
- ভুল করে কিছু delete/break হওয়ার ঝুঁকি কম।
- Compliance/audit সহজ হয়।

### বাস্তবে কীভাবে?

1. শুরুতে **কম** permission দিন, দরকার হলে বাড়ান (deny by default)।
2. `*` (সব) action এড়িয়ে চলুন; নির্দিষ্ট action দিন।
3. `Resource: "*"` এর বদলে নির্দিষ্ট ARN দিন।
4. **IAM Access Analyzer** ব্যবহার করে অতিরিক্ত permission খুঁজুন।
5. নিয়মিত **unused permission** review ও সরিয়ে ফেলুন।

### খারাপ vs ভালো উদাহরণ

```json
// ❌ খারাপ — সবকিছুতে full access
{ "Effect": "Allow", "Action": "*", "Resource": "*" }
```

```json
// ✅ ভালো — শুধু দরকারি action ও নির্দিষ্ট resource
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::reports-bucket/2026/*"
}
```

> 💡 একটি বহুল-ব্যবহৃত multi-tenant SaaS এ প্রতিটি tenant এর data আলাদা রাখতে least privilege + resource-level condition খুব গুরুত্বপূর্ণ — একজনের credential দিয়ে যেন অন্যজনের data পড়া না যায়।

---

## ৮. AWS CLI ইনস্টল ও Configure

### AWS CLI কী?

**AWS CLI** হলো command line দিয়ে AWS চালানোর টুল। Console এ যা click করে করেন, CLI দিয়ে এক command এ করা যায় — দ্রুত এবং স্বয়ংক্রিয় করা যায়।

### ইনস্টল

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version   # যাচাই
```

**macOS:**
```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
aws --version
```

**Windows:** অফিসিয়াল MSI installer চালান, তারপর `aws --version`।

### Access Key তৈরি (CLI ব্যবহারের আগে)

CLI কাজ করতে **access key** লাগে (programmatic credential)। IAM user এর জন্য:

**Console:** IAM → Users → (user) → **Security credentials** → **Create access key** → use case "CLI" → কপি করে নিরাপদে রাখুন।

**CLI দিয়ে (যদি আগেই অন্য credential থাকে):**
```bash
aws iam create-access-key --user-name developer1
```

> ⚠️ **Secret access key শুধু একবারই দেখা যায়!** কপি করে নিরাপদে রাখুন। হারালে নতুন বানাতে হবে।

### Configure করা

```bash
aws configure
```
এটি চারটি জিনিস চাইবে:
```
AWS Access Key ID     [None]: AKIAxxxxxxxxxxxxxxxx
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name   [None]: eu-south-1
Default output format [None]: json
```

এটি দুটি file বানায়:
- `~/.aws/credentials` — key (গোপন)।
- `~/.aws/config` — region, output format।

### একাধিক account: Named Profile

```bash
# একটি আলাদা profile configure
aws configure --profile work

# ব্যবহার
aws s3 ls --profile work
```

### যাচাই

```bash
# আপনি কে তা দেখা
aws sts get-caller-identity

# আউটপুট যেমন:
# {
#   "UserId": "AIDAxxxx",
#   "Account": "123456789012",
#   "Arn": "arn:aws:iam::123456789012:user/developer1"
# }
```

### আরও নিরাপদ: access key এর বদলে IAM Identity Center / SSO

আধুনিক best practice হলো long-lived access key এড়ানো। বদলে:
```bash
aws configure sso        # SSO ভিত্তিক, অস্থায়ী credential
```
এটি short-lived credential দেয় — অনেক বেশি নিরাপদ।

---

## ৯. Real-world উদাহরণ

### দৃশ্য: একটি ছোট দলের জন্য নিরাপদ AWS setup

ধরুন একটি startup এর backend একটি FastAPI app, যা S3 তে file রাখে এবং RDS PostgreSQL ব্যবহার করে। দলে ৩ জন developer ও ১টি production application।

**পরিকল্পনা:**

1. **Root user** — MFA চালু, তালাবন্দি, শুধু জরুরি কাজে।
2. **IAM Group "Developers"** — একটি policy যা S3 ও RDS এর নির্দিষ্ট resource এ access দেয়, কিন্তু IAM/billing এ নয়।
3. **৩ জন IAM user** — সবাই `Developers` group এ, প্রত্যেকের MFA।
4. **IAM Role "AppServerRole"** — EC2 instance এ attach করা, যাতে app টি **access key ছাড়াই** S3 তে লিখতে পারে।
5. **Budget alarm** — $50/মাস ছাড়ালে email।

**কেন এই কাঠামো?**
- কারো ল্যাপটপ চুরি হলেও MFA থাকায় নিরাপদ।
- App এ কোনো hardcoded key নেই → key leak এর ঝুঁকি নেই (Role ব্যবহার)।
- Developer রা ভুল করে production অন্য কিছু ভাঙতে পারে না (least privilege)।
- খরচ হঠাৎ বাড়লে সঙ্গে সঙ্গে জানা যায়।

### App এ Role ব্যবহারের সুবিধা (key ছাড়া)

EC2 তে Role attach থাকলে SDK স্বয়ংক্রিয়ভাবে অস্থায়ী credential নেয়:

```python
# কোনো key লাগছে না — instance role থেকে credential আসে
import boto3
s3 = boto3.client("s3")
s3.upload_file("report.pdf", "reports-bucket", "2026/report.pdf")
```

---

## ১০. IAM Best Practices

- ✅ **Root user দিয়ে দৈনন্দিন কাজ করবেন না** — শুধু IAM user।
- ✅ **Root ও সব user এ MFA** চালু করুন।
- ✅ **Root এর access key রাখবেন না** — থাকলে delete করুন।
- ✅ **Permission group এ দিন, user এ নয়।**
- ✅ **Least privilege** মেনে চলুন — কম দিয়ে শুরু।
- ✅ **Application/service এর জন্য Role ব্যবহার করুন**, hardcoded key নয়।
- ✅ **Access key নিয়মিত rotate** করুন; ব্যবহার না হলে delete।
- ✅ **Strong password policy** সেট করুন (length, complexity, rotation)।
- ✅ **IAM Access Analyzer** ও **Credential Report** দিয়ে নিয়মিত audit।
- ✅ **CloudTrail** চালু রাখুন — কে কী করল তার log।
- ✅ **Secret কখনো code/Git এ রাখবেন না** — Secrets Manager/Parameter Store ব্যবহার করুন।
- ✅ **প্রথম দিনেই Budget alarm** বসান।

### Credential report বের করা

```bash
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d
```

---

## ১১. Common Mistakes

- ❌ **Root user দিয়ে সবসময় কাজ করা** — বিশাল নিরাপত্তা ঝুঁকি।
- ❌ **MFA না করা** — password leak হলেই account compromised।
- ❌ **Access key Git/GitHub এ commit করা** — bot সেকেন্ডে চুরি করে crypto mining চালায়, হাজার ডলার বিল। (commit করলে সঙ্গে সঙ্গে deactivate ও rotate করুন।)
- ❌ **`Action: "*", Resource: "*"` সবাইকে দেওয়া** — least privilege লঙ্ঘন।
- ❌ **Application এ hardcoded key** — Role ব্যবহার করুন।
- ❌ **Secret access key হারিয়ে ফেলা** — একবারই দেখায়, কপি না করলে নতুন বানাতে হয়।
- ❌ **Explicit Deny ভুলে যাওয়া** — Deny সবসময় Allow কে হারায়, ভুললে debug কঠিন হয়।
- ❌ **পুরোনো/অব্যবহৃত user ও key রেখে দেওয়া** — attack surface বাড়ে।
- ❌ **Budget alarm না বসানো** — অপ্রত্যাশিত বড় বিল।

---

## ১২. ইন্টারভিউ/এক্সাম টিপস

> AWS Certified Cloud Practitioner / Solutions Architect Associate এবং দৈনন্দিন interview এর জন্য।

**মূল প্রশ্ন ও উত্তরের সূত্র:**

1. **Root user vs IAM user?** — Root = সীমাহীন, account খোলার সময় তৈরি, শুধু জরুরি কাজে; IAM user = সীমিত permission, দৈনন্দিন কাজে।
2. **IAM এর কোন কোন কাজ শুধু root করতে পারে?** — Account close, support plan পরিবর্তন, root email/password পরিবর্তন, billing access activation।
3. **User vs Role এর মূল পার্থক্য?** — User এর **স্থায়ী** credential; Role এর **অস্থায়ী** credential, কেউ "assume" করে। Service/app এর জন্য Role।
4. **Policy evaluation logic?** — Default Deny → কোনো Allow থাকলে Allow → কিন্তু কোনো **explicit Deny থাকলে চূড়ান্ত Deny**। (Deny > Allow।)
5. **Least privilege কী?** — শুধু দরকারি permission দেওয়া, বেশি নয়।
6. **MFA কী এবং কেন?** — দ্বিতীয় factor (ফোনের কোড), password চুরি হলেও সুরক্ষা।
7. **Group এর সুবিধা?** — অনেক user এ একসাথে permission manage করা।
8. **EC2 কে S3 access কীভাবে দেবেন নিরাপদে?** — instance এ **IAM Role** attach করে (key hardcode নয়)।
9. **Managed vs Inline policy?** — Managed পুনর্ব্যবহারযোগ্য ও আলাদা object; Inline সরাসরি একটি identity তে embedded, ১:১।

**মনে রাখার ট্রিক:**

- **"Explicit Deny always wins"** — সবচেয়ে বেশি জিজ্ঞাসা করা নিয়ম।
- **IAM is global** — region নির্ভর নয়, পুরো account এ এক।
- **Role = temporary, User = permanent.**
- নিরাপত্তা চেকলিস্ট ক্রম: **MFA → admin IAM user → root তালাবন্দি → Budget alarm**।
- **AWS এর "Shared Responsibility Model":** AWS security **OF** the cloud (hardware, facility); আপনি security **IN** the cloud (IAM, data, config) এর দায়িত্বে।

**পরবর্তী ধাপ:** এই দুই অধ্যায় শেষ করার পর আপনি নিরাপদভাবে AWS শুরু করার জন্য প্রস্তুত। পরের অধ্যায়ে সাধারণত compute (EC2) বা storage (S3) নিয়ে কাজ শুরু হয়।

---

> 📝 অভিনন্দন! আপনি এখন একটি নিরাপদ AWS account সেট করতে এবং IAM এর মূল ধারণা বুঝতে পারেন। নিরাপত্তা সবসময় প্রথম — এই অভ্যাস গোড়া থেকেই গড়ে তুলুন।
