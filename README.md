# 🚀 Terraform Lab 01 - Launch an AWS EC2 Instance using Terraform

## 📌 Project Overview

This project demonstrates how to provision an AWS EC2 instance using **Terraform** from a **local Windows machine** using **Visual Studio Code**.

Instead of manually creating resources from the AWS Console, Infrastructure as Code (IaC) is used to automate the provisioning process.

---

# 🛠 Technologies Used

- Terraform v1.15.7
- AWS CLI v2
- AWS EC2
- AWS IAM
- Visual Studio Code
- Git
- Windows 11

---

# 📁 Project Structure

```
Lab-01-EC2/
│
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── main.tf
├── outputs.tf
├── .gitignore
└── README.md
```

---

# 📖 Learning Objectives

During this lab, I learned:

- Installing Terraform
- Installing AWS CLI
- Configuring AWS CLI
- Creating an IAM User
- Understanding AWS Authentication
- Using Variables
- Creating Resources
- Creating Security Groups
- Using Outputs
- Running Terraform from VS Code
- Understanding the Terraform Workflow

---

# Step 1 - Install Terraform

Download Terraform from:

https://developer.hashicorp.com/terraform/downloads

Verify installation:

```bash
terraform --version
```

Example:

```
Terraform v1.15.7
```

---

# Step 2 - Install AWS CLI

Download AWS CLI:

https://aws.amazon.com/cli/

Verify installation:

```bash
aws --version
```

Example:

```
aws-cli/2.35.x
```

---

# Step 3 - Install Git

Verify Git installation:

```bash
git --version
```

---

# Step 4 - Create IAM User

Created an IAM User named:

```
terraform-user
```

Attached Policy:

```
AdministratorAccess
```

Created:

- Access Key
- Secret Access Key

Configured AWS CLI:

```bash
aws configure
```

Verified:

```bash
aws sts get-caller-identity
```

Output:

```
{
    "Account": "xxxxxxxxxxxx",
    "Arn": "arn:aws:iam::<account-id>:user/terraform-user"
}
```

---

# Step 5 - Create Terraform Project

Created a new folder:

```
Lab-01-EC2
```

Opened the folder using Visual Studio Code.

---

# Step 6 - Create Terraform Files

Created the following files:

```
providers.tf
variables.tf
terraform.tfvars
main.tf
outputs.tf
.gitignore
```

---

# providers.tf

Configured:

- Terraform Version
- AWS Provider
- AWS Region

Example:

```hcl
terraform {
  required_version = ">= 1.15.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

---

# variables.tf

Created variables for:

- AWS Region
- AMI ID
- Instance Type
- Key Pair

Example:

```hcl
variable "aws_region" {
  type = string
}
```

---

# terraform.tfvars

Assigned values to variables.

Example:

```hcl
aws_region    = "ap-southeast-2"
ami_id        = "ami-xxxxxxxx"
instance_type = "t3.micro"
key_pair_name = "linux"
```

---

# main.tf

Created:

- Security Group
- EC2 Instance

Configured:

- SSH (22)
- HTTP (80)

Attached:

- Existing Key Pair
- Terraform-created Security Group

Used Variables instead of hardcoded values.

---

# outputs.tf

Displayed:

- EC2 Instance ID
- Public IP
- Public DNS

Example:

```hcl
output "public_ip" {
  value = aws_instance.my_first_instance.public_ip
}
```

---

# .gitignore

Ignored:

```
.terraform/
*.tfstate
*.tfstate.*
crash.log
```

---

# Terraform Workflow

### Format

```bash
terraform fmt
```

Formats Terraform code.

---

### Initialize

```bash
terraform init
```

Purpose:

- Downloads AWS Provider
- Creates `.terraform` directory
- Creates `.terraform.lock.hcl`

---

### Validate

```bash
terraform validate
```

Checks Terraform syntax and configuration.

---

### Plan

```bash
terraform plan
```

Displays execution plan without creating resources.

Example:

```
Plan: 2 to add, 0 to change, 0 to destroy
```

Resources:

- Security Group
- EC2 Instance

---

### Apply

```bash
terraform apply
```

Creates AWS resources.

Terraform automatically:

- Created Security Group
- Created EC2 Instance
- Attached Security Group
- Displayed Outputs

---

### Destroy

```bash
terraform destroy
```

Deletes all resources managed by Terraform.

---

# AWS Resources Created

- EC2 Instance
- Security Group

---

# Concepts Learned

## Infrastructure as Code (IaC)

Infrastructure is defined using code instead of manual AWS Console operations.

---

## Provider

The AWS Provider enables Terraform to communicate with AWS services.

---

## Variables

Variables make Terraform configurations reusable and easier to maintain.

---

## Resource

Resources represent AWS services such as:

- EC2
- Security Group
- S3
- VPC

---

## Outputs

Outputs display useful information after deployment.

Examples:

- Public IP
- Public DNS
- Instance ID

---

## Dependency Graph

Terraform automatically understands resource dependencies.

Example:

```
Security Group
       │
       ▼
EC2 Instance
```

No manual ordering is required.

---

## State File

Terraform stores infrastructure information inside:

```
terraform.tfstate
```

This allows Terraform to compare:

- Current Infrastructure
- Desired Infrastructure

---

# Commands Used

```bash
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

---

# Outcome

Successfully provisioned an AWS EC2 instance using Terraform from a local Windows machine through Visual Studio Code.

The project demonstrates Infrastructure as Code (IaC) principles using Terraform and AWS.

---

# Author

**Nithishpavan N K**

Learning DevOps | AWS | Terraform | Docker | Linux | Jenkins
