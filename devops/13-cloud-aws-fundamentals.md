# Module 13: Cloud ও AWS Fundamentals

[⬅ পূর্ববর্তী: Jenkins ও GitLab CI](12-jenkins-gitlab-ci.md) | [Course home](README.md) | [পরবর্তী: Terraform ➡](14-terraform.md)

**Level:** Intermediate · **সময়:** ৪ ঘণ্টা · **Hands-on:** হ্যাঁ (AWS Free Tier)

---

## 13.1 Cloud কী? (বিদ্যুতের গল্প)

১০০ বছর আগে কারখানাগুলো নিজের জেনারেটর চালাত। তারপর এলো বিদ্যুৎ grid: সুইচ টিপুন, যতটুকু ব্যবহার ততটুকু বিল। **Cloud computing** হলো computer-এর জন্য সেই grid। নিজে server কেনা, data center ভাড়া, AC, বিদ্যুৎ সামলানোর বদলে Amazon/Microsoft/Google-এর কাছ থেকে মিনিট হিসেবে ভাড়া।

| সুবিধা | উদাহরণ |
|---|---|
| **শুরুর খরচ নেই** | ১ লাখ টাকার server না কিনে ঘণ্টায় কয়েক টাকায় |
| **মুহূর্তে বাড়ানো-কমানো (elasticity)** | ঈদের sale-এ ১০০ server, পরের দিন ১০টা |
| **সারা পৃথিবীতে** | Singapore, Mumbai, Frankfurt-এ কয়েক মিনিটে |
| **Managed service** | Database backup, patch, failover cloud নিজে সামলায় |

### Service model: পিৎজার উপমা

| Model | আপনি সামলান | Provider সামলায় | পিৎজা উপমা | উদাহরণ |
|---|---|---|---|---|
| On-premises | সব | কিছুই না | বাড়িতে নিজে বানানো | নিজের data center |
| **IaaS** | OS, runtime, app, data | Hardware, network, virtualization | Take-and-bake (কাঁচা পিৎজা কিনে নিজের চুলায়) | EC2, Azure VM |
| **PaaS** | শুধু app ও data | বাকি সব | Delivery | Elastic Beanstalk, App Service, Heroku |
| **SaaS** | শুধু ব্যবহার | সব | রেস্টুরেন্টে খাওয়া | Gmail, Slack, GitHub |
| **Serverless/FaaS** | শুধু function code | সব, এমনকি scaling | এক টুকরো কেনা | AWS Lambda |

### তিন বড় cloud: নাম মেলানোর তালিকা

| কাজ | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual machine | EC2 | Virtual Machines | Compute Engine |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Managed SQL | RDS / Aurora | Azure SQL / Database for PostgreSQL | Cloud SQL |
| Private network | VPC | VNet | VPC |
| Identity | IAM | Entra ID + RBAC | IAM |
| Kubernetes | EKS | AKS | GKE |
| Serverless function | Lambda | Functions | Cloud Run functions |
| Container registry | ECR | ACR | Artifact Registry |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| IaC (নিজস্ব) | CloudFormation | Bicep/ARM | Deployment Manager / Infra Manager |

💡 বাজারে AWS সবচেয়ে বড়, তাই এই course-এ AWS। একটা cloud ভালো করে শিখলে বাকিগুলো শুধু নাম বদল।

---

## 13.2 AWS-এর ভৌগোলিক কাঠামো

```
Region (যেমন ap-southeast-1 = Singapore)
 ├─ Availability Zone (AZ) a  ◀ এক বা একাধিক আলাদা data center
 ├─ AZ b                      ◀ কয়েক কিমি দূরে, আলাদা বিদ্যুৎ ও network
 └─ AZ c
```

- **Region**: একটা ভৌগোলিক এলাকা। ব্যবহারকারীর কাছের region বাছুন (বাংলাদেশের জন্য Singapore `ap-southeast-1` বা Mumbai `ap-south-1` জনপ্রিয়)।
- **AZ**: Region-এর ভেতরে আলাদা data center। **High availability-র নিয়ম:** সবসময় অন্তত ২টা AZ-এ app চালান। একটা data center-এ আগুন লাগলেও আপনার site চলবে।

---

## 13.3 Account ও নিরাপত্তা: প্রথম দিনের কাজ (খুব জরুরি)

