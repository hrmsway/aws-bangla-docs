# Scaling & Load Balancing — Zero to Advanced

এই অধ্যায়ে আমরা শিখব কীভাবে একটি অ্যাপ্লিকেশনকে **highly available** (সবসময় চালু) ও **scalable** (চাপ বাড়লে বড়, কমলে ছোট) বানানো যায়। এর মূল উপাদান: **Elastic Load Balancer**, **Auto Scaling Group**, **Route 53**, ও **CloudFront**।

---

## ১. High Availability (HA) ও Scalability — ধারণা

### সহজ ব্যাখ্যা

- **High Availability (HA):** একটা component fail করলেও system চালু থাকবে। অর্থাৎ "single point of failure" নেই। সাধারণত একাধিক **Availability Zone (AZ)**-এ resource ছড়িয়ে দিয়ে করা হয়।
- **Scalability:** চাহিদা (load) বাড়লে system নিজে বড় হতে পারে, কমলে ছোট হতে পারে।
  - **Vertical scaling (scale up):** একই server-কে আরও বড় (বেশি CPU/RAM) করা। সীমা আছে।
  - **Horizontal scaling (scale out):** আরও server যোগ করা। Cloud-এ এটাই পছন্দনীয় (প্রায় unlimited)।
- **Elasticity:** automatic scalability — চাহিদা অনুযায়ী নিজে নিজে বাড়া/কমা।

### কেন দরকার

- একটি server fail করলে সাইট ডাউন হওয়া যাবে না (HA)।
- Black Friday-তে হঠাৎ ১০ গুণ traffic এলে সাইট যেন crash না করে (scale out)।
- রাতে traffic কম হলে অপ্রয়োজনীয় server বন্ধ করে খরচ বাঁচানো (scale in)।

| ধারণা | লক্ষ্য | AWS টুল |
|-------|--------|---------|
| High Availability | downtime এড়ানো | Multi-AZ, ELB, ASG |
| Scalability | load সামলানো | Auto Scaling, ELB |
| Fault Tolerance | fail হলেও কাজ চলা | Multi-AZ + replication |

---

## ২. Elastic Load Balancer (ELB)

Load Balancer আসা traffic-কে একাধিক target (EC2 instance, container, IP)-এর মধ্যে ভাগ করে দেয়। ফলে কোনো একটি server-এর ওপর সব চাপ পড়ে না, এবং একটি fail করলে traffic বাকি গুলোতে যায়।

### ELB এর ধরন

| Type | Layer | কীসের জন্য | মূল বৈশিষ্ট্য |
|------|-------|------------|---------------|
| **ALB** (Application LB) | Layer 7 (HTTP/HTTPS) | web app, microservices, container | path/host-based routing, WebSocket, redirects, WAF |
| **NLB** (Network LB) | Layer 4 (TCP/UDP) | অতি high performance, low latency, static IP | লক্ষ লক্ষ request/sec, static/Elastic IP, TLS passthrough |
| **GLB** (Gateway LB) | Layer 3 | third-party appliance (firewall, IDS/IPS) | traffic appliance-এ পাঠায় inspection-এর জন্য |
| **CLB** (Classic LB) | Layer 4/7 (legacy) | পুরোনো deployments | নতুন কাজে ব্যবহার করো না |

### কোনটা কখন?

- **HTTP/HTTPS web app, path/host routing দরকার** → **ALB**।
- **TCP/UDP, super low latency, static IP দরকার, millions rps** → **NLB**।
- **Firewall/security appliance-এর সামনে** → **GLB**।
- Classic LB = পুরোনো, এড়িয়ে চলো।

### Target Groups

Target group হলো traffic যেই targets-এ যাবে তাদের একটি গ্রুপ (EC2 instances / IPs / Lambda / containers)। ELB একটি **listener** rule দিয়ে নির্দিষ্ট target group-এ traffic পাঠায়।

- একটি ALB একাধিক target group-এ route করতে পারে (যেমন `/api/*` → API group, `/img/*` → image group)।
- প্রতিটি target group-এর নিজস্ব **health check** থাকে।

