# Terraform AWS CI/CD Pipeline

Automated Infrastructure as Code (IaC) validation pipeline using **Terraform** and **GitHub Actions**. Every push or pull request to `main` automatically verifies formatting, initializes providers, and validates the Terraform configuration.

![Terraform CI/CD](https://github.com/heyjarvis99/terraform-aws-CICD-pipeline/actions/workflows/terraform.yml/badge.svg)

## What This Pipeline Does

1. **Checkout Code:** Pulls the latest repository changes on an `ubuntu-latest` runner.
2. **Setup Terraform:** Installs Terraform `1.9.8` using `hashicorp/setup-terraform`.
3. **Format Check:** Runs `terraform fmt -check` to enforce consistent HCL formatting.
4. **Initialize:** Runs `terraform init -backend=false` to verify provider configuration without requiring remote state credentials.
5. **Validate:** Runs `terraform validate` to catch syntax and configuration errors before deployment.

## Repository Structure

- `.github/workflows/terraform.yml` — GitHub Actions CI workflow
- `main.tf` — AWS provider & caller identity configuration
- `README.md` — Project documentation

## Prerequisites

- **Terraform** `>= 1.5.0`
- **Git** & a **GitHub** account
- **AWS CLI** (optional, required only if running `terraform plan` / `apply` locally)

## Local Usage

```bash
terraform fmt -check
terraform init -backend=false
terraform validate
