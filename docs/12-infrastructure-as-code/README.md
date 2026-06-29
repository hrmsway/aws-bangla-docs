# Infrastructure as Code (IaC) — সম্পূর্ণ গাইড

> AWS Bangla Course — Module 12
> এই মডিউলে আমরা শিখব কীভাবে কোড লিখে পুরো cloud infrastructure তৈরি, পরিবর্তন এবং ধ্বংস করা যায় — হাতে হাতে Console এ ক্লিক না করে।

---

## সূচিপত্র

1. [IaC কী এবং কেন দরকার](#১-iac-কী-এবং-কেন-দরকার)
2. [IaC এর ধরন (Declarative vs Imperative)](#২-iac-এর-ধরন)
3. [AWS CloudFormation](#৩-aws-cloudformation)
4. [একটি সম্পূর্ণ EC2 + S3 CloudFormation Stack](#৪-একটি-সম্পূর্ণ-ec2--s3-cloudformation-stack)
5. [AWS CDK সংক্ষেপে](#৫-aws-cdk-সংক্ষেপে)
6. [Terraform সংক্ষেপে](#৬-terraform-সংক্ষেপে)
7. [CloudFormation vs Terraform তুলনা](#৭-cloudformation-vs-terraform-তুলনা)
8. [Console Step-by-Step](#৮-console-step-by-step)
9. [AWS CLI দিয়ে কাজ](#৯-aws-cli-দিয়ে-কাজ)
10. [Real-world উদাহরণ](#১০-real-world-উদাহরণ)
11. [Best Practices](#১১-best-practices)
12. [Common Mistakes](#১২-common-mistakes)
13. [ইন্টারভিউ / এক্সাম টিপস](#১৩-ইন্টারভিউ--এক্সাম-টিপস)

---

## ১. IaC কী এবং কেন দরকার

**Infrastructure as Code (IaC)** মানে হলো আপনার সার্ভার, নেটওয়ার্ক, ডেটাবেজ, স্টোরেজ — অর্থাৎ পুরো infrastructure কে একটি **text file (code)** আকারে লিখে রাখা এবং সেই কোড থেকে স্বয়ংক্রিয়ভাবে infrastructure তৈরি করা।

সহজ কথায়: আগে যেখানে আপনি AWS Console এ গিয়ে মাউস দিয়ে ক্লিক করে EC2 instance, S3 bucket, VPC ইত্যাদি বানাতেন — এখন আপনি একটা ফাইলে লিখে দেবেন "আমার ২টা EC2, ১টা S3 bucket দরকার" এবং একটা কমান্ড চালালেই সব তৈরি হয়ে যাবে।

### কেন দরকার

| সমস্যা (Manual / Console এ) | IaC এর সমাধান |
|---|---|
| একই setup বারবার বানাতে অনেক সময় লাগে | এক কমান্ডে minutes এ পুরো environment |
| dev, staging, prod এ আলাদা আলাদা ভুল হয় | একই code থেকে identical environment |
| কে কী পরিবর্তন করেছে বোঝা যায় না | Git এ version control + history |
| নতুন member কে setup বোঝানো কঠিন | code টাই documentation |
| ভুল করে delete হলে recover করা কঠিন | code থেকে আবার বানিয়ে ফেলা যায় |
| একই কাজ দশবার করতে দশবার manual effort | repeatable, automated |

### মূল সুবিধাগুলো

- **Repeatability (পুনরাবৃত্তি):** একই কোড দিয়ে যতবার ইচ্ছা একই infrastructure বানানো যায়।
- **Version Control:** Git এ রাখা যায়, তাই কে কখন কী বদলেছে track করা যায়, এবং দরকারে আগের version এ ফিরে যাওয়া যায়।
- **Consistency:** Human error কমে, dev আর prod এর মধ্যে পার্থক্য থাকে না।
- **Speed:** কয়েক ঘণ্টার কাজ কয়েক মিনিটে।
- **Documentation:** কোড নিজেই বলে দেয় আপনার infrastructure কেমন।
- **Disaster Recovery:** কোনো region down হলে অন্য region এ একই code চালিয়ে দ্রুত recover।

---

## ২. IaC এর ধরন

IaC মূলত দুই ভাবে লেখা যায়:

### Declarative (ঘোষণামূলক) — "কী চাই" বলি

আপনি শুধু final state বলেন — "আমার এই জিনিসগুলো থাকা উচিত"। টুল নিজেই বুঝে নেয় কীভাবে সেখানে পৌঁছাতে হবে।

- উদাহরণ: **CloudFormation, Terraform**
- বেশিরভাগ আধুনিক IaC এই ধরনের।

### Imperative (আদেশমূলক) — "কীভাবে করতে হবে" বলি

আপনি step by step আদেশ দেন — "প্রথমে এটা বানাও, তারপর ওটা"।

- উদাহরণ: shell script, AWS CLI দিয়ে লেখা script।
- **AWS CDK** কিছুটা hybrid — আপনি কোড (TypeScript/Python) লেখেন, কিন্তু সেটা শেষে declarative CloudFormation এ রূপান্তরিত হয়।

> **মনে রাখবেন:** Declarative approach সাধারণত বেশি নিরাপদ কারণ টুল current state আর desired state তুলনা করে শুধু পার্থক্যটুকু apply করে।

---

## ৩. AWS CloudFormation

**CloudFormation** হলো AWS এর নিজস্ব, ফ্রি IaC service। আপনি একটা **template** (YAML বা JSON) লেখেন, AWS সেটা পড়ে আপনার জন্য সব resource বানিয়ে দেয়।

### মূল ধারণাগুলো (Core Concepts)

| Concept | বাংলা ব্যাখ্যা |
|---|---|
| **Template** | YAML/JSON ফাইল যেখানে আপনি infrastructure এর বর্ণনা লেখেন। এটাই blueprint। |
| **Stack** | একটা template থেকে তৈরি হওয়া সব resource এর collection। Stack delete করলে সব resource একসাথে মুছে যায়। |
| **Resource** | আসল AWS জিনিস — যেমন EC2 instance, S3 bucket, RDS database। Template এ এটা বাধ্যতামূলক। |
| **Parameters** | Input value যা stack বানানোর সময় দেওয়া যায় (যেমন instance type, environment name)। |
| **Mappings** | Key-value lookup table (যেমন region অনুযায়ী AMI ID)। |
| **Outputs** | Stack তৈরির পর যে value গুলো return করা হয় (যেমন bucket এর নাম, public IP)। |
| **Conditions** | শর্ত অনুযায়ী resource বানানো (যেমন শুধু prod এ বানাও)। |
| **Change Set** | Apply করার আগে কী পরিবর্তন হবে তার preview। |
| **Drift Detection** | কেউ Console এ ম্যানুয়ালি কিছু বদলালে CloudFormation সেটা ধরতে পারে। |

### একটি Template এর কাঠামো

```yaml
AWSTemplateFormatVersion: "2010-09-09"   # template এর version (optional কিন্তু recommended)
Description: "আমার প্রথম CloudFormation template"

Parameters:        # input values
  # ...

Mappings:          # lookup tables
  # ...

Conditions:        # শর্ত
  # ...

Resources:         # বাধ্যতামূলক — আসল AWS resource
  # ...

Outputs:           # ফেরত দেওয়া value
  # ...
```

> শুধু **`Resources`** section বাধ্যতামূলক। বাকি সব optional।

---

## ৪. একটি সম্পূর্ণ EC2 + S3 CloudFormation Stack

নিচে একটি বাস্তব template যা একটি **EC2 instance** এবং একটি **S3 bucket** তৈরি করে। এতে আমরা Parameters, Mappings, Resources এবং Outputs ব্যবহার করেছি।

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >
  একটি EC2 instance এবং একটি S3 bucket তৈরি করে।
  Parameters দিয়ে instance type এবং environment নাম নেওয়া হয়।

# ---------- ১. Parameters: stack বানানোর সময় input ----------
Parameters:
  EnvironmentName:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod
    Description: কোন environment এর জন্য (dev/staging/prod)

  InstanceTypeParam:
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t3.small
      - t3.medium
    Description: EC2 instance এর size

  KeyPairName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: SSH এর জন্য existing key pair এর নাম

# ---------- ২. Mappings: region অনুযায়ী AMI ID ----------
Mappings:
  RegionAmiMap:
    eu-south-1:        # Milan
      AMI: ami-0abcd1234example01
    us-east-1:
      AMI: ami-0abcd1234example02
    ap-south-1:        # Mumbai
      AMI: ami-0abcd1234example03

# ---------- ৩. Resources: আসল AWS জিনিস ----------
Resources:

  # একটি Security Group — SSH এবং HTTP allow করে
  WebServerSG:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow SSH and HTTP"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0       # প্রোডাকশনে এটা সংকীর্ণ করুন!
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Environment
          Value: !Ref EnvironmentName

  # একটি EC2 instance
  WebServerInstance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceTypeParam
      KeyName: !Ref KeyPairName
      ImageId: !FindInMap [RegionAmiMap, !Ref "AWS::Region", AMI]
      SecurityGroupIds:
        - !Ref WebServerSG
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          yum update -y
          yum install -y httpd
          systemctl enable httpd
          systemctl start httpd
          echo "<h1>Hello from ${EnvironmentName}</h1>" > /var/www/html/index.html
      Tags:
        - Key: Name
          Value: !Sub "${EnvironmentName}-web-server"

  # একটি S3 bucket
  AppDataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${EnvironmentName}-app-data-${AWS::AccountId}"
      VersioningConfiguration:
        Status: Enabled
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      Tags:
        - Key: Environment
          Value: !Ref EnvironmentName

# ---------- ৪. Outputs: তৈরির পর ফেরত দেওয়া value ----------
Outputs:
  InstancePublicIP:
    Description: "EC2 instance এর Public IP"
    Value: !GetAtt WebServerInstance.PublicIp

  InstanceId:
    Description: "EC2 instance এর ID"
    Value: !Ref WebServerInstance

  BucketName:
    Description: "তৈরি হওয়া S3 bucket এর নাম"
    Value: !Ref AppDataBucket
    Export:
      Name: !Sub "${EnvironmentName}-bucket-name"   # অন্য stack এ ব্যবহার করা যাবে
```

### গুরুত্বপূর্ণ Intrinsic Functions (অন্তর্নিহিত ফাংশন)

CloudFormation এ কিছু special function থাকে যা runtime এ value বের করে আনে:

| Function | কাজ | উদাহরণ |
|---|---|---|
| `!Ref` | কোনো parameter বা resource এর মান/ID দেয় | `!Ref EnvironmentName` |
| `!GetAtt` | resource এর কোনো attribute দেয় | `!GetAtt WebServerInstance.PublicIp` |
| `!Sub` | string এর ভেতর variable বসায় | `!Sub "${EnvironmentName}-bucket"` |
| `!FindInMap` | Mappings থেকে value খোঁজে | `!FindInMap [RegionAmiMap, !Ref "AWS::Region", AMI]` |
| `!Join` | string জোড়া লাগায় | `!Join ["-", [app, prod]]` |
| `!Select` | list থেকে একটা element নেয় | `!Select [0, !GetAZs ""]` |

---

## ৫. AWS CDK সংক্ষেপে

**AWS Cloud Development Kit (CDK)** দিয়ে আপনি **আসল programming language** (TypeScript, Python, Java, Go, C#) দিয়ে infrastructure লেখেন। CDK সেই কোডকে নিজে থেকেই CloudFormation template এ রূপান্তর করে deploy করে।

### কেন CDK?

- লুপ, if-else, function, class ব্যবহার করা যায় — YAML এ যেটা সম্ভব না।
- IDE তে auto-complete এবং type-checking পাওয়া যায়।
- কম লাইনে অনেক কাজ (high-level constructs)।
- নিচে শেষমেশ CloudFormation, তাই AWS এর সব সুবিধা থাকে।

### Python এ একটি ছোট CDK উদাহরণ

```python
from aws_cdk import (
    Stack,
    aws_s3 as s3,
    aws_ec2 as ec2,
    RemovalPolicy,
)
from constructs import Construct


class MyAppStack(Stack):
    def __init__(self, scope: Construct, construct_id: str, **kwargs) -> None:
        super().__init__(scope, construct_id, **kwargs)

        # একটি S3 bucket — মাত্র কয়েক লাইনে encryption + versioning
        bucket = s3.Bucket(
            self,
            "AppDataBucket",
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            removal_policy=RemovalPolicy.DESTROY,   # dev এ; prod এ RETAIN
        )

        # একটি VPC (CDK নিজে subnets, route tables সব বানিয়ে দেয়)
        vpc = ec2.Vpc(self, "AppVpc", max_azs=2)

        # একটি EC2 instance
        ec2.Instance(
            self,
            "WebServer",
            vpc=vpc,
            instance_type=ec2.InstanceType("t3.micro"),
            machine_image=ec2.AmazonLinuxImage(),
        )
```

### CDK এর গুরুত্বপূর্ণ কমান্ড

```bash
cdk init app --language python    # নতুন প্রজেক্ট
cdk synth                          # CloudFormation template generate করে দেখায়
cdk diff                           # current vs নতুন কী পার্থক্য
cdk deploy                         # deploy করে
cdk destroy                        # সব মুছে ফেলে
```

> **Note:** CDK ব্যবহারের আগে একবার `cdk bootstrap` চালাতে হয় — এটা account/region এ CDK এর দরকারি জিনিস (S3 bucket ইত্যাদি) সেট করে।

---

## ৬. Terraform সংক্ষেপে

**Terraform** হলো HashiCorp এর তৈরি একটি **open-source, multi-cloud** IaC tool। এটি শুধু AWS না — Azure, GCP, এমনকি Kubernetes ও সামলাতে পারে। ভাষা: **HCL (HashiCorp Configuration Language)**।

### মূল ধারণা

| Concept | ব্যাখ্যা |
|---|---|
| **Provider** | কোন cloud এর সাথে কথা বলবে (aws, azurerm, google) |
| **Resource** | আসল infrastructure object (aws_instance, aws_s3_bucket) |
| **Variable** | input value |
| **Output** | return value |
| **State** | Terraform কী কী বানিয়েছে তার রেকর্ড (`terraform.tfstate` ফাইল) |
| **Module** | পুনর্ব্যবহারযোগ্য resource এর প্যাকেজ |

### State কী এবং কেন গুরুত্বপূর্ণ

Terraform একটি **state file** এ মনে রাখে সে কোন কোন resource বানিয়েছে। পরের বার চালালে সে state এর সাথে আপনার code তুলনা করে শুধু পার্থক্যটুকু apply করে।

> **খুব গুরুত্বপূর্ণ:** team এ কাজ করলে state file কে **remote backend** (যেমন S3 + DynamoDB lock) এ রাখুন — না হলে দুজন একসাথে চালালে state নষ্ট হতে পারে।

### একটি .tf উদাহরণ (EC2 + S3)

```hcl
# ---------- Provider ----------
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  # team এর জন্য remote state (recommended)
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "app/terraform.tfstate"
    region         = "eu-south-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}

# ---------- Variables ----------
variable "aws_region" {
  type    = string
  default = "eu-south-1"
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

# ---------- Resources ----------
resource "aws_s3_bucket" "app_data" {
  bucket = "${var.environment}-app-data-bucket"

  tags = {
    Environment = var.environment
  }
}

resource "aws_s3_bucket_versioning" "app_data_versioning" {
  bucket = aws_s3_bucket.app_data.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-0abcd1234example01"
  instance_type = var.instance_type

  tags = {
    Name        = "${var.environment}-web-server"
    Environment = var.environment
  }
}

# ---------- Outputs ----------
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}

output "bucket_name" {
  value = aws_s3_bucket.app_data.id
}
```

### Terraform এর মূল কমান্ড (workflow)

```bash
terraform init       # provider download + backend setup (প্রথমবার)
terraform fmt        # code সুন্দর করে format
terraform validate   # syntax ঠিক আছে কিনা
terraform plan       # কী পরিবর্তন হবে তার preview (apply এর আগে অবশ্যই দেখুন)
terraform apply      # আসলে তৈরি/পরিবর্তন করে
terraform destroy    # সব মুছে ফেলে
terraform state list # state এ কী কী আছে দেখায়
```

---

## ৭. CloudFormation vs Terraform তুলনা

| বিষয় | CloudFormation | Terraform |
|---|---|---|
| **মালিক** | AWS | HashiCorp |
| **Cloud support** | শুধু AWS | Multi-cloud (AWS, Azure, GCP, ...) |
| **ভাষা** | YAML / JSON | HCL |
| **State file** | AWS নিজে manage করে (আপনাকে ভাবতে হয় না) | আপনাকে state file manage করতে হয় |
| **খরচ** | ফ্রি (resource এর খরচ আলাদা) | ফ্রি (open-source); Terraform Cloud আলাদা |
| **নতুন AWS feature** | সাধারণত দ্রুত সাপোর্ট | কখনো কখনো একটু দেরি |
| **Modularity** | Nested stacks, modules কম নমনীয় | Modules খুব শক্তিশালী |
| **Drift detection** | built-in | `terraform plan` দিয়ে |
| **Rollback** | অটো rollback on failure | নিজে handle করতে হয় |
| **শেখার সহজতা** | AWS-only হলে সহজ | একটু বেশি concept |

> **সংক্ষেপে:** শুধু AWS এ থাকলে এবং AWS-native চাইলে **CloudFormation** (বা CDK) ভালো। একাধিক cloud বা বেশি নমনীয়তা চাইলে **Terraform**।

---

## ৮. Console Step-by-Step

### CloudFormation দিয়ে stack তৈরি (Console)

1. AWS Console এ লগইন করে **CloudFormation** service এ যান।
2. **Create stack → With new resources (standard)** এ ক্লিক করুন।
3. **Prerequisite — Prepare template:** "Template is ready" select করুন।
4. **Specify template:** "Upload a template file" বেছে নিন এবং আপনার `.yaml` ফাইল upload করুন (অথবা S3 URL দিন)।
5. **Next** চাপুন। **Stack name** দিন (যেমন `my-web-stack`)।
6. **Parameters** এ EnvironmentName, InstanceType, KeyPairName ইত্যাদি পূরণ করুন।
7. **Next** — Tags, permissions (IAM role), rollback config সেট করুন (optional)।
8. **Next** — সব review করুন। নিচে IAM resource তৈরি হলে checkbox টিক দিন।
9. **Submit/Create stack** চাপুন।
10. **Events** ট্যাবে দেখুন progress (`CREATE_IN_PROGRESS` → `CREATE_COMPLETE`)।
11. **Outputs** ট্যাবে আপনার IP, bucket name ইত্যাদি দেখতে পাবেন।

### Stack আপডেট ও ডিলিট

- **Update:** Stack select করে **Update** → নতুন template দিন → **Change set** দেখে confirm করুন।
- **Delete:** Stack select করে **Delete** — সব resource একসাথে মুছে যাবে (DeletionPolicy ছাড়া)।

---

## ৯. AWS CLI দিয়ে কাজ

### CloudFormation CLI কমান্ড

```bash
# Stack তৈরি
aws cloudformation create-stack \
  --stack-name my-web-stack \
  --template-body file://ec2-s3-stack.yaml \
  --parameters \
      ParameterKey=EnvironmentName,ParameterValue=dev \
      ParameterKey=InstanceTypeParam,ParameterValue=t3.micro \
      ParameterKey=KeyPairName,ParameterValue=my-key \
  --capabilities CAPABILITY_NAMED_IAM

# Stack এর status দেখা
aws cloudformation describe-stacks --stack-name my-web-stack

# Outputs দেখা
aws cloudformation describe-stacks \
  --stack-name my-web-stack \
  --query "Stacks[0].Outputs"

# Change set দিয়ে নিরাপদে update (preview সহ)
aws cloudformation create-change-set \
  --stack-name my-web-stack \
  --change-set-name my-changes \
  --template-body file://ec2-s3-stack.yaml

aws cloudformation describe-change-set \
  --stack-name my-web-stack --change-set-name my-changes

aws cloudformation execute-change-set \
  --stack-name my-web-stack --change-set-name my-changes

# Drift detection (কেউ manual বদলেছে কিনা)
aws cloudformation detect-stack-drift --stack-name my-web-stack

# Stack delete
aws cloudformation delete-stack --stack-name my-web-stack

# Template validate করা (deploy এর আগে)
aws cloudformation validate-template --template-body file://ec2-s3-stack.yaml
```

### `deploy` কমান্ড (সহজ — create/update দুটোই করে)

```bash
aws cloudformation deploy \
  --template-file ec2-s3-stack.yaml \
  --stack-name my-web-stack \
  --parameter-overrides EnvironmentName=prod InstanceTypeParam=t3.small \
  --capabilities CAPABILITY_NAMED_IAM
```

---

## ১০. Real-world উদাহরণ

### দৃশ্য: একটি startup এ ৩টি environment

ধরুন AUREV এর মতো একটি প্ল্যাটফর্মে আপনার দরকার `dev`, `staging`, `prod` — তিনটি আলাদা কিন্তু **একই কাঠামোর** environment।

**IaC ছাড়া:** প্রতিটি environment হাতে বানাতে গেলে — তিনগুণ সময়, এবং prod এ ভুলে একটা security group খোলা থেকে গেল, dev এ একটা encryption বন্ধ — inconsistency এর পাহাড়।

**IaC দিয়ে:** একটাই template, শুধু `EnvironmentName` parameter বদলে তিনবার deploy:

```bash
aws cloudformation deploy --template-file app.yaml --stack-name app-dev \
  --parameter-overrides EnvironmentName=dev
aws cloudformation deploy --template-file app.yaml --stack-name app-staging \
  --parameter-overrides EnvironmentName=staging
aws cloudformation deploy --template-file app.yaml --stack-name app-prod \
  --parameter-overrides EnvironmentName=prod InstanceTypeParam=t3.medium
```

তিনটি environment **হুবহু একই**, শুধু size আর নামে পার্থক্য। এই template টা Git এ থাকে, তাই কে কখন কী বদলেছে সব track করা যায়, এবং নতুন কেউ এলে শুধু কোড দেখেই পুরো infra বুঝে যায়।

### দৃশ্য: Disaster recovery

eu-south-1 (Milan) region down হলে, একই template `eu-west-1` এ চালিয়ে কয়েক মিনিটে পুরো infra আবার দাঁড় করানো যায় — manual rebuild এর ঘণ্টার পর ঘণ্টা বাঁচে।

---

## ১১. Best Practices

- **Version control:** সব template/`.tf` ফাইল Git এ রাখুন। কখনো শুধু Console এ পরিবর্তন করবেন না (drift হয়)।
- **Parameters/Variables ব্যবহার করুন:** hard-code এড়িয়ে চলুন, যাতে একই কোড বিভিন্ন environment এ চলে।
- **Small, modular stacks:** এক বিশাল stack না বানিয়ে network, app, database আলাদা stack এ ভাগ করুন।
- **Preview সবসময়:** apply এর আগে `change set` (CloudFormation) বা `terraform plan` দেখুন।
- **Least privilege:** stack যে IAM role দিয়ে চলে তাতে শুধু দরকারি permission দিন।
- **Tagging:** সব resource এ Environment, Owner, Project tag দিন — খরচ track ও cleanup সহজ হয়।
- **DeletionPolicy / RemovalPolicy:** গুরুত্বপূর্ণ data (S3, RDS) এ `Retain` রাখুন যাতে ভুলে delete না হয়।
- **Encryption ডিফল্টে on:** S3, EBS, RDS সব জায়গায়।
- **Remote state (Terraform):** S3 backend + DynamoDB lock ব্যবহার করুন।
- **CI/CD তে IaC চালান:** PR merge হলে অটো plan/deploy (পরের module দেখুন)।
- **No secrets in templates:** password/key কখনো template এ না — Secrets Manager / SSM Parameter Store ব্যবহার করুন।

---

## ১২. Common Mistakes

| ভুল | কী হয় | সঠিক উপায় |
|---|---|---|
| Console এ ম্যানুয়ালি বদল করা | Drift — code আর বাস্তব মিলে না | শুধু কোড দিয়ে বদলান |
| State file (Terraform) Git এ commit করা | Secret leak, conflict | remote backend + `.gitignore` |
| `plan`/change set না দেখে apply | ভুল করে resource delete হয়ে যায় | সবসময় আগে preview |
| Hard-coded AMI/region/account ID | অন্য region/account এ চলে না | Mappings/variables/pseudo-params |
| Secret সরাসরি template এ লেখা | নিরাপত্তা ঝুঁকি | Secrets Manager / SSM |
| খুব বড় একটা stack বানানো | ছোট পরিবর্তনেও বড় ঝুঁকি, ধীর | ছোট ছোট stack |
| DeletionPolicy না দেওয়া | prod database ভুলে মুছে যায় | `Retain` দিন |
| Capability flag ভুলে যাওয়া | IAM resource তৈরি fail | `--capabilities CAPABILITY_NAMED_IAM` |
| Stack rollback আটকে যাওয়া উপেক্ষা করা | পরের deploy fail | `UPDATE_ROLLBACK_FAILED` ঠিক করুন |
| একই নামের S3 bucket | বিশ্বজুড়ে unique হতে হয়, fail করে | নামে AccountId/random যোগ করুন |

---

## ১৩. ইন্টারভিউ / এক্সাম টিপস

> AWS Solutions Architect / DevOps সার্টিফিকেশন এবং চাকরির ইন্টারভিউতে প্রায়ই আসে এমন পয়েন্ট।

- **IaC এর সুবিধা ৩টা মনে রাখুন:** repeatability, version control, consistency।
- **CloudFormation এ একমাত্র বাধ্যতামূলক section হলো `Resources`** — এক্সামে আসে।
- **Stack vs Template:** Template হলো blueprint (ফাইল), Stack হলো সেই template থেকে তৈরি running resource এর collection।
- **`!Ref` vs `!GetAtt`:** `!Ref` সাধারণত ID/নাম দেয়; `!GetAtt` নির্দিষ্ট attribute (যেমন PublicIp) দেয়।
- **Change Set** কী জানতে চাইবে — apply এর আগে পরিবর্তনের preview।
- **Drift detection** — Console এ manual পরিবর্তন ধরার উপায়।
- **DeletionPolicy: Retain** — stack delete হলেও resource রাখার উপায় (data protection)।
- **Terraform state** — কেন দরকার, কেন remote + lock দরকার (team collaboration)।
- **Declarative vs Imperative** পার্থক্য বলতে পারা।
- **CloudFormation vs Terraform:** CFN = AWS-only + AWS state manage করে; Terraform = multi-cloud + আপনি state manage করেন।
- **CDK শেষমেশ CloudFormation এ compile হয়** — এটা একটা common trick question।
- **Nested Stacks vs Cross-stack reference (Export/ImportValue):** বড় architecture ভাগ করার দুই উপায়।
- **StackSets** — একাধিক account/region এ একই stack deploy করার উপায়।

---

### সারসংক্ষেপ

IaC দিয়ে আপনি infrastructure কে কোডে পরিণত করেন — যা repeatable, version-controlled, এবং consistent। **CloudFormation** AWS-native, **CDK** আসল programming language দিয়ে, আর **Terraform** multi-cloud। যেকোনো একটা ভালোভাবে শিখুন, কিন্তু তিনটার মূল ধারণা জানা থাকলে আপনি যেকোনো team এ মানিয়ে নিতে পারবেন।

পরের module: **CI/CD** — যেখানে আমরা এই IaC এবং app কে automatically test ও deploy করব।
