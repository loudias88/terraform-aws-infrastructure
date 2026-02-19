# Terraform AWS Infrastructure

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6-purple?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Production--Ready-orange?logo=amazonwebservices)
![License](https://img.shields.io/badge/License-MIT-green)
![CI](https://img.shields.io/badge/CI-Passing-brightgreen)

Production-ready AWS infrastructure managed with Terraform. Provides a complete, modular infrastructure setup following AWS Well-Architected Framework best practices, with support for multiple environments and secure state management.

## Table of Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Modules](#modules)
- [Environments](#environments)
- [State Management](#state-management)
- [Makefile Commands](#makefile-commands)
- [Tagging Strategy](#tagging-strategy)
- [Pre-commit Hooks](#pre-commit-hooks)
- [CI/CD](#cicd)
- [Contributing](#contributing)
- [License](#license)

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          AWS Account                            │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                     VPC (10.0.0.0/16)                     │  │
│  │                                                           │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │  │
│  │  │   AZ-1a     │  │   AZ-1b     │  │   AZ-1c     │      │  │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │      │  │
│  │  │ │ Public  │ │  │ │ Public  │ │  │ │ Public  │ │      │  │
│  │  │ │ Subnet  │ │  │ │ Subnet  │ │  │ │ Subnet  │ │      │  │
│  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │      │  │
│  │  │ ┌────▼────┐ │  │ ┌────▼────┐ │  │ ┌────▼────┐ │      │  │
│  │  │ │  NAT GW │ │  │ │  NAT GW │ │  │ │  NAT GW │ │      │  │
│  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │      │  │
│  │  │ ┌────▼────┐ │  │ ┌────▼────┐ │  │ ┌────▼────┐ │      │  │
│  │  │ │ Private │ │  │ │ Private │ │  │ │ Private │ │      │  │
│  │  │ │ Subnet  │ │  │ │ Subnet  │ │  │ │ Subnet  │ │      │  │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │      │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘      │  │
│  │                                                           │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │              EKS Cluster (Private)                │    │  │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │    │  │
│  │  │  │ Node     │  │ Node     │  │ Node     │       │    │  │
│  │  │  │ Group 1  │  │ Group 2  │  │ Group 3  │       │    │  │
│  │  │  └──────────┘  └──────────┘  └──────────┘       │    │  │
│  │  │  IRSA enabled                                    │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │ RDS Primary  │  │  S3 Buckets  │  │   Secrets    │   │  │
│  │  │ (Multi-AZ)   │  │ (Encrypted)  │  │   Manager    │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- [Terraform](https://www.terraform.io/downloads) >= 1.6.0
- [AWS CLI](https://aws.amazon.com/cli/) v2 configured with appropriate credentials
- [kubectl](https://kubernetes.io/docs/tasks/tools/) for EKS cluster management
- [pre-commit](https://pre-commit.com/) for git hooks
- AWS account with appropriate IAM permissions
- S3 bucket and DynamoDB table for Terraform state

## Project Structure

```
terraform-aws-infrastructure/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── eks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── irsa.tf
│   │   └── README.md
│   ├── rds/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── s3/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── iam/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   └── security-groups/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── README.md
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   ├── backend.tf
│   │   └── providers.tf
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
├── Makefile
├── .pre-commit-config.yaml
├── .gitignore
└── README.md
```

## Quick Start

```bash
git clone https://github.com/yourusername/terraform-aws-infrastructure.git
cd terraform-aws-infrastructure

pre-commit install

make init ENV=dev
make plan ENV=dev
make apply ENV=dev
```

## Modules

| Module | Description | Key Resources |
|--------|-------------|---------------|
| **vpc** | Multi-AZ VPC with public/private subnets | VPC, Subnets, NAT Gateways, Route Tables, IGW |
| **eks** | Managed Kubernetes cluster with IRSA | EKS Cluster, Node Groups, OIDC Provider, IRSA Roles |
| **rds** | PostgreSQL database with high availability | RDS Instance, Subnet Group, Parameter Group, Secrets Manager |
| **s3** | Encrypted storage with lifecycle management | S3 Bucket, Bucket Policy, Lifecycle Rules, Versioning |
| **iam** | IAM roles and policies (least privilege) | IAM Roles, Policies, Instance Profiles |
| **security-groups** | Network access control | Security Groups, Ingress/Egress Rules |

## Environments

| Environment | Description | CIDR Block |
|-------------|-------------|------------|
| **dev** | Development environment | 10.0.0.0/16 |
| **staging** | Pre-production testing | 10.1.0.0/16 |
| **prod** | Production workloads | 10.2.0.0/16 |

Each environment has isolated state and configuration via separate `terraform.tfvars` files.

## State Management

Terraform state is stored remotely in S3 with DynamoDB for state locking:

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "aws-infrastructure/dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

## Makefile Commands

| Command | Description |
|---------|-------------|
| `make init ENV=<env>` | Initialize Terraform for the specified environment |
| `make plan ENV=<env>` | Generate execution plan |
| `make apply ENV=<env>` | Apply infrastructure changes |
| `make destroy ENV=<env>` | Destroy all infrastructure (requires confirmation) |
| `make fmt` | Format all Terraform files |
| `make validate` | Validate Terraform configuration |
| `make lint` | Run tflint on all modules |
| `make docs` | Generate module documentation |

## Tagging Strategy

All resources are tagged with the following standard tags:

| Tag | Description | Example |
|-----|-------------|---------|
| `Environment` | Deployment environment | `dev`, `staging`, `prod` |
| `Project` | Project identifier | `aws-infrastructure` |
| `ManagedBy` | Management tool | `terraform` |
| `Owner` | Team or individual owner | `platform-team` |
| `CostCenter` | Cost allocation identifier | `engineering` |

## Pre-commit Hooks

- `terraform fmt` - Automatic formatting
- `terraform validate` - Configuration validation
- `tflint` - Terraform linting
- `checkov` - Security scanning
- `terraform-docs` - Documentation generation

## CI/CD

- **Pull Request**: `terraform fmt`, `validate`, `plan` on all environments
- **Main Branch**: Automatic `apply` for dev, manual approval for staging/prod
- **Security**: Checkov and tfsec scanning on every PR

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-module`)
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
