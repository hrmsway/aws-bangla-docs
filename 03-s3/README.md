# Amazon S3 (Simple Storage Service) — সম্পূর্ণ গাইড

> এই অধ্যায়ে আমরা AWS-এর সবচেয়ে জনপ্রিয় storage সার্ভিস **S3** নিয়ে শুরু থেকে অ্যাডভান্সড পর্যন্ত শিখব। প্রতিটি কনসেপ্ট সহজ Bangla ব্যাখ্যা, কেন দরকার, Console step, CLI উদাহরণ, real-world scenario, best practices এবং common mistakes সহ আলোচনা করা হয়েছে।

---

## সূচিপত্র (Table of Contents)

1. [S3 কী এবং কেন দরকার](#১-s3-কী-এবং-কেন-দরকার)
2. [Bucket ও Object](#২-bucket-ও-object)
3. [Bucket Naming Rules](#৩-bucket-naming-rules)
4. [Storage Classes](#৪-storage-classes)
5. [Versioning](#৫-versioning)
6. [Lifecycle Policy](#৬-lifecycle-policy)
7. [Bucket Policy ও ACL](#৭-bucket-policy-ও-acl)
8. [Encryption](#৮-encryption)
9. [Static Website Hosting](#৯-static-website-hosting)
10. [Presigned URL](#১০-presigned-url)
11. [S3 CLI ও Sync](#১১-s3-cli-ও-sync)
12. [Transfer Acceleration](#১২-transfer-acceleration)
13. [Real-World উদাহরণ](#১৩-real-world-উদাহরণ)
14. [Best Practices](#১৪-best-practices)
15. [Common Mistakes](#১৫-common-mistakes)
16. [ইন্টারভিউ/এক্সাম টিপস](#১৬-ইন্টারভিউএক্সাম-টিপস)

---

## ১. S3 কী এবং কেন দরকার

**Amazon S3 (Simple Storage Service)** হলো একটি **object storage** সার্ভিস যেখানে আপনি যেকোনো পরিমাণ data (file) ইন্টারনেটের মাধ্যমে store ও retrieve করতে পারেন। এটা virtually unlimited, অত্যন্ত durable এবং সস্তা।

### কেন দরকার?

- **Unlimited storage** — কত GB/TB/PB লাগবে আগে থেকে বলতে হয় না।
- **11 nines durability (99.999999999%)** — ডেটা হারানোর সম্ভাবনা প্রায় শূন্য।
- **High availability** — যেকোনো সময়, যেকোনো জায়গা থেকে access।
- **Pay only for what you use** — যত data store/transfer করবেন তত টাকা।
- **Integrations** — প্রায় সব AWS সার্ভিসের সাথে কাজ করে।

### কোথায় ব্যবহার হয়?

- Website-এর image, video, static asset
- Application file upload (user document, profile picture)
- Backup ও archive
- Data lake ও big data analytics
- Log storage
- Static website hosting
- Software distribution

> **মনে রাখবেন:** S3 হলো **object storage**, file system (যেমন EBS) নয়। আপনি file-এর একটা অংশ edit করতে পারবেন না; পুরো object replace করতে হয়।

---

## ২. Bucket ও Object

S3-এর দুটো মৌলিক ধারণা:

- **Bucket** — একটা container/folder যেখানে object রাখা হয়। প্রতিটি bucket-এর নাম globally unique হতে হয়।
- **Object** — আসল file (data) + তার metadata। প্রতিটি object-এর একটা **key** (নাম/path) থাকে।

### একটা object-এ কী থাকে?

| অংশ | বর্ণনা |
|------|--------|
| **Key** | object-এর unique নাম, যেমন `images/2026/logo.png` |
| **Value** | আসল data (file content) |
| **Metadata** | content type, size, custom data |
| **Version ID** | versioning চালু থাকলে |
| **Tags** | categorization-এর জন্য |

### "Folder" আসলে কী?

S3-তে সত্যিকারের folder নেই — এটা flat storage। `images/2026/logo.png`-এর `images/2026/` অংশটা শুধু key-এর prefix; Console এটাকে folder হিসেবে দেখায় সুবিধার জন্য।

### Bucket তৈরি (CLI)

```bash
aws s3 mb s3://my-unique-bucket-name-2026 --region eu-south-1
```

---

## ৩. Bucket Naming Rules

Bucket-এর নাম **globally unique** (পুরো AWS-এ একটাই) হতে হয় এবং কিছু নিয়ম মানতে হয়:

| নিয়ম | উদাহরণ |
|------|---------|
| ৩-৬৩ অক্ষর | `my-bucket` ✅ |
| শুধু lowercase letter, number, hyphen, dot | `my-bucket-1` ✅, `My_Bucket` ❌ |
| letter বা number দিয়ে শুরু ও শেষ | `my-bucket` ✅, `-bucket-` ❌ |
| IP address-এর মতো হতে পারবে না | `192.168.1.1` ❌ |
| `xn--`, `sthree-` দিয়ে শুরু নয় | reserved prefix |
| `-s3alias`, `--ol-s3` দিয়ে শেষ নয় | reserved suffix |
| dot (.) এড়িয়ে চলা ভালো | TLS/virtual-hosting সমস্যা করে |

> **টিপস:** নাম unique রাখতে account ID বা random suffix যোগ করুন, যেমন `myapp-assets-prod-849201`।

---

## ৪. Storage Classes

S3-তে বিভিন্ন **storage class** আছে — কতবার data access করবেন তার উপর ভিত্তি করে সঠিকটা বেছে নিলে অনেক টাকা বাঁচে।

| Storage Class | কখন ব্যবহার | Access pattern | দাম | Retrieval |
|---------------|--------------|----------------|------|-----------|
| **S3 Standard** | ঘন ঘন access করা data | frequent | বেশি | তাৎক্ষণিক |
| **S3 Standard-IA** | কম access কিন্তু দ্রুত দরকার | infrequent | মাঝারি | তাৎক্ষণিক (retrieval fee) |
| **S3 One Zone-IA** | কম access, re-creatable data | infrequent | কম | তাৎক্ষণিক (১ AZ মাত্র) |
| **S3 Intelligent-Tiering** | unpredictable access | যেকোনো | auto-optimized | তাৎক্ষণিক |
| **S3 Glacier Instant Retrieval** | archive কিন্তু দ্রুত দরকার মাঝে মাঝে | rare | কম | মিলিসেকেন্ড |
| **S3 Glacier Flexible Retrieval** | archive, কয়েক মিনিট/ঘণ্টা অপেক্ষা OK | rare | খুব কম | মিনিট-ঘণ্টা |
| **S3 Glacier Deep Archive** | দীর্ঘমেয়াদী archive (৭-১০ বছর) | প্রায় কখনো না | সবচেয়ে কম | ১২ ঘণ্টা পর্যন্ত |

### গুরুত্বপূর্ণ পয়েন্ট

- **Standard** — default, সবচেয়ে নমনীয়, কিন্তু দামি।
- **Standard-IA** — মাসে কয়েকবার access করা backup-এর জন্য ভালো (storage সস্তা, কিন্তু retrieval-এ fee)।
- **One Zone-IA** — শুধু ১টা AZ-তে রাখে, তাই সস্তা কিন্তু AZ fail করলে data যায়; re-creatable data-র জন্য।
- **Intelligent-Tiering** — access pattern না জানলে best; AWS automatic সবচেয়ে সস্তা tier-এ সরায়।
- **Glacier Deep Archive** — compliance/legal data যা বছরের পর বছর রাখতে হয় কিন্তু প্রায় access হয় না।

```bash
# Object upload করার সময় storage class নির্দিষ্ট করা
aws s3 cp backup.zip s3://my-bucket/backups/ \
  --storage-class STANDARD_IA
```

---

## ৫. Versioning

**Versioning** চালু করলে একই key-তে নতুন object upload করলে পুরোনোটা মুছে না গিয়ে আলাদা version হিসেবে থাকে।

### কেন দরকার?

- ভুলে overwrite/delete করলে আগের version ফিরে পাওয়া যায়।
- ransomware/accidental delete থেকে সুরক্ষা।
- audit history।

### গুরুত্বপূর্ণ পয়েন্ট

- একবার চালু করলে আর fully off করা যায় না, শুধু **suspend** করা যায়।
- Delete করলে আসলে একটা **delete marker** বসে; আসল data থাকে (recover করা যায়)।
- সব version-ই storage হিসেবে গণনা হয় → খরচ বাড়ে → Lifecycle দিয়ে পুরোনো version মুছুন।

### Versioning চালু (CLI)

```bash
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled

# সব version দেখা
aws s3api list-object-versions --bucket my-bucket --prefix data/

# নির্দিষ্ট version restore/get করা
aws s3api get-object \
  --bucket my-bucket --key data/file.txt \
  --version-id 3sL4kqtJlcpXroDTDmJ+rmSpXd3dIbrHY+MTRCxf3vjVBH40Nr8X8gdRQBpUMLUo \
  restored-file.txt
```

> **Best practice:** Versioning + MFA Delete চালু রাখলে critical bucket-এ accidental/malicious delete ঠেকানো যায়।

---

## ৬. Lifecycle Policy

**Lifecycle policy** দিয়ে আপনি automatic rule সেট করেন — যেমন কত দিন পর object সস্তা storage class-এ যাবে, কত দিন পর মুছে যাবে।

### কেন দরকার?

- পুরোনো data automatic সস্তা tier-এ সরিয়ে খরচ কমানো।
- পুরোনো version/incomplete upload মুছে storage বাঁচানো।
- compliance অনুযায়ী retention।

### উদাহরণ rule

- ৩০ দিন পর → Standard-IA
- ৯০ দিন পর → Glacier
- ৩৬৫ দিন পর → delete

### CLI দিয়ে lifecycle সেট করা

প্রথমে একটা JSON ফাইল `lifecycle.json` বানান:

```json
{
  "Rules": [
    {
      "ID": "archive-and-expire-logs",
      "Filter": { "Prefix": "logs/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
    }
  ]
}
```

তারপর apply করুন:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-bucket \
  --lifecycle-configuration file://lifecycle.json
```

> **টিপস:** `AbortIncompleteMultipartUpload` rule যোগ করুন — অসম্পূর্ণ multipart upload-এর "ভুতুড়ে" খরচ বন্ধ হয়।

---

## ৭. Bucket Policy ও ACL

S3-তে access নিয়ন্ত্রণের কয়েকটা উপায়:

| পদ্ধতি | বর্ণনা | কখন ব্যবহার |
|--------|--------|--------------|
| **IAM Policy** | user/role-এর permission | account-এর ভেতরে access |
| **Bucket Policy** | bucket-level JSON policy | cross-account, public access |
| **ACL (Access Control List)** | পুরোনো object/bucket-level grant | এখন discourage করা হয় |
| **Block Public Access** | সব public access ব্লক করার master switch | নিরাপত্তা (default ON) |

### Bucket Policy উদাহরণ — সবাইকে read অনুমতি (static website)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-website-bucket/*"
    }
  ]
}
```

```bash
aws s3api put-bucket-policy \
  --bucket my-website-bucket \
  --policy file://bucket-policy.json
```

### ACL সম্পর্কে

ACL একটা পুরোনো mechanism। AWS এখন **ACL বন্ধ রাখা (Bucket owner enforced)** recommend করে এবং bucket policy/IAM ব্যবহার করতে বলে।

> **অত্যন্ত গুরুত্বপূর্ণ:** **Block Public Access** default-এ ON থাকে এবং সব account/bucket-এ এটা ON রাখাই নিরাপদ। শুধু যখন সত্যিই public access (যেমন static website) দরকার, তখন সচেতনভাবে নির্দিষ্ট bucket-এ off করুন।

---

## ৮. Encryption

S3 data দুইভাবে encrypt হতে পারে:

- **In transit** — HTTPS/TLS দিয়ে transfer-এর সময়।
- **At rest** — disk-এ store থাকা অবস্থায়।

### At-rest encryption-এর প্রকার

| Type | কে key manage করে | কখন ব্যবহার |
|------|---------------------|--------------|
| **SSE-S3** | AWS (AES-256), সম্পূর্ণ automatic | সাধারণ ব্যবহার (default) |
| **SSE-KMS** | AWS KMS, audit ও fine-grained control | compliance, key rotation, access log |
| **SSE-C** | আপনি নিজে key দেন | নিজের key রাখতে চাইলে |
| **DSSE-KMS** | double-layer KMS | কঠোর compliance |

> **নোট:** ২০২৩ সাল থেকে S3 সব নতুন object **default-এ SSE-S3 দিয়ে encrypt** করে। তাই encryption এখন always-on।

### SSE-KMS দিয়ে upload (CLI)

```bash
aws s3 cp secret.pdf s3://my-bucket/docs/ \
  --sse aws:kms \
  --sse-kms-key-id arn:aws:kms:eu-south-1:123456789012:key/abcd-1234
```

### Default bucket encryption সেট করা

```bash
aws s3api put-bucket-encryption \
  --bucket my-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:eu-south-1:123456789012:key/abcd-1234"
      },
      "BucketKeyEnabled": true
    }]
  }'
```

> **খরচ টিপস:** SSE-KMS ব্যবহারে **S3 Bucket Keys** চালু করুন — KMS API call কমে, খরচ কমে।

---

## ৯. Static Website Hosting

S3 দিয়ে আপনি কোনো server ছাড়াই একটা static website (HTML, CSS, JS, image) host করতে পারেন।

### Console step

1. Bucket তৈরি করুন (নাম সাধারণত domain-এর মতো)।
2. **Properties** → **Static website hosting** → Enable।
3. Index document (`index.html`) ও Error document (`error.html`) দিন।
4. **Permissions** → Block Public Access বন্ধ করুন (এই bucket-এ)।
5. Public read bucket policy যোগ করুন (উপরে দেখানো)।
6. ফাইল upload করুন।
7. দেওয়া website endpoint URL দিয়ে access করুন।

### CLI দিয়ে

```bash
# Static hosting চালু করা
aws s3 website s3://my-website-bucket/ \
  --index-document index.html \
  --error-document error.html

# পুরো ফোল্ডার upload
aws s3 sync ./build s3://my-website-bucket/ --delete
```

> **Production টিপস:** শুধু S3 website endpoint HTTPS support করে না। Production-এ **CloudFront** (CDN) সামনে রাখুন — HTTPS, custom domain, caching, এবং নিরাপত্তা পাবেন। তখন bucket public না রেখে CloudFront OAC (Origin Access Control) ব্যবহার করুন।

---

## ১০. Presigned URL

**Presigned URL** হলো একটা temporary URL যা দিয়ে কেউ AWS credentials ছাড়াই একটা নির্দিষ্ট object download (GET) বা upload (PUT) করতে পারে — শুধু নির্দিষ্ট সময়ের জন্য।

### কেন দরকার?

- Private object সাময়িকভাবে কাউকে share করতে (bucket public না করেই)।
- User-কে সরাসরি browser থেকে file upload করতে দিতে (server-এ load না দিয়ে)।

### CLI দিয়ে presigned download URL তৈরি

```bash
# ১ ঘণ্টা (3600 সেকেন্ড) মেয়াদের download URL
aws s3 presign s3://my-bucket/private/report.pdf --expires-in 3600
```

### Python (boto3) দিয়ে upload presigned URL

```python
import boto3

s3 = boto3.client("s3", region_name="eu-south-1")
url = s3.generate_presigned_url(
    ClientMethod="put_object",
    Params={"Bucket": "my-bucket", "Key": "uploads/photo.jpg"},
    ExpiresIn=900,  # ১৫ মিনিট
)
print(url)
```

> **মনে রাখবেন:** Presigned URL-এর permission যিনি তৈরি করেন তার permission অনুযায়ী হয়। URL leak হলে মেয়াদ শেষ না হওয়া পর্যন্ত যে কেউ ব্যবহার করতে পারে — তাই expiry ছোট রাখুন।

---

## ১১. S3 CLI ও Sync

S3-এর সাথে কাজের জন্য দুই ধরনের CLI command আছে: high-level `aws s3` ও low-level `aws s3api`।

### সাধারণ `aws s3` command

```bash
# Bucket তালিকা
aws s3 ls

# Bucket-এর ভেতরের object তালিকা
aws s3 ls s3://my-bucket/ --recursive --human-readable --summarize

# File upload
aws s3 cp localfile.txt s3://my-bucket/folder/

# File download
aws s3 cp s3://my-bucket/folder/file.txt ./

# পুরো ফোল্ডার upload
aws s3 cp ./mydir s3://my-bucket/mydir/ --recursive

# Object মুছে ফেলা
aws s3 rm s3://my-bucket/folder/file.txt

# Bucket ও সব object মুছে ফেলা
aws s3 rb s3://my-bucket --force
```

### `sync` — সবচেয়ে শক্তিশালী command

`sync` শুধু পরিবর্তিত/নতুন ফাইল copy করে (incremental), তাই দ্রুত ও সাশ্রয়ী।

```bash
# Local → S3 (নতুন/পরিবর্তিত ফাইল upload)
aws s3 sync ./website s3://my-bucket/

# --delete: source-এ নেই এমন ফাইল destination থেকেও মুছে দেয় (mirror)
aws s3 sync ./website s3://my-bucket/ --delete

# S3 → Local (download)
aws s3 sync s3://my-bucket/backups ./local-backups

# S3 → S3 (এক bucket থেকে আরেক bucket-এ)
aws s3 sync s3://source-bucket s3://dest-bucket

# নির্দিষ্ট ফাইল exclude/include
aws s3 sync ./src s3://my-bucket/ \
  --exclude "*" --include "*.html" --include "*.css"
```

> **সতর্কতা:** `--delete` flag বিপজ্জনক — ভুল direction-এ চালালে data মুছে যেতে পারে। প্রথমে `--dryrun` দিয়ে test করুন।

```bash
aws s3 sync ./website s3://my-bucket/ --delete --dryrun
```

---

## ১২. Transfer Acceleration

**S3 Transfer Acceleration** দূরবর্তী জায়গা থেকে S3-তে upload/download দ্রুত করে। এটা AWS-এর CloudFront edge location ব্যবহার করে — user-এর কাছের edge-এ data যায়, তারপর AWS-এর fast internal network দিয়ে bucket-এ পৌঁছায়।

### কখন দরকার?

- User এবং bucket ভৌগোলিকভাবে অনেক দূরে।
- বড় ফাইল নিয়মিত transfer।
- Global user base থেকে upload।

```bash
# Transfer Acceleration চালু করা
aws s3api put-bucket-accelerate-configuration \
  --bucket my-bucket \
  --accelerate-configuration Status=Enabled

# Accelerated endpoint দিয়ে upload
aws s3 cp bigfile.zip s3://my-bucket/ \
  --endpoint-url https://s3-accelerate.amazonaws.com
```

> **নোট:** Transfer Acceleration-এর জন্য আলাদা charge আছে, এবং কাছাকাছি region হলে তেমন সুবিধা নাও দিতে পারে। AWS-এর Speed Comparison tool দিয়ে আগে যাচাই করুন।

---

## ১৩. Real-World উদাহরণ

### Scenario: একটি photo-sharing application-এর storage architecture

ধরুন আপনি একটি photo-sharing app বানাচ্ছেন। লক্ষ্য: নিরাপদ, সাশ্রয়ী, scalable।

1. **Bucket structure:**
   - `myapp-uploads-prod` (user upload)
   - `myapp-assets-prod` (public static asset)
2. **Direct browser upload:** server load কমাতে user-কে **presigned PUT URL** দিন; user সরাসরি S3-তে upload করে।
3. **Security:** `Block Public Access` ON; bucket private; access শুধু presigned URL/CloudFront দিয়ে।
4. **Encryption:** SSE-KMS + Bucket Keys চালু।
5. **Storage classes + Lifecycle:**
   - নতুন photo → Standard
   - ৬০ দিন পর কম-দেখা photo → Standard-IA
   - ১ বছর পর → Glacier Instant Retrieval
6. **Versioning:** accidental delete/overwrite থেকে সুরক্ষা; পুরোনো version ৩০ দিন পর lifecycle দিয়ে মুছে দেওয়া।
7. **Delivery:** thumbnail ও public image **CloudFront** দিয়ে cache করে দ্রুত পরিবেশন (HTTPS সহ)।
8. **Global upload:** দূরের user-দের জন্য **Transfer Acceleration**।
9. **Cost monitoring:** S3 Storage Lens দিয়ে খরচ ও access pattern বিশ্লেষণ।

এই architecture-এ ডেটা নিরাপদ, খরচ optimized (পুরোনো ফাইল সস্তা tier-এ), এবং worldwide দ্রুত।

---

## ১৪. Best Practices

- **Block Public Access সব account-level-এ ON রাখুন**; শুধু দরকারি bucket-এ সচেতনভাবে খুলুন।
- **Encryption always** — SSE-S3 minimum; sensitive data-তে SSE-KMS + Bucket Keys।
- **Versioning চালু** critical bucket-এ; Lifecycle দিয়ে পুরোনো version পরিষ্কার করুন।
- **Lifecycle policy** দিয়ে storage class transition ও cleanup automate করুন।
- **Least privilege** — IAM/bucket policy-তে শুধু দরকারি access।
- **ACL এড়িয়ে চলুন** (Bucket owner enforced); bucket policy/IAM ব্যবহার করুন।
- **HTTPS enforce করুন** bucket policy দিয়ে (`aws:SecureTransport`)।
- **Presigned URL-এর expiry ছোট রাখুন**।
- **Tag ও prefix structure** ভালোভাবে ডিজাইন করুন (cost allocation, lifecycle)।
- **S3 Storage Lens / Cost Explorer** দিয়ে নিয়মিত খরচ পর্যালোচনা।
- **MFA Delete** critical bucket-এ।
- **Production static site-এ CloudFront** ব্যবহার করুন।

---

## ১৫. Common Mistakes

| ভুল | ফলাফল | সমাধান |
|-----|--------|---------|
| Bucket accidentally public | data leak (বড় security breach) | Block Public Access ON রাখুন |
| `--delete` ভুল direction-এ sync | data মুছে যায় | আগে `--dryrun` করুন |
| Versioning ছাড়া accidental overwrite | পুরোনো data হারানো | versioning চালু করুন |
| ভুল storage class (সব Standard) | অতিরিক্ত খরচ | lifecycle + IA/Glacier ব্যবহার |
| Incomplete multipart upload জমা | লুকানো খরচ | lifecycle-এ abort rule |
| Bucket name globally unique না হওয়া | তৈরি fail | unique suffix যোগ করুন |
| Presigned URL দীর্ঘ expiry | leak হলে অপব্যবহার | ছোট expiry |
| ACL দিয়ে access control | জটিল, error-prone | bucket policy/IAM |
| S3 কে file system ভাবা | partial edit সম্ভব নয় | whole-object model বুঝুন |
| একই key বারবার read (high cost) | অপ্রয়োজনীয় request charge | CloudFront দিয়ে cache |

---

## ১৬. ইন্টারভিউ/এক্সাম টিপস

- **S3 = object storage, EBS = block storage, EFS = file storage** — পার্থক্য পরীক্ষায় খুব আসে।
- **Durability 99.999999999% (11 nines); Standard availability 99.99%**।
- **Bucket name globally unique এবং DNS-compliant**।
- **Storage class মনে রাখুন:** Standard (frequent) → Standard-IA (infrequent, fast) → One Zone-IA (1 AZ) → Glacier IR/Flexible → Deep Archive (সবচেয়ে সস্তা, ১২ ঘণ্টা retrieval)।
- **Intelligent-Tiering** — access pattern অজানা হলে best; auto-tiering।
- **Versioning suspend করা যায়, fully off করা যায় না**।
- **Delete করলে delete marker বসে** (versioning চালু থাকলে data recover করা যায়)।
- **SSE-S3 (AES-256, AWS-managed) vs SSE-KMS (audit/control) vs SSE-C (customer key)** — পার্থক্য জানুন।
- **নতুন object default-এ encrypted (SSE-S3)**।
- **Presigned URL credential-free, time-limited access**।
- **Bucket Key** KMS খরচ কমায়।
- **Strong read-after-write consistency** — ২০২০ সাল থেকে S3 strongly consistent।
- **Static website endpoint HTTPS দেয় না → CloudFront লাগে**।
- **Transfer Acceleration = CloudFront edge দিয়ে দ্রুত long-distance transfer**।
- **Max object size 5 TB; single PUT 5 GB (এর বেশি হলে multipart upload)**।
- **Cross-Region Replication (CRR) ও Same-Region Replication (SRR)** — versioning চালু থাকা লাগে।

---

> **আগের অধ্যায়:** [02-ec2 — Amazon EC2 (Compute)](../02-ec2/README.md)
