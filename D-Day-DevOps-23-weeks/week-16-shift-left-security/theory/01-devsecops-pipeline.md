# DevSecOps Pipeline: Shift-Left Security

## Table of Contents

1. [Introduction to Shift-Left Security](#introduction-to-shift-left-security)
2. [The DevSecOps Mindset](#the-devsecops-mindset)
3. [Static Application Security Testing (SAST)](#static-application-security-testing-sast)
4. [Dynamic Application Security Testing (DAST)](#dynamic-application-security-testing-dast)
5. [Software Composition Analysis (SCA)](#software-composition-analysis-sca)
6. [Secret Scanning](#secret-scanning)
7. [Building a Secure Pipeline](#building-a-secure-pipeline)

---

## Introduction to Shift-Left Security

### What is Shift-Left?

"Shift-left" refers to moving security testing earlier in the software development lifecycle (SDLC). Traditional security testing occurred late in development, making vulnerabilities expensive and time-consuming to fix.

```
Traditional Approach (Shift-Right):
┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────────┐
│  Plan  │─▶│  Code  │─▶│ Build  │─▶│ Deploy │─▶│  Security  │
└────────┘  └────────┘  └────────┘  └────────┘  └────────────┘
                                                      │
                                          Vulnerabilities found
                                          late = expensive fixes

Shift-Left Approach:
┌────────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│  Security  │─▶│  Code  │─▶│ Build  │─▶│  Test  │─▶│ Deploy │
└────────────┘  └────────┘  └────────┘  └────────┘  └────────┘
      │              │           │           │
   Threat        SAST/SCA    Container    DAST
   Modeling      Scanning    Scanning    Testing
```

### Cost of Fixing Vulnerabilities

| Stage | Relative Cost | Example |
|-------|---------------|---------|
| Design | 1x | $100 |
| Development | 6x | $600 |
| Testing | 15x | $1,500 |
| Production | 100x | $10,000 |

### Key Principles

1. **Security as Code**: Define security policies in version-controlled files
2. **Automation First**: Automate security testing in CI/CD
3. **Continuous Feedback**: Provide immediate security feedback to developers
4. **Shared Responsibility**: Security is everyone's responsibility
5. **Risk-Based Approach**: Prioritize based on risk, not just severity

---

## The DevSecOps Mindset

### Cultural Shift

DevSecOps requires a cultural transformation:

```
┌─────────────────────────────────────────────────────────────┐
│                    DevSecOps Culture                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Traditional                    DevSecOps                   │
│  ──────────                    ─────────                    │
│  Security = Blocker     ──▶    Security = Enabler          │
│  "No" Department        ──▶    Collaborative Partner       │
│  Manual Reviews         ──▶    Automated Guardrails        │
│  Compliance Checkbox    ──▶    Continuous Assurance        │
│  Blame Culture          ──▶    Learning Culture            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Security Champions Program

Embed security expertise within development teams:

```yaml
# security-champions.yaml
program:
  name: Security Champions
  structure:
    - role: Security Champion
      per_team: 1-2 developers
      responsibilities:
        - Triage security findings
        - Mentor team on secure coding
        - Liaison with security team
        - Review security-sensitive changes
      
    training:
      - Secure coding practices
      - OWASP Top 10
      - Tool-specific training
      - Threat modeling basics
    
    recognition:
      - Dedicated time allocation (10-20%)
      - Career development path
      - Community of practice meetings
```

---

## Static Application Security Testing (SAST)

### What is SAST?

SAST analyzes source code, bytecode, or binaries without executing the application. It identifies vulnerabilities by examining code patterns and data flows.

### How SAST Works

```
┌─────────────────────────────────────────────────────────────┐
│                    SAST Analysis Flow                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Source Code ──▶ Parser ──▶ AST ──▶ Analysis ──▶ Results   │
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐ │
│  │ def foo():│   │  Parse   │   │ Pattern  │   │ SQL Inj  │ │
│  │   query = │──▶│  into    │──▶│ Matching │──▶│ Line 42  │ │
│  │   "SELECT"│   │   AST    │   │ + Taint  │   │ HIGH     │ │
│  │   + input │   │          │   │ Analysis │   │          │ │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Semgrep: Modern SAST Tool

Semgrep is a fast, open-source SAST tool that supports multiple languages.

#### Installation

```bash
# Using pip
pip install semgrep

# Using Homebrew
brew install semgrep

# Using Docker
docker run --rm -v "${PWD}:/src" returntocorp/semgrep semgrep --config=auto
```

#### Basic Usage

```bash
# Run with auto-config (recommended rules)
semgrep --config=auto .

# Run specific rule packs
semgrep --config=p/security-audit .
semgrep --config=p/owasp-top-ten .
semgrep --config=p/secrets .

# Run with multiple configs
semgrep --config=p/security-audit --config=p/python .
```

#### Custom Semgrep Rules

```yaml
# .semgrep/custom-rules.yaml
rules:
  - id: hardcoded-password
    patterns:
      - pattern-either:
          - pattern: password = "..."
          - pattern: PASSWORD = "..."
          - pattern: passwd = "..."
    message: "Hardcoded password detected"
    languages: [python, javascript, java]
    severity: ERROR
    metadata:
      cwe: "CWE-798: Use of Hard-coded Credentials"
      owasp: "A07:2021 - Identification and Authentication Failures"

  - id: sql-injection
    patterns:
      - pattern-either:
          - pattern: |
              $QUERY = "..." + $INPUT + "..."
              $CURSOR.execute($QUERY)
          - pattern: |
              $CURSOR.execute("..." + $INPUT + "...")
    message: "Potential SQL injection vulnerability"
    languages: [python]
    severity: ERROR
    metadata:
      cwe: "CWE-89: SQL Injection"
      owasp: "A03:2021 - Injection"

  - id: insecure-deserialization
    pattern: pickle.loads($X)
    message: "Insecure deserialization with pickle"
    languages: [python]
    severity: WARNING
    fix: "Use json.loads() for untrusted data"
```

#### Semgrep in CI/CD

```yaml
# .github/workflows/semgrep.yml
name: Semgrep Security Scan

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  semgrep:
    runs-on: ubuntu-latest
    container:
      image: returntocorp/semgrep
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Semgrep
        run: |
          semgrep ci \
            --config=p/security-audit \
            --config=p/secrets \
            --sarif --output=semgrep.sarif
        env:
          SEMGREP_APP_TOKEN: ${{ secrets.SEMGREP_APP_TOKEN }}
      
      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: semgrep.sarif
        if: always()
```

### Common SAST Findings

| Vulnerability | CWE | Example |
|--------------|-----|---------|
| SQL Injection | CWE-89 | `query = "SELECT * FROM users WHERE id=" + user_input` |
| XSS | CWE-79 | `innerHTML = userInput` |
| Path Traversal | CWE-22 | `open("/data/" + filename)` |
| Command Injection | CWE-78 | `os.system("ping " + host)` |
| Hardcoded Secrets | CWE-798 | `api_key = "sk-1234567890"` |

---

## Dynamic Application Security Testing (DAST)

### What is DAST?

DAST tests running applications by simulating attacks. It finds vulnerabilities that only manifest at runtime.

### SAST vs DAST

| Aspect | SAST | DAST |
|--------|------|------|
| Testing Type | White-box | Black-box |
| When | Development | Testing/Staging |
| Requires | Source code | Running application |
| Finds | Code-level issues | Runtime vulnerabilities |
| False Positives | Higher | Lower |
| Coverage | All code paths | Reachable paths only |

### OWASP ZAP

OWASP ZAP (Zed Attack Proxy) is the most popular open-source DAST tool.

#### Installation

```bash
# Using Docker
docker pull owasp/zap2docker-stable

# Using Homebrew
brew install --cask owasp-zap
```

#### Baseline Scan

```bash
# Quick baseline scan
docker run -t owasp/zap2docker-stable zap-baseline.py \
  -t https://target-app.example.com \
  -r report.html

# With authentication
docker run -t owasp/zap2docker-stable zap-baseline.py \
  -t https://target-app.example.com \
  -r report.html \
  --auth-login-url https://target-app.example.com/login \
  --auth-username admin \
  --auth-password password
```

#### Full Scan

```bash
# Full active scan (more thorough, takes longer)
docker run -t owasp/zap2docker-stable zap-full-scan.py \
  -t https://target-app.example.com \
  -r full-report.html \
  -J full-report.json
```

#### ZAP in CI/CD

```yaml
# .github/workflows/dast.yml
name: DAST Scan

on:
  workflow_run:
    workflows: ["Deploy to Staging"]
    types: [completed]

jobs:
  zap-scan:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.9.0
        with:
          target: 'https://staging.example.com'
          rules_file_name: '.zap/rules.tsv'
          cmd_options: '-a'
      
      - name: Upload Report
        uses: actions/upload-artifact@v3
        with:
          name: zap-report
          path: report_html.html
```

#### ZAP Rules Configuration

```tsv
# .zap/rules.tsv
# Rule ID	Action	Description
10021	IGNORE	X-Content-Type-Options Header Missing
10038	WARN	Content Security Policy Header Not Set
40012	FAIL	Cross Site Scripting (Reflected)
40014	FAIL	Cross Site Scripting (Persistent)
40018	FAIL	SQL Injection
90022	FAIL	Application Error Disclosure
```

---

## Software Composition Analysis (SCA)

### What is SCA?

SCA identifies vulnerabilities in third-party dependencies and open-source components.

### Why SCA Matters

```
┌─────────────────────────────────────────────────────────────┐
│              Modern Application Composition                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                Your Code (10-20%)                    │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                      │   │
│  │           Open Source Dependencies (80-90%)          │   │
│  │                                                      │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐      │   │
│  │  │ npm  │ │ pip  │ │maven │ │ go   │ │ ...  │      │   │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘      │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Average application: 500+ dependencies                     │
│  New vulnerabilities: 20,000+ per year                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Dependency-Check (OWASP)

```bash
# Install
brew install dependency-check

# Scan a project
dependency-check --project "MyApp" --scan ./src --format HTML --out ./reports

# Scan with specific analyzers
dependency-check \
  --project "MyApp" \
  --scan . \
  --enableExperimental \
  --format JSON \
  --format HTML \
  --out ./reports
```

### Snyk

```bash
# Install
npm install -g snyk

# Authenticate
snyk auth

# Test for vulnerabilities
snyk test

# Monitor project (continuous monitoring)
snyk monitor

# Test container image
snyk container test nginx:latest

# Test IaC
snyk iac test ./terraform/
```

### GitHub Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  # Python dependencies
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    labels:
      - "dependencies"
      - "security"
    reviewers:
      - "security-team"
    
  # npm dependencies
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "daily"
    open-pull-requests-limit: 10
    ignore:
      - dependency-name: "lodash"
        versions: ["4.x"]
    
  # Docker base images
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
    
  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Vulnerability Databases

| Database | URL | Coverage |
|----------|-----|----------|
| NVD | nvd.nist.gov | Comprehensive CVE database |
| GitHub Advisory | github.com/advisories | GitHub ecosystem |
| OSV | osv.dev | Open Source Vulnerabilities |
| Snyk DB | snyk.io/vuln | Commercial + open source |

---

## Secret Scanning

### The Problem

```
┌─────────────────────────────────────────────────────────────┐
│                 Secrets in Code: The Risk                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Common Leaked Secrets:                                     │
│  • API keys (AWS, GCP, Azure)                              │
│  • Database credentials                                     │
│  • OAuth tokens                                            │
│  • Private keys (SSH, TLS)                                 │
│  • Webhook URLs                                            │
│                                                             │
│  Impact:                                                    │
│  • Data breaches                                           │
│  • Unauthorized access                                      │
│  • Financial loss (crypto mining)                          │
│  • Compliance violations                                    │
│                                                             │
│  Statistics:                                                │
│  • 6M+ secrets exposed on GitHub annually                  │
│  • Average time to exploit: < 1 minute                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Gitleaks

Gitleaks is a fast, open-source secret scanner.

#### Installation

```bash
# Homebrew
brew install gitleaks

# Go
go install github.com/gitleaks/gitleaks/v8@latest

# Docker
docker pull ghcr.io/gitleaks/gitleaks:latest
```

#### Usage

```bash
# Scan current directory
gitleaks detect --source . --verbose

# Scan git history
gitleaks detect --source . --verbose --log-opts="--all"

# Generate report
gitleaks detect --source . --report-format json --report-path gitleaks-report.json

# Scan specific commits
gitleaks detect --source . --log-opts="HEAD~10..HEAD"
```

#### Custom Configuration

```toml
# .gitleaks.toml
title = "Custom Gitleaks Config"

[extend]
useDefault = true

[[rules]]
id = "custom-api-key"
description = "Custom API Key Pattern"
regex = '''(?i)mycompany[_-]?api[_-]?key['\"]?\s*[:=]\s*['\"]?([a-zA-Z0-9]{32,})['\"]?'''
secretGroup = 1
entropy = 3.5
keywords = ["mycompany", "api", "key"]

[[rules]]
id = "internal-token"
description = "Internal Service Token"
regex = '''int_[a-zA-Z0-9]{40}'''
keywords = ["int_"]

[allowlist]
description = "Global allowlist"
paths = [
  '''\.gitleaks\.toml$''',
  '''(.*?)(jpg|gif|png|doc|pdf|bin)$''',
  '''vendor/''',
  '''node_modules/'''
]

regexes = [
  '''EXAMPLE_KEY''',
  '''test[_-]?key'''
]
```

#### Pre-commit Hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### GitHub Secret Scanning

```yaml
# Enable in repository settings or via API
# Settings > Code security and analysis > Secret scanning

# Custom patterns (GitHub Enterprise)
# .github/secret_scanning.yml
patterns:
  - name: "Internal API Key"
    pattern: "int_[a-zA-Z0-9]{40}"
    
  - name: "Database Connection String"
    pattern: "mongodb\\+srv://[^:]+:[^@]+@[^/]+/[^?]+"
```

### Trufflehog

```bash
# Install
brew install trufflehog

# Scan git repository
trufflehog git https://github.com/org/repo --only-verified

# Scan filesystem
trufflehog filesystem --directory=/path/to/code

# Scan with specific detectors
trufflehog git https://github.com/org/repo \
  --only-verified \
  --include-detectors="AWS,GitHub,Slack"
```

---

## Building a Secure Pipeline

### Complete Pipeline Architecture

```yaml
# .github/workflows/secure-pipeline.yml
name: Secure CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Stage 1: Secret Scanning
  secrets-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Gitleaks Scan
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # Stage 2: SAST
  sast:
    runs-on: ubuntu-latest
    needs: secrets-scan
    steps:
      - uses: actions/checkout@v4
      
      - name: Semgrep Scan
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/secrets
            p/owasp-top-ten

  # Stage 3: SCA
  sca:
    runs-on: ubuntu-latest
    needs: secrets-scan
    steps:
      - uses: actions/checkout@v4
      
      - name: Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'MyApp'
          path: '.'
          format: 'HTML'
          out: 'reports'
      
      - name: Upload Report
        uses: actions/upload-artifact@v3
        with:
          name: dependency-check-report
          path: reports/

  # Stage 4: Build and Scan Container
  build-scan:
    runs-on: ubuntu-latest
    needs: [sast, sca]
    outputs:
      digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Image
        id: build
        run: |
          docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} .
          echo "digest=$(docker inspect --format='{{index .RepoDigests 0}}' ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }})" >> $GITHUB_OUTPUT
      
      - name: Trivy Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: '${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      
      - name: Upload Trivy Results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  # Stage 5: Sign Image
  sign:
    runs-on: ubuntu-latest
    needs: build-scan
    if: github.event_name != 'pull_request'
    steps:
      - name: Sign Image
        run: |
          cosign sign --yes ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ needs.build-scan.outputs.digest }}
        env:
          COSIGN_EXPERIMENTAL: 1

  # Stage 6: Deploy to Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: sign
    environment: staging
    steps:
      - name: Deploy
        run: |
          # Deploy to staging environment
          echo "Deploying to staging..."

  # Stage 7: DAST
  dast:
    runs-on: ubuntu-latest
    needs: deploy-staging
    steps:
      - name: ZAP Scan
        uses: zaproxy/action-baseline@v0.9.0
        with:
          target: 'https://staging.example.com'
```

### Security Gates

```yaml
# Define quality gates
security_gates:
  sast:
    critical: 0      # Zero critical findings allowed
    high: 5          # Max 5 high findings
    medium: 20       # Max 20 medium findings
    
  sca:
    critical: 0
    high: 0          # No high vulnerabilities in dependencies
    
  container:
    critical: 0
    high: 0
    
  dast:
    high: 0
    medium: 10
```

### Metrics and Reporting

```yaml
# Security metrics to track
metrics:
  - name: mean_time_to_remediate
    description: Average time to fix vulnerabilities
    target: "< 7 days for critical, < 30 days for high"
    
  - name: vulnerability_escape_rate
    description: Vulnerabilities found in production vs development
    target: "< 5%"
    
  - name: security_debt
    description: Total open security findings
    target: "Decreasing trend"
    
  - name: scan_coverage
    description: Percentage of code/containers scanned
    target: "100%"
```

---

## Summary

### Key Takeaways

1. **Shift-left** moves security earlier, reducing costs and improving quality
2. **SAST** finds code-level vulnerabilities without running the application
3. **DAST** tests running applications for runtime vulnerabilities
4. **SCA** identifies vulnerable dependencies
5. **Secret scanning** prevents credential leaks
6. **Automation** is essential for consistent security testing

### Tool Selection Guide

| Need | Recommended Tool | Alternative |
|------|-----------------|-------------|
| SAST | Semgrep | SonarQube, CodeQL |
| DAST | OWASP ZAP | Burp Suite, Nuclei |
| SCA | Snyk | Dependabot, OWASP DC |
| Secrets | Gitleaks | Trufflehog, detect-secrets |
| Container | Trivy | Grype, Clair |

### Next Steps

1. Complete the hands-on lab to build a secure pipeline
2. Learn about container security in the next theory module
3. Practice writing custom security rules
