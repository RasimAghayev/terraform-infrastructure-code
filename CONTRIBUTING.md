# Contributing to terraform-infrastructure-code

Thank you for your interest in contributing to terraform-infrastructure-code! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/terraform-infrastructure-code.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/terraform-infrastructure-code.git
cd terraform-infrastructure-code

# Install tools
# terraform, terragrunt, tfsec, checkov, infracost, terraform-docs
```

## Code Standards

### Terraform Style Guide

- Follow [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)
- Use `terraform fmt` for formatting
- Pin provider versions
- Use semantic versioning for modules
- Validate inputs with `validation` blocks
- Document all inputs/outputs with descriptions

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New module or feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add AWS EKS managed node group module`

### Testing

- Format: `terraform fmt -recursive -check`
- Validate: `terraform validate`
- Security: `tfsec .`, `checkov -d .`
- Cost: `infracost breakdown --path .`
- Policy: `opa eval -i plan.json -d policies/`
- Integration: Test in cloud sandbox

### Documentation

- Generate docs: `terraform-docs markdown table --output-file README.md ./modules/<module>`
- Update root README.md for new modules
- Include examples in module README

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Run all validation checks
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Terraform version and provider versions
- Include plan output (sanitized)
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.