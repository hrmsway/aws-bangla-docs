# AWS Storage (স্টোরেজ) — Zero to Advanced

এই অধ্যায়ে আমরা AWS-এর storage services গুলো বিস্তারিতভাবে শিখব। ডেটা সংরক্ষণ (store) করা যেকোনো অ্যাপ্লিকেশনের মূল ভিত্তি। AWS অনেক ধরনের storage option দেয় — কোনটা কখন ব্যবহার করতে হবে, সেটা বোঝাই এই অধ্যায়ের লক্ষ্য।

---

## ১. Storage এর তিন ধরন: Block, Object, File

AWS-এ (এবং সাধারণভাবে cloud computing-এ) storage মূলত তিন ধরনের হয়। প্রতিটির আলাদা use case আছে।

| ধরন | কী জিনিস | উদাহরণ (AWS) | সাধারণ ব্যবহার |
|------|----------|--------------|----------------|
| **Block Storage** | Raw blocks (যেমন হার্ড ডিস্কের মতো), OS এতে filesystem বানায় | **EBS**, Instance Store | EC2-এর boot volume, database |
| **Object Storage** | প্রতিটি ফাইল একটি "object" (data + metadata + unique ID) | **S3**, Glacier | ছবি, ভিডিও, backup, static website, big data |
| **File Storage** | Network shared filesystem (NFS/SMB), একাধিক সার্ভার একসাথে mount করে | **EFS**, **FSx** | shared content, CMS, ML training data |

### সহজ ব্যাখ্যা

- **Block** = একটা খালি হার্ড ডিস্ক। তুমি এতে যা খুশি format/filesystem বসাতে পারো। একটি instance-এ attach থাকে (সাধারণত)।
- **Object** = একটা বিশাল গুদাম যেখানে প্রতিটি জিনিসের একটা lebel (key) আছে। HTTP API দিয়ে access করো, mount করো না।
- **File** = অফিসের shared drive। অনেকজন একসাথে পড়তে-লিখতে পারে।

### কেন এত ভাগ?

- Database-এর জন্য দরকার fast, low-latency block storage।
- লক্ষ লক্ষ ছবি রাখার জন্য সস্তা ও infinitely scalable object storage (S3)।
- একাধিক সার্ভার থেকে একই data access করতে file storage (EFS)।

---

## ২. Amazon EBS (Elastic Block Store)

EBS হলো EC2 instance-এর জন্য network-attached block storage। একটা EBS volume একটা virtual hard drive — তুমি একটা instance-এ attach করো, format করো, আর data রাখো।

### মূল বৈশিষ্ট্য

- নির্দিষ্ট একটি **Availability Zone (AZ)**-এ থাকে। অন্য AZ-এর instance-এ সরাসরি attach করা যায় না।
- Instance terminate হলেও EBS volume বেঁচে থাকতে পারে (যদি "delete on termination" বন্ধ থাকে)।
- Auto-replicated হয় সেই AZ-এর ভেতরে (durability-এর জন্য)।

### EBS Volume Types

| Type | পূর্ণরূপ | কীসের জন্য | বৈশিষ্ট্য |
|------|----------|-------------|-----------|
| **gp3** | General Purpose SSD | সাধারণ workload, boot volume | Default পছন্দ। 3000 IOPS + 125 MB/s baseline (আলাদা করে বাড়ানো যায়, size থেকে আলাদা) |
| **gp2** | General Purpose SSD (পুরোনো) | পুরোনো deployments | IOPS volume size-এর সাথে বাঁধা (3 IOPS/GB) |
| **io2 / io2 Block Express** | Provisioned IOPS SSD | বড় database, mission-critical (high IOPS) | সর্বোচ্চ durability (99.999%), খুব high IOPS |
| **io1** | Provisioned IOPS SSD (পুরোনো) | high IOPS | io2-এর আগের version |
| **st1** | Throughput Optimized HDD | big data, log processing, streaming | sequential read/write-এ ভালো, sস্তা; boot volume হিসেবে চলবে না |
| **sc1** | Cold HDD | কম-access করা, archive-জাতীয় | সবচেয়ে সস্তা HDD; boot volume হিসেবে চলবে না |

> **মনে রাখো:** সাধারণ ক্ষেত্রে **gp3** বেছে নাও। gp2-এর চেয়ে gp3 সস্তা ও দ্রুত। SSD = gp/io (random I/O ভালো), HDD = st/sc (sequential I/O, সস্তা)।