1. [aws.amazon.com](https://aws.amazon.com)-এ account খুলুন (card লাগবে, Free Tier-এ সীমার ভেতরে বিনামূল্যে)।
2. **Root user-এ MFA চালু করুন** (Google Authenticator ইত্যাদি)। তারপর root আর প্রায় কখনো ব্যবহার করবেন না।
3. **Billing alert:** Billing → **Budgets** → ৫ ডলারের budget, email alert। ⚠️ ভুলে চালু রাখা একটা বড় server বা NAT Gateway মাস শেষে বড় বিল দিতে পারে।
4. প্রতিদিনের কাজের জন্য **IAM Identity Center** (বা অন্তত একটা IAM user) দিয়ে আলাদা admin user বানান।

---

## 13.4 IAM: কে, কী, কোথায় করতে পারবে

IAM (Identity and Access Management) হলো AWS-এর দারোয়ান।

| জিনিস | মানে | উদাহরণ |
|---|---|---|
| **User** | একজন মানুষ বা program-এর স্থায়ী পরিচয় | `rahim` |
| **Group** | User-দের দল | `developers` |
| **Role** | সাময়িকভাবে "পরা যায়" এমন পরিচয়, স্থায়ী password/key নেই | EC2 server-এর role যাতে S3 পড়তে পারে |
| **Policy** | অনুমতির JSON দলিল | "এই bucket পড়া যাবে" |

### Policy-র গঠন

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::myshop-assets",
        "arn:aws:s3:::myshop-assets/*"
      ]
    }
  ]
}
```

পড়ুন এভাবে: **Effect** (অনুমতি/নিষেধ) + **Action** (কোন কাজ) + **Resource** (কিসের উপর)। ARN = Amazon Resource Name, AWS-এ প্রতিটি জিনিসের অনন্য ঠিকানা।

💡 **সোনালি নিয়ম:**
- **Least privilege:** শুধু যতটুকু দরকার। `"Action": "*"` প্রায় কখনো না।
- **Server ও pipeline-এ access key নয়, role।** EC2-তে instance role, GitHub Actions-এ OIDC role (Module 11)। Access key ফাঁস হওয়া AWS-এ সবচেয়ে সাধারণ নিরাপত্তা দুর্ঘটনা।

---

## 13.5 AWS CLI

```bash
# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install
aws --version

# Windows: msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Login:

```bash
aws configure sso          # IAM Identity Center ব্যবহার করলে (সুপারিশকৃত, স্বল্পমেয়াদি credential)
aws configure              # অথবা access key দিয়ে (শেখার জন্য ঠিক আছে)
aws sts get-caller-identity   # আমি কে হিসেবে login? (সবচেয়ে দরকারি debug command)
```

Command-এর গঠন: `aws <service> <action> --option value`

```bash
aws s3 ls
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table
aws ec2 describe-regions --output text
```

`--query` = JMESPath দিয়ে JSON থেকে শুধু দরকারি অংশ। `--output` = `json`/`table`/`text`/`yaml`।

---

## 13.6 VPC: নিজের private network

VPC (Virtual Private Cloud) হলো cloud-এর ভেতরে আপনার নিজের আলাদা পাড়া। Module 05-এর networking এখানে কাজে লাগবে।

```
VPC 10.0.0.0/16 (ap-southeast-1)
│
├── Internet Gateway (IGW)  ◀ পাড়ার প্রধান গেট, internet-এর সাথে
│
├── AZ-a                                   ├── AZ-b
│   ├─ Public subnet 10.0.1.0/24           │   ├─ Public subnet 10.0.2.0/24
│   │    └─ Load balancer, NAT Gateway     │   │    └─ Load balancer
│   └─ Private subnet 10.0.11.0/24         │   └─ Private subnet 10.0.12.0/24
│        └─ App server, Database           │        └─ App server, Database
```

| অংশ | কাজ |
|---|---|
| **Subnet** | VPC-র একটা টুকরো, একটা AZ-এ |
| **Public subnet** | Route table-এ `0.0.0.0/0 → IGW` আছে, internet থেকে পৌঁছানো যায় |
| **Private subnet** | সরাসরি internet নেই, নিরাপদ (app, database এখানে) |
| **NAT Gateway** | Private subnet-এর server বাইরে যেতে পারে (update download), কিন্তু বাইরে থেকে ভেতরে আসা যায় না। ⚠️ ঘণ্টা হিসেবে চার্জ, lab শেষে মুছুন |
| **Route table** | কোন destination-এর packet কোন দিকে যাবে |
| **Security Group** | প্রতিটি server-এর firewall (stateful: ভেতরে আসার অনুমতি দিলে উত্তর নিজে বাইরে যায়) |
| **NACL** | Subnet স্তরের firewall (stateless, কম ব্যবহার হয়) |