### Health Checks

ELB নিয়মিত প্রতিটি target-এ "তুমি ঠিক আছ?" জিজ্ঞেস করে (যেমন `/health` endpoint-এ HTTP 200 চায়)।

- **Healthy** target-এই শুধু traffic যায়।
- **Unhealthy** হলে traffic বন্ধ; healthy হলে আবার চালু।
- প্যারামিটার: interval, timeout, healthy/unhealthy threshold, path।

### Console step-by-step: একটি ALB তৈরি

1. Console → **EC2 → Load Balancers → Create load balancer**।
2. **Application Load Balancer** নির্বাচন → নাম দাও।
3. Scheme = **Internet-facing**, IP type = IPv4।
4. **Network mapping**: VPC ও কমপক্ষে **দুটি AZ** নির্বাচন করো (HA-র জন্য)।
5. **Security group**: port 80/443 inbound allow।
6. **Listeners**: HTTP:80 (বা HTTPS:443 + ACM certificate)।
7. **Target group** তৈরি করো (instance type), health check path = `/health`।
8. Targets (instances) register করো → **Create**।

### AWS CLI উদাহরণ

```bash
# target group তৈরি
aws elbv2 create-target-group \
  --name web-tg \
  --protocol HTTP --port 80 \
  --vpc-id vpc-0abc123 \
  --health-check-path /health \
  --health-check-interval-seconds 15

# ALB তৈরি (দুই subnet = দুই AZ)
aws elbv2 create-load-balancer \
  --name web-alb \
  --subnets subnet-0aaa subnet-0bbb \
  --security-groups sg-0lb123 \
  --type application

# listener (HTTP:80 → target group)
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:...:loadbalancer/app/web-alb/xyz \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:...:targetgroup/web-tg/abc

# target register
aws elbv2 register-targets \
  --target-group-arn arn:aws:...:targetgroup/web-tg/abc \
  --targets Id=i-0instance1 Id=i-0instance2
```

---

## ৩. Auto Scaling Group (ASG)

ASG নিজে নিজে EC2 instance-এর সংখ্যা বাড়ায়-কমায়, যাতে সবসময় ঠিক পরিমাণ capacity থাকে।

### মূল উপাদান

- **Launch Template** (বা পুরোনো Launch Configuration): নতুন instance কেমন হবে তার "ব্লুপ্রিন্ট" — AMI, instance type, key pair, security group, user data, IAM role ইত্যাদি।
- **Desired / Min / Max capacity:**
  - **Min** = সর্বনিম্ন কয়টা instance সবসময় চলবে।
  - **Max** = সর্বোচ্চ কয়টা পর্যন্ত যেতে পারবে।
  - **Desired** = এখন কয়টা চলবে (scaling এর মধ্যে এটাই পরিবর্তিত হয়)।
- ASG-কে একাধিক AZ-তে ছড়িয়ে দাও → HA।
- ASG-কে target group-এর সাথে যুক্ত করলে নতুন instance স্বয়ংক্রিয়ভাবে ELB-তে register হয়।

### Scaling Policies

| Policy | কীভাবে কাজ করে |
|--------|----------------|
| **Target Tracking** | একটি metric-কে target-এ ধরে রাখে (যেমন avg CPU = 50%)। সবচেয়ে সহজ ও সাধারণ। |
| **Step Scaling** | metric কতটা বেশি/কম তার ওপর ভিত্তি করে ধাপে ধাপে যোগ/বিয়োগ |
| **Simple Scaling** | একটি alarm trigger হলে একটি fixed পরিবর্তন (পুরোনো) |
| **Scheduled Scaling** | নির্দিষ্ট সময়ে (যেমন প্রতিদিন সকাল ৯টায়) capacity বদলানো |
| **Predictive Scaling** | ML দিয়ে ভবিষ্যতের load অনুমান করে আগেভাগে scale |

### Console step-by-step: একটি ASG তৈরি

