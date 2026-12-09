## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New module
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing module
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Policy addition/update
- [ ] Terragrunt configuration change
- [ ] CI/CD changes

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Format check: `terraform fmt -recursive -check`
- [ ] Validation: `terraform validate`
- [ ] Security scan: `tfsec .` and `checkov -d .`
- [ ] Cost estimation: `infracost breakdown --path .`
- [ ] Policy check: `opa eval -i plan.json -d policies/`
- [ ] Plan applies cleanly in test environment
- [ ] Documentation generated: `terraform-docs markdown table --output-file README.md ./modules/<module>`

## Checklist

- [ ] My code follows Terraform best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex Terraform logic
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new security warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] Provider versions are pinned
- [ ] Input variables have validation rules
- [ ] Outputs are documented
- [ ] Module follows semantic versioning

## Screenshots (if applicable)

## Additional Notes