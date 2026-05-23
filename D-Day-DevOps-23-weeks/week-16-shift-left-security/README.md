# Week 16: Shift Left Security

## Overview

This week introduces the "shift left" security paradigm, where security testing moves earlier in the development lifecycle. You'll learn to integrate security tools directly into CI/CD pipelines, scan containers for vulnerabilities, and establish a security-first development culture.

## Learning Objectives

By the end of this week, you will be able to:

- Understand and implement the shift-left security mindset
- Configure SAST, DAST, and SCA tools in CI/CD pipelines
- Scan container images for vulnerabilities using Trivy
- Sign and verify container images with Cosign
- Generate and analyze Software Bill of Materials (SBOM)
- Use Checkov for Infrastructure as Code security scanning
- Detect and prevent secrets from being committed to repositories

## Prerequisites

- Completed Weeks 1-15 (especially CI/CD and Kubernetes content)
- GitHub account with Actions enabled
- Docker installed locally
- Basic understanding of YAML and CI/CD concepts

## Content Structure

### Theory

| File | Topics Covered | Duration |
|------|----------------|----------|
| [01-devsecops-pipeline.md](theory/01-devsecops-pipeline.md) | SAST, DAST, SCA, Secret Scanning, Shift-Left Mindset | 2 hours |
| [02-container-security.md](theory/02-container-security.md) | Trivy, Cosign, SBOM with Syft, Checkov | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-secure-pipeline.md](labs/lab-01-secure-pipeline.md) | Build secure CI/CD with Semgrep, Trivy, Cosign, Checkov | 3 hours |

## Key Tools Covered

| Tool | Purpose | Category |
|------|---------|----------|
| Semgrep | Static Application Security Testing (SAST) | Code Analysis |
| Trivy | Container and IaC vulnerability scanning | Vulnerability Scanner |
| Cosign | Container image signing and verification | Supply Chain Security |
| Syft | SBOM generation | Supply Chain Security |
| Checkov | Infrastructure as Code security scanning | IaC Security |
| Gitleaks | Secret detection in repositories | Secret Scanning |
| OWASP ZAP | Dynamic Application Security Testing (DAST) | Runtime Testing |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Shift-Left Security Pipeline                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │   Code   │──▶│  Build   │──▶│   Test   │──▶│  Deploy  │──▶│ Monitor  │  │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘  │
│       │              │              │              │              │         │
│       ▼              ▼              ▼              ▼              ▼         │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │ Gitleaks │   │  Trivy   │   │   DAST   │   │ Checkov  │   │  Falco   │  │
│  │ Semgrep  │   │  Cosign  │   │ OWASP ZAP│   │ Kyverno  │   │ Runtime  │  │
│  │   SCA    │   │   Syft   │   │          │   │          │   │          │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│                                                                             │
│  ◀─────────────────── SHIFT LEFT ───────────────────▶                      │
│  Earlier Detection = Lower Cost = Better Security                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Study Schedule

| Day | Focus Area | Activities |
|-----|------------|------------|
| Day 1 | DevSecOps Fundamentals | Read theory/01, understand SAST/DAST/SCA |
| Day 2 | Container Security | Read theory/02, explore Trivy and Cosign |
| Day 3-4 | Hands-on Lab | Complete lab-01, build secure pipeline |
| Day 5 | Review & Practice | Review concepts, experiment with tools |

## Quick Reference Commands

```bash
# Trivy - Scan container image
trivy image nginx:latest

# Trivy - Scan filesystem
trivy fs --security-checks vuln,secret,config .

# Cosign - Sign image
cosign sign --key cosign.key myregistry/myimage:tag

# Cosign - Verify image
cosign verify --key cosign.pub myregistry/myimage:tag

# Syft - Generate SBOM
syft myregistry/myimage:tag -o spdx-json > sbom.json

# Checkov - Scan Terraform
checkov -d ./terraform

# Gitleaks - Scan repository
gitleaks detect --source . --verbose

# Semgrep - Run security rules
semgrep --config=p/security-audit .
```

## Resources

### Documentation
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
- [Cosign Documentation](https://docs.sigstore.dev/cosign/overview/)
- [Semgrep Documentation](https://semgrep.dev/docs/)
- [Checkov Documentation](https://www.checkov.io/1.Welcome/Quick%20Start.html)
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)

### Additional Reading
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [CIS Software Supply Chain Security Guide](https://www.cisecurity.org/benchmark/software_supply_chain)
- [SLSA Framework](https://slsa.dev/)

## Assessment Checklist

- [ ] Can explain the shift-left security concept and its benefits
- [ ] Understand differences between SAST, DAST, and SCA
- [ ] Can configure Trivy for container scanning
- [ ] Can sign and verify images with Cosign
- [ ] Can generate and interpret SBOMs
- [ ] Can use Checkov for IaC security scanning
- [ ] Successfully built a secure CI/CD pipeline with multiple security gates
