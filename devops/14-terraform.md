# Module 14: Terraform (Infrastructure as Code)

[⬅ পূর্ববর্তী: Cloud ও AWS](13-cloud-aws-fundamentals.md) | [Course home](README.md) | [পরবর্তী: Ansible ➡](15-ansible.md)

**Level:** Intermediate → Advanced · **সময়:** ৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 14.1 Infrastructure as Code (IaC) কেন?

আগের module-এ হাতে ১০টা CLI command দিয়ে একটা server বানালেন। এবার কল্পনা করুন:

- Staging ও production হুবহু একই রকম বানাতে হবে
- ৬ মাস পরে কেউ জানতে চাইল "এই security group-এ port 3306 কে, কেন খুলেছে?"
- পুরো region ডুবে গেছে, অন্য region-এ ১ ঘণ্টায় সব আবার বানাতে হবে

Console-এ click করে এগুলো অসম্ভব। **IaC** মানে infrastructure-কে code হিসেবে লেখা, যা Git-এ থাকে, review হয়, আর যতবার চালান একই ফল দেয়।

**উপমা:** হাতে click করা = মুখে মুখে বাড়ির কাজ বুঝিয়ে দেওয়া। IaC = স্থপতির নকশা (blueprint)। নকশা থাকলে একই বাড়ি যতবার খুশি, যেকোনো জায়গায় বানানো যায়।

### Declarative vs Imperative

| | Imperative (কীভাবে) | Declarative (কী চাই) |
|---|---|---|
| উদাহরণ | Bash/CLI script: "server বানাও, তারপর port খোলো" | Terraform: "আমি ৩টা server চাই, port 80 খোলা" |
| আবার চালালে | আরও ৩টা server বানিয়ে ফেলবে! | দেখবে ৩টা আছেই, কিছু করবে না |

Terraform **declarative**: আপনি শেষ অবস্থা বর্ণনা করেন, Terraform নিজে হিসাব করে কী বানাতে/বদলাতে/মুছতে হবে।

### IaC tool-এর জগৎ

| Tool | বিশেষত্ব |
|---|---|
| **Terraform** (HashiCorp, এখন IBM) | সবচেয়ে জনপ্রিয়, শত শত provider, HCL ভাষা। লাইসেন্স BSL |
| **OpenTofu** | Terraform-এর open-source fork (Linux Foundation), command `tofu`, প্রায় হুবহু একই। এই module-এর সব কিছু OpenTofu-তেও চলবে |
| **Pulumi** | সাধারণ programming ভাষায় (Python, TypeScript, Go) |
| **CloudFormation / Bicep** | শুধু AWS / শুধু Azure |
| **Crossplane** | Kubernetes-এর ভেতর থেকে cloud resource |

---

## 14.2 Install

```bash
# Ubuntu
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
terraform -version
```

Windows: `winget install Hashicorp.Terraform`। VS Code-এ **HashiCorp Terraform** extension install করুন (auto-complete ও রঙ)।

AWS credential আগের module-এর মতো (`aws configure` বা SSO); Terraform নিজে সেগুলো পড়ে নেয়।

---

## 14.3 প্রথম Terraform project

```bash
mkdir ~/tf-lab && cd ~/tf-lab
```

`main.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"     # কোন provider (plugin)
      version = "~> 6.0"             # 6.x যেকোনো, কিন্তু 7 না
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
  default_tags {                     # সব resource-এ নিজে নিজে এই tag
    tags = {
      Project   = "tf-lab"
      ManagedBy = "terraform"
    }
  }
}

resource "aws_s3_bucket" "assets" {          # resource "<type>" "<local নাম>"
  bucket = "tf-lab-assets-rahim-2026"         # আসল bucket নাম (অনন্য হতে হবে)
}

resource "aws_s3_bucket_versioning" "assets" {
  bucket = aws_s3_bucket.assets.id            # অন্য resource-এর মান ব্যবহার (reference)
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Terraform-এর চার ধাপের workflow

```bash
terraform init       # provider plugin download, backend সেট (একবার, বা provider বদলালে)
terraform fmt        # code সুন্দর করে সাজাও
terraform validate   # syntax ঠিক আছে?
terraform plan       # কী কী করবে তার পূর্বাভাস (কিছুই বদলায় না)
terraform apply      # আসলে করো ("yes" টাইপ করে নিশ্চিত করতে হবে)
terraform destroy    # সব মুছে ফেলো
```

### `plan` output পড়া (সবচেয়ে জরুরি দক্ষতা)

```
  # aws_s3_bucket.assets will be created
  + resource "aws_s3_bucket" "assets" {
      + bucket = "tf-lab-assets-rahim-2026"
      + arn    = (known after apply)
      ...
    }

