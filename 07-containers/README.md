# ০৭ — Containers (Docker, ECR, ECS, Fargate, EKS)

এই অধ্যায়ে আমরা শিখব কীভাবে AWS-এ **container** দিয়ে অ্যাপ চালানো হয়। Docker সংক্ষেপে, তারপর ECR (image registry), ECS (orchestration), Fargate vs EC2, EKS (Kubernetes), কখন কোনটা ব্যবহার করবেন, একটি পূর্ণ deploy উদাহরণ, best practices, common mistakes ও ইন্টারভিউ টিপস।

---

## ১. Container ও Docker সংক্ষেপে

### Container কী?
**Container** হলো আপনার অ্যাপ + তার সব dependency (library, runtime, config) একসাথে প্যাকেজ করা একটি হালকা, পোর্টেবল ইউনিট। "আমার মেশিনে চলে কিন্তু server-এ চলে না" — এই সমস্যা container সমাধান করে, কারণ container সব জায়গায় একইভাবে চলে।

### Container vs VM
| বিষয় | Virtual Machine (VM) | Container |
|------|----------------------|-----------|
| OS | প্রতিটির আলাদা পুরো OS | host OS kernel শেয়ার করে |
| Size | GB (ভারী) | MB (হালকা) |
| Start time | মিনিট | সেকেন্ড |
| Isolation | শক্তিশালী | process-level |
| Density | কম | অনেক বেশি |

### Docker
**Docker** হলো container বানানো ও চালানোর সবচেয়ে জনপ্রিয় টুল। মূল ধারণা:
- **Dockerfile** — image বানানোর recipe।
- **Image** — অপরিবর্তনীয় (immutable) টেমপ্লেট, যা থেকে container চলে।
- **Container** — image-এর চলমান instance।
- **Registry** — image রাখার জায়গা (Docker Hub, AWS ECR)।

```dockerfile
# একটি সাধারণ Dockerfile (Python web app)
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

```bash
docker build -t myapp:1.0 .     # image বানানো
docker run -p 8000:8000 myapp:1.0   # container চালানো
docker ps                        # চলমান container দেখা
```

### কেন container দরকার?
- **Consistency** — dev, test, prod সব জায়গায় একই behavior।
- **Portability** — যেকোনো cloud/মেশিনে চলে।
- **Efficiency** — VM-এর চেয়ে হালকা, দ্রুত, বেশি density।
- **Microservices** — প্রতিটি সার্ভিস আলাদা container-এ স্বাধীনভাবে deploy/scale।

---

## ২. ECR (Elastic Container Registry)

ECR হলো AWS-এর private **Docker image registry** — আপনার container image নিরাপদে রাখার জায়গা (Docker Hub-এর AWS সংস্করণ, IAM দিয়ে সুরক্ষিত)।

### কেন দরকার?
- ECS/EKS image টানে (pull) ECR থেকে।
- Private, IAM-controlled, AWS-এর ভেতরে দ্রুত pull (low latency)।
- Image scanning (vulnerability), lifecycle policy (পুরোনো image মুছে ফেলা)।

### Console step-by-step
1. Console → **ECR** → **Create repository**।
2. Visibility = **Private**, নাম দিন (যেমন `myapp`)।
3. **Create**। তারপর repo খুলে **View push commands** দেখুন — সব কমান্ড দেওয়া থাকে।

### AWS CLI: image push/pull

```bash
ACCOUNT=111122223333
REGION=ap-south-1
REPO=myapp

# ১) Repository বানানো
aws ecr create-repository --repository-name $REPO --region $REGION

# ২) Docker-কে ECR-এ login করানো
aws ecr get-login-password --region $REGION \
  | docker login --username AWS \
    --password-stdin $ACCOUNT.dkr.ecr.$REGION.amazonaws.com

# ৩) Local image-কে ECR tag দেওয়া
docker tag myapp:1.0 $ACCOUNT.dkr.ecr.$REGION.amazonaws.com/$REPO:1.0

# ৪) Push করা
docker push $ACCOUNT.dkr.ecr.$REGION.amazonaws.com/$REPO:1.0