1. **EC2 → Launch Templates → Create launch template** (AMI, type, SG, key, user data দাও)।
2. **EC2 → Auto Scaling Groups → Create**।
3. Launch template নির্বাচন করো।
4. VPC ও **একাধিক subnet (AZ)** নির্বাচন করো।
5. **Load balancing**: বিদ্যমান target group attach করো।
6. **Group size**: Desired = 2, Min = 2, Max = 6।
7. **Scaling policy**: Target tracking → metric `Average CPU utilization`, target = `50`।
8. **Create**।

### AWS CLI উদাহরণ

```bash
# launch template তৈরি
aws ec2 create-launch-template \
  --launch-template-name web-lt \
  --version-description v1 \
  --launch-template-data '{"ImageId":"ami-0abc123","InstanceType":"t3.micro","SecurityGroupIds":["sg-0web"]}'

# ASG তৈরি (min 2, desired 2, max 6, target group সহ)
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-0aaa,subnet-0bbb" \
  --target-group-arns arn:aws:...:targetgroup/web-tg/abc

# target tracking scaling policy (CPU 50% ধরে রাখা)
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name cpu50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
```

---

## ৪. Amazon Route 53 (DNS)

Route 53 হলো AWS-এর managed **DNS** service। ডোমেইন নাম (যেমন `aurev.ai`) কে IP/endpoint-এ রূপান্তর করে। এছাড়া domain registration ও health check-ও করে।

### মূল ধারণা

- **Hosted zone**: একটি domain-এর সব DNS record এর container।
- **Records**: A, AAAA, CNAME, MX, TXT, এবং AWS-specific **Alias** record (ELB/CloudFront/S3-কে free-তে point করা যায়, root domain-এও কাজ করে যেখানে CNAME পারে না)।
- **TTL**: record কতক্ষণ cache হবে।

### Routing Policies

| Policy | কাজ | উদাহরণ |
|--------|-----|--------|
| **Simple** | একটি record, একাধিক value হলে random | একক resource |
| **Weighted** | শতাংশ অনুযায়ী traffic ভাগ | A/B testing, ধীরে নতুন version rollout (90/10) |
| **Latency-based** | user-এর কাছে কম latency-র region-এ পাঠায় | global app, দ্রুততম region |
| **Failover** | primary fail করলে secondary-তে যায় (active-passive) | DR সাইট |
| **Geolocation** | user-এর ভৌগোলিক অবস্থান অনুযায়ী | দেশভিত্তিক content/ভাষা, compliance |
| **Geoproximity** | অবস্থান + bias দিয়ে route | নির্দিষ্ট region-এ বেশি/কম টানা |
| **Multivalue answer** | একাধিক healthy IP return (basic load spreading) | health check সহ একাধিক record |

### Console step-by-step (alias record)

1. Console → **Route 53 → Hosted zones → তোমার domain**।
2. **Create record**।
3. Record name (যেমন `www`), Type = **A**।
4. **Alias** চালু করো → "Route traffic to" → Application Load Balancer → region ও ALB নির্বাচন করো।
5. Routing policy = Simple (বা প্রয়োজনমতো Weighted/Latency)। **Create records**।