Plan: 2 to add, 0 to change, 0 to destroy.
```

| চিহ্ন | মানে |
|---|---|
| `+` | নতুন তৈরি হবে |
| `~` | জায়গায় বদলাবে (update in-place) |
| `-` | মুছে যাবে |
| `-/+` | ⚠️ মুছে নতুন বানাবে (replace)। Database-এর ক্ষেত্রে মানে data হারানো! |

⚠️ **নিয়ম:** `apply`-এর আগে প্রতিবার `plan` মনোযোগ দিয়ে পড়ুন, বিশেষ করে `destroy` ও `-/+` সংখ্যা। Production-এ "0 to destroy" প্রত্যাশা করলে আর "3 to destroy" দেখলে থামুন।

---

## 14.4 HCL ভাষার মূল উপাদান

### Variable (input)

`variables.tf`:

```hcl
variable "environment" {
  description = "dev, staging বা prod"
  type        = string
  default     = "dev"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment অবশ্যই dev, staging বা prod হতে হবে।"
  }
}

variable "instance_count" {
  type    = number
  default = 1
}

variable "allowed_cidrs" {
  type    = list(string)
  default = ["0.0.0.0/0"]
}
```

মান দেওয়ার উপায় (অগ্রাধিকার কম থেকে বেশি): `default` → `terraform.tfvars` file → `-var-file=prod.tfvars` → `-var="environment=prod"` → environment variable `TF_VAR_environment=prod`।

`prod.tfvars`:
```hcl
environment    = "prod"
instance_count = 3
```

### Output

`outputs.tf`:
```hcl
output "bucket_arn" {
  value = aws_s3_bucket.assets.arn
}
output "web_ips" {
  value = aws_instance.web[*].public_ip     # [*] = সবগুলোর
}
```

`terraform output` বা `terraform output -raw bucket_arn` দিয়ে দেখুন।

### Locals ও data source

```hcl
locals {
  name_prefix = "shop-${var.environment}"     # বারবার ব্যবহারের জন্য হিসাব করা মান
}

data "aws_ami" "ubuntu" {                      # data = বিদ্যমান কিছু খুঁজে আনো (বানায় না)
  most_recent = true
  owners      = ["099720109477"]               # Canonical (Ubuntu-র প্রকাশক)
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}
```

### Loop: `count` ও `for_each`

```hcl
resource "aws_instance" "web" {
  count         = var.instance_count                 # n টা কপি
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.environment == "prod" ? "t3.small" : "t3.micro"   # শর্ত (ternary)
  tags = { Name = "${local.name_prefix}-web-${count.index}" }           # 0, 1, 2...
}