### Snapshots (ব্যাকআপ)

Snapshot হলো EBS volume-এর একটি point-in-time backup, যা **S3**-এ সংরক্ষিত হয় (region-wide, AZ-নির্ভর নয়)।

- Snapshot **incremental** — শুধু পরিবর্তিত block গুলো save হয়, তাই খরচ কম।
- Snapshot থেকে নতুন volume বানানো যায় (এমনকি অন্য AZ-তে → এটাই AZ migration-এর উপায়)।
- Snapshot অন্য region-এ copy করে DR (disaster recovery) করা যায়।
- **Data Lifecycle Manager (DLM)** দিয়ে automated snapshot schedule করা যায়।

### Encryption

- EBS volume **at-rest encryption** সমর্থন করে, **AWS KMS** key দিয়ে।
- Encryption on করলে: data at rest, snapshots, এবং instance ও volume-এর মধ্যে data in transit সবই encrypted।
- Encrypted volume থেকে নেওয়া snapshot-ও encrypted।
- Account-এ **EBS encryption by default** চালু করে রাখা best practice।

### Console step-by-step: একটি EBS volume তৈরি ও attach

1. AWS Console → **EC2** → বাঁ পাশে **Elastic Block Store → Volumes**।
2. **Create volume** ক্লিক করো।
3. Volume type = **gp3**, Size = যেমন `20` GiB, Availability Zone = তোমার instance যেই AZ-তে আছে সেটাই দাও।
4. **Encryption** → "Encrypt this volume" টিক দাও, KMS key নির্বাচন করো।
5. **Create volume**।
6. নতুন volume select করো → **Actions → Attach volume** → instance নির্বাচন করো → device name (যেমন `/dev/sdf`)।
7. Instance-এ SSH করে format ও mount করো (নিচে CLI অংশ দেখো)।

### AWS CLI উদাহরণ

```bash
# একটি gp3 volume তৈরি (এনক্রিপ্টেড)
aws ec2 create-volume \
  --availability-zone ap-south-1a \
  --size 20 \
  --volume-type gp3 \
  --iops 3000 \
  --throughput 125 \
  --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=data-vol}]'

# volume একটি instance-এ attach করা
aws ec2 attach-volume \
  --volume-id vol-0abc123 \
  --instance-id i-0def456 \
  --device /dev/sdf

# snapshot তৈরি
aws ec2 create-snapshot \
  --volume-id vol-0abc123 \
  --description "daily backup data-vol"

# snapshot অন্য region-এ copy (DR)
aws ec2 copy-snapshot \
  --source-region ap-south-1 \
  --source-snapshot-id snap-0xyz789 \
  --destination-region ap-southeast-1
```

```bash
# instance-এর ভেতরে: format ও mount (Linux)
sudo mkfs -t xfs /dev/xvdf          # নতুন volume format
sudo mkdir /data
sudo mount /dev/xvdf /data
# reboot-এও mount রাখতে /etc/fstab-এ এন্ট্রি যোগ করো (UUID দিয়ে)
echo '/dev/xvdf /data xfs defaults,nofail 0 2' | sudo tee -a /etc/fstab
```

---

## ৩. Instance Store (Ephemeral Storage)

Instance store হলো EC2 host machine-এর সাথে শারীরিকভাবে যুক্ত (physically attached) local disk।

### সহজ ব্যাখ্যা

- খুব **দ্রুত** (host-এর সাথেই থাকে, network নয়)।
- কিন্তু **ephemeral** — instance stop/terminate হলে বা hardware fail করলে **data মুছে যায়**।
- দাম instance price-এর সাথেই ধরা থাকে।

### কখন ব্যবহার

- Temporary data, cache, scratch space, buffer।
- যেই data হারালে কোনো সমস্যা নেই (replicate করা ডেটা, যেমন একটি distributed cache-এর node)।

> **Common mistake:** গুরুত্বপূর্ণ data instance store-এ রাখা। Reboot-এ টিকে যায়, কিন্তু stop/terminate-এ চিরতরে যায়। গুরুত্বপূর্ণ কিছু = EBS বা S3।

---

## ৪. Amazon EFS (Elastic File System)

EFS হলো একটি fully-managed **NFS** (Network File System) — Linux-এর জন্য shared file storage। একাধিক EC2 instance (এমনকি একাধিক AZ থেকে) একসাথে এটি mount করে একই ফাইল পড়তে-লিখতে পারে।

### মূল বৈশিষ্ট্য

