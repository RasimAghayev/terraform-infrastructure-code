# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in any of our Terraform modules, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected module(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated module versions
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Terraform

- Pin provider versions in required_providers
- Use least privilege IAM policies
- Enable encryption at rest and in transit
- Use private endpoints where possible
- Implement network segmentation
- Scan with tfsec, checkov, terrascan
- Policy as Code with OPA/Rego
- Rotate secrets regularly
- Use dynamic secrets (Vault)
- Enable audit logging

## Scope

This security policy applies to all Terraform modules, Terragrunt configurations, and policies in this repository.