resource "aws_iam_user" "devs" {
  for_each = toset(["rahim", "karim", "salma"])      # নাম ধরে (মাঝখান থেকে একজন বাদ দিলে বাকিরা অক্ষত)
  name     = each.key
}
```

💡 **`count` vs `for_each`:** list-এর মাঝখান থেকে কিছু সরালে `count` পরের সবগুলোর index বদলে replace করে ফেলে। নাম দিয়ে চেনা জিনিসের জন্য `for_each` ব্যবহার করুন।

---

## 14.5 সম্পূর্ণ উদাহরণ: VPC + web server

`network.tf`:

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags = { Name = "${local.name_prefix}-vpc" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-southeast-1a"
  map_public_ip_on_launch = true
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name   = "${local.name_prefix}-web-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = var.allowed_cidrs
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"            # সব protocol
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

`compute.tf`:

```hcl
resource "aws_instance" "web" {
  count                  = var.instance_count
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  user_data              = <<-EOF
    #!/bin/bash
    apt-get update && apt-get install -y nginx
    echo "<h1>${local.name_prefix} server ${count.index}</h1>" > /var/www/html/index.html
  EOF
  tags = { Name = "${local.name_prefix}-web-${count.index}" }
}
```

```bash
terraform init && terraform plan -out=tfplan    # plan file-এ save
terraform apply tfplan                           # ঠিক সেই plan-ই প্রয়োগ (আর প্রশ্ন করবে না)
terraform output web_ips
curl http://<ip>
terraform destroy
```

**Dependency graph:** Terraform reference (`aws_vpc.main.id`) দেখে নিজেই বোঝে আগে VPC, তারপর subnet, তারপর server। আপনাকে ক্রম বলতে হয় না।

```bash
terraform graph | dot -Tpng > graph.png    # সম্পর্কের ছবি (graphviz লাগবে)
```

---

## 14.6 State: Terraform-এর স্মৃতি

Terraform কীভাবে জানে কোন bucket সে বানিয়েছে? **`terraform.tfstate`** file-এ। এটা code ও আসল জগতের মাঝে map।

⚠️ State file সম্পর্কে তিনটি কঠোর নিয়ম:
1. **Git-এ রাখবেন না** (এতে password-সহ সংবেদনশীল তথ্য থাকতে পারে)।
2. **হাতে edit করবেন না।**
3. **Team-এ local state না, remote backend।** নাহলে দুজন একসাথে apply করে সব গোলমাল।

### Remote backend (S3 + locking)

```hcl
terraform {
  backend "s3" {
    bucket       = "mycompany-tfstate"          # আগে থেকে বানানো, versioning চালু
    key          = "shop/prod/terraform.tfstate"
    region       = "ap-southeast-1"
    encrypt      = true
    use_lockfile = true                          # একজন apply করার সময় অন্যজন আটকে যাবে
  }
}
```

Backend বদলানোর পর `terraform init -migrate-state`।

### State command

```bash
terraform state list                          # state-এ কী কী আছে
terraform state show aws_instance.web[0]      # একটার বিস্তারিত
terraform state mv aws_instance.a aws_instance.b   # code-এ নাম বদলালে (মুছে নতুন বানানো এড়াতে)
terraform state rm aws_s3_bucket.old          # Terraform-এর তত্ত্বাবধান থেকে সরাও (আসল জিনিস মোছে না)
terraform import aws_s3_bucket.legacy my-old-bucket   # হাতে বানানো জিনিস Terraform-এ আনো
```

আধুনিক পদ্ধতি: code-এ `import` ও `moved` block লিখে, যাতে এটাও review হয়:

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "my-old-bucket"
}

moved {
  from = aws_instance.a
  to   = aws_instance.b
}
```

### Drift

কেউ console থেকে হাতে কিছু বদলালে code ও বাস্তবের মধ্যে ফারাক হয়, একে বলে **drift**। `terraform plan` সেটা দেখাবে (`~` চিহ্ন)। নিয়মিত (যেমন প্রতি রাতে CI-তে) `plan` চালিয়ে drift ধরুন।

---

## 14.7 Module: পুনর্ব্যবহারযোগ্য blueprint

একই VPC কাঠামো dev, staging, prod তিন জায়গায় লাগবে। Copy-paste না করে **module** বানান।

```
infra/
├── modules/
│   └── web-stack/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── envs/
    ├── dev/main.tf
    └── prod/main.tf
```

`envs/prod/main.tf`:

```hcl
module "web" {
  source         = "../../modules/web-stack"
  environment    = "prod"
  instance_count = 3
  allowed_cidrs  = ["0.0.0.0/0"]
}

output "ips" {
  value = module.web.web_ips
}
```