- **Multi-AZ**, automatically scaling — আগে থেকে size ঠিক করতে হয় না, যত data ততই বাড়ে।
- শুধু যত GB ব্যবহার করো ততটুকুর জন্য pay।
- Storage classes: **Standard** ও **Infrequent Access (IA)** + **Archive** (lifecycle দিয়ে কম-access ফাইল সস্তা tier-এ যায়)।
- **শুধু Linux** (NFS)। Windows-এর জন্য FSx।

### কেন দরকার

একাধিক web server যদি একই uploaded files বা shared config পড়তে চায়, তাহলে EBS দিয়ে হবে না (EBS সাধারণত এক instance-এ)। EFS দিলে সবাই একই filesystem দেখে।

### Console step-by-step

1. Console → **EFS** → **Create file system**।
2. Name দাও, VPC নির্বাচন করো।
3. (Advanced) প্রতিটি AZ-তে **mount target** ও security group ঠিক করো (NFS port `2049` allow থাকতে হবে)।
4. Performance/throughput mode default রাখো। **Encryption at rest** চালু রাখো।
5. **Create**।

### AWS CLI / mount উদাহরণ

```bash
# file system তৈরি (encrypted)
aws efs create-file-system \
  --encrypted \
  --performance-mode generalPurpose \
  --tags Key=Name,Value=shared-fs

# instance-এ mount (amazon-efs-utils দরকার)
sudo yum install -y amazon-efs-utils
sudo mkdir /mnt/efs
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs

# fstab-এ (boot-এ auto mount)
echo 'fs-0123456789abcdef0:/ /mnt/efs efs _netdev,tls 0 0' | sudo tee -a /etc/fstab
```

---

## ৫. Amazon FSx (সংক্ষেপে)

FSx হলো managed **third-party file systems**। বিশেষ ক্ষেত্রের জন্য।

| FSx ধরন | কীসের জন্য |
|----------|------------|
| **FSx for Windows File Server** | Windows-ভিত্তিক apps, SMB protocol, Active Directory integration |
| **FSx for Lustre** | High Performance Computing (HPC), ML training, big data — খুব fast |
| **FSx for NetApp ONTAP** | Enterprise NetApp feature (snapshots, dedup, multi-protocol) |
| **FSx for OpenZFS** | ZFS-based workload migration |

> পরীক্ষায় মনে রাখো: **Windows shared drive → FSx for Windows**; **HPC/ML super-fast → FSx for Lustre**; **Linux shared NFS → EFS**।

---

## ৬. Amazon S3 ও Glacier Retrieval Tiers

S3 object storage বিস্তারিত আলাদা অধ্যায়ে; এখানে আমরা **archival (Glacier)** ও **retrieval** অংশে ফোকাস করি, কারণ এটি storage decision-এ গুরুত্বপূর্ণ।

### S3 Storage Classes (সংক্ষিপ্ত)

| Class | Access pattern | খরচ |
|-------|----------------|-----|
| S3 Standard | ঘন ঘন access | বেশি storage cost, কম access cost |
| S3 Intelligent-Tiering | অজানা/পরিবর্তনশীল pattern | AWS নিজেই tier সরায় |
| S3 Standard-IA | কম access, কিন্তু দ্রুত দরকার | কম storage, retrieval fee আছে |
| S3 One Zone-IA | কম access, একটি AZ-তেই (কম durable) | আরও সস্তা |
| **S3 Glacier Instant Retrieval** | archive কিন্তু মাঝে মাঝে instant দরকার | সস্তা storage, ms-এ access |
| **S3 Glacier Flexible Retrieval** | archive, কিছুক্ষণ অপেক্ষা চলবে | আরও সস্তা |
| **S3 Glacier Deep Archive** | দীর্ঘমেয়াদী archive, কদাচিৎ access | সবচেয়ে সস্তা |

### Glacier Retrieval Tiers (কত দ্রুত ফাইল ফেরত পাবে)

**S3 Glacier Flexible Retrieval:**
| Tier | সময় | খরচ |
|------|------|-----|
| Expedited | 1–5 মিনিট | বেশি |
| Standard | 3–5 ঘণ্টা | মাঝারি |
| Bulk | 5–12 ঘণ্টা | সবচেয়ে সস্তা |

**S3 Glacier Deep Archive:**
| Tier | সময় |
|------|------|
| Standard | 12 ঘণ্টা পর্যন্ত |
| Bulk | 48 ঘণ্টা পর্যন্ত |