### AWS CLI উদাহরণ (weighted record)

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456ABC \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "v2-canary",
        "Weight": 10,
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "dualstack.web-alb-123.ap-south-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'
```

---

## ৫. Amazon CloudFront (CDN)

CloudFront হলো AWS-এর **Content Delivery Network (CDN)** — বিশ্বজুড়ে **edge location**-এ content cache করে, যাতে user-এর কাছের জায়গা থেকে দ্রুত deliver হয়।

### মূল ধারণা

- **Origin**: যেখান থেকে আসল content আসে — S3 bucket, ALB, বা যেকোনো HTTP server।
- **Edge location**: বিশ্বজুড়ে ছড়ানো cache server। User কাছেরটা থেকে content পায় → কম latency।
- **Caching**: static content (ছবি, CSS, JS, video) edge-এ cache হয়; বারবার origin-এ যেতে হয় না → origin-এর load কমে, খরচ কমে।
- **Cache behavior / TTL**: কোন path কতক্ষণ cache হবে।
- **OAC (Origin Access Control)**: S3 origin-কে private রেখে শুধু CloudFront-কে access দেওয়া (পুরোনো OAI-এর জায়গায় এখন OAC)। সরাসরি S3 URL দিয়ে কেউ ফাইল পাবে না।
- **HTTPS, custom domain (ACM cert), WAF, geo-restriction** সাপোর্ট করে।

### কেন দরকার

- Global users-এর জন্য দ্রুত load।
- Origin server-এর ওপর চাপ কমানো (offload)।
- DDoS protection (AWS Shield) ও edge security।

### Console step-by-step (S3 origin + OAC)

1. Console → **CloudFront → Create distribution**।
2. **Origin domain**: তোমার S3 bucket নির্বাচন করো।
3. **Origin access**: "Origin access control settings (recommended)" → OAC তৈরি করো।
4. CloudFront দেওয়া bucket policy টা S3-তে যোগ করো (Console ইঙ্গিত দেয়)।
5. **Viewer protocol policy**: "Redirect HTTP to HTTPS"।
6. **Default cache behavior** ঠিক করো; চাইলে custom domain + ACM certificate দাও।
7. **Create distribution** (deploy হতে কয়েক মিনিট লাগে)।

### AWS CLI উদাহরণ (cache invalidation)

```bash
# নতুন content deploy করার পর পুরোনো cache মুছতে invalidation
aws cloudfront create-invalidation \
  --distribution-id E1ABCDEF2GHIJK \
  --paths "/index.html" "/css/*"
```

---

## ৬. একটি Scalable Web App Architecture (উদাহরণ)

নিচে একটি classic, highly available + scalable 3-tier architecture:

```
                       (User)
                          |
                     Route 53 (DNS)
                          |
                    CloudFront (CDN)
                  /                 \
         static (S3 + OAC)        dynamic
                                      |
                          Application Load Balancer
                          (Multi-AZ, Internet-facing)
                                      |
                  ----------------------------------------
                  |                                      |
            AZ-a: EC2 (ASG)                        AZ-b: EC2 (ASG)
                  |                                      |
                  ----------------------------------------
                                      |
                          RDS Multi-AZ (Primary + Standby)
                                      |
                              ElastiCache (cache)
