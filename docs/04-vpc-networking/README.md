# Module 04: VPC ও Networking (Zero to Advanced)

AWS-এর নেটওয়ার্কিং বুঝলে আপনি বাকি সব সার্ভিস (EC2, RDS, ECS, Lambda) অনেক সহজে বুঝবেন, কারণ প্রায় সব কিছুই কোনো না কোনোভাবে নেটওয়ার্কের ভেতরে চলে। এই মডিউলে আমরা একদম শুরু থেকে advanced লেভেল পর্যন্ত VPC networking শিখব।

---

## সূচিপত্র (Table of Contents)

1. [VPC কী এবং কেন দরকার](#1-vpc-কী-এবং-কেন-দরকার)
2. [CIDR Block](#2-cidr-block)
3. [Subnets (Public/Private)](#3-subnets-publicprivate)
4. [Route Tables](#4-route-tables)
5. [Internet Gateway (IGW)](#5-internet-gateway-igw)
6. [NAT Gateway vs NAT Instance](#6-nat-gateway-vs-nat-instance)
7. [Security Groups vs Network ACL](#7-security-groups-vs-network-acl)
8. [VPC Peering](#8-vpc-peering)
9. [VPC Endpoints](#9-vpc-endpoints)
10. [Bastion Host](#10-bastion-host)
11. [3-Tier Architecture নেটওয়ার্ক ডিজাইন](#11-3-tier-architecture-নেটওয়ার্ক-ডিজাইন)
12. [Best Practices](#12-best-practices)
13. [Common Mistakes](#13-common-mistakes)
14. [ইন্টারভিউ/এক্সাম টিপস](#14-ইন্টারভিউএক্সাম-টিপস)

---

## 1. VPC কী এবং কেন দরকার

### সহজ ব্যাখ্যা
**VPC (Virtual Private Cloud)** হলো AWS cloud-এর ভেতরে আপনার নিজের একটি logically isolated (আলাদা করা) নেটওয়ার্ক। ভাবুন AWS একটি বিশাল data center, আর আপনি সেখানে নিজের জন্য একটি দেয়াল-ঘেরা প্রাইভেট এলাকা ভাড়া নিলেন — যেখানে আপনি ঠিক করবেন কোন IP address ব্যবহার হবে, কোন মেশিন কোন মেশিনের সাথে কথা বলতে পারবে, আর কোনটা ইন্টারনেট থেকে দেখা যাবে।

### কেন দরকার
- **Isolation:** আপনার resources অন্য AWS customer-দের থেকে সম্পূর্ণ আলাদা থাকে।
- **Control:** IP range, subnet, routing, firewall — সব আপনার নিয়ন্ত্রণে।
- **Security:** কোন traffic ভেতরে আসবে আর বাইরে যাবে তা নিখুঁতভাবে নিয়ন্ত্রণ করা যায়।
- **Hybrid connectivity:** on-premise data center-এর সাথে VPN/Direct Connect দিয়ে যুক্ত করা যায়।

### গুরুত্বপূর্ণ পয়েন্ট
- VPC একটি **region**-এর মধ্যে থাকে, কিন্তু একাধিক **Availability Zone (AZ)** জুড়ে বিস্তৃত হতে পারে।
- প্রতিটি নতুন AWS account-এ প্রতি region-এ একটি **default VPC** থাকে।
- একটি account-এ default-ভাবে প্রতি region-এ ৫টি VPC তৈরি করা যায় (soft limit, বাড়ানো যায়)।

### Real-world উদাহরণ
ধরুন AUREV-এর production environment। আমরা একটি VPC-তে রাখি FastAPI backend (private subnet), PostgreSQL RDS (আরও deep private subnet), আর শুধু Application Load Balancer থাকে public subnet-এ। ফলে database সরাসরি ইন্টারনেট থেকে কখনোই reachable নয় — এটাই VPC-র মূল শক্তি।

---

## 2. CIDR Block

### সহজ ব্যাখ্যা
**CIDR (Classless Inter-Domain Routing)** block হলো আপনার নেটওয়ার্কের IP address-এর পরিসর। উদাহরণ: `10.0.0.0/16`। এখানে `/16` মানে প্রথম ১৬ bit fixed (network অংশ), বাকি bit গুলো host-এর জন্য।

### CIDR সংখ্যা বোঝা
একটি IPv4 address-এ মোট ৩২ bit থাকে। `/n` যত ছোট, তত বেশি IP।

| CIDR | মোট IP | ব্যবহার্য (AWS) | উদাহরণ |
|------|--------|------------------|---------|
| /16 | 65,536 | 65,531 | পুরো VPC |
| /24 | 256 | 251 | একটি subnet |
| /28 | 16 | 11 | ছোট subnet |

> **নোট:** AWS প্রতিটি subnet-এ ৫টি IP reserve করে রাখে (network address, VPC router, DNS, future use, broadcast)। তাই `/24`-তে ব্যবহারযোগ্য থাকে 251টি, 256 নয়।

### নিয়ম
- VPC-র CIDR `/16` থেকে `/28`-এর মধ্যে হতে হবে।
- Private IP range ব্যবহার করুন (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`।
- VPC তৈরির পর primary CIDR পরিবর্তন করা যায় না, তবে secondary CIDR যোগ করা যায়।

### Real-world টিপ
ভবিষ্যতে VPC peering করতে চাইলে যেন **CIDR overlap** না হয়, সেজন্য আগে থেকে planning জরুরি। দুই VPC-র CIDR একই হলে peering কাজ করবে না।

---

## 3. Subnets (Public/Private)

### সহজ ব্যাখ্যা
**Subnet** হলো VPC-র CIDR-কে ছোট ছোট ভাগে ভাগ করা। প্রতিটি subnet একটি নির্দিষ্ট **AZ**-তে থাকে।

- **Public Subnet:** যার route table-এ Internet Gateway-র route আছে। এখানকার resource ইন্টারনেটের সাথে সরাসরি কথা বলতে পারে (public IP থাকলে)।
- **Private Subnet:** যার route table-এ IGW নেই। ইন্টারনেট থেকে সরাসরি reach করা যায় না; বাইরে যেতে হলে NAT লাগে।

> **মূল কথা:** Subnet নিজে public/private নয় — route table-এর route-ই ঠিক করে এটি public না private।

### কেন দরকার
- নিরাপত্তার জন্য tier আলাদা করা (web vs app vs db)।
- High availability-র জন্য একাধিক AZ-তে subnet ছড়িয়ে দেওয়া।

### AWS Console step-by-step (Subnet তৈরি)
1. **VPC Console** → **Subnets** → **Create subnet**।
2. **VPC ID** সিলেক্ট করুন।
3. Subnet name দিন (যেমন `public-subnet-1a`)।
4. **Availability Zone** বেছে নিন (যেমন `eu-south-1a`)।
5. **IPv4 CIDR block** দিন (যেমন `10.0.1.0/24`)।
6. **Create subnet** ক্লিক করুন।
7. Public করতে হলে: subnet সিলেক্ট → **Actions** → **Edit subnet settings** → **Enable auto-assign public IPv4** চালু করুন।

### AWS CLI উদাহরণ
```bash
# VPC তৈরি
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --region eu-south-1 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=aurev-prod-vpc}]'

# Public subnet তৈরি
aws ec2 create-subnet \
  --vpc-id vpc-0abc123 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone eu-south-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-1a}]'

# Private subnet তৈরি
aws ec2 create-subnet \
  --vpc-id vpc-0abc123 \
  --cidr-block 10.0.11.0/24 \
  --availability-zone eu-south-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-1a}]'

# Subnet-এ auto-assign public IP চালু করা
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0public1a \
  --map-public-ip-on-launch
```

### Real-world উদাহরণ
একটি production setup-এ সাধারণত প্রতি AZ-তে দুটি subnet থাকে: একটি public (load balancer-এর জন্য), একটি private (app/db-র জন্য)। ২টি AZ ব্যবহার করলে মোট ৪টি subnet — এটাই minimum HA pattern।

---

## 4. Route Tables

### সহজ ব্যাখ্যা
**Route Table** হলো একটি নিয়মের সেট যা বলে দেয়: "এই destination IP-র জন্য traffic কোথায় পাঠাব?" প্রতিটি subnet-এর সাথে একটি route table যুক্ত থাকে।

### কীভাবে কাজ করে
প্রতিটি route table-এ একটি **local route** থাকে (যেমন `10.0.0.0/16 → local`) যা VPC-র ভেতরের communication handle করে — এটা মুছে ফেলা যায় না। তারপর আপনি অতিরিক্ত route যোগ করেন।

| Destination | Target | অর্থ |
|-------------|--------|------|
| 10.0.0.0/16 | local | VPC-র ভেতরের traffic |
| 0.0.0.0/0 | igw-xxxx | বাকি সব → Internet Gateway (public subnet) |
| 0.0.0.0/0 | nat-xxxx | বাকি সব → NAT Gateway (private subnet) |

### AWS CLI উদাহরণ
```bash
# Route table তৈরি
aws ec2 create-route-table --vpc-id vpc-0abc123 \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]'

# Internet-এর route যোগ করা (public subnet-এর জন্য)
aws ec2 create-route \
  --route-table-id rtb-0public \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0abc

# Subnet-এর সাথে route table associate করা
aws ec2 associate-route-table \
  --route-table-id rtb-0public \
  --subnet-id subnet-0public1a
```

### Best Practice
প্রতিটি tier-এর জন্য আলাদা route table রাখুন (public-rt, private-rt)। একটি subnet একসাথে একটিমাত্র route table-এর সাথে associate থাকতে পারে।

---

## 5. Internet Gateway (IGW)

### সহজ ব্যাখ্যা
**Internet Gateway** হলো VPC আর ইন্টারনেটের মধ্যে দরজা। এটি দুটি কাজ করে:
1. VPC-র resource-কে ইন্টারনেটে route করতে দেয়।
2. Public IP থাকা instance-এর জন্য NAT সম্পাদন করে (private IP ↔ public IP)।

### গুরুত্বপূর্ণ পয়েন্ট
- প্রতি VPC-তে একটিমাত্র IGW attach করা যায়।
- IGW horizontally scaled, redundant, এবং highly available — আপনাকে কিছু manage করতে হয় না।
- ইন্টারনেট access-এর জন্য তিনটি জিনিস লাগে: (১) IGW attached, (২) route table-এ `0.0.0.0/0 → igw`, (৩) instance-এ public IP।

### AWS CLI উদাহরণ
```bash
# IGW তৈরি
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=aurev-igw}]'

# VPC-তে attach করা
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-0abc \
  --vpc-id vpc-0abc123
```

---

## 6. NAT Gateway vs NAT Instance

### সহজ ব্যাখ্যা
Private subnet-এর resource ইন্টারনেট থেকে reachable নয়, কিন্তু অনেক সময় তাদের **outbound** access দরকার হয় (যেমন OS update, package download, external API call)। **NAT (Network Address Translation)** এই outbound access দেয়, কিন্তু inbound connection ব্লক রাখে।

### NAT Gateway vs NAT Instance

| বৈশিষ্ট্য | NAT Gateway | NAT Instance |
|----------|-------------|--------------|
| ব্যবস্থাপনা | AWS managed | আপনি নিজে EC2 manage করবেন |
| Availability | AZ-তে HA (per-AZ) | আপনাকে নিজে HA বানাতে হবে |
| Bandwidth | up to 100 Gbps, auto-scale | instance type-নির্ভর |
| Maintenance | লাগে না | patching, monitoring আপনার দায়িত্ব |
| খরচ | বেশি (per-hour + per-GB) | কম (ছোট instance) |
| Security Group | লাগে না | লাগে |

### কোনটা কখন
- **Production:** NAT Gateway (সহজ, নির্ভরযোগ্য)।
- **খুব খরচ-সংবেদনশীল dev/test:** NAT Instance চলতে পারে।

### HA নিয়ম
প্রতিটি AZ-তে আলাদা NAT Gateway রাখুন এবং সেই AZ-র private subnet-এর route table-এ সেই AZ-র NAT-এ পাঠান। তাহলে এক AZ ডাউন হলেও অন্য AZ চলবে।

### AWS CLI উদাহরণ
```bash
# NAT Gateway-র জন্য Elastic IP লাগবে
aws ec2 allocate-address --domain vpc

# NAT Gateway তৈরি (public subnet-এ বসাতে হয়)
aws ec2 create-nat-gateway \
  --subnet-id subnet-0public1a \
  --allocation-id eipalloc-0abc \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=nat-1a}]'

# Private route table-এ NAT-এর route যোগ
aws ec2 create-route \
  --route-table-id rtb-0private \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-0abc
```

> **খরচ সতর্কতা:** NAT Gateway 24/7 চললে মাসে উল্লেখযোগ্য বিল আসে, এবং per-GB data processing চার্জ আছে। অপ্রয়োজনে চালু রাখবেন না।

---

## 7. Security Groups vs Network ACL

দুটোই firewall, কিন্তু কাজ করে ভিন্ন level-এ।

### Security Group (SG)
- কাজ করে **instance/ENI level**-এ।
- **Stateful:** outbound allow করলে তার return inbound automatic allow হয় (এবং উল্টোটাও)।
- শুধু **allow** rule (deny লেখা যায় না)।
- সব rule একসাথে evaluate হয়।

### Network ACL (NACL)
- কাজ করে **subnet level**-এ।
- **Stateless:** inbound আর outbound আলাদাভাবে define করতে হয় (return traffic-এর জন্য ephemeral ports খোলা রাখতে হয়)।
- **allow এবং deny** দুটোই লেখা যায়।
- Rule **নম্বর অনুযায়ী** evaluate হয় (ছোট থেকে বড়); প্রথম match জিতে যায়।

### তুলনা টেবিল

| বৈশিষ্ট্য | Security Group | Network ACL |
|----------|----------------|-------------|
| Level | Instance / ENI | Subnet |
| State | Stateful | Stateless |
| Rules | শুধু Allow | Allow + Deny |
| Evaluation | সব rule একসাথে | নম্বর অনুযায়ী, ক্রমানুসারে |
| Default | সব outbound allow, সব inbound deny | default NACL সব allow করে |

### Real-world ব্যবহার
- **Security Group:** আপনার primary firewall। "DB SG শুধু App SG থেকে port 5432 allow করবে" — এভাবে SG-কে source হিসেবে reference করা যায়, যা খুব শক্তিশালী।
- **NACL:** subnet-wide coarse control বা নির্দিষ্ট malicious IP block করতে। অধিকাংশ ক্ষেত্রে default NACL-ই যথেষ্ট।

### AWS CLI উদাহরণ
```bash
# Security Group তৈরি
aws ec2 create-security-group \
  --group-name app-sg --description "App tier SG" \
  --vpc-id vpc-0abc123

# App SG-তে শুধু ALB SG থেকে port 8000 allow
aws ec2 authorize-security-group-ingress \
  --group-id sg-0app \
  --protocol tcp --port 8000 \
  --source-group sg-0alb

# DB SG-তে শুধু App SG থেকে port 5432 (PostgreSQL) allow
aws ec2 authorize-security-group-ingress \
  --group-id sg-0db \
  --protocol tcp --port 5432 \
  --source-group sg-0app
```

---

## 8. VPC Peering

### সহজ ব্যাখ্যা
**VPC Peering** দুটি VPC-কে একে অপরের সাথে private IP দিয়ে যোগাযোগ করার সুযোগ দেয়, যেন তারা একই নেটওয়ার্কে আছে। Traffic AWS-এর private backbone দিয়ে যায়, ইন্টারনেটে যায় না।

### গুরুত্বপূর্ণ পয়েন্ট
- দুই VPC-র **CIDR overlap করা যাবে না**।
- Peering **non-transitive**: A↔B এবং B↔C থাকলেও A সরাসরি C-র সাথে কথা বলতে পারবে না।
- দুই দিকেই route table আপডেট করতে হয়।
- Cross-region এবং cross-account peering সম্ভব।

### AWS CLI উদাহরণ
```bash
# Peering request তৈরি
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-0aaa --peer-vpc-id vpc-0bbb

# Accepter side গ্রহণ করবে
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-0abc

# দুই VPC-তেই route যোগ করতে হবে
aws ec2 create-route --route-table-id rtb-aaa \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-0abc
```

> অনেক VPC জুড়ে scale করতে হলে peering-এর mesh জটিল হয়ে যায় — তখন **Transit Gateway** বেশি উপযুক্ত (hub-and-spoke model)।

---

## 9. VPC Endpoints

### সহজ ব্যাখ্যা
**VPC Endpoint** দিয়ে VPC থেকে AWS service-এ (যেমন S3, DynamoDB, Secrets Manager) যেতে পারবেন **ইন্টারনেট/NAT ছাড়াই**, private network দিয়ে।

### দুই ধরন

| ধরন | কাজ করে | কোন service |
|-----|---------|-------------|
| **Gateway Endpoint** | route table-এ entry দিয়ে | শুধু **S3** ও **DynamoDB** (ফ্রি) |
| **Interface Endpoint** | ENI + private IP দিয়ে (PrivateLink) | প্রায় সব service (per-hour + per-GB চার্জ) |

### কেন দরকার
- **Security:** traffic AWS network-এ থাকে, ইন্টারনেটে যায় না।
- **খরচ:** S3-তে অনেক traffic থাকলে Gateway Endpoint দিয়ে NAT Gateway-র data charge বাঁচে।
- **Compliance:** EU data residency-র মতো ক্ষেত্রে traffic public internet এড়ানো যায়।

### AWS CLI উদাহরণ
```bash
# S3 Gateway Endpoint (route table-এ যুক্ত হয়)
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0abc123 \
  --service-name com.amazonaws.eu-south-1.s3 \
  --route-table-ids rtb-0private \
  --vpc-endpoint-type Gateway

# Secrets Manager Interface Endpoint
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0abc123 \
  --service-name com.amazonaws.eu-south-1.secretsmanager \
  --vpc-endpoint-type Interface \
  --subnet-ids subnet-0private1a subnet-0private1b \
  --security-group-ids sg-0endpoint
```

### Real-world উদাহরণ
AUREV-এ AWS Secrets Manager + KMS থেকে secret টানা হয় private subnet-এ থাকা ECS task থেকে। Interface Endpoint ব্যবহার করলে এই call NAT Gateway-র মধ্য দিয়ে না গিয়ে সরাসরি private থাকে — নিরাপদ ও সস্তা।

---

## 10. Bastion Host

### সহজ ব্যাখ্যা
**Bastion Host** (jump box) হলো public subnet-এ থাকা একটি hardened EC2 instance, যার মাধ্যমে আপনি private subnet-এর resource-এ (যেমন app server, database) SSH/RDP করেন। Private resource সরাসরি ইন্টারনেটে exposed না করে শুধু এই একটি entry point দিয়ে access দেওয়া হয়।

### কীভাবে কাজ করে
```
আপনার ল্যাপটপ → (SSH) → Bastion (public subnet) → (SSH) → App server (private subnet)
```

### Security Best Practice
- Bastion-এর SG-তে শুধু আপনার office/VPN IP থেকে port 22 allow করুন।
- Private instance-এর SG-তে শুধু Bastion SG থেকে port 22 allow।
- SSH agent forwarding বা `ProxyJump` ব্যবহার করুন, private key bastion-এ রাখবেন না।

### আধুনিক বিকল্প: SSM Session Manager
আজকাল **AWS Systems Manager Session Manager** ব্যবহার করে bastion host ছাড়াই private instance-এ shell access নেওয়া যায় — কোনো open port লাগে না, সব IAM দিয়ে নিয়ন্ত্রিত ও logged। নতুন setup-এ এটাই recommended।

```bash
# SSM দিয়ে private instance-এ session (port খোলা ছাড়াই)
aws ssm start-session --target i-0privateinstance
```

---

## 11. 3-Tier Architecture নেটওয়ার্ক ডিজাইন

একটি ক্লাসিক production-grade design, যা প্রায় সব real app-এ ব্যবহৃত হয়।

### স্তর (Tiers)
1. **Web/Presentation tier** — Load Balancer (public subnet)
2. **Application tier** — backend servers / ECS / EC2 (private subnet)
3. **Data tier** — RDS/Aurora database (isolated private subnet)

### নেটওয়ার্ক লেআউট (২ AZ, HA)

```
VPC: 10.0.0.0/16  (Region: eu-south-1)

┌─────────────────────────────────────────────────────────────┐
│  AZ: eu-south-1a              │  AZ: eu-south-1b              │
├───────────────────────────────┼──────────────────────────────┤
│  Public:  10.0.1.0/24         │  Public:  10.0.2.0/24        │
│    └─ ALB, NAT GW-1a          │    └─ ALB, NAT GW-1b         │
│  App:     10.0.11.0/24        │  App:     10.0.12.0/24       │
│    └─ ECS / EC2 backend       │    └─ ECS / EC2 backend      │
│  DB:      10.0.21.0/24        │  DB:      10.0.22.0/24       │
│    └─ RDS primary             │    └─ RDS standby (Multi-AZ) │
└───────────────────────────────┴──────────────────────────────┘
                    │
              Internet Gateway
                    │
                Internet
```

### Traffic flow
1. User → Internet → IGW → **ALB** (public subnet)।
2. ALB → **App server** (private subnet, port 8000)।
3. App server → **RDS** (DB subnet, port 5432)।
4. App server-এর outbound (API call, update) → **NAT Gateway** → IGW → Internet।

### Security Group chain
| SG | Inbound allow |
|----|---------------|
| ALB SG | 0.0.0.0/0 → 443 |
| App SG | ALB SG → 8000 |
| DB SG | App SG → 5432 |

এই chain-এর সৌন্দর্য: DB কখনো ইন্টারনেট বা ALB থেকে সরাসরি reachable নয়, শুধু App tier থেকে।

### এই design-এ AUREV stack
- ALB → FastAPI (ECS Fargate, private) → PostgreSQL 17 + pgvector (RDS Multi-AZ, isolated)।
- Redis ElastiCache ও app tier-এর পাশে private subnet-এ।
- Secrets Manager Interface Endpoint দিয়ে secret টানা।

---

## 12. Best Practices

- **Multi-AZ ব্যবহার করুন** — সব production resource কমপক্ষে ২টি AZ-তে ছড়িয়ে দিন।
- **CIDR planning আগে করুন** — ভবিষ্যৎ growth ও peering মাথায় রেখে non-overlapping range বেছে নিন।
- **Least privilege SG** — port `0.0.0.0/0`-তে খুলবেন না যদি না সত্যিই দরকার; SG-কে source হিসেবে reference করুন IP-র বদলে।
- **Database আলাদা isolated subnet-এ** রাখুন, কোনো internet route ছাড়া।
- **VPC Flow Logs চালু করুন** — troubleshooting ও security audit-এর জন্য।
- **S3/DynamoDB-র জন্য Gateway Endpoint** ব্যবহার করুন (ফ্রি ও নিরাপদ)।
- **Tag সব resource** — Name, Environment, Owner দিয়ে।
- **Bastion-এর বদলে SSM Session Manager** ব্যবহার করুন যেখানে সম্ভব।
- **Infrastructure as Code** (Terraform/CloudFormation) দিয়ে VPC বানান, manual click নয়।

---

## 13. Common Mistakes

| ভুল | পরিণতি | সমাধান |
|-----|--------|--------|
| CIDR overlap করে VPC বানানো | পরে peering/VPN ব্যর্থ | আগে থেকে IP planning |
| Public subnet-এ DB রাখা | নিরাপত্তা ঝুঁকি | DB সর্বদা private/isolated subnet-এ |
| Route table-এ IGW route ভুলে যাওয়া | "internet কাজ করছে না" | public subnet-এ `0.0.0.0/0 → igw` নিশ্চিত করুন |
| একটিমাত্র AZ-তে সব resource | এক AZ ডাউন হলে পুরো app ডাউন | Multi-AZ |
| NACL stateless ভুলে যাওয়া | inbound allow আছে কিন্তু return ব্লক | ephemeral ports (1024-65535) outbound-এ খুলুন |
| NAT Gateway সব private subnet-এর জন্য একটি | NAT-র AZ ডাউন হলে সব private subnet বিচ্ছিন্ন | প্রতি AZ-তে NAT |
| SG-তে port `0.0.0.0/0` SSH | পুরো ইন্টারনেট থেকে SSH ঝুঁকি | শুধু নিজের IP / VPN range |
| Auto-assign public IP off রেখে public subnet-এ instance লঞ্চ | instance ইন্টারনেটে যেতে পারে না | subnet-এ map-public-ip চালু বা Elastic IP |
| অপ্রয়োজনে NAT Gateway চালু রাখা | বড় বিল | dev environment-এ বন্ধ রাখুন |

---

## 14. ইন্টারভিউ/এক্সাম টিপস

- **Subnet public না private তা ঠিক করে route table** — IGW route থাকলে public। মনে রাখুন।
- **Security Group = stateful, NACL = stateless** — সবচেয়ে common প্রশ্ন।
- **NACL-এ stateless** বলে return traffic-এর জন্য **ephemeral ports** খোলা রাখতে হয় (Linux 32768-60999, NLB/AWS 1024-65535)।
- **VPC Peering non-transitive** এবং **CIDR overlap চলবে না** — মনে রাখুন।
- **Gateway Endpoint শুধু S3 ও DynamoDB-র জন্য এবং ফ্রি**; বাকি সব **Interface Endpoint** (PrivateLink, paid)।
- প্রতি subnet-এ AWS **৫টি IP reserve** করে।
- IGW দিয়ে public IP-র instance ইন্টারনেটে যায়; private subnet-এর outbound-এ **NAT** লাগে।
- NAT Gateway public subnet-এ বসে এবং Elastic IP লাগে।
- প্রতি AZ-তে আলাদা NAT না দিলে single point of failure।
- "Private subnet-এ থাকা EC2 কীভাবে S3-তে যাবে NAT ছাড়া?" → **S3 Gateway Endpoint**।
- "Open port ছাড়া private instance-এ shell?" → **SSM Session Manager**।
- VPC একটি **region**-এর মধ্যে, subnet একটি **AZ**-এর মধ্যে।
- **Transit Gateway** — অনেক VPC-কে hub-and-spoke-এ যুক্ত করতে, peering mesh-এর scalable বিকল্প।

---

> পরবর্তী মডিউল: **05 - Databases** (RDS, Aurora, DynamoDB, ElastiCache)। নেটওয়ার্ক বোঝা শেষে database tier কীভাবে এই private subnet-এ বসে তা পরিষ্কার হবে।