> **মূল ধারণা:** যত দ্রুত ফেরত চাইবে, তত বেশি খরচ। আর Glacier-এ storage সস্তা কিন্তু retrieval-এ সময়/টাকা লাগে — তাই শুধু archival data-র জন্য।

### AWS CLI উদাহরণ (lifecycle ও restore)

```bash
# একটি object Glacier থেকে restore করা (Flexible Retrieval, Standard tier, 7 দিন available)
aws s3api restore-object \
  --bucket my-archive-bucket \
  --key data/2024-report.zip \
  --restore-request Days=7,GlacierJobParameters={Tier=Standard}

# lifecycle rule: 30 দিন পর Standard-IA, 90 দিন পর Glacier, 365 দিন পর মুছে ফেলা
# (lifecycle.json ফাইল বানিয়ে নিচের কমান্ড দাও)
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-bucket \
  --lifecycle-configuration file://lifecycle.json
```

---

## ৭. AWS Backup

AWS Backup একটি **centralized backup service** — একাধিক service-এর backup এক জায়গা থেকে policy দিয়ে manage করা যায়।

### সহজ ব্যাখ্যা

আলাদা আলাদা করে EBS snapshot, RDS snapshot, EFS backup ইত্যাদি না করে — একটা **backup plan** বানাও, যা schedule + retention + এমনকি cross-region copy সব handle করে।

### কী কী cover করে

EBS, EC2, RDS, DynamoDB, EFS, FSx, Storage Gateway, S3, Aurora ইত্যাদি।

### মূল ধারণা

- **Backup plan:** কখন backup নেবে (schedule), কতদিন রাখবে (retention)।
- **Backup vault:** যেখানে backup গুলো জমা থাকে (encrypted, KMS দিয়ে)।
- **Vault Lock:** WORM (Write Once Read Many) — backup মুছে ফেলা/বদলানো ঠেকায়, compliance-এর জন্য।

### CLI উদাহরণ

```bash
# একটি backup vault তৈরি
aws backup create-backup-vault --backup-vault-name prod-vault

# একটি resource এর on-demand backup শুরু
aws backup start-backup-job \
  --backup-vault-name prod-vault \
  --resource-arn arn:aws:ec2:ap-south-1:111122223333:volume/vol-0abc123 \
  --iam-role-arn arn:aws:iam::111122223333:role/AWSBackupDefaultServiceRole
```

---

## ৮. AWS Storage Gateway (সংক্ষেপে)

Storage Gateway হলো **hybrid cloud storage** — on-premises (নিজের ডেটা সেন্টার) থেকে AWS storage ব্যবহার করার সেতু।

| ধরন | কাজ |
|------|-----|
| **S3 File Gateway** | on-prem থেকে NFS/SMB হিসেবে ফাইল রাখো, পেছনে S3-তে যায় |
| **Volume Gateway** | on-prem iSCSI block volume, S3-তে backup |
| **Tape Gateway (VTL)** | পুরোনো tape backup software-কে cloud-এ migrate (virtual tape) |

> পরীক্ষার keyword: "on-premises + AWS cloud storage bridge" = **Storage Gateway**।

---

## ৯. কোন কেসে কোন Storage? (Decision Guide)

| পরিস্থিতি | সঠিক পছন্দ |
|-----------|------------|
| EC2-র boot disk / database disk | **EBS gp3** (বা high IOPS হলে io2) |
| খুব দ্রুত temporary/scratch data | **Instance Store** |
| একাধিক Linux server একই ফাইল share করবে | **EFS** |
| Windows app shared drive / Active Directory | **FSx for Windows** |
| HPC, ML training, super fast | **FSx for Lustre** |
| ছবি/ভিডিও/static site/বিশাল object | **S3** |
| দীর্ঘমেয়াদী, কদাচিৎ access (archive) | **S3 Glacier / Deep Archive** |
| সব service-এর centralized backup | **AWS Backup** |
| on-premises ↔ AWS hybrid storage | **Storage Gateway** |
| অজানা/পরিবর্তনশীল access pattern, খরচ optimize | **S3 Intelligent-Tiering** |

---

## ১০. Real-world উদাহরণ

ধরা যাক একটি ছবি-শেয়ারিং অ্যাপ (যেমন EliteHaven-এর property photos):

