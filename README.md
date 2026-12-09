# terraform-infrastructure-code

A comprehensive collection of Terraform modules and configurations for cloud infrastructure provisioning.

## Features

- Reusable Terraform modules for AWS, Azure, GCP
- Multi-environment support (dev, staging, prod)
- Terragrunt integration for DRY configurations
- Policy as Code (OPA/Rego, Sentinel)
- Cost estimation (Infracost)
- Security scanning (tfsec, checkov)
- Documentation generation (terraform-docs)

## Structure

```
.
├── modules/                 # Reusable Terraform modules
│   ├── aws/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── rds/
│   │   ├── s3/
│   │   └── iam/
│   ├── azure/
│   │   ├── vnet/
│   │   ├── aks/
│   │   └── storage/
│   └── gcp/
│       ├── vpc/
│       ├── gke/
│       └── cloudsql/
├── environments/            # Environment-specific configurations
│   ├── dev/
│   ├── staging/
│   └── prod/
├── terragrunt/              # Terragrunt configurations
├── policies/                # OPA/Rego policies
├── examples/                # Complete examples
└── scripts/                 # Helper scripts
```

## Quick Start

### Using Terraform Directly

```bash
cd environments/dev
terraform init
terraform plan
terraform apply
```

### Using Terragrunt (Recommended)

```bash
cd terragrunt/dev
terragrunt run-all plan
terragrunt run-all apply
```

## Modules

### AWS Modules

| Module | Description |
|--------|-------------|
| vpc | VPC with public/private subnets, NAT gateways |
| eks | EKS cluster with managed node groups |
| rds | RDS instance with backup, monitoring |
| s3 | S3 bucket with versioning, encryption |
| iam | IAM roles, policies, OIDC providers |

### Azure Modules

| Module | Description |
|--------|-------------|
| vnet | Virtual Network with subnets, peering |
| aks | AKS cluster with system/user node pools |
| storage | Storage account with containers |

### GCP Modules

| Module | Description |
|--------|-------------|
| vpc | VPC with subnets, Cloud NAT |
| gke | GKE cluster with node pools |
| cloudsql | Cloud SQL with replication, backups |

## Best Practices Implemented

- ✅ Module versioning with semantic versioning
- ✅ Input validation with variable validation
- ✅ Output documentation
- ✅ Remote state with locking
- ✅ Provider version pinning
- ✅ Naming conventions
- ✅ Tagging strategy
- ✅ Drift detection

## Development

### Prerequisites

- Terraform 1.6+
- Terragrunt 0.55+ (optional)
- AWS CLI / Azure CLI / gcloud
- tfsec, checkov, infracost

### Validation

```bash
# Format code
terraform fmt -recursive

# Validate syntax
terraform validate

# Security scan
tfsec .
checkov -d .

# Cost estimation
infracost breakdown --path .

# Policy check
opa eval -i plan.json -d policies/ "data.terraform.deny"
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.