# ৫) Pull করা
docker pull $ACCOUNT.dkr.ecr.$REGION.amazonaws.com/$REPO:1.0
```

---

## ৩. ECS (Elastic Container Service)

ECS হলো AWS-এর নিজস্ব **container orchestration** সার্ভিস — অনেক container deploy, scale, manage ও restart করে। Kubernetes-এর চেয়ে সহজ, AWS-এর সাথে গভীরভাবে integrated।

### ECS-এর মূল উপাদান

| উপাদান | ব্যাখ্যা |
|--------|----------|
| **Task Definition** | blueprint: কোন image, কত CPU/memory, port, env var, log config। (অনেকটা recipe) |
| **Task** | task definition থেকে চলমান একটি/একাধিক container-এর instance |
| **Service** | নির্দিষ্ট সংখ্যক task সবসময় চালু রাখে, fail হলে restart, load balancer-এর সাথে যুক্ত, scaling করে |
| **Cluster** | task/service চালানোর logical গ্রুপ (Fargate বা EC2 capacity) |

### Task Definition (JSON উদাহরণ)

```json
{
  "family": "myapp-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "myapp",
      "image": "111122223333.dkr.ecr.ap-south-1.amazonaws.com/myapp:1.0",
      "essential": true,
      "portMappings": [{ "containerPort": 8000, "protocol": "tcp" }],
      "environment": [{ "name": "ENV", "value": "prod" }],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/myapp",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

---

## ৪. Fargate vs EC2 launch type

ECS দুই ভাবে container চালাতে পারে:

| বিষয় | **Fargate** (serverless) | **EC2** launch type |
|------|--------------------------|----------------------|
| Server management | নেই (AWS করে) | আপনি EC2 instance manage করেন |
| Billing | per task vCPU+memory (চলার সময়) | per EC2 instance (বসে থাকলেও) |
| Scaling | সহজ, দ্রুত | ASG সেটআপ লাগে |
| Control | কম (no OS access) | বেশি (OS, GPU, custom AMI) |
| কখন | সাধারণ workload, কম ops | খুব high density, GPU, cost-optimize at scale |

> **নিয়ম**: শুরুতে এবং বেশিরভাগ ক্ষেত্রে **Fargate** — কম ঝামেলা। খুব বড় scale-এ cost বাঁচাতে বা GPU/বিশেষ হার্ডওয়্যার লাগলে **EC2**।

---

## ৫. EKS (Elastic Kubernetes Service) — সংক্ষেপে

EKS হলো AWS-এ managed **Kubernetes**। Kubernetes (k8s) হলো ইন্ডাস্ট্রি-স্ট্যান্ডার্ড, open-source container orchestrator। EKS-এ AWS control plane manage করে, আপনি worker node (EC2/Fargate) ও workload manage করেন।

মূল k8s ধারণা: **Pod** (এক বা একাধিক container), **Deployment** (desired state), **Service** (networking), **Namespace**, **kubectl** (CLI)।

### কেন EKS?
- Kubernetes ecosystem/tooling দরকার (Helm, operators, service mesh)।
- Multi-cloud / hybrid portability।
- Team-এর আগে থেকেই Kubernetes জানা আছে।

### দাম: EKS control plane-এর জন্য ঘণ্টাপ্রতি charge (cluster চললেই), তার ওপর node-এর খরচ। ECS-এর control plane ফ্রি।

```bash
# eksctl দিয়ে দ্রুত cluster (Fargate সহ)
eksctl create cluster --name demo --region ap-south-1 --fargate

# kubectl দিয়ে deploy
kubectl apply -f deployment.yaml
kubectl get pods
```

---

## ৬. কখন ECS vs EKS vs Lambda

| চাহিদা | বেছে নিন |
|--------|----------|
| ছোট event-driven function, < ১৫ মিনিট, কোনো server চাই না | **Lambda** |
| Container দরকার, AWS-এ সহজ orchestration, কম ops | **ECS (Fargate)** |
| Kubernetes দরকার / multi-cloud / k8s tooling / টিম k8s জানে | **EKS** |
| Long-running, custom runtime, container দরকার কিন্তু k8s জটিলতা চাই না | **ECS Fargate** |
| খুব high-density, GPU, special hardware, cost-optimize at huge scale | **ECS/EKS on EC2** |

সরল decision: **Lambda (সবচেয়ে কম ops) → ECS Fargate (container, কম ops) → EKS (সবচেয়ে control + complexity)**।

---

## ৭. Real-world Deploy উদাহরণ (Dockerfile → ECR → ECS Fargate)

ধরা যাক আমরা একটি Python web app container হিসেবে ECS Fargate-এ deploy করব।

### আর্কিটেকচার
```
Dockerfile → docker build → ECR (image) → ECS Task Definition → ECS Service (Fargate) → ALB → Users
```

### ধাপ ১: Dockerfile (multi-stage, slim)

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
# non-root user (security best practice)
RUN useradd -m appuser
USER appuser
CMD ["python", "app.py"]
```

### ধাপ ২: Build ও ECR-এ push

```bash
ACCOUNT=111122223333; REGION=ap-south-1; REPO=myapp

aws ecr create-repository --repository-name $REPO --region $REGION

aws ecr get-login-password --region $REGION \
  | docker login --username AWS --password-stdin $ACCOUNT.dkr.ecr.$REGION.amazonaws.com

docker build -t $REPO:1.0 .
docker tag $REPO:1.0 $ACCOUNT.dkr.ecr.$REGION.amazonaws.com/$REPO:1.0
docker push $ACCOUNT.dkr.ecr.$REGION.amazonaws.com/$REPO:1.0
```

### ধাপ ৩: Cluster ও Task Definition

```bash
# Cluster বানানো
aws ecs create-cluster --cluster-name myapp-cluster

# CloudWatch log group
aws logs create-log-group --log-group-name /ecs/myapp

# Task definition register করা (উপরের JSON ফাইল থেকে)
aws ecs register-task-definition --cli-input-json file://task-def.json
```

### ধাপ ৪: Service বানানো (Fargate)

```bash
aws ecs create-service \
  --cluster myapp-cluster \
  --service-name myapp-service \
  --task-definition myapp-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-aaa,subnet-bbb],securityGroups=[sg-123],assignPublicIp=ENABLED}"