- **Original ছবি upload** → **S3 Standard** (durable, scalable, public/private control)।
- **6 মাস পর কম-access ছবি** → lifecycle দিয়ে **S3 Standard-IA → Glacier**।
- **Web server fleet-এর shared theme/config** → **EFS** (সব server একই দেখে)।
- **Database server** → **EBS io2** volume (high IOPS দরকার), সাথে **automated snapshots**।
- **প্রতিদিনের সব backup** → **AWS Backup** plan, cross-region copy সহ DR-এর জন্য।
- **পুরোনো on-prem NAS migrate** → **S3 File Gateway**।

---

## ১১. Best Practices

- ✅ Default-এ **gp3** ব্যবহার করো (gp2-এর চেয়ে সস্তা ও fast)।
- ✅ Account-wide **EBS encryption by default** চালু রাখো।
- ✅ গুরুত্বপূর্ণ data সবসময় **automated snapshot / AWS Backup** দিয়ে backup নাও।
- ✅ DR-এর জন্য snapshot/backup **cross-region copy** করো।
- ✅ S3-তে **lifecycle policy** দিয়ে পুরোনো data সস্তা tier-এ সরাও।
- ✅ Backup vault-এ **Vault Lock** (compliance) ও KMS encryption ব্যবহার করো।
- ✅ EFS/FSx-এ **encryption at rest + in transit** চালু রাখো।
- ✅ Volume ও snapshot গুলোতে **tag** দাও (cost tracking ও automation-এর জন্য)।

---

## ১২. Common Mistakes (সাধারণ ভুল)

- ❌ **Instance store-এ গুরুত্বপূর্ণ data রাখা** — terminate-এ মুছে যায়।
- ❌ ভাবা যে EBS volume অন্য AZ-তে সরাসরি attach হবে — হয় না; snapshot লাগে।
- ❌ Snapshot **full backup** ভাবা — আসলে incremental; একটি delete করলে others কাজ করে (AWS chain manage করে), কিন্তু retention policy ঠিকমতো না দিলে অপ্রয়োজনীয় খরচ হয়।
- ❌ EFS security group-এ NFS port `2049` allow না করে mount fail।
- ❌ Glacier থেকে object সরাসরি `aws s3 cp` করার চেষ্টা — আগে **restore** করতে হয়।
- ❌ Boot volume হিসেবে **st1/sc1 (HDD)** দেওয়ার চেষ্টা — boot-এর জন্য SSD (gp/io) লাগে।
- ❌ Encryption পরে চালু করার চেষ্টা — existing unencrypted volume সরাসরি encrypt হয় না; encrypted snapshot → নতুন encrypted volume বানাতে হয়।
- ❌ S3-কে filesystem-এর মতো mount করে database চালানোর চেষ্টা — object storage এর জন্য নয়।

---

## ১৩. ইন্টারভিউ / এক্সাম টিপস

- **Block vs Object vs File** — তিনটার পার্থক্য আর AWS service মনে রাখো (EBS / S3 / EFS-FSx)।
- **gp3 = default**; **io2 = highest IOPS/durability**; **st1 = throughput HDD**; **sc1 = cold HDD (সবচেয়ে সস্তা)**।
- **EBS = এক AZ**; **EFS = multi-AZ**; **Instance Store = ephemeral**।
- Snapshot **S3-তে store হয়, incremental, region-level**; অন্য AZ-তে volume বানাতে snapshot লাগে।
- **EFS = Linux/NFS**, **FSx for Windows = Windows/SMB**, **FSx for Lustre = HPC/ML**।
- **Glacier tiers**: Expedited (মিনিট) > Standard (ঘণ্টা) > Bulk (সবচেয়ে সস্তা/ধীর)। Deep Archive সবচেয়ে সস্তা ও ধীর।
- **AWS Backup** = centralized, multi-service backup + Vault Lock (WORM)।
- **Storage Gateway** = hybrid (on-prem ↔ cloud)। File/Volume/Tape gateway।
- Scenario keyword মনে রাখো: "shared across instances" → EFS; "lowest cost archive" → Glacier Deep Archive; "high IOPS database" → io2; "on-premises bridge" → Storage Gateway।

---

### এক নজরে সারাংশ

> **EBS** = এক instance-এর হার্ড ডিস্ক (block, এক AZ)। **EFS/FSx** = shared filesystem। **S3** = বিশাল object গুদাম। **Instance Store** = fast কিন্তু ephemeral। **Glacier** = সস্তা archive। **AWS Backup** = সব এক জায়গায় backup। **Storage Gateway** = hybrid সেতু।

পরবর্তী অধ্যায়: **Scaling & Load Balancing** — কীভাবে app-কে highly available ও scalable বানাবে।