### Security group উদাহরণ (৩-স্তর app)

| Group | Inbound rule |
|---|---|
| `alb-sg` | 443 from `0.0.0.0/0` |
| `app-sg` | 8000 from **`alb-sg`** (IP না, group দিয়ে!) |
| `db-sg` | 5432 from **`app-sg`** |

এতে database শুধু app server থেকে, app শুধু load balancer থেকে পৌঁছানো যায়। এটাই **defense in depth**।

---

## 13.7 EC2: Virtual server

```bash
# একটা key pair বানাও
aws ec2 create-key-pair --key-name lab-key --query KeyMaterial --output text > lab-key.pem
chmod 400 lab-key.pem

# Security group: শুধু আপনার IP থেকে SSH
MYIP=$(curl -s https://checkip.amazonaws.com)
SG=$(aws ec2 create-security-group --group-name lab-sg --description "lab" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr $MYIP/32
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80 --cidr 0.0.0.0/0

# Server চালু (সর্বশেষ Ubuntu 24.04 AMI খুঁজে)
AMI=$(aws ssm get-parameters --names /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query "Parameters[0].Value" --output text)
aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --key-name lab-key --security-group-ids $SG \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab-web}]' \
  --user-data '#!/bin/bash
apt-get update && apt-get install -y nginx'
```

| শব্দ | মানে |
|---|---|
| **AMI** | Server-এর ছাঁচ (OS image) |
| **Instance type** | আকার: `t3.micro` (২ vCPU, ১ GB) ... `m7i.4xlarge` |
| **User data** | প্রথম boot-এ একবার চলা script (এখানে nginx install) |
| **EBS** | Server-এর disk (network-attached, server বন্ধ হলেও থাকে) |
| **Elastic IP** | স্থায়ী public IP |

```bash
aws ec2 describe-instances --filters "Name=tag:Name,Values=lab-web" \
  --query "Reservations[].Instances[].PublicIpAddress" --output text
ssh -i lab-key.pem ubuntu@<public-ip>
```

Instance type পরিবার: `t` = সাধারণ/burstable, `m` = সুষম, `c` = CPU বেশি, `r` = memory বেশি, `g` = GPU। শেষে `g` (যেমন `m7g`) = ARM Graviton, সাধারণত ২০% সস্তা।

### Scaling: Auto Scaling Group + Load Balancer

```
                 ┌──────────────────────────┐
User ─▶ ALB ───▶ │ Auto Scaling Group        │
(Application     │  min 2, desired 3, max 10 │
 Load Balancer)  │  CPU > 60% হলে server যোগ  │
                 └──────────────────────────┘
```

ASG নিজে নিজে server যোগ/বাদ দেয়, আর কোনো server অসুস্থ হলে নতুন দিয়ে বদলে দেয়।

---

## 13.8 S3: অসীম file গুদাম

S3 (Simple Storage Service) = **object storage**। File (object) রাখা হয় **bucket**-এ। Backup, ছবি, log, static website, Terraform state সব এখানে।

```bash
aws s3 mb s3://myshop-assets-<unique-suffix>          # make bucket (নাম সারা পৃথিবীতে অনন্য)
aws s3 cp logo.png s3://myshop-assets-xyz/images/     # upload
aws s3 ls s3://myshop-assets-xyz/ --recursive
aws s3 sync ./website s3://myshop-assets-xyz/site/    # শুধু পরিবর্তিত file পাঠাও
aws s3 cp s3://myshop-assets-xyz/images/logo.png .    # download
aws s3 presign s3://myshop-assets-xyz/report.pdf --expires-in 3600   # ১ ঘণ্টার জন্য share link
aws s3 rb s3://myshop-assets-xyz --force              # ⚠️ bucket ও সব ভেতরের জিনিস মুছো
```

| Feature | কাজ |
|---|---|
| **Block Public Access** | Default চালু। ⚠️ ভুল করে public bucket = বহু বড় data leak-এর কারণ |
| **Versioning** | Overwrite/delete হলেও পুরনো version থাকে |
| **Lifecycle rule** | ৩০ দিন পর সস্তা storage class-এ, ৩৬৫ দিন পর মুছে ফেলো |
| **Storage class** | Standard → Infrequent Access → Glacier (archive, খুব সস্তা) |
| **Encryption** | Default-এ চালু (SSE-S3), চাইলে KMS key |

