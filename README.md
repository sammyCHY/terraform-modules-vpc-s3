# Terraform Modules: AWS VPC and S3

A Terraform learning project that explores reusable modules for AWS networking and an S3 bucket, with an S3 backend configuration for Terraform state.

## Concepts demonstrated

- Reusable Terraform module structure.
- AWS VPC and S3 resource configuration.
- Remote state configuration using an S3 backend.

Inspect the module inputs and outputs before applying. Backend infrastructure, including the state bucket and any required lock mechanism, must exist and be configured for the Terraform version and AWS provider used by this repository.

## Prerequisites

- Terraform installed.
- AWS CLI configured with a profile or environment-based credentials.
- An AWS region and backend resources configured without committing secrets.

## Typical workflow

From the Terraform project directory:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan before applying. Provisioned AWS resources may incur charges. When finished, review the destroy plan and remove only resources created for this exercise.

## Security notes

Use encrypted remote state with restricted access. Terraform state can contain sensitive values; do not commit state files, credentials, or populated variable files.

## Project context

This is a portfolio/learning exercise, not a claim of production infrastructure.