```

### ধাপ ৫: যাচাই

```bash
aws ecs list-tasks --cluster myapp-cluster
aws ecs describe-services --cluster myapp-cluster --services myapp-service
```

> Production-এ এর সামনে একটি **Application Load Balancer (ALB)** যুক্ত করা হয়, service-কে ALB target group-এ register করে। আর পুরো এই stack **Terraform / CDK / CloudFormation / `ecs deploy`** দিয়ে automate করা হয়।

### Console step-by-step (সংক্ষেপে)
1. **ECR** → repo বানান → push commands দিয়ে image push।
2. **ECS** → **Create cluster** (Fargate)।
3. **Task definitions** → **Create new** → image URI, CPU/memory, port, log দিন।
4. **Clusters** → cluster → **Create Service** → task definition, desired count, networking, ALB।
5. Service চালু হলে ALB DNS / task public IP দিয়ে অ্যাপ অ্যাক্সেস করুন।

---

## ৮. Best Practices

- **ছোট image** — slim/alpine base, multi-stage build, `--no-cache-dir`। দ্রুত pull, কম খরচ।
- **নির্দিষ্ট tag** ব্যবহার করুন (`1.0`, git SHA), `latest` নয় — reproducibility।
- **Non-root user** container-এ — security।
- **ECR image scanning** চালু করুন; **lifecycle policy** দিয়ে পুরোনো image মুছুন।
- **Health check** দিন (container + ALB)।
- **Least privilege IAM** — task role (app permission) vs execution role (ECR pull, logs) আলাদা রাখুন।
- **Secrets** — Secrets Manager/SSM থেকে inject করুন, image-এ hard-code নয়।
- **Logging** — `awslogs` driver দিয়ে CloudWatch-এ পাঠান।
- **Auto Scaling** — ECS Service Auto Scaling দিয়ে CPU/memory অনুযায়ী scale।
- **Fargate দিয়ে শুরু করুন**, প্রয়োজনে EC2-তে যান।
- **IaC** — সব Terraform/CDK/CloudFormation দিয়ে manage করুন।

---

## ৯. Common Mistakes (সাধারণ ভুল)

| ভুল | কেন সমস্যা | সমাধান |
|-----|-----------|--------|
| `latest` tag ব্যবহার | কোন version চলছে অনিশ্চিত, rollback কঠিন | immutable tag (SHA/version) |
| বিশাল image | ধীর pull, বেশি খরচ, বেশি attack surface | slim base, multi-stage |
| Container-এ secret hard-code | leak | Secrets Manager/SSM |
| ECR login না করে push | `no basic auth credentials` error | `get-login-password \| docker login` |
| Execution role-এ ECR/logs permission নেই | task start fail | `ecsTaskExecutionRole` attach |
| task role vs execution role গুলিয়ে ফেলা | app permission কাজ করে না | দুটো আলাদা করে বুঝুন |
| `assignPublicIp` ছাড়া public subnet-এ task | ECR pull fail (no internet) | NAT/public IP/VPC endpoint |
| root user হিসেবে container চালানো | security ঝুঁকি | `USER` non-root |
| Health check না দেওয়া | unhealthy task traffic পায় | ALB/container health check |
| ECS লাগলেও জোর করে EKS | অপ্রয়োজনীয় জটিলতা ও খরচ | প্রয়োজন না হলে ECS Fargate |
| Auto scaling না করা | spike-এ down / idle-এ অপচয় | Service Auto Scaling |

---

## ১০. ইন্টারভিউ / এক্সাম টিপস

- **ECR** = private Docker registry; push-এর আগে `aws ecr get-login-password | docker login` লাগে।
- **ECS উপাদান ক্রম**: Cluster → Service → Task → Task Definition (→ Container)। Task Definition = blueprint।
- **Fargate vs EC2 launch type**: Fargate = serverless, no server manage, per-task billing; EC2 = আপনি instance manage করেন, বেশি control।
- **ECS vs EKS**: ECS = AWS-native, সহজ, control plane ফ্রি; EKS = Kubernetes, portable, control plane-এ ঘণ্টাপ্রতি খরচ।
- **কখন Lambda vs ECS vs EKS** — খুব কমন প্রশ্ন: Lambda (event, short, no server), ECS Fargate (container, কম ops), EKS (k8s দরকার)।
- **Task role vs Execution role**: Execution role = AWS-কে দরকার (ECR pull, CloudWatch logs); Task role = container-এর app-কে দরকার (S3, DynamoDB ইত্যাদি)।
- **Container vs VM**: container OS kernel শেয়ার করে, হালকা ও দ্রুত।
- **awsvpc network mode** — Fargate-এ প্রতিটি task নিজের ENI/IP পায়।
- **EKS control plane managed** কিন্তু node আপনি manage করেন (বা Fargate profile)।
- **Image scanning** ও **lifecycle policy** ECR-এর security/cost feature।
- **Dockerfile layer caching** — কম-পরিবর্তনশীল layer (যেমন `pip install`) আগে রাখলে build দ্রুত।
- **Multi-stage build** কী ও কেন (ছোট final image) — বলতে পারলে ভালো।

---

## সারসংক্ষেপ

Container দিয়ে অ্যাপ একবার প্যাকেজ করে সব জায়গায় একইভাবে চালানো যায়। **Docker** দিয়ে image বানান, **ECR**-এ রাখুন, **ECS** (সহজ, AWS-native) বা **EKS** (Kubernetes) দিয়ে orchestrate করুন; **Fargate** নিলে server manage করতে হয় না। ছোট event-driven কাজে **Lambda**, container-ভিত্তিক service-এ **ECS Fargate**, আর Kubernetes দরকার হলে **EKS** — এই decision framework মনে রাখুন। IaC, least-privilege IAM, ছোট image ও proper logging — production-এ এগুলোই পার্থক্য গড়ে দেয়।
