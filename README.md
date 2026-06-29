# AWS শূন্য থেকে অ্যাডভান্স — বাংলা ডকুমেন্টেশন 🇧🇩☁️

একদম beginner থেকে advanced level পর্যন্ত **Amazon Web Services (AWS)** শেখার সম্পূর্ণ বাংলা গাইড। প্রতিটি টপিক সহজ ভাষায় ব্যাখ্যা করা হয়েছে — সাথে আছে AWS Console-এর step-by-step নির্দেশনা, AWS CLI উদাহরণ, real-world use case, best practices, common mistakes এবং interview/exam টিপস।

> টেকনিক্যাল টার্ম, সার্ভিস নাম, কমান্ড ও কোড ইংরেজিতে রাখা হয়েছে; ব্যাখ্যা বাংলায়।

## 📚 কোর্স সূচি (Course Index)

| # | টপিক | লেভেল |
|---|------|-------|
| 00 | [Introduction — Cloud ও AWS পরিচিতি](./00-introduction/) | 🟢 Beginner |
| 01 | [Account ও IAM](./01-account-and-iam/) | 🟢 Beginner |
| 02 | [EC2 — Virtual Servers](./02-ec2/) | 🟢 Beginner |
| 03 | [S3 — Object Storage](./03-s3/) | 🟢 Beginner |
| 04 | [VPC ও Networking](./04-vpc-networking/) | 🟡 Intermediate |
| 05 | [Databases (RDS, DynamoDB, ...)](./05-databases/) | 🟡 Intermediate |
| 06 | [Serverless (Lambda, API Gateway, ...)](./06-serverless/) | 🟡 Intermediate |
| 07 | [Containers (ECS, EKS, ECR)](./07-containers/) | 🟡 Intermediate |
| 08 | [Storage (EBS, EFS, Glacier)](./08-storage/) | 🟡 Intermediate |
| 09 | [Scaling ও Load Balancing](./09-scaling-and-load-balancing/) | 🟡 Intermediate |
| 10 | [Monitoring ও Logging](./10-monitoring-and-logging/) | 🟠 Advanced |
| 11 | [Security](./11-security/) | 🟠 Advanced |
| 12 | [Infrastructure as Code (CloudFormation, Terraform)](./12-infrastructure-as-code/) | 🟠 Advanced |
| 13 | [CI/CD](./13-cicd/) | 🟠 Advanced |
| 14 | [Advanced Architecture ও Well-Architected](./14-advanced-architecture/) | 🔴 Expert |

## 🎯 কীভাবে এই কোর্স ব্যবহার করবেন

1. ০ থেকে ১৪ — ক্রমানুসারে পড়ুন। প্রতিটি টপিক আগের টপিকের উপর ভিত্তি করে।
2. প্রতিটি README পড়ার পর AWS Free Tier অ্যাকাউন্টে নিজে হাতে practice করুন।
3. CLI উদাহরণগুলো নিজে চালিয়ে দেখুন — শুধু পড়লে মনে থাকে না।
4. শেষের "ইন্টারভিউ/এক্সাম টিপস" সেকশন AWS Certification (Cloud Practitioner / Solutions Architect Associate) প্রস্তুতিতে কাজে লাগবে।

## ⚠️ গুরুত্বপূর্ণ সতর্কতা

- যেকোনো resource তৈরি করার আগে **pricing** দেখে নিন। কাজ শেষে অপ্রয়োজনীয় resource **delete/terminate** করুন, না হলে বিল আসবে।
- **Root user** দিয়ে দৈনিক কাজ করবেন না — IAM user ব্যবহার করুন এবং MFA চালু রাখুন।
- Access key কখনো public repo বা কোডে রাখবেন না।

## 📄 লাইসেন্স

শিক্ষামূলক ব্যবহারের জন্য মুক্ত। অবদান (contribution) স্বাগতম।

---
> তথ্যসূত্র: AWS Official Documentation (docs.aws.amazon.com)। AWS দ্রুত পরিবর্তনশীল — pricing ও feature limit সবসময় official docs থেকে যাচাই করে নিন।
