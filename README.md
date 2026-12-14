
# Secure AWS S3 Infrastructure Using Terraform

## Project Overview
Automated provisioning of a secure AWS S3 bucket
using Terraform Infrastructure as Code.

## AWS Services
- Amazon S3

## Infrastructure Features
- S3 bucket provisioning
- Bucket versioning
- AES256 server-side encryption
- Public access blocking
- Bucket ownership enforcement
- Resource tagging

## Architecture
Ubuntu EC2
    |
    v
Terraform
    |
    v
AWS Provider
    |
    v
Amazon S3 Bucket

## AWS Configuration
Region: ap-south-1

## Terraform Files
- providers.tf
- variables.tf
- main.tf
- outputs.tf

## Deployment Commands

terraform init
terraform validate
terraform plan
terraform apply

## Verification
AWS CLI commands were used to verify
bucket security and object operations.

## Cleanup
terraform destroy

Note: Empty the S3 bucket, including all
object versions and delete markers, before
running terraform destroy.