---

## 13.9 RDS ও অন্যান্য গুরুত্বপূর্ণ service

- **RDS**: Managed database (PostgreSQL, MySQL, MariaDB ইত্যাদি)। Backup, patch, **Multi-AZ failover** AWS সামলায়। নিজের EC2-তে database চালানোর চেয়ে প্রায় সবসময় ভালো।
- **Route 53**: DNS + domain কেনা + health check-ভিত্তিক routing।
- **CloudFront**: CDN, সারা পৃথিবীতে কাছের জায়গা থেকে content।
- **ECR**: Docker image registry।
- **ECS / Fargate**: Kubernetes ছাড়াই container চালানো (সহজ)।
- **EKS**: Managed Kubernetes (Module 16–17)।
- **Lambda**: Server ছাড়া function। উদাহরণ: S3-এ ছবি upload হলে নিজে নিজে thumbnail বানানো।
- **CloudWatch**: Metric, log, alarm।
- **Secrets Manager / SSM Parameter Store**: Password ও config নিরাপদে রাখা।
- **SSM Session Manager**: SSH port না খুলে, key ছাড়াই server-এ ঢোকা (নিরাপদ আধুনিক পদ্ধতি)।

---

## 13.10 খরচ নিয়ন্ত্রণ (FinOps-এর প্রথম পাঠ)

| কৌশল | সাশ্রয় |
|---|---|
| ব্যবহার শেষে resource মুছে ফেলা | ১০০% 😄 |
| Dev/test server রাতে ও সপ্তাহান্তে বন্ধ | ~৬০% |
| সঠিক আকার (right-sizing): ২০% CPU ব্যবহৃত server ছোট করুন | ৩০–৫০% |
| Savings Plans / Reserved (১–৩ বছরের প্রতিশ্রুতি) | ৩০–৭০% |
| Spot instance (বাতিল হতে পারে, batch কাজে) | ৭০–৯০% পর্যন্ত |
| Graviton (ARM) | ~২০% |
| S3 lifecycle | Storage খরচ বহুগুণ কম |

প্রতিটি resource-এ **tag** দিন: `Project`, `Environment`, `Owner`। তারপর Cost Explorer-এ tag দিয়ে দেখুন কোন project কত খরচ করছে।

### Lab পরিষ্কার

```bash
aws ec2 terminate-instances --instance-ids <id>
aws ec2 delete-security-group --group-id $SG      # instance মুছে যাওয়ার পর
aws ec2 delete-key-pair --key-name lab-key
```

💡 এই হাতে করা ঝামেলাই কারণ যে আমরা পরের module-এ **Terraform** শিখব: এক command-এ সব বানানো, এক command-এ সব মোছা।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] IaaS, PaaS, SaaS, Serverless-এর পার্থক্য উপমা দিয়ে বলতে
- [ ] Region ও AZ ব্যাখ্যা করে কেন multi-AZ দরকার বলতে
- [ ] Root account নিরাপদ করে billing alert বসাতে
- [ ] IAM user, group, role, policy-র পার্থক্য বলতে ও least privilege policy লিখতে
- [ ] Public/private subnet, IGW, NAT, security group দিয়ে VPC design আঁকতে
- [ ] CLI দিয়ে EC2 চালাতে ও S3 ব্যবহার করতে
- [ ] খরচ কমানোর অন্তত ৫টি কৌশল বলতে

## 🧪 Practice

1. Account-এ MFA ও ৫ ডলারের budget alert বসান।
2. CLI দিয়ে EC2 চালু করে user data-র nginx browser-এ দেখুন, তারপর terminate করুন।
3. একটা S3 bucket বানিয়ে versioning চালু করুন, একই নামের file দুবার upload করে দুটো version দেখুন (`aws s3api list-object-versions`)।
4. একটা IAM policy লিখুন যা শুধু একটা নির্দিষ্ট bucket-এ read-only access দেয়।
5. কাগজে আপনার shop app-এর জন্য ২-AZ, ৩-স্তরের VPC আঁকুন: subnet CIDR ও security group rule সহ।
6. শেষে নিশ্চিত হোন সব resource মুছেছেন (EC2 console-এ সব region দেখুন!)।

---

[⬅ পূর্ববর্তী: Jenkins ও GitLab CI](12-jenkins-gitlab-ci.md) | [Course home](README.md) | [পরবর্তী: Terraform ➡](14-terraform.md)