**Public module** (Terraform Registry থেকে, হাজারো মানুষ পরীক্ষা করেছে):

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"                       # সবসময় version pin করুন
  name = "shop-prod"
  cidr = "10.0.0.0/16"
  azs             = ["ap-southeast-1a", "ap-southeast-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = true                 # খরচ বাঁচাতে (prod-এ প্রতি AZ-এ একটা ভালো)
}
```

💡 পরিবেশ আলাদা করার দুই পদ্ধতি: **আলাদা folder** (`envs/dev`, `envs/prod`, প্রতিটির আলাদা state; সবচেয়ে পরিষ্কার, সুপারিশকৃত) অথবা **workspace** (`terraform workspace new prod`; ছোট project-এ ঠিক আছে)।

---

## 14.8 Team-এ Terraform: CI/CD ও নিরাপত্তা

আদর্শ workflow:

```
Developer: branch-এ .tf বদলায় → PR খোলে
     │
     ▼
CI: fmt -check → validate → tflint → checkov/trivy (security) → plan
     │      (plan output PR-এ comment হিসেবে)
     ▼
Reviewer plan পড়ে approve করে → merge
     │
     ▼
CD: main-এ apply (production-এ manual approval)
```

```yaml
# .github/workflows/terraform.yml (সংক্ষেপে)
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate
      - run: terraform plan -input=false -no-color -out=tfplan
```

| Tool | কাজ |
|---|---|
| `tflint` | ভুল instance type, অব্যবহৃত variable ইত্যাদি ধরে |
| `checkov` / `trivy config .` | Security ভুল: public S3, খোলা SSH, encryption নেই |
| `terraform-docs` | Module-এর README নিজে নিজে বানায় |
| `infracost` | PR-এ দেখায় এই পরিবর্তনে মাসে কত খরচ বাড়বে |
| Atlantis / HCP Terraform / Spacelift | PR-ভিত্তিক Terraform automation platform |

### Secret

```hcl
variable "db_password" {
  type      = string
  sensitive = true          # plan/output-এ লুকানো থাকবে
}
```

আরও ভালো: password Terraform-এ না দিয়ে AWS Secrets Manager-এ রাখুন, অথবা RDS-কে নিজে password বানাতে দিন (`manage_master_user_password = true`)।

### Lifecycle সুরক্ষা

```hcl
resource "aws_db_instance" "main" {
  # ...
  lifecycle {
    prevent_destroy = true        # ভুল করে destroy-এর চেষ্টা করলে error দেবে
    ignore_changes  = [tags["LastModifiedBy"]]   # এই পরিবর্তন উপেক্ষা করো
  }
}
```

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] IaC কেন দরকার ও declarative-এর মানে বলতে
- [ ] `init → plan → apply → destroy` workflow চালাতে ও plan-এর `+ ~ - -/+` পড়তে
- [ ] Variable, output, locals, data source, `count`, `for_each` ব্যবহার করতে
- [ ] VPC + subnet + security group + EC2 Terraform দিয়ে বানাতে
- [ ] State কী, কেন remote backend ও locking দরকার বলতে
- [ ] `import`, `moved`, `state mv` দিয়ে state সামলাতে
- [ ] Module বানিয়ে dev/prod আলাদা করতে
- [ ] Terraform-এর জন্য PR-ভিত্তিক CI pipeline design করতে

## 🧪 Practice

1. 14.5-এর VPC + web server বানান, browser-এ দেখুন, `destroy` করুন।
2. `instance_count` ১ থেকে ৩ করুন, `plan`-এ শুধু `2 to add` দেখাচ্ছে কিনা মিলিয়ে নিন।
3. Console-এ হাতে security group-এ একটা rule যোগ করুন, তারপর `terraform plan` চালিয়ে drift দেখুন।
4. State-কে S3 backend-এ সরান (bucket আগে হাতে বা আলাদা Terraform দিয়ে বানান)।
5. Code-কে `modules/web-stack` বানিয়ে `envs/dev` ও `envs/prod` থেকে ব্যবহার করুন।
6. `trivy config .` বা `checkov -d .` চালিয়ে security warning গুলো ঠিক করুন।
7. সবশেষে সব `destroy` করুন ও AWS console-এ যাচাই করুন।

---

[⬅ পূর্ববর্তী: Cloud ও AWS](13-cloud-aws-fundamentals.md) | [Course home](README.md) | [পরবর্তী: Ansible ➡](15-ansible.md)
