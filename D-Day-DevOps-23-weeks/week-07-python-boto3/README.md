# Week 7: Python Foundations + Boto3

## Overview

This week introduces Python as the primary scripting language for DevOps automation, with a deep focus on AWS SDK (Boto3) for infrastructure management.

## Learning Objectives

By the end of this week, you will be able to:

- Set up Python development environments for DevOps work
- Use Python data structures effectively for infrastructure data
- Execute system commands and manage processes with os/subprocess
- Parse and generate JSON/YAML configuration files
- Understand Boto3 architecture: sessions, clients, and resources
- Handle pagination and errors in AWS API calls
- Build production-ready CLI tools for AWS auditing

## Prerequisites

- AWS account with programmatic access configured
- Python 3.9+ installed
- Basic understanding of AWS services (EC2, S3, RDS)
- Familiarity with command-line interfaces

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-python-devops.md](theory/01-python-devops.md) | Python for DevOps Engineers | 3-4 hours |
| [02-boto3-deep-dive.md](theory/02-boto3-deep-dive.md) | Boto3 Deep Dive | 3-4 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-aws-audit-cli.md](labs/lab-01-aws-audit-cli.md) | Build AWS Audit CLI Tool | 4-5 hours |

## Key Technologies

- **Python 3.9+**: Core scripting language
- **Boto3**: AWS SDK for Python
- **Click/Typer**: CLI framework
- **PyYAML**: YAML parsing
- **Rich**: Terminal formatting

## Week Schedule

### Day 1-2: Python Foundations
- Environment setup (pyenv, venv, poetry)
- Data structures for infrastructure data
- File operations and JSON/YAML handling

### Day 3-4: Boto3 Mastery
- Sessions and credential management
- Clients vs Resources API
- Pagination patterns
- Error handling and retries

### Day 5-7: Hands-on Lab
- Build multi-region AWS audit CLI
- Scan EC2, S3, RDS resources
- Generate compliance reports

## Assessment Criteria

- [ ] Python environment properly configured
- [ ] Understanding of Boto3 session management
- [ ] Ability to handle AWS API pagination
- [ ] Working CLI tool that audits AWS resources
- [ ] Proper error handling and logging

## Resources

### Documentation
- [Python Official Documentation](https://docs.python.org/3/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [AWS SDK Examples](https://github.com/awsdocs/aws-doc-sdk-examples)

### Tools
- [pyenv](https://github.com/pyenv/pyenv) - Python version management
- [Poetry](https://python-poetry.org/) - Dependency management
- [Rich](https://rich.readthedocs.io/) - Terminal formatting

## Next Week Preview

Week 8 covers AWS Lambda and serverless architecture, where you'll apply your Python and Boto3 skills to build event-driven automation.
