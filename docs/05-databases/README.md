# Module 05: AWS Databases (Zero to Advanced)

প্রতিটি application-এর হৃদয় হলো তার data। AWS-এ একাধিক database service আছে, প্রতিটি আলাদা কাজের জন্য optimized। এই মডিউলে আমরা শিখব কোন database কখন বেছে নিতে হয়, কীভাবে সেটআপ করতে হয়, এবং production-এ কীভাবে নিরাপদ ও নির্ভরযোগ্যভাবে চালাতে হয়।

---

## সূচিপত্র (Table of Contents)

1. [AWS Database ক্যাটাগরি](#1-aws-database-ক্যাটাগরি)
2. [Amazon RDS](#2-amazon-rds)
3. [Multi-AZ vs Read Replica](#3-multi-az-vs-read-replica)
4. [Backups ও Parameter Groups](#4-backups-ও-parameter-groups)
5. [Amazon Aurora](#5-amazon-aurora)
6. [Amazon DynamoDB](#6-amazon-dynamodb)
7. [Amazon ElastiCache](#7-amazon-elasticache)
8. [কোন কেসে কোন Database](#8-কোন-কেসে-কোন-database)
9. [Database Migration (DMS)](#9-database-migration-dms)
10. [Best Practices](#10-best-practices)
11. [Common Mistakes](#11-common-mistakes)
12. [ইন্টারভিউ/এক্সাম টিপস](#12-ইন্টারভিউএক্সাম-টিপস)

---

## 1. AWS Database ক্যাটাগরি

AWS-এর database গুলোকে কাজের ধরন অনুযায়ী ভাগ করা যায়:

| ক্যাটাগরি | উদাহরণ | ব্যবহার |
|-----------|--------|---------|
| **Relational (SQL)** | RDS, Aurora | structured data, transactions, joins |
| **Key-Value / NoSQL** | DynamoDB | high scale, low latency, flexible schema |
| **In-memory / Cache** | ElastiCache (Redis/Memcached) | super-fast caching, session, leaderboard |
| **Document** | DocumentDB | MongoDB-compatible document store |
| **Graph** | Neptune | relationship-heavy data (social, fraud) |
| **Wide-column** | Keyspaces | Cassandra-compatible |
| **Time-series** | Timestream | IoT, metrics |
| **Ledger** | QLDB | immutable, verifiable history |
| **Search/Vector** | OpenSearch, pgvector on RDS | full-text ও vector search |

### Managed কেন
এই সব service **managed** — AWS patching, backup, failover, hardware সামলায়। আপনি শুধু schema আর query নিয়ে ভাবেন। এতে operational বোঝা অনেক কমে।

> **AUREV নোট:** আমরা ব্যবহার করি **PostgreSQL 17 + pgvector** (RDS-এ relational + vector search একসাথে) এবং **Redis 7** (ElastiCache, Streams ও caching-এর জন্য)।

---

## 2. Amazon RDS

### সহজ ব্যাখ্যা
**RDS (Relational Database Service)** হলো managed relational database। আপনি engine বেছে নেন, AWS বাকি infrastructure (server, OS, patching, backup) সামলায়।

### Supported Engines
| Engine | বৈশিষ্ট্য |
|--------|----------|
| **PostgreSQL** | feature-rich, extension support (pgvector, PostGIS) |
| **MySQL** | জনপ্রিয়, ব্যাপক community |
| **MariaDB** | MySQL fork |
| **Oracle** | enterprise, license লাগে |
| **SQL Server** | Microsoft stack |
| **Aurora** | AWS-এর নিজস্ব cloud-native (MySQL/PostgreSQL compatible) |

### কেন RDS (নিজে EC2-তে DB চালানোর বদলে)
- Automated backups ও point-in-time recovery।
- One-click Multi-AZ failover।
- Automated patching ও minor version upgrade।
- Easy scaling (instance class বদলানো, storage autoscaling)।
- Monitoring (CloudWatch, Performance Insights)।

### AWS Console step-by-step (RDS তৈরি)
1. **RDS Console** → **Create database**।
2. **Standard create** বেছে নিন।
3. Engine: **PostgreSQL** (version 17)।
4. Template: **Production** (Multi-AZ default চালু করে)।
5. DB instance identifier, master username, password দিন (বা **Manage master credentials in Secrets Manager** বেছে নিন)।
6. Instance class: যেমন `db.r6g.large`।
7. Storage: **gp3** (SSD), autoscaling চালু রাখুন।
8. **Connectivity:** VPC ও **DB private subnet** বেছে নিন, **Public access = No**।
9. Security Group: শুধু App SG থেকে port 5432 allow।
10. **Create database**।

### AWS CLI উদাহরণ
```bash
# RDS PostgreSQL instance তৈরি (Multi-AZ, private)
aws rds create-db-instance \
  --db-instance-identifier aurev-prod-db \
  --db-instance-class db.r6g.large \
  --engine postgres \
  --engine-version 17.2 \
  --master-username aurevadmin \
  --manage-master-user-password \
  --allocated-storage 100 \
  --storage-type gp3 \
  --multi-az \
  --db-subnet-group-name aurev-db-subnet-group \
  --vpc-security-group-ids sg-0db \
  --no-publicly-accessible \
  --backup-retention-period 7 \
  --storage-encrypted \
  --region eu-south-1

# Connection endpoint দেখা
aws rds describe-db-instances \
  --db-instance-identifier aurev-prod-db \
  --query 'DBInstances[0].Endpoint.Address'
```

### Storage types
| Type | ব্যবহার |
|------|---------|
| gp3 | general purpose, predictable cost (default চয়েস) |
| io1/io2 | high IOPS, latency-sensitive |
| Magnetic | legacy, ব্যবহার করবেন না |

---

## 3. Multi-AZ vs Read Replica

এই দুটো প্রায়ই গুলিয়ে ফেলা হয় — কিন্তু এদের উদ্দেশ্য সম্পূর্ণ আলাদা।

### Multi-AZ (High Availability)
- একটি **standby** copy অন্য AZ-তে synchronous-ভাবে replicate হয়।
- Primary fail করলে AWS **automatic failover** করে standby-তে (DNS endpoint একই থাকে)।
- Standby-তে **read/write করা যায় না** — এটা শুধু disaster recovery-র জন্য।
- উদ্দেশ্য: **availability ও durability**।

### Read Replica (Scaling)
- একটি বা একাধিক **read-only** copy, asynchronous replication।
- Application-এর **read traffic** এদের দিকে পাঠিয়ে primary-র load কমানো যায়।
- Same region বা cross-region-এ হতে পারে।
- Manually এটিকে standalone DB হিসেবে promote করা যায়।
- উদ্দেশ্য: **read scalability** (এবং কিছুটা DR)।

### তুলনা টেবিল

| বৈশিষ্ট্য | Multi-AZ | Read Replica |
|----------|----------|--------------|
| উদ্দেশ্য | High Availability | Read scaling |
| Replication | Synchronous | Asynchronous |
| Failover | Automatic | Manual (promote) |
| Read traffic নেয়? | না | হ্যাঁ |
| Cross-region? | (Multi-AZ cluster বিশেষ ক্ষেত্রে) | হ্যাঁ |

> **মনে রাখুন:** এ দুটো একসাথেও ব্যবহার হয় — Multi-AZ primary + কয়েকটি Read Replica = HA এবং scale দুটোই।

### AWS CLI উদাহরণ
```bash
# Read Replica তৈরি
aws rds create-db-instance-read-replica \
  --db-instance-identifier aurev-prod-db-reader \
  --source-db-instance-identifier aurev-prod-db \
  --db-instance-class db.r6g.large
```

---

## 4. Backups ও Parameter Groups

### Automated Backups
- প্রতিদিন automated snapshot + transaction logs।
- **Point-in-Time Recovery (PITR):** retention window-এর যেকোনো সেকেন্ডে restore করা যায়।
- Retention: 0-35 দিন (0 মানে backup বন্ধ — production-এ কখনো নয়)।

### Manual Snapshots
- আপনি নিজে তৈরি করেন, delete না করা পর্যন্ত থাকে।
- Major change-এর আগে নেওয়া ভালো।

```bash
# Manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier aurev-prod-db \
  --db-snapshot-identifier aurev-pre-migration-snap

# Snapshot থেকে নতুন instance restore
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier aurev-restored \
  --db-snapshot-identifier aurev-pre-migration-snap
```

### Parameter Groups
- Database engine-এর configuration (যেমন `max_connections`, `shared_buffers`, `work_mem`) এর সেট।
- Default parameter group **edit করা যায় না** — নিজের custom group বানিয়ে instance-এ লাগান।
- কিছু parameter **dynamic** (instant apply), কিছু **static** (reboot লাগে)।

```bash
# Custom parameter group তৈরি
aws rds create-db-parameter-group \
  --db-parameter-group-name aurev-pg17 \
  --db-parameter-group-family postgres17 \
  --description "AUREV PostgreSQL 17 tuning"

# একটি parameter পরিবর্তন
aws rds modify-db-parameter-group \
  --db-parameter-group-name aurev-pg17 \
  --parameters "ParameterName=max_connections,ParameterValue=300,ApplyMethod=pending-reboot"
```

### Option Groups (সংক্ষেপে)
Option group দিয়ে engine-specific feature (যেমন Oracle-এর TDE, SQL Server-এর native backup) যোগ করা হয়। PostgreSQL/MySQL-এ extension সাধারণত SQL দিয়ে enable করা হয় (`CREATE EXTENSION vector;`)।

---

## 5. Amazon Aurora

### সহজ ব্যাখ্যা
**Aurora** হলো AWS-এর নিজস্ব cloud-native relational database, যা **MySQL** ও **PostgreSQL** compatible। সাধারণ RDS-এর চেয়ে দ্রুত ও বেশি resilient, কারণ এর storage layer আলাদাভাবে design করা।

### মূল বৈশিষ্ট্য
- Storage **৬ কপিতে, ৩ AZ জুড়ে** auto-replicate — অত্যন্ত durable।
- Storage **নিজে নিজে scale** হয় (10 GB → 128 TB পর্যন্ত)।
- **15টি পর্যন্ত read replica**, খুব কম replication lag।
- **Aurora Serverless v2:** load অনুযায়ী capacity auto-scale (variable workload-এ আদর্শ)।
- **Global Database:** cross-region, low-latency global read এবং DR।
- RDS-এর তুলনায় MySQL-এ ~5x, PostgreSQL-এ ~3x throughput (AWS দাবি)।

### Aurora vs RDS

| বৈশিষ্ট্য | RDS (standard) | Aurora |
|----------|----------------|--------|
| Storage | EBS-based, manual scale | auto-scale, 6-copy/3-AZ |
| Read replicas | up to 5/15 (engine-নির্ভর) | up to 15, কম lag |
| Failover | ~60-120s | দ্রুত (~30s বা কম) |
| Serverless | না | হ্যাঁ (v2) |
| খরচ | কম, predictable | বেশি, কিন্তু performance বেশি |

### কখন Aurora
- High performance ও high availability দরকার।
- Variable/unpredictable load (Serverless v2)।
- Global multi-region read দরকার।

### কখন standard RDS
- ছোট/মাঝারি, predictable workload।
- খরচ কমানো priority।
- বিশেষ engine (Oracle, SQL Server) দরকার।

```bash
# Aurora PostgreSQL cluster তৈরি
aws rds create-db-cluster \
  --db-cluster-identifier aurev-aurora \
  --engine aurora-postgresql \
  --engine-version 16.4 \
  --master-username aurevadmin \
  --manage-master-user-password \
  --vpc-security-group-ids sg-0db \
  --db-subnet-group-name aurev-db-subnet-group

# Cluster-এ writer instance যোগ
aws rds create-db-instance \
  --db-instance-identifier aurev-aurora-writer \
  --db-cluster-identifier aurev-aurora \
  --engine aurora-postgresql \
  --db-instance-class db.r6g.large
```

---

## 6. Amazon DynamoDB

### সহজ ব্যাখ্যা
**DynamoDB** হলো fully managed **NoSQL key-value ও document** database। এটি প্রায় unlimited scale-এ single-digit millisecond latency দেয়, কোনো server manage করতে হয় না।

### মূল ধারণা
- **Table** → **Items** (rows) → **Attributes** (columns)।
- Schema **flexible** — প্রতিটি item-এ ভিন্ন attribute থাকতে পারে (primary key বাদে)।

### Primary Key
| ধরন | গঠন | উদাহরণ |
|-----|-----|--------|
| **Partition key** (simple) | শুধু একটি key | `user_id` |
| **Composite** | Partition key + Sort key | `user_id` + `created_at` |

- **Partition key** ঠিক করে data কোন physical partition-এ যাবে। ভালো distribution-এর জন্য high-cardinality key দরকার।
- **Sort key** একই partition-এর item গুলোকে sorted রাখে, range query করতে দেয়।

### Capacity: RCU ও WCU
- **RCU (Read Capacity Unit):** 1 RCU = প্রতি সেকেন্ডে একটি strongly consistent read (4 KB পর্যন্ত), বা দুটি eventually consistent read।
- **WCU (Write Capacity Unit):** 1 WCU = প্রতি সেকেন্ডে একটি write (1 KB পর্যন্ত)।

### On-demand vs Provisioned
| Mode | বৈশিষ্ট্য | কখন |
|------|----------|-----|
| **On-demand** | auto-scale, pay-per-request | unpredictable / spiky traffic, নতুন app |
| **Provisioned** | আপনি RCU/WCU সেট করেন (auto-scaling সহ) | predictable, steady traffic, খরচ optimize |

### Secondary Indexes
| Index | বৈশিষ্ট্য |
|-------|----------|
| **GSI (Global Secondary Index)** | ভিন্ন partition + sort key, table-এর যেকোনো সময় তৈরি, নিজস্ব capacity, eventually consistent |
| **LSI (Local Secondary Index)** | একই partition key কিন্তু ভিন্ন sort key, **শুধু table তৈরির সময়** বানানো যায়, strongly consistent পারে |

> **মনে রাখুন:** LSI table তৈরির সময়ই বানাতে হয়, GSI যেকোনো সময়।

### AWS CLI উদাহরণ
```bash
# On-demand mode-এ table তৈরি (composite key)
aws dynamodb create-table \
  --table-name Bookings \
  --attribute-definitions \
      AttributeName=client_id,AttributeType=S \
      AttributeName=booking_date,AttributeType=S \
  --key-schema \
      AttributeName=client_id,KeyType=HASH \
      AttributeName=booking_date,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --region eu-south-1

# Item লেখা
aws dynamodb put-item \
  --table-name Bookings \
  --item '{"client_id":{"S":"c123"},"booking_date":{"S":"2026-07-01"},"hotel":{"S":"Aman Venice"}}'

# Query (partition key দিয়ে)
aws dynamodb query \
  --table-name Bookings \
  --key-condition-expression "client_id = :cid" \
  --expression-attribute-values '{":cid":{"S":"c123"}}'
```

### Real-world উদাহরণ
DynamoDB session store, shopping cart, IoT event, বা high-velocity event log-এর জন্য আদর্শ। কিন্তু complex join বা ad-hoc analytical query-র জন্য নয় — সেখানে relational ভালো।

---

## 7. Amazon ElastiCache

### সহজ ব্যাখ্যা
**ElastiCache** হলো managed in-memory cache (RAM-এ data রাখে), তাই access অত্যন্ত দ্রুত (microsecond-millisecond)। দুটি engine: **Redis** এবং **Memcached**।

### কেন দরকার
- Database-এর load কমানো (frequent query cache করা)।
- Session store।
- Leaderboard, rate limiting, pub/sub, queue।
- Read-heavy app-এ latency নাটকীয়ভাবে কমানো।

### Redis vs Memcached

| বৈশিষ্ট্য | Redis | Memcached |
|----------|-------|-----------|
| Data structures | rich (list, set, sorted set, hash, stream) | শুধু simple key-value |
| Persistence | হ্যাঁ (snapshot/AOF) | না |
| Replication / HA | হ্যাঁ (Multi-AZ, failover) | না (multi-threaded scale-out) |
| Pub/Sub, Streams | হ্যাঁ | না |
| Multi-threaded | (limited) | হ্যাঁ |
| কখন | বেশিরভাগ ক্ষেত্রে, advanced feature দরকার | শুধু simple, large cache, multi-thread |

> বেশিরভাগ আধুনিক app-এ **Redis**-ই বেছে নেওয়া হয়, কারণ এর feature বেশি এবং HA আছে।

### AWS CLI উদাহরণ
```bash
# Redis (cluster mode disabled) তৈরি
aws elasticache create-replication-group \
  --replication-group-id aurev-redis \
  --replication-group-description "AUREV Redis cache" \
  --engine redis \
  --engine-version 7.1 \
  --cache-node-type cache.r6g.large \
  --num-cache-clusters 2 \
  --automatic-failover-enabled \
  --multi-az-enabled \
  --cache-subnet-group-name aurev-cache-subnet \
  --security-group-ids sg-0cache \
  --at-rest-encryption-enabled \
  --transit-encryption-enabled
```

### Caching pattern: Cache-Aside (Lazy Loading)
```
1. App cache-এ খোঁজে।
2. পেলে (hit) → ফেরত দেয়।
3. না পেলে (miss) → DB থেকে আনে → cache-এ রাখে (TTL সহ) → ফেরত দেয়।
```
TTL (Time To Live) সেট করে stale data এড়ানো হয়।

### Real-world উদাহরণ
AUREV-এ Redis 7 Streams ব্যবহার হয় background work (ai-worker, task-worker) coordinate করতে, এবং hot data (যেমন repeated RAG lookup বা session) cache করতে।

---

## 8. কোন কেসে কোন Database

### সিদ্ধান্ত নেওয়ার গাইড

| প্রয়োজন | সুপারিশ |
|---------|---------|
| Structured data, transactions, joins, reporting | **RDS / Aurora (PostgreSQL/MySQL)** |
| High-performance, HA, serverless relational | **Aurora** |
| Massive scale, key-value, predictable low latency | **DynamoDB** |
| Flexible schema, document-style | **DynamoDB** বা DocumentDB |
| Caching, session, leaderboard, real-time | **ElastiCache (Redis)** |
| Full-text / vector search | **OpenSearch** বা **pgvector on RDS** |
| Relationship-heavy (social graph, fraud) | **Neptune** |
| Time-series / IoT metrics | **Timestream** |
| Immutable audit log | **QLDB** |

### সহজ থাম্ব রুল
- **Relational প্রশ্ন (join, transaction, schema fixed)?** → RDS/Aurora।
- **Scale ও latency সবচেয়ে গুরুত্বপূর্ণ, access pattern predictable?** → DynamoDB।
- **শুধু দ্রুত করতে চাই (cache)?** → ElastiCache।

### Real-world stack উদাহরণ (AUREV)
- **Primary store:** PostgreSQL 17 (RDS, relational + pgvector vector search) — tenant data, bookings, embeddings।
- **Cache + streams:** Redis 7 (ElastiCache)।
- এক জায়গায় relational + vector রাখা যায় বলে আলাদা vector DB-র operational overhead এড়ানো হয়।

---

## 9. Database Migration (DMS)

### সহজ ব্যাখ্যা
**AWS DMS (Database Migration Service)** দিয়ে একটি database থেকে আরেকটিতে data migrate করা যায় — minimal downtime-এ। Source চলতে থাকে migration চলাকালীন।

### দুই ধরনের migration
- **Homogeneous** — একই engine (MySQL → MySQL, Oracle → Oracle)। সহজ।
- **Heterogeneous** — ভিন্ন engine (Oracle → PostgreSQL)। এক্ষেত্রে **AWS SCT (Schema Conversion Tool)** দিয়ে আগে schema/code convert করতে হয়।

### কীভাবে কাজ করে
```
Source DB → DMS Replication Instance → Target DB
            (full load + ongoing CDC replication)
```
- **Full load:** existing data কপি।
- **CDC (Change Data Capture):** migration চলাকালীন source-এর নতুন পরিবর্তন target-এ ধরে রাখে — তাই near-zero downtime cutover সম্ভব।

### মূল উপাদান
| উপাদান | কাজ |
|--------|-----|
| Replication Instance | যে EC2 migration চালায় |
| Source/Target Endpoint | connection তথ্য |
| Migration Task | কী migrate হবে + mode (full/CDC) |

### সংক্ষিপ্ত CLI ধারণা
```bash
# Replication instance তৈরি
aws dms create-replication-instance \
  --replication-instance-identifier aurev-dms \
  --replication-instance-class dms.t3.medium \
  --allocated-storage 50
# এরপর endpoint ও task তৈরি করে migration চালানো হয়।
```

> **কখন DMS:** on-premise → AWS migration, engine পরিবর্তন, বা cross-account/region data move-এ। ছোট one-time dump-এর জন্য `pg_dump`/`mysqldump`-ই যথেষ্ট হতে পারে।

---

## 10. Best Practices

- **Database সর্বদা private/isolated subnet-এ**, `Publicly accessible = No`।
- **Encryption at rest (KMS) ও in transit (SSL/TLS)** চালু রাখুন — GDPR/compliance-এর জন্য আবশ্যক।
- **Multi-AZ চালু করুন** production-এ।
- **Automated backup retention** কমপক্ষে 7 দিন; major change-এর আগে manual snapshot।
- **Master password Secrets Manager-এ** রাখুন, code/env-এ হার্ডকোড নয়।
- **Least privilege SG** — DB শুধু App tier থেকে accessible।
- **Read traffic Read Replica-তে** offload করুন heavy read app-এ।
- **Performance Insights ও CloudWatch alarm** (CPU, connections, free storage, replica lag) সেট করুন।
- **DynamoDB-তে access pattern আগে design করুন**, তারপর key/index ঠিক করুন (relational-এর মতো পরে normalize নয়)।
- **Cache-এ TTL** দিন stale data এড়াতে।
- **Connection pooling** (যেমন RDS Proxy / PgBouncer) ব্যবহার করুন serverless/high-concurrency-তে।
- **Storage autoscaling** চালু রাখুন যেন disk full না হয়।

---

## 11. Common Mistakes

| ভুল | পরিণতি | সমাধান |
|-----|--------|--------|
| DB public access চালু রাখা | নিরাপত্তা ঝুঁকি, brute-force | `Publicly accessible = No`, private subnet |
| Multi-AZ আর Read Replica গুলিয়ে ফেলা | ভুল architecture choice | Multi-AZ=HA, Replica=scaling মনে রাখুন |
| Backup retention 0 | data loss-এ recovery নেই | কমপক্ষে 7 দিন |
| Encryption পরে চালু করতে চাওয়া | RDS-এ encryption শুধু creation-এ সেট হয় | শুরুতেই encrypted বানান |
| DynamoDB-তে low-cardinality partition key | hot partition, throttling | high-cardinality key বাছুন |
| LSI পরে যোগ করতে চাওয়া | সম্ভব নয় | LSI শুধু table তৈরির সময় |
| Provisioned mode-এ spiky traffic | throttling বা over-provision খরচ | spiky হলে On-demand |
| Cache-এ TTL না দেওয়া | stale data | যুক্তিসঙ্গত TTL |
| Master password env-এ hardcode | secret leak | Secrets Manager |
| Production-এ single-AZ | failover নেই, downtime | Multi-AZ |
| Heterogeneous migration-এ SCT না করা | schema/code অসামঞ্জস্য | আগে SCT দিয়ে convert |

---

## 12. ইন্টারভিউ/এক্সাম টিপস

- **Multi-AZ = High Availability (synchronous, auto failover, no read)।** **Read Replica = read scaling (asynchronous, manual promote)।** — সবচেয়ে common প্রশ্ন।
- **RDS encryption শুধু creation-এ চালু করা যায়**; পরে চাইলে snapshot নিয়ে encrypted copy থেকে restore করতে হয়।
- **Aurora storage = 6 কপি, 3 AZ জুড়ে**; auto-scale up to 128 TB।
- **Aurora Serverless v2** — variable workload-এ auto-scaling।
- **DynamoDB: LSI table তৈরির সময়ই** (sort key ভিন্ন, same partition key, strongly consistent পারে); **GSI যেকোনো সময়** (key ভিন্ন, নিজস্ব capacity, eventually consistent)।
- **1 RCU = 4 KB strongly consistent read/sec** (বা 2 eventually consistent); **1 WCU = 1 KB write/sec**।
- **On-demand vs Provisioned** — spiky/unpredictable হলে On-demand।
- **ElastiCache: Redis-এ persistence + HA + rich data structure; Memcached শুধু simple, multi-threaded, no persistence।**
- **DMS heterogeneous migration-এ SCT লাগে; CDC দিয়ে near-zero downtime।**
- Parameter group: **dynamic** parameter instant, **static** parameter reboot-এ apply।
- **RDS Proxy** — connection pooling, Lambda/serverless-এ DB connection storm এড়াতে।
- "Massive scale, single-digit ms, predictable access pattern" শুনলেই → **DynamoDB**।
- "Relational + need joins/transactions" → **RDS/Aurora**।
- "Reduce DB load / faster reads" → **ElastiCache**।

---

> আগের মডিউল: **04 - VPC Networking** (database কোন subnet-এ বসে তা সেখানে দেখানো হয়েছে)। এই দুই মডিউল একসাথে পড়লে production-grade secure data tier design স্পষ্ট হবে।
