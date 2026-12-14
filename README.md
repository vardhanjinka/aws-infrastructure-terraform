
# AWS Infrastructure Using Terraform

## Project Overview

This project provisions a secure Amazon S3 bucket using Terraform (Infrastructure as Code).

The infrastructure is deployed in the AWS Mumbai region (ap-south-1).

## AWS Services Used

- Amazon S3
- AWS IAM

## Technologies Used

- Terraform
- AWS CLI
- Ubuntu Linux
- Git and GitHub

## Infrastructure Features

1. S3 bucket creation
2. S3 bucket versioning enabled
3. Server-side encryption using AES256 (SSE-S3)
4. All four S3 public access block settings enabled
5. Bucket ownership enforced using BucketOwnerEnforced

## Project Structure

```text
aws-s3-terraform/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── .gitignore
├── .terraform.lock.hcl
└── README.md
```

## Terraform Commands

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Preview:

```bash
terraform plan
```

Deploy:

```bash
terraform apply
```

View outputs:

```bash
terraform output
```

## Security

- Public access blocked
- Server-side encryption enabled
- Versioning enabled
- Bucket ownership enforced
- Terraform state files excluded from Git

## AWS Region

ap-south-1

## Author

Vardhan Jinka