```

### ব্যাখ্যা

- **Route 53** → ডোমেইন resolve করে CloudFront-এ পাঠায়।
- **CloudFront** → static content (S3 থেকে, OAC সহ) edge থেকে দ্রুত দেয়; dynamic request ALB-তে পাঠায়।
- **ALB** → দুই AZ-তে থাকা EC2 instances-এ traffic ভাগ করে; health check করে।
- **Auto Scaling Group** → CPU/load অনুযায়ী instance বাড়ায়-কমায়; multi-AZ → একটা AZ পড়লেও চলে।
- **RDS Multi-AZ** → database fail হলে standby-তে auto failover।
- **ElastiCache** → ঘন ঘন query cache করে DB-র চাপ কমায়।

এই pattern-এ কোনো single point of failure নেই, এবং চাপ অনুযায়ী automatic scale হয়।

---

## ৭. Best Practices

- ✅ ELB ও ASG সবসময় **কমপক্ষে দুই AZ**-এ ছড়াও (HA)।
- ✅ ASG-তে যথাযথ **min/max** দাও — min খুব কম দিলে spike-এ ধীর response; max খুব কম দিলে throttle।
- ✅ **Target tracking** policy দিয়ে শুরু করো (সবচেয়ে সহজ ও নির্ভরযোগ্য)।
- ✅ একটি হালকা, নির্ভরযোগ্য **`/health` endpoint** বানাও (DB-নির্ভর না করাই ভালো, না হলে DB hiccup-এ পুরো fleet unhealthy)।
- ✅ Launch Configuration নয়, **Launch Template** ব্যবহার করো (নতুন, বেশি feature)।
- ✅ ALB-তে **HTTPS (ACM cert)** ও HTTP→HTTPS redirect দাও।
- ✅ CloudFront-এ S3 origin **OAC দিয়ে private** রাখো (সরাসরি bucket exposed করো না)।
- ✅ Static asset-এ লম্বা TTL + versioned filename (যেমন `app.v2.js`) দাও; invalidation কমে।
- ✅ Predictive/Scheduled scaling ব্যবহার করো জানা traffic pattern-এ (যেমন সকালে peak)।
- ✅ Stateless application বানাও (session DB/ElastiCache-এ রাখো), যাতে যেকোনো instance যেকোনো request নিতে পারে।

---

## ৮. Common Mistakes (সাধারণ ভুল)

- ❌ সব instance **একই AZ**-তে রাখা — সেই AZ পড়লে পুরো app down।
- ❌ Health check path ভুল/ভারী দেওয়া → ভালো instance-ও unhealthy mark হয়ে terminate।
- ❌ ASG-র **max খুব কম** দেওয়া → high traffic-এ আর scale করতে পারে না।
- ❌ Stateful app (local-এ session রাখা) — instance বদলালে user logout হয়ে যায়; sticky session-এর ওপর অতিনির্ভরতা।
- ❌ NLB দরকার যেখানে ALB ব্যবহার (বা উল্টো) — Layer 4 vs Layer 7 ভুল বোঝা।
- ❌ **CNAME দিয়ে root domain** (`example.com`) point করার চেষ্টা — হয় না; **Alias** record লাগে।
- ❌ CloudFront-এ deploy-এর পর cache **invalidate না করা** → user পুরোনো content দেখে।
- ❌ S3 bucket public রেখে CloudFront ব্যবহার — OAC-এর পুরো নিরাপত্তা সুবিধা হারানো।
- ❌ Scale-in policy খুব আক্রমণাত্মক → instance ঘন ঘন terminate (flapping), connection drop।
- ❌ ELB-তে SSL termination করে backend-এ plain HTTP, কিন্তু security group ভুল — internal traffic exposed।

---

## ৯. ইন্টারভিউ / এক্সাম টিপস

- **HA vs Scalability vs Elasticity** — পার্থক্য পরিষ্কার রাখো। HA = downtime নেই; Scalability = বড়/ছোট হওয়ার ক্ষমতা; Elasticity = automatic।
- **Vertical (scale up) vs Horizontal (scale out)** — cloud-এ horizontal পছন্দনীয়।
- **ALB = Layer 7 (HTTP, path/host routing)**; **NLB = Layer 4 (TCP/UDP, static IP, ultra-fast)**; **GLB = appliance**; **CLB = legacy**।
- **Static IP দরকার? → NLB।** Path-based routing দরকার? → ALB।
- **Target group**-এ target register হয়, প্রতিটির health check থাকে।
- **ASG**: Launch Template + min/desired/max + scaling policy। Multi-AZ = HA।
- **Target Tracking** = সবচেয়ে সাধারণ scaling policy। **Scheduled** = জানা সময়; **Predictive** = ML।
- **Route 53 routing policies** মুখস্থ: Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multivalue। Keyword মেলাও (DR → Failover; দেশভিত্তিক → Geolocation; দ্রুততম region → Latency; canary/A-B → Weighted)।
- **Alias record** = root domain-এ ELB/CloudFront/S3 point করার AWS-only উপায় (free, CNAME নয়)।
- **CloudFront** = CDN, edge caching; **OAC** দিয়ে S3 private রাখো; static content offload করে origin বাঁচায়।
- Scenario keyword: "global low latency static content" → CloudFront; "auto add/remove servers" → ASG; "distribute traffic across instances" → ELB।

---

### এক নজরে সারাংশ

> **Route 53** ব্যবহারকারীকে সঠিক জায়গায় পাঠায় → **CloudFront** কাছের edge থেকে দ্রুত content দেয় → **ELB** traffic একাধিক AZ-র server-এ ভাগ করে → **Auto Scaling Group** চাপ অনুযায়ী server বাড়ায়-কমায়। সব মিলে: highly available + scalable + fault-tolerant।

আগের অধ্যায়: **Storage**। পরবর্তী ধাপে আমরা database ও networking গভীরে যাব।
