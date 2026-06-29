# Amazon EC2 (Elastic Compute Cloud) — সম্পূর্ণ গাইড

> এই অধ্যায়ে আমরা AWS-এর সবচেয়ে গুরুত্বপূর্ণ এবং বহুল ব্যবহৃত সার্ভিস **EC2** নিয়ে শুরু থেকে অ্যাডভান্সড লেভেল পর্যন্ত শিখব। প্রতিটি কনসেপ্ট সহজ Bangla ব্যাখ্যা, Console step, CLI উদাহরণ, real-world scenario, best practices এবং common mistakes সহ আলোচনা করা হয়েছে।

---

## সূচিপত্র (Table of Contents)

1. [EC2 কী এবং কেন দরকার](#১-ec2-কী-এবং-কেন-দরকার)
2. [Instance Types](#২-instance-types)
3. [AMI (Amazon Machine Image)](#৩-ami-amazon-machine-image)
4. [Instance Launch — Step by Step](#৪-instance-launch--step-by-step)
5. [Key Pairs ও SSH Login](#৫-key-pairs-ও-ssh-login)
6. [Security Groups](#৬-security-groups)
7. [EBS Volumes ও Snapshots](#৭-ebs-volumes-ও-snapshots)
8. [Elastic IP](#৮-elastic-ip)
9. [User Data Scripts](#৯-user-data-scripts)
10. [Instance Metadata](#১০-instance-metadata)
11. [Pricing Models](#১১-pricing-models)
12. [Placement Groups](#১২-placement-groups)
13. [Real-World উদাহরণ](#১৩-real-world-উদাহরণ)
14. [Best Practices](#১৪-best-practices)
15. [Common Mistakes](#১৫-common-mistakes)
16. [ইন্টারভিউ/এক্সাম টিপস](#১৬-ইন্টারভিউএক্সাম-টিপস)

---

## ১. EC2 কী এবং কেন দরকার

**EC2 (Elastic Compute Cloud)** হলো AWS-এর একটি সার্ভিস যা আপনাকে cloud-এ virtual server (যাকে **instance** বলা হয়) ভাড়া নিতে দেয়। সহজ ভাষায়, EC2 হলো ইন্টারনেটের মধ্যে একটা কম্পিউটার যা আপনি কয়েক মিনিটেই চালু করতে পারেন এবং যত ইচ্ছা ব্যবহার করতে পারেন।

### কেন দরকার?

- **নিজের কোনো হার্ডওয়্যার কেনার দরকার নেই** — সার্ভার, ডেটা সেন্টার, কুলিং, বিদ্যুৎ — কিছুই কিনতে হবে না।
- **Elastic (স্থিতিস্থাপক)** — চাহিদা বাড়লে instance বাড়ানো যায়, কমলে কমানো যায়।
- **Pay-as-you-go** — যতক্ষণ ব্যবহার করবেন ততক্ষণের টাকা দিবেন।
- **মিনিটেই scale up/down** — Black Friday-তে ১০০টা সার্ভার, বাকি সময় ৫টা।

### কোথায় ব্যবহার হয়?

- Web application ও API hosting
- Database server
- Machine Learning training (GPU instances)
- Batch processing ও background jobs
- Game server, CI/CD runner ইত্যাদি

> **Analogy:** আপনি যদি একটা বাড়ি কিনতে না চান কিন্তু থাকতে চান, তাহলে ভাড়া নেন। EC2 হলো ঠিক তেমনই — কম্পিউটার "ভাড়া" নেওয়া, যতদিন দরকার ততদিন।

---

## ২. Instance Types

EC2 instance আসে বিভিন্ন "type" বা পরিবারে, যাতে আপনি আপনার কাজের জন্য সঠিক ভারসাম্যের CPU, RAM, storage এবং network বেছে নিতে পারেন।

### Instance naming বোঝা

উদাহরণ: `m5.2xlarge`

| অংশ | অর্থ |
|------|------|
| `m` | Instance family (general purpose) |
| `5` | Generation (নতুন generation = ভালো performance) |
| `2xlarge` | Size (যত বড়, তত বেশি CPU/RAM) |

### প্রধান categories

| Category | Family উদাহরণ | কীসের জন্য | Real-world ব্যবহার |
|----------|---------------|-------------|---------------------|
| **General Purpose** | t3, t4g, m6i, m7g | CPU, RAM, network-এর ভারসাম্য | Web server, ছোট database, dev environment |
| **Compute Optimized** | c6i, c7g | বেশি CPU power | High-performance computing, video encoding, gaming server, batch processing |
| **Memory Optimized** | r6i, x2idn | বেশি RAM | বড় in-memory database (Redis), real-time analytics, SAP HANA |
| **Storage Optimized** | i4i, d3 | দ্রুত local NVMe storage | NoSQL database, data warehouse, log processing |
| **Accelerated Computing** | p4, g5, inf2 | GPU/specialized hardware | ML training, deep learning, graphics rendering |

### t-family (Burstable) — বিশেষভাবে গুরুত্বপূর্ণ

`t3`, `t4g` instance গুলো **burstable** — সাধারণত কম CPU ব্যবহার করে "CPU credit" জমায়, এবং হঠাৎ লোড বাড়লে সেই credit খরচ করে দ্রুত চলে। ছোট/মাঝারি workload-এর জন্য সবচেয়ে cost-effective।

> **টিপস:** `g` দিয়ে শেষ হওয়া family (যেমন `t4g`, `m7g`, `c7g`) AWS-এর নিজস্ব **Graviton (ARM)** processor ব্যবহার করে — সাধারণত ২০-৪০% সস্তা এবং বেশি energy-efficient।

---

## ৩. AMI (Amazon Machine Image)

**AMI** হলো একটা template যেখানে operating system, software, configuration সব pre-installed থাকে। যখন আপনি instance launch করেন, তখন AMI থেকেই সেটা তৈরি হয়।

### AMI-তে কী থাকে?

- Operating System (Amazon Linux, Ubuntu, Windows, Red Hat ইত্যাদি)
- Pre-installed software ও packages
- Permission settings (কে এই AMI ব্যবহার করতে পারবে)
- Block device mapping (কোন EBS volume attach হবে)

### AMI-এর প্রকার

| প্রকার | বর্ণনা |
|--------|--------|
| **AWS provided** | Amazon Linux 2023, Ubuntu, Windows Server ইত্যাদি |
| **AWS Marketplace** | Third-party vendor-এর তৈরি (যেমন Bitnami WordPress) |
| **Community AMI** | অন্য user-দের share করা |
| **Custom (নিজের)** | আপনার চলমান instance থেকে তৈরি করা |

### কেন Custom AMI দরকার?

ধরুন আপনি একটা server-এ Nginx, Node.js, আপনার app সব setup করেছেন। প্রতিবার নতুন server-এ একই কাজ করতে চান না। তাই আপনি একটা custom AMI বানিয়ে রাখেন — নতুন instance এক ক্লিকেই সব setup নিয়ে চালু হয়। এটাকে **golden image** বলে।

### CLI দিয়ে custom AMI তৈরি

```bash
aws ec2 create-image \
  --instance-id i-0abcd1234efgh5678 \
  --name "my-web-app-v1" \
  --description "Nginx + Node.js + app pre-installed" \
  --no-reboot
```

---

## ৪. Instance Launch — Step by Step

### পদ্ধতি A: AWS Console দিয়ে

1. AWS Console-এ লগইন করে **EC2** সার্ভিসে যান।
2. উপরে ডানদিকে সঠিক **Region** নির্বাচন করুন (যেমন `eu-south-1` Milan)।
3. **Launch Instance** বাটনে ক্লিক করুন।
4. **Name and tags** — একটা নাম দিন, যেমন `web-server-prod`।
5. **Application and OS Images (AMI)** — Amazon Linux 2023 বা Ubuntu বেছে নিন।
6. **Instance type** — `t3.micro` (Free Tier eligible) বা প্রয়োজন অনুযায়ী।
7. **Key pair** — নতুন key pair তৈরি করুন বা বিদ্যমানটি বেছে নিন (SSH login-এর জন্য জরুরি)।
8. **Network settings** — VPC, subnet, এবং Security Group নির্বাচন/তৈরি করুন।
9. **Configure storage** — root EBS volume size দিন (default 8 GB)।
10. **Advanced details** — দরকার হলে user data script দিন।
11. **Launch Instance** ক্লিক করুন।

কিছুক্ষণের মধ্যে instance "running" state-এ আসবে।

### পদ্ধতি B: AWS CLI দিয়ে

```bash
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server-prod}]'
```

Instance-এর state দেখা:

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=web-server-prod" \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name,IP:PublicIpAddress}" \
  --output table
```

Instance থামানো/চালু/মুছে ফেলা:

```bash
# Stop (থামালে compute charge বন্ধ, কিন্তু EBS storage charge থাকে)
aws ec2 stop-instances --instance-ids i-0abcd1234efgh5678

# Start
aws ec2 start-instances --instance-ids i-0abcd1234efgh5678

# Terminate (স্থায়ীভাবে মুছে ফেলা)
aws ec2 terminate-instances --instance-ids i-0abcd1234efgh5678
```

> **মনে রাখবেন:** **Stop** আর **Terminate** এক জিনিস নয়। Stop করলে instance পরে আবার চালু করা যায়। Terminate করলে instance চিরতরে মুছে যায় (root volume default-এ delete হয়)।

---

## ৫. Key Pairs ও SSH Login

**Key pair** হলো public key এবং private key-এর একটা জোড়া যা দিয়ে আপনি নিরাপদে instance-এ SSH login করেন।

- **Public key** — AWS instance-এ রাখে।
- **Private key** (`.pem` ফাইল) — আপনার কাছে থাকে। এটা হারালে আর কখনো পাবেন না।

### Key pair তৈরি (CLI)

```bash
aws ec2 create-key-pair \
  --key-name my-key-pair \
  --query "KeyMaterial" \
  --output text > my-key-pair.pem

# Private key ফাইলের permission ঠিক করুন (না করলে SSH কাজ করবে না)
chmod 400 my-key-pair.pem
```

### SSH দিয়ে login

```bash
# Amazon Linux-এর জন্য user "ec2-user"
ssh -i my-key-pair.pem ec2-user@<public-ip-address>

# Ubuntu-এর জন্য user "ubuntu"
ssh -i my-key-pair.pem ubuntu@<public-ip-address>
```

| OS | Default SSH user |
|----|------------------|
| Amazon Linux | `ec2-user` |
| Ubuntu | `ubuntu` |
| CentOS | `centos` |
| Debian | `admin` |
| RHEL | `ec2-user` বা `root` |

> **নিরাপত্তা টিপস:** Private key (`.pem`) কখনো Git-এ commit করবেন না, কাউকে share করবেন না। হারালে instance থেকে নতুন key যোগ করতে হবে (EC2 Instance Connect বা user data দিয়ে)।

---

## ৬. Security Groups

**Security Group** হলো একটা virtual firewall যা instance-এর inbound (আসা) ও outbound (যাওয়া) traffic নিয়ন্ত্রণ করে।

### গুরুত্বপূর্ণ বৈশিষ্ট্য

- **Stateful** — আপনি যদি inbound অনুমতি দেন, return traffic automatic অনুমতি পায়।
- শুধু **allow** rule থাকে, **deny** rule নেই (deny চাইলে Network ACL ব্যবহার করুন)।
- একটা instance-এ একাধিক Security Group attach করা যায়।
- পরিবর্তন সাথে সাথে কার্যকর হয়।

### সাধারণ port সমূহ

| Port | Protocol | কীসের জন্য |
|------|----------|-------------|
| 22 | TCP | SSH (Linux login) |
| 3389 | TCP | RDP (Windows login) |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |

### Security Group তৈরি ও rule যোগ (CLI)

```bash
# Security Group তৈরি
aws ec2 create-security-group \
  --group-name web-sg \
  --description "Allow HTTP/HTTPS and SSH" \
  --vpc-id vpc-0123456789abcdef0

# SSH শুধু নিজের IP থেকে অনুমতি দিন (0.0.0.0/0 নয়!)
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp --port 22 --cidr 203.0.113.25/32

# HTTP সবার জন্য খুলুন
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
```

> **সবচেয়ে বড় ভুল:** SSH (port 22) `0.0.0.0/0` (সারা পৃথিবী) থেকে খুলে রাখা। সবসময় নিজের IP দিয়ে সীমাবদ্ধ করুন (`/32`)।

---

## ৭. EBS Volumes ও Snapshots

**EBS (Elastic Block Store)** হলো network-attached persistent storage যা instance-এর হার্ডডিস্কের মতো কাজ করে। Instance terminate হলেও EBS volume (যদি delete-on-termination বন্ধ থাকে) থেকে যায়।

### EBS volume types

| Type | নাম | কীসের জন্য |
|------|-----|-------------|
| `gp3` | General Purpose SSD | বেশিরভাগ workload (default, cost-effective) |
| `gp2` | General Purpose SSD (পুরোনো) | gp3 দিয়ে replace করা ভালো |
| `io2` / `io1` | Provisioned IOPS SSD | high-performance database |
| `st1` | Throughput Optimized HDD | big data, log processing |
| `sc1` | Cold HDD | কম-ব্যবহৃত, সস্তা storage |

### গুরুত্বপূর্ণ পয়েন্ট

- EBS volume একটা নির্দিষ্ট **Availability Zone (AZ)**-এ থাকে; একই AZ-এর instance-এ attach করা যায়।
- একটা volume একসাথে একটা instance-এ attach (io2 Multi-Attach ব্যতিক্রম)।
- root volume ছাড়াও আলাদা data volume attach করা যায়।

### Snapshot কী?

**Snapshot** হলো EBS volume-এর backup, যা S3-তে store হয় (incremental)। Snapshot থেকে নতুন volume তৈরি করা যায়, এমনকি অন্য AZ বা Region-এও।

```bash
# Snapshot তৈরি
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "daily backup $(date +%F)"

# Snapshot থেকে নতুন volume তৈরি
aws ec2 create-volume \
  --snapshot-id snap-0123456789abcdef0 \
  --availability-zone eu-south-1a \
  --volume-type gp3

# Volume কে instance-এ attach
aws ec2 attach-volume \
  --volume-id vol-0123456789abcdef0 \
  --instance-id i-0abcd1234efgh5678 \
  --device /dev/sdf
```

> **Best practice:** নিয়মিত automated snapshot-এর জন্য **Amazon Data Lifecycle Manager (DLM)** ব্যবহার করুন — হাতে snapshot নেওয়ার দরকার নেই।

---

## ৮. Elastic IP

সাধারণ public IP address instance stop/start করলে বদলে যায়। **Elastic IP (EIP)** হলো একটা static (স্থির) public IPv4 address যা আপনার account-এর সাথে থাকে এবং বদলায় না।

### কেন দরকার?

- DNS record একই IP-তে point করে রাখতে।
- Instance বদলালেও একই IP রাখতে (EIP নতুন instance-এ remap করা যায়)।

```bash
# Elastic IP allocate করুন
aws ec2 allocate-address --domain vpc

# Instance-এ associate করুন
aws ec2 associate-address \
  --instance-id i-0abcd1234efgh5678 \
  --allocation-id eipalloc-0123456789abcdef0
```

> **খরচের সতর্কতা:** Elastic IP যদি কোনো running instance-এর সাথে যুক্ত না থাকে, AWS এর জন্য charge করে। ২০২৪ সাল থেকে AWS সব public IPv4-এর জন্যই ঘণ্টাপ্রতি চার্জ করে। ব্যবহার না হলে release করুন:

```bash
aws ec2 release-address --allocation-id eipalloc-0123456789abcdef0
```

---

## ৯. User Data Scripts

**User data** হলো একটা script যা instance প্রথমবার boot হওয়ার সময় automatically চলে। এটা দিয়ে software install, configuration ইত্যাদি automate করা যায়।

### উদাহরণ: boot-এর সময় Nginx install ও চালু

```bash
#!/bin/bash
yum update -y
yum install -y nginx
systemctl enable nginx
systemctl start nginx
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
```

### CLI দিয়ে user data সহ launch

```bash
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-0123456789abcdef0 \
  --user-data file://startup-script.sh
```

> **মনে রাখবেন:** User data default-এ শুধু **প্রথম boot**-এ চলে। প্রতি boot-এ চালাতে চাইলে script-এ `cloud-init` directive লাগে। User data-তে কখনো plaintext password/secret রাখবেন না (Secrets Manager ব্যবহার করুন)।

---

## ১০. Instance Metadata

প্রতিটি running instance তার নিজের সম্পর্কে তথ্য (instance ID, IP, region, IAM role credentials ইত্যাদি) একটা বিশেষ internal address-এ রাখে: `169.254.169.254`। একে **Instance Metadata Service (IMDS)** বলে।

### IMDSv2 (নিরাপদ, recommended) দিয়ে metadata পড়া

```bash
# প্রথমে একটা token নিন
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# তারপর token দিয়ে metadata পড়ুন
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/public-ipv4
```

### কেন গুরুত্বপূর্ণ?

- Application code instance-এর নিজের তথ্য জানতে পারে (যেমন কোন AZ-তে আছে)।
- IAM role-এর temporary credentials এখান থেকেই আসে (hard-coded key লাগে না — এটাই best practice)।

> **নিরাপত্তা:** সবসময় **IMDSv2** enforce করুন (token-based)। পুরোনো IMDSv1 SSRF attack-এর ঝুঁকিতে থাকে।

```bash
aws ec2 modify-instance-metadata-options \
  --instance-id i-0abcd1234efgh5678 \
  --http-tokens required
```

---

## ১১. Pricing Models

EC2-এর জন্য বিভিন্ন pricing model আছে। সঠিকটা বেছে নিলে অনেক টাকা বাঁচে।

| Model | বর্ণনা | কখন ব্যবহার | সাশ্রয় |
|-------|--------|--------------|---------|
| **On-Demand** | যতক্ষণ চালাবেন তত টাকা, কোনো commitment নেই | unpredictable, স্বল্পমেয়াদী, dev/test | বেসলাইন (সবচেয়ে দামি) |
| **Reserved Instances (RI)** | ১ বা ৩ বছরের commitment | predictable, ২৪/৭ চলা workload | ~৪০-৭২% |
| **Savings Plans** | ঘণ্টাপ্রতি একটা $ amount commit (নমনীয়) | flexible, RI-এর চেয়ে সহজ | ~৪০-৭২% |
| **Spot Instances** | AWS-এর unused capacity, খুব সস্তা কিন্তু যেকোনো সময় বন্ধ হতে পারে | fault-tolerant, batch, CI, big data | ~৭০-৯০% |
| **Dedicated Hosts** | পুরো physical server আপনার একার | compliance, licensing (BYOL) | দামি |

### Spot Instance — গুরুত্বপূর্ণ বিস্তারিত

Spot instance খুব সস্তা, কিন্তু AWS-এর যখন capacity দরকার হয়, ২ মিনিটের নোটিশে instance বন্ধ করে দিতে পারে (interruption)। তাই এগুলো এমন কাজের জন্য যেগুলো হঠাৎ থেমে গেলে সমস্যা নেই — যেমন batch processing, ML training, CI/CD।

```bash
# Spot price history দেখা
aws ec2 describe-spot-price-history \
  --instance-types t3.large \
  --product-descriptions "Linux/UNIX" \
  --max-items 5
```

> **Real choice:** Production web server যা সবসময় চলে → Savings Plan/RI। হঠাৎ-প্রয়োজন test server → On-Demand। বড় data crunching job → Spot।

---

## ১২. Placement Groups

**Placement Group** দিয়ে আপনি নিয়ন্ত্রণ করেন AWS আপনার instance গুলো physically কীভাবে রাখবে।

| Type | বর্ণনা | কীসের জন্য |
|------|--------|-------------|
| **Cluster** | একই AZ-তে কাছাকাছি রাখে | low latency, high throughput (HPC) |
| **Spread** | আলাদা hardware-এ ছড়িয়ে রাখে | high availability, critical instances |
| **Partition** | আলাদা partition (rack)-এ ভাগ করে | বড় distributed system (HDFS, Kafka, Cassandra) |

```bash
# Cluster placement group তৈরি
aws ec2 create-placement-group \
  --group-name my-cluster-pg \
  --strategy cluster
```

> **মনে রাখবেন:** Cluster group একই AZ-তে — তাই AZ fail করলে সব instance যায়। তাই critical availability চাইলে Spread/Partition ভালো।

---

## ১৩. Real-World উদাহরণ

### Scenario: একটি scalable web application deploy করা

ধরুন আপনি একটি e-commerce site চালান। লক্ষ্য: নিরাপদ, scalable, cost-effective।

1. **AMI তৈরি:** Nginx + Node.js + app pre-installed করা একটা golden AMI বানান।
2. **Instance type:** `t3.medium` (burstable, খরচ কম, traffic spike সামলায়)।
3. **Security Group:**
   - Port 443 (HTTPS) → `0.0.0.0/0` (সবার জন্য)
   - Port 22 (SSH) → শুধু office IP `203.0.113.25/32`
4. **Auto Scaling Group:** traffic বাড়লে instance বাড়ে, কমলে কমে।
5. **Load Balancer (ALB):** traffic একাধিক instance-এ ভাগ করে।
6. **EBS:** `gp3` volume + DLM দিয়ে দৈনিক snapshot।
7. **Pricing:** baseline instance-এ Savings Plan, peak load-এ On-Demand/Spot।
8. **Elastic IP / DNS:** Route 53 দিয়ে domain → Load Balancer।
9. **User data:** boot-এ latest config pull করে app চালু।
10. **IAM role** instance-এ attach (S3, Secrets Manager access — কোনো hard-coded key নেই)।

এই architecture-এ একটা instance fail করলেও site চালু থাকে, traffic বাড়লে automatic scale হয়, এবং খরচ optimized থাকে।

---

## ১৪. Best Practices

- **IAM Role ব্যবহার করুন**, instance-এ কখনো AWS access key hard-code করবেন না।
- **Security Group-এ least privilege** — শুধু দরকারি port, দরকারি IP।
- **SSH port 22 কখনো `0.0.0.0/0`-তে খুলবেন না** — bastion host বা Session Manager ব্যবহার করুন।
- **নিয়মিত EBS snapshot** নিন (DLM দিয়ে automate)।
- **Tag সব resource** (`Name`, `Environment`, `Owner`, `CostCenter`) — billing ও management সহজ হয়।
- **Right-sizing** — over-provision করবেন না; CloudWatch দিয়ে monitor করে সঠিক size বেছে নিন।
- **IMDSv2 enforce করুন**।
- **Stop/Terminate policy** — অব্যবহৃত instance বন্ধ/মুছে টাকা বাঁচান।
- **Multi-AZ deployment** — উচ্চ availability-র জন্য একাধিক AZ ব্যবহার করুন।
- **Latest generation instance** ব্যবহার করুন (পুরোনোর চেয়ে সস্তা ও দ্রুত)।

---

## ১৫. Common Mistakes

| ভুল | ফলাফল | সমাধান |
|-----|--------|---------|
| SSH (22) সবার জন্য খোলা | নিরাপত্তা ঝুঁকি, brute-force attack | নিজের IP-তে সীমাবদ্ধ করুন |
| Private key (.pem) Git-এ commit | account compromise | `.gitignore`, secret scanner |
| Stop আর Terminate গুলিয়ে ফেলা | ডেটা হারানো | পার্থক্য বুঝুন; termination protection দিন |
| অব্যবহৃত Elastic IP রাখা | অপ্রয়োজনীয় বিল | release করুন |
| Over-provisioned instance | বেশি খরচ | right-sizing করুন |
| Hard-coded AWS credentials | leak ঝুঁকি | IAM role ব্যবহার করুন |
| Snapshot/backup না নেওয়া | ডেটা হারানো | DLM দিয়ে automate |
| ভুল AZ-তে EBS attach করার চেষ্টা | error | একই AZ নিশ্চিত করুন |
| Single AZ-তে সব instance | AZ fail হলে পুরো downtime | Multi-AZ করুন |
| user data-তে secret রাখা | credential leak | Secrets Manager |

---

## ১৬. ইন্টারভিউ/এক্সাম টিপস

- **Stop vs Terminate:** Stop = compute বন্ধ কিন্তু EBS থাকে ও পরে start করা যায়; Terminate = স্থায়ীভাবে মুছে যায়।
- **Security Group is stateful; Network ACL is stateless** — এই পার্থক্য পরীক্ষায় খুব আসে।
- **Security Group-এ deny rule নেই**, শুধু allow। NACL-এ allow ও deny দুটোই আছে।
- **EBS একই AZ-এ আবদ্ধ**; অন্য AZ-তে নিতে snapshot তৈরি করে restore করতে হয়।
- **Instance Store (ephemeral) vs EBS:** Instance store stop/terminate-এ ডেটা হারায়; EBS persistent।
- **Spot = সবচেয়ে সস্তা (~৯০%) কিন্তু interruptible**; Reserved/Savings Plan = predictable workload-এর জন্য সাশ্রয়।
- **Savings Plans RI-এর চেয়ে flexible** (instance family/size/region-এ পরিবর্তন সহজ)।
- **Placement Group:** Cluster = low latency; Spread = high availability; Partition = বড় distributed system।
- **Metadata endpoint `169.254.169.254`** — এটা মুখস্থ রাখুন; IMDSv2 token-based ও নিরাপদ।
- **Graviton (ARM, `g`-suffix) instance** সস্তা ও energy-efficient।
- **AMI region-specific** — অন্য region-এ ব্যবহার করতে copy করতে হয়।
- **Elastic IP** না-যুক্ত থাকলে charge হয়।
- **User data প্রথম boot-এ চলে** (default)।

---

> **পরবর্তী অধ্যায়:** [03-s3 — Amazon S3 (Object Storage)](../03-s3/README.md)
