# CI/CD on AWS — সম্পূর্ণ গাইড

> AWS Bangla Course — Module 13
> এই মডিউলে শিখব কীভাবে কোড লেখার পর সেটা automatically test, build এবং deploy হয় — কোনো manual ঝামেলা ছাড়াই।

---

## সূচিপত্র

1. [CI/CD কী এবং কেন দরকার](#১-cicd-কী-এবং-কেন-দরকার)
2. [AWS এর CI/CD টুলস (CodeSuite)](#২-aws-এর-cicd-টুলস-codesuite)
3. [AWS CodeCommit](#৩-aws-codecommit)
4. [AWS CodeBuild (buildspec.yml)](#৪-aws-codebuild)
5. [AWS CodeDeploy (deployment strategies)](#৫-aws-codedeploy)
6. [AWS CodePipeline](#৬-aws-codepipeline)
7. [GitHub Actions দিয়ে AWS Deploy](#৭-github-actions-দিয়ে-aws-deploy)
8. [End-to-End Pipeline উদাহরণ](#৮-end-to-end-pipeline-উদাহরণ)
9. [Console Step-by-Step](#৯-console-step-by-step)
10. [Real-world উদাহরণ](#১০-real-world-উদাহরণ)
11. [Best Practices](#১১-best-practices)
12. [Common Mistakes](#১২-common-mistakes)
13. [ইন্টারভিউ / এক্সাম টিপস](#১৩-ইন্টারভিউ--এক্সাম-টিপস)

---

## ১. CI/CD কী এবং কেন দরকার

**CI/CD** হলো software তৈরি, test এবং deploy করার একটি স্বয়ংক্রিয় (automated) পদ্ধতি।

### CI — Continuous Integration (অবিরাম একীভবন)

ডেভেলপাররা যখনই কোড push করে, তখনই সেটা automatically:
- **build** হয় (compile/package),
- **test** চলে (unit, integration test),
- ভুল থাকলে সাথে সাথে জানিয়ে দেয়।

লক্ষ্য: ছোট ছোট পরিবর্তন বারবার merge করা, যাতে বড় conflict বা bug জমে না যায়।

### CD — Continuous Delivery / Deployment (অবিরাম সরবরাহ/মোতায়েন)

- **Continuous Delivery:** test পাস করা কোড সবসময় **deploy করার জন্য তৈরি** থাকে; শেষ ধাপে একজন মানুষ approve করে।
- **Continuous Deployment:** approve এর দরকার নেই — test পাস করলেই **automatically production এ** চলে যায়।

### কেন দরকার

| Manual পদ্ধতির সমস্যা | CI/CD এর সমাধান |
|---|---|
| হাতে build/test/deploy — সময়সাপেক্ষ ও ভুলপ্রবণ | সব automated, দ্রুত |
| "আমার মেশিনে তো চলছিল" সমস্যা | একই pipeline সবার জন্য |
| Release করতে ভয় লাগে | ছোট ছোট নিরাপদ release |
| Bug late এ ধরা পড়ে | প্রতি commit এ সাথে সাথে test |
| Rollback কঠিন | automated rollback strategy |
| রাত জেগে deploy | এক ক্লিকে / অটো deploy |

### মূল সুবিধা

- **দ্রুত feedback** — bug সাথে সাথে ধরা পড়ে।
- **নির্ভরযোগ্য release** — প্রতিবার একই প্রক্রিয়া।
- **কম human error** — যন্ত্র ভুল করে না।
- **দ্রুত time-to-market** — ফিচার তাড়াতাড়ি user এর কাছে।

---

## ২. AWS এর CI/CD টুলস (CodeSuite)

AWS এর CI/CD টুলগুলো একসাথে **"Code" family** নামে পরিচিত:

| Service | কাজ | তুলনা |
|---|---|---|
| **CodeCommit** | Git repository host করা | GitHub / GitLab এর মতো |
| **CodeBuild** | কোড build ও test করা | Jenkins build / GitHub Actions runner |
| **CodeDeploy** | deploy করা (EC2, Lambda, ECS) | deployment automation |
| **CodePipeline** | পুরো প্রক্রিয়া (source→build→deploy) এক সুতোয় বাঁধা | orchestrator |
| **CodeArtifact** | package/dependency রাখা | npm/PyPI mirror |
| **CodeGuru** | কোড review + performance | AI reviewer |

> **মনে রাখুন:** CodePipeline হলো **কন্ডাক্টর** — সে CodeCommit থেকে কোড নেয়, CodeBuild দিয়ে build/test করায়, CodeDeploy দিয়ে deploy করায়।

---

## ৩. AWS CodeCommit

**CodeCommit** হলো AWS এর fully-managed, private **Git repository** service। GitHub এর মতো, কিন্তু AWS এর ভেতরে এবং IAM দিয়ে নিয়ন্ত্রিত।

### কেন CodeCommit

- AWS IAM দিয়ে access control।
- Data AWS এর ভেতরেই থাকে (compliance/residency দরকার হলে সুবিধা)।
- অন্য Code services এর সাথে সহজ integration।

### CLI দিয়ে শুরু

```bash
# একটি repository তৈরি
aws codecommit create-repository \
  --repository-name my-app \
  --repository-description "AUREV demo app"

# clone (HTTPS — git credential helper সহ)
git clone https://git-codecommit.eu-south-1.amazonaws.com/v1/repos/my-app

cd my-app
echo "# My App" > README.md
git add .
git commit -m "Initial commit"
git push origin main
```

> **Note:** CodeCommit এ push করতে IAM user এ Git credentials অথবা SSH key সেট করতে হয়।

---

## ৪. AWS CodeBuild

**CodeBuild** হলো একটি fully-managed build service। আপনার server (build machine) manage করতে হয় না — শুধু বলে দিন কী command চালাতে হবে, AWS একটা temporary container এ সেগুলো চালিয়ে দেয়।

### buildspec.yml

CodeBuild কী করবে তা একটা `buildspec.yml` ফাইলে লেখা থাকে (repo এর root এ)। এতে কয়েকটা **phase** থাকে:

| Phase | কাজ |
|---|---|
| `install` | runtime/tool ইনস্টল |
| `pre_build` | build এর আগের প্রস্তুতি (login, dependency) |
| `build` | আসল build/compile/test |
| `post_build` | build এর পরের কাজ (push image, package) |
| `artifacts` | কোন ফাইলগুলো output হিসেবে রাখা হবে |
| `cache` | পরের বার দ্রুত করতে cache |

### উদাহরণ buildspec.yml (একটি Node.js + Docker app)

```yaml
version: 0.2

env:
  variables:
    NODE_ENV: "production"
  # parameter-store থেকে secret আনা (secret কখনো plain লেখা যাবে না)
  parameter-store:
    DB_PASSWORD: "/myapp/db/password"

phases:
  install:
    runtime-versions:
      nodejs: 20
    commands:
      - echo "Installing dependencies..."
      - npm ci

  pre_build:
    commands:
      - echo "Logging in to Amazon ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | \
          docker login --username AWS --password-stdin $ECR_REGISTRY
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)

  build:
    commands:
      - echo "Running tests..."
      - npm test
      - echo "Building Docker image..."
      - docker build -t $ECR_REGISTRY/my-app:$IMAGE_TAG .

  post_build:
    commands:
      - echo "Pushing image to ECR..."
      - docker push $ECR_REGISTRY/my-app:$IMAGE_TAG
      - printf '[{"name":"my-app","imageUri":"%s"}]' \
          "$ECR_REGISTRY/my-app:$IMAGE_TAG" > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
    - appspec.yml
    - scripts/**/*

cache:
  paths:
    - "node_modules/**/*"
```

### CodeBuild project তৈরি (CLI)

```bash
aws codebuild create-project \
  --name my-app-build \
  --source type=CODECOMMIT,location=https://git-codecommit.eu-south-1.amazonaws.com/v1/repos/my-app \
  --artifacts type=NO_ARTIFACTS \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:7.0,computeType=BUILD_GENERAL1_SMALL,privilegedMode=true \
  --service-role arn:aws:iam::123456789012:role/CodeBuildServiceRole

# build চালানো
aws codebuild start-build --project-name my-app-build
```

---

## ৫. AWS CodeDeploy

**CodeDeploy** automated ভাবে আপনার application নতুন version কে EC2, on-prem server, Lambda বা ECS এ deploy করে — এবং সমস্যা হলে rollback করতে পারে।

### appspec ফাইল

CodeDeploy কীভাবে deploy করবে তা `appspec.yml` (EC2/on-prem) বা `appspec.yaml` (ECS/Lambda) এ লেখা থাকে। এতে **lifecycle hooks** থাকে যেখানে আপনি script চালাতে পারেন।

```yaml
# EC2/on-prem এর জন্য appspec.yml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/html
hooks:
  BeforeInstall:
    - location: scripts/stop_server.sh
      timeout: 60
  AfterInstall:
    - location: scripts/install_deps.sh
      timeout: 120
  ApplicationStart:
    - location: scripts/start_server.sh
      timeout: 60
  ValidateService:
    - location: scripts/health_check.sh
      timeout: 60
```

### Deployment Strategies (মোতায়েন কৌশল)

| Strategy | কীভাবে কাজ করে | সুবিধা | অসুবিধা |
|---|---|---|---|
| **In-place** | একই server এ পুরনো version থামিয়ে নতুন বসানো হয় | সহজ, কম খরচ | deploy এর সময় downtime; rollback ধীর |
| **Blue/Green** | নতুন version আলাদা (green) environment এ বসিয়ে, test করে, তারপর traffic switch | প্রায় zero downtime; দ্রুত rollback (traffic ফিরিয়ে দিলেই হয়) | দ্বিগুণ resource দরকার |
| **Canary** | প্রথমে অল্প (যেমন ১০%) traffic নতুন version এ, ঠিক থাকলে বাকিটা | ঝুঁকি কম, ধীরে ধীরে রোলআউট | একটু জটিল, সময় বেশি |
| **Linear** | নির্দিষ্ট সময় পরপর সমান অংশে (যেমন প্রতি ৫ মিনিটে ১০%) traffic বাড়ানো | মসৃণ, নিয়ন্ত্রিত | ধীর |

#### ব্যাখ্যা সহজভাবে

- **In-place:** যেমন আপনার বাড়ির আসবাব সরিয়ে নতুন বসানো — কিছুক্ষণ ঘর খালি (downtime)।
- **Blue/Green:** নতুন বাড়ি পুরো সাজিয়ে রেডি করে তারপর সবাইকে নিয়ে যাওয়া; পছন্দ না হলে আবার পুরনো বাড়িতে ফিরে আসা সহজ।
- **Canary:** কয়লাখনিতে আগে canary পাখি পাঠানোর মতো — অল্প user দিয়ে test করে দেখা সব ঠিক কিনা, তারপর সবাইকে।

```bash
# CodeDeploy application ও deployment group তৈরি (blue/green উদাহরণ)
aws deploy create-application --application-name my-app --compute-platform ECS

aws deploy create-deployment-group \
  --application-name my-app \
  --deployment-group-name my-app-dg \
  --deployment-config-name CodeDeployDefault.ECSCanary10Percent5Minutes \
  --service-role-arn arn:aws:iam::123456789012:role/CodeDeployServiceRole
```

---

## ৬. AWS CodePipeline

**CodePipeline** হলো orchestrator — সে CI/CD এর সব ধাপকে **stage** এ সাজিয়ে এক সুতোয় বাঁধে। কোড push হলে স্বয়ংক্রিয়ভাবে পুরো pipeline চলে।

### সাধারণ Stage গুলো

```
Source  →  Build  →  (Test)  →  (Approval)  →  Deploy
(CodeCommit)  (CodeBuild)              (manual)   (CodeDeploy)
```

### Pipeline এর JSON সংজ্ঞা (সংক্ষিপ্ত উদাহরণ)

```json
{
  "pipeline": {
    "name": "my-app-pipeline",
    "roleArn": "arn:aws:iam::123456789012:role/CodePipelineServiceRole",
    "artifactStore": {
      "type": "S3",
      "location": "my-pipeline-artifacts-bucket"
    },
    "stages": [
      {
        "name": "Source",
        "actions": [{
          "name": "SourceAction",
          "actionTypeId": {
            "category": "Source", "owner": "AWS",
            "provider": "CodeCommit", "version": "1"
          },
          "configuration": { "RepositoryName": "my-app", "BranchName": "main" },
          "outputArtifacts": [{ "name": "SourceOutput" }]
        }]
      },
      {
        "name": "Build",
        "actions": [{
          "name": "BuildAction",
          "actionTypeId": {
            "category": "Build", "owner": "AWS",
            "provider": "CodeBuild", "version": "1"
          },
          "configuration": { "ProjectName": "my-app-build" },
          "inputArtifacts": [{ "name": "SourceOutput" }],
          "outputArtifacts": [{ "name": "BuildOutput" }]
        }]
      },
      {
        "name": "Deploy",
        "actions": [{
          "name": "DeployAction",
          "actionTypeId": {
            "category": "Deploy", "owner": "AWS",
            "provider": "CodeDeploy", "version": "1"
          },
          "configuration": {
            "ApplicationName": "my-app",
            "DeploymentGroupName": "my-app-dg"
          },
          "inputArtifacts": [{ "name": "BuildOutput" }]
        }]
      }
    ]
  }
}
```

```bash
# pipeline তৈরি
aws codepipeline create-pipeline --cli-input-json file://pipeline.json

# manually চালানো
aws codepipeline start-pipeline-execution --name my-app-pipeline

# অবস্থা দেখা
aws codepipeline get-pipeline-state --name my-app-pipeline
```

### Manual Approval stage

Production এ যাওয়ার আগে একজন মানুষ approve করুক — এমন একটা stage যোগ করা যায়:

```json
{
  "name": "Approval",
  "actions": [{
    "name": "ManualApproval",
    "actionTypeId": {
      "category": "Approval", "owner": "AWS",
      "provider": "Manual", "version": "1"
    },
    "configuration": {
      "NotificationArn": "arn:aws:sns:eu-south-1:123456789012:deploy-approvals",
      "CustomData": "Production এ deploy করার অনুমতি দিন"
    }
  }]
}
```

---

## ৭. GitHub Actions দিয়ে AWS Deploy

অনেক team GitHub এ কোড রাখে এবং **GitHub Actions** দিয়ে AWS এ deploy করে। মূল কথা: GitHub থেকে AWS এ নিরাপদে access নেওয়া — সবচেয়ে ভালো উপায় **OIDC** (long-lived secret key এড়িয়ে)।

### উদাহরণ: `.github/workflows/deploy.yml`

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ main ]

permissions:
  id-token: write     # OIDC এর জন্য দরকার
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC — no static keys)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsRole
          aws-region: eu-south-1

      - name: Login to Amazon ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        env:
          REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          IMAGE=$REGISTRY/my-app:${{ github.sha }}
          docker build -t $IMAGE .
          docker push $IMAGE

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster my-cluster \
            --service my-app-service \
            --force-new-deployment
```

> **নিরাপত্তা:** AWS access key/secret GitHub এ hard-code করবেন না। OIDC দিয়ে temporary credential নিন — এটাই আধুনিক best practice।

---

## ৮. End-to-End Pipeline উদাহরণ

ধরুন একটি web app এর সম্পূর্ণ যাত্রা — ডেভেলপার commit থেকে production পর্যন্ত:

```
Developer push (CodeCommit/GitHub)
        │
        ▼
┌──────────────────────────────────────────────┐
│  CodePipeline (orchestrator)                  │
│                                               │
│  Stage 1: Source                              │
│     └─ CodeCommit থেকে কোড নেয়                │
│                                               │
│  Stage 2: Build & Test (CodeBuild)            │
│     └─ npm ci → npm test → docker build       │
│     └─ image ECR এ push                        │
│                                               │
│  Stage 3: Deploy to Staging (CodeDeploy)      │
│     └─ in-place deploy → health check         │
│                                               │
│  Stage 4: Manual Approval                     │
│     └─ team lead approve করে                  │
│                                               │
│  Stage 5: Deploy to Production (CodeDeploy)   │
│     └─ Blue/Green বা Canary 10%               │
│     └─ CloudWatch alarm এ সমস্যা হলে auto-rollback │
└──────────────────────────────────────────────┘
        │
        ▼
   Users get new version 🎉
```

### এই flow এর ধাপে ধাপে ব্যাখ্যা

1. **Source:** ডেভেলপার `main` branch এ push করল। CodePipeline ট্রিগার হলো।
2. **Build:** CodeBuild dependency ইনস্টল করে, test চালায়, Docker image বানিয়ে ECR এ push করে। **test fail করলে এখানেই থেমে যায়** — খারাপ কোড আর এগোয় না।
3. **Staging Deploy:** নতুন version আগে staging এ যায়, যেখানে আসল প্রোডাকশনের আগে যাচাই করা হয়।
4. **Approval:** একজন মানুষ চূড়ান্ত সম্মতি দেয় (Continuous Delivery)।
5. **Production Deploy:** Blue/Green বা Canary দিয়ে নিরাপদে প্রোডাকশনে যায়। CloudWatch alarm কোনো error spike দেখলে **স্বয়ংক্রিয়ভাবে rollback** হয়।

এই পুরো জিনিসটা একবার সেট করলে, ডেভেলপার শুধু কোড push করবে — বাকি সব automatic।

---

## ৯. Console Step-by-Step

### CodePipeline তৈরি (Console)

1. AWS Console → **CodePipeline** → **Create pipeline**।
2. **Pipeline name** দিন, একটা **service role** নতুন তৈরি করতে দিন।
3. **Source stage:** provider বাছুন (CodeCommit/GitHub/S3), repo ও branch দিন। GitHub হলে connection তৈরি করতে হবে।
4. **Build stage:** CodeBuild project বাছুন (বা নতুন তৈরি করুন)। buildspec.yml repo তে থাকবে।
5. **Deploy stage:** CodeDeploy / ECS / Elastic Beanstalk / S3 বাছুন এবং target দিন।
6. **Review** করে **Create pipeline** চাপুন।
7. পরের push এ pipeline স্বয়ংক্রিয়ভাবে চলবে; প্রতিটি stage এর progress live দেখা যাবে।

### CodeBuild project তৈরি (Console)

1. **CodeBuild** → **Create build project**।
2. Source (repo) সংযুক্ত করুন।
3. Environment image বাছুন (managed image, যেমন Amazon Linux/standard:7.0); Docker দরকার হলে **Privileged** on করুন।
4. Buildspec — "Use a buildspec file" (repo এর `buildspec.yml`) বাছুন।
5. Service role দিন (ECR/S3 access সহ)।
6. **Create**।

---

## ১০. Real-world উদাহরণ

### দৃশ্য: ছোট team, ঘন ঘন release

আগে: প্রতি release এ একজন ডেভেলপার রাতে SSH করে server এ গিয়ে git pull করত, manually restart করত — মাঝে মাঝে ভুল হতো, downtime হতো।

CI/CD এর পরে:
- ডেভেলপার দিনের বেলায় কোড merge করে।
- Pipeline নিজে test চালায়, staging এ deploy করে।
- Team lead এক ক্লিকে approve করে।
- Canary deploy দিয়ে ১০% user এ নতুন version যায়; CloudWatch metrics ঠিক থাকলে বাকিটা।
- কোনো error spike হলে auto-rollback — কেউ রাত জাগে না।

ফলাফল: দিনে একাধিকবার নিরাপদ release, কম stress, কম bug।

### দৃশ্য: GitHub + AWS

অনেক startup GitHub এ কোড রাখে কিন্তু AWS এ চালায়। তারা GitHub Actions দিয়ে build/test করে, OIDC দিয়ে AWS এ নিরাপদে image push করে এবং ECS service update করে — CodePipeline ছাড়াই সম্পূর্ণ CI/CD।

---

## ১১. Best Practices

- **প্রতিটি stage এ test:** খারাপ কোড যেন production এ না পৌঁছায় — build stage এ test fail করলে pipeline থামুক।
- **ছোট, ঘন ঘন commit:** বড় বড় release এর চেয়ে নিরাপদ।
- **Production এ Blue/Green বা Canary:** zero-downtime ও দ্রুত rollback।
- **Automated rollback:** CloudWatch alarm এর সাথে যুক্ত করুন।
- **Secrets কখনো plain text এ না:** Secrets Manager / SSM Parameter Store ব্যবহার করুন; buildspec এ `parameter-store` দিয়ে আনুন।
- **Least privilege IAM:** প্রতিটি service role এ শুধু দরকারি permission।
- **OIDC ব্যবহার (GitHub):** static AWS key এড়িয়ে চলুন।
- **Pipeline as Code:** pipeline নিজেও CloudFormation/Terraform দিয়ে define করুন।
- **Manual approval before prod:** গুরুত্বপূর্ণ environment এ মানুষের সম্মতি।
- **Notification:** SNS/Slack এ build fail/deploy success জানান।
- **Artifact versioning:** প্রতিটি build এর immutable artifact (image tag = commit SHA)।
- **Cache ব্যবহার:** dependency cache দিয়ে build দ্রুত করুন।

---

## ১২. Common Mistakes

| ভুল | কী হয় | সঠিক উপায় |
|---|---|---|
| Test ছাড়া deploy | bug সরাসরি প্রোডাকশনে | প্রতি stage এ automated test |
| Secret buildspec/repo তে লেখা | নিরাপত্তা ঝুঁকি | SSM/Secrets Manager |
| IAM role এ অতিরিক্ত permission | নিরাপত্তা ঝুঁকি | least privilege |
| In-place deploy on prod | downtime, ঝুঁকিপূর্ণ rollback | Blue/Green বা Canary |
| Rollback strategy না থাকা | সমস্যা হলে দীর্ঘ outage | auto-rollback + alarm |
| `latest` tag ব্যবহার | কোন version চলছে বোঝা যায় না | commit SHA tag |
| Docker build এ privileged mode ভুলে যাওয়া | CodeBuild এ docker fail | `privilegedMode=true` |
| Pipeline manually তৈরি, code এ না | reproducible না | pipeline as code |
| একটাই environment (সরাসরি prod) | test করার জায়গা নেই | dev/staging/prod ভাগ |
| GitHub এ static AWS key | leak হলে বড় ক্ষতি | OIDC |
| Build cache না করা | প্রতিবার ধীর build | cache config |

---

## ১৩. ইন্টারভিউ / এক্সাম টিপস

> AWS DevOps / Solutions Architect সার্টিফিকেশন এবং ইন্টারভিউতে প্রায়ই আসে।

- **CI vs CD পার্থক্য:** CI = automated build+test on every commit; CD = test পাস করা কোড deploy এর জন্য রেডি (Delivery) বা auto-deploy (Deployment)।
- **Continuous Delivery vs Continuous Deployment:** Delivery তে শেষে manual approval থাকে, Deployment এ থাকে না — common trick question।
- **চারটি Code service মনে রাখুন:** CodeCommit (repo), CodeBuild (build), CodeDeploy (deploy), CodePipeline (orchestrator)।
- **buildspec.yml এর phases:** install, pre_build, build, post_build, artifacts।
- **Deployment strategies:** In-place, Blue/Green, Canary, Linear — কোনটা কখন।
- **Blue/Green এর মূল সুবিধা:** near-zero downtime + দ্রুত rollback (traffic switch back)।
- **Canary:** অল্প traffic দিয়ে শুরু, ঠিক থাকলে বাকিটা।
- **appspec.yml এর hooks:** BeforeInstall, AfterInstall, ApplicationStart, ValidateService।
- **CodeDeploy কোথায় deploy করতে পারে:** EC2, on-prem, Lambda, ECS।
- **CodePipeline এর artifact store:** S3।
- **Manual approval stage** কীভাবে দেয় এবং SNS notification।
- **GitHub Actions + AWS:** OIDC দিয়ে keyless auth — সবচেয়ে নিরাপদ।
- **auto-rollback** CloudWatch alarm এর সাথে কীভাবে কাজ করে।
- **Privileged mode** CodeBuild এ docker build এর জন্য দরকার।

---

### সারসংক্ষেপ

CI/CD আপনার কোডকে commit থেকে production পর্যন্ত automatically, নিরাপদে এবং বারবার একইভাবে পৌঁছে দেয়। AWS এ মূল চারটি টুল — **CodeCommit, CodeBuild, CodeDeploy, CodePipeline** — মিলে একটি সম্পূর্ণ pipeline বানায়; অথবা **GitHub Actions** দিয়েও AWS এ deploy করা যায়। সবচেয়ে বড় কথা: **প্রতি stage এ test, নিরাপদ deployment strategy (Blue/Green/Canary), এবং auto-rollback** — এই তিনটা থাকলে আপনি নির্ভয়ে দিনে বহুবার release করতে পারবেন।

আগের module: **Infrastructure as Code** — যা এই pipeline দিয়ে deploy করা হয়।
