# Terraform Fundamentals

## Table of Contents

1. [Introduction to Infrastructure as Code](#introduction-to-infrastructure-as-code)
2. [Terraform Architecture](#terraform-architecture)
3. [Providers](#providers)
4. [Resources](#resources)
5. [State Management](#state-management)
6. [Variables and Outputs](#variables-and-outputs)
7. [Modules](#modules)
8. [Best Practices](#best-practices)

---

## Introduction to Infrastructure as Code

### What is IaC?

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes.

### Benefits of IaC

| Benefit | Description |
|---------|-------------|
| **Version Control** | Track changes, review history, collaborate |
| **Consistency** | Same configuration = same infrastructure |
| **Automation** | Reduce manual errors, increase speed |
| **Documentation** | Code serves as documentation |
| **Reusability** | Create modules for common patterns |

### Terraform vs Other IaC Tools

| Feature | Terraform | CloudFormation | Pulumi |
|---------|-----------|----------------|--------|
| Multi-cloud | ✅ | ❌ (AWS only) | ✅ |
| Language | HCL | YAML/JSON | Python/TS/Go |
| State | External | Managed by AWS | External |
| Learning Curve | Medium | Medium | Higher |

---

## Terraform Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Terraform CLI                             │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Config    │  │    State    │  │  Providers  │         │
│  │   Files     │  │    File     │  │             │         │
│  │  (.tf)      │  │ (.tfstate)  │  │  (plugins)  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Cloud Providers                           │
│         AWS    │    Azure    │    GCP    │    Others        │
└─────────────────────────────────────────────────────────────┘
```

### Terraform Workflow

```bash
# 1. Write configuration
vim main.tf

# 2. Initialize working directory
terraform init

# 3. Preview changes
terraform plan

# 4. Apply changes
terraform apply

# 5. Destroy when done
terraform destroy
```

---

## Providers

### What are Providers?

Providers are plugins that Terraform uses to interact with cloud platforms, SaaS providers, and other APIs.

### AWS Provider Configuration

```hcl
# Basic provider configuration
terraform {
  required_version = ">= 1.5.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
  
  default_tags {
    tags = {
      Environment = "dev"
      ManagedBy   = "terraform"
      Project     = "devops-bootcamp"
    }
  }
}
```

### Multiple Provider Configurations

```hcl
# Default provider (us-east-1)
provider "aws" {
  region = "us-east-1"
  alias  = "primary"
}

# Secondary region for DR
provider "aws" {
  region = "us-west-2"
  alias  = "dr"
}

# Use specific provider
resource "aws_s3_bucket" "primary_bucket" {
  provider = aws.primary
  bucket   = "my-primary-bucket"
}

resource "aws_s3_bucket" "dr_bucket" {
  provider = aws.dr
  bucket   = "my-dr-bucket"
}
```

### Provider Authentication

```hcl
# Method 1: Environment variables (recommended)
# export AWS_ACCESS_KEY_ID="your-access-key"
# export AWS_SECRET_ACCESS_KEY="your-secret-key"
# export AWS_REGION="us-east-1"

# Method 2: Shared credentials file
provider "aws" {
  region                   = "us-east-1"
  shared_credentials_files = ["~/.aws/credentials"]
  profile                  = "devops-bootcamp"
}

# Method 3: Assume role (for cross-account)
provider "aws" {
  region = "us-east-1"
  
  assume_role {
    role_arn     = "arn:aws:iam::ACCOUNT_ID:role/TerraformRole"
    session_name = "terraform-session"
  }
}
```

---

## Resources

### Resource Syntax

```hcl
resource "<PROVIDER>_<TYPE>" "<NAME>" {
  # Configuration arguments
  argument1 = value1
  argument2 = value2
  
  # Nested block
  nested_block {
    nested_argument = value
  }
}
```

### Common AWS Resources

#### VPC

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-subnet-${count.index + 1}"
    Type = "public"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "main-igw"
  }
}
```

#### Security Group

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    description = "HTTPS from anywhere"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    description = "Allow all outbound"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "web-sg"
  }
}
```

#### EC2 Instance

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
  
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public[0].id
  vpc_security_group_ids = [aws_security_group.web.id]
  
  user_data = <<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Hello from Terraform!</h1>" > /var/www/html/index.html
  EOF
  
  tags = {
    Name = "web-server"
  }
}
```

### Resource Dependencies

```hcl
# Implicit dependency (Terraform detects automatically)
resource "aws_instance" "web" {
  subnet_id = aws_subnet.public.id  # Depends on subnet
}

# Explicit dependency (when needed)
resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  
  depends_on = [
    aws_internet_gateway.main,
    aws_nat_gateway.main
  ]
}
```

---

## State Management

### What is Terraform State?

State is how Terraform tracks the resources it manages. It maps configuration to real-world resources.

### Local State (Default)

```bash
# State file created locally
terraform apply
ls -la terraform.tfstate
```

### Remote State with S3

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "environments/dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

### Creating State Infrastructure

```hcl
# state-infrastructure/main.tf
# Run this FIRST with local state, then migrate

resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name    = "Terraform State"
    Purpose = "Store Terraform state files"
  }
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_lock" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
  
  tags = {
    Name    = "Terraform State Lock"
    Purpose = "Prevent concurrent state modifications"
  }
}

data "aws_caller_identity" "current" {}

output "state_bucket_name" {
  value = aws_s3_bucket.terraform_state.id
}

output "dynamodb_table_name" {
  value = aws_dynamodb_table.terraform_lock.name
}
```

### State Commands

```bash
# List resources in state
terraform state list

# Show specific resource
terraform state show aws_instance.web

# Move resource (rename)
terraform state mv aws_instance.web aws_instance.web_server

# Remove resource from state (doesn't destroy)
terraform state rm aws_instance.web

# Import existing resource
terraform import aws_instance.web i-1234567890abcdef0

# Pull remote state locally
terraform state pull > terraform.tfstate.backup

# Push local state to remote
terraform state push terraform.tfstate
```

### Workspaces for Multi-Environment

```bash
# List workspaces
terraform workspace list

# Create new workspace
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Switch workspace
terraform workspace select dev

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete staging
```

```hcl
# Using workspace in configuration
locals {
  environment = terraform.workspace
  
  instance_type = {
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "t3.medium"
  }
}

resource "aws_instance" "web" {
  instance_type = local.instance_type[local.environment]
  
  tags = {
    Environment = local.environment
  }
}
```

---

## Variables and Outputs

### Variable Types

```hcl
# String
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

# Number
variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 2
}

# Boolean
variable "enable_monitoring" {
  description = "Enable detailed monitoring"
  type        = bool
  default     = false
}

# List
variable "availability_zones" {
  description = "List of AZs"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b"]
}

# Map
variable "instance_types" {
  description = "Instance types per environment"
  type        = map(string)
  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}

# Object
variable "vpc_config" {
  description = "VPC configuration"
  type = object({
    cidr_block           = string
    enable_dns_hostnames = bool
    public_subnets       = list(string)
    private_subnets      = list(string)
  })
  default = {
    cidr_block           = "10.0.0.0/16"
    enable_dns_hostnames = true
    public_subnets       = ["10.0.1.0/24", "10.0.2.0/24"]
    private_subnets      = ["10.0.10.0/24", "10.0.11.0/24"]
  }
}

# Sensitive variable
variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

### Variable Validation

```hcl
variable "environment" {
  description = "Environment name"
  type        = string
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  
  validation {
    condition     = can(regex("^t3\\.", var.instance_type))
    error_message = "Instance type must be from the t3 family."
  }
}
```

### Setting Variables

```bash
# Method 1: Command line
terraform apply -var="environment=prod" -var="instance_count=3"

# Method 2: Variable file
terraform apply -var-file="prod.tfvars"

# Method 3: Environment variables
export TF_VAR_environment="prod"
export TF_VAR_instance_count=3
terraform apply

# Method 4: Auto-loaded files
# terraform.tfvars or *.auto.tfvars are loaded automatically
```

```hcl
# prod.tfvars
environment       = "prod"
instance_count    = 3
enable_monitoring = true

vpc_config = {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  public_subnets       = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnets      = ["10.0.10.0/24", "10.0.11.0/24", "10.0.12.0/24"]
}
```

### Outputs

```hcl
# Basic output
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.main.id
}

# Sensitive output
output "db_endpoint" {
  description = "Database endpoint"
  value       = aws_db_instance.main.endpoint
  sensitive   = true
}

# Complex output
output "instance_details" {
  description = "Details of all instances"
  value = {
    for instance in aws_instance.web :
    instance.id => {
      public_ip  = instance.public_ip
      private_ip = instance.private_ip
      az         = instance.availability_zone
    }
  }
}

# Conditional output
output "load_balancer_dns" {
  description = "Load balancer DNS name"
  value       = var.create_alb ? aws_lb.main[0].dns_name : null
}
```

### Using Outputs

```bash
# Show all outputs
terraform output

# Show specific output
terraform output vpc_id

# Get output as JSON
terraform output -json

# Use in scripts
VPC_ID=$(terraform output -raw vpc_id)
```

---

## Modules

### What are Modules?

Modules are containers for multiple resources that are used together. They enable code reuse and organization.

### Module Structure

```
modules/
└── vpc/
    ├── main.tf          # Resources
    ├── variables.tf     # Input variables
    ├── outputs.tf       # Output values
    ├── versions.tf      # Provider requirements
    └── README.md        # Documentation
```

### Creating a Module

```hcl
# modules/vpc/variables.tf
variable "name" {
  description = "Name prefix for resources"
  type        = string
}

variable "cidr_block" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidrs" {
  description = "Public subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24"]
}

variable "private_subnet_cidrs" {
  description = "Private subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.10.0/24", "10.0.11.0/24"]
}

variable "tags" {
  description = "Tags to apply to resources"
  type        = map(string)
  default     = {}
}
```

```hcl
# modules/vpc/main.tf
data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = merge(var.tags, {
    Name = "${var.name}-vpc"
  })
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  
  tags = merge(var.tags, {
    Name = "${var.name}-public-${count.index + 1}"
    Type = "public"
  })
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = merge(var.tags, {
    Name = "${var.name}-private-${count.index + 1}"
    Type = "private"
  })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  
  tags = merge(var.tags, {
    Name = "${var.name}-igw"
  })
}

resource "aws_eip" "nat" {
  count  = length(var.public_subnet_cidrs)
  domain = "vpc"
  
  tags = merge(var.tags, {
    Name = "${var.name}-nat-eip-${count.index + 1}"
  })
}

resource "aws_nat_gateway" "this" {
  count         = length(var.public_subnet_cidrs)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  
  tags = merge(var.tags, {
    Name = "${var.name}-nat-${count.index + 1}"
  })
  
  depends_on = [aws_internet_gateway.this]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  
  tags = merge(var.tags, {
    Name = "${var.name}-public-rt"
  })
}

resource "aws_route_table" "private" {
  count  = length(var.private_subnet_cidrs)
  vpc_id = aws_vpc.this.id
  
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.this[count.index].id
  }
  
  tags = merge(var.tags, {
    Name = "${var.name}-private-rt-${count.index + 1}"
  })
}

resource "aws_route_table_association" "public" {
  count          = length(var.public_subnet_cidrs)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = length(var.private_subnet_cidrs)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

```hcl
# modules/vpc/outputs.tf
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.this.id
}

output "vpc_cidr_block" {
  description = "The CIDR block of the VPC"
  value       = aws_vpc.this.cidr_block
}

output "public_subnet_ids" {
  description = "List of public subnet IDs"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "List of private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "nat_gateway_ips" {
  description = "List of NAT Gateway public IPs"
  value       = aws_eip.nat[*].public_ip
}

output "internet_gateway_id" {
  description = "The ID of the Internet Gateway"
  value       = aws_internet_gateway.this.id
}
```

### Using Modules

```hcl
# main.tf
module "vpc" {
  source = "./modules/vpc"
  
  name                 = "devops-bootcamp"
  cidr_block           = "10.0.0.0/16"
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs = ["10.0.10.0/24", "10.0.11.0/24"]
  
  tags = {
    Environment = "dev"
    Project     = "devops-bootcamp"
  }
}

# Reference module outputs
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_ids[0]
  # ...
}
```

### Module Sources

```hcl
# Local path
module "vpc" {
  source = "./modules/vpc"
}

# Terraform Registry
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
}

# GitHub
module "vpc" {
  source = "github.com/terraform-aws-modules/terraform-aws-vpc?ref=v5.0.0"
}

# S3 bucket
module "vpc" {
  source = "s3::https://s3-us-east-1.amazonaws.com/my-bucket/modules/vpc.zip"
}
```

---

## Best Practices

### File Organization

```
project/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   └── prod/
├── modules/
│   ├── vpc/
│   ├── ecs/
│   └── rds/
└── README.md
```

### Naming Conventions

```hcl
# Use lowercase with underscores for resources
resource "aws_security_group" "web_server" { }

# Use descriptive names
resource "aws_iam_role" "ecs_task_execution" { }

# Prefix with environment
resource "aws_s3_bucket" "dev_application_logs" { }
```

### Security Best Practices

```hcl
# 1. Never hardcode credentials
# BAD
provider "aws" {
  access_key = "AKIAIOSFODNN7EXAMPLE"  # NEVER DO THIS
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}

# GOOD - Use environment variables or IAM roles

# 2. Encrypt state
terraform {
  backend "s3" {
    encrypt = true
  }
}

# 3. Use sensitive flag
variable "db_password" {
  type      = string
  sensitive = true
}

# 4. Restrict security groups
resource "aws_security_group" "web" {
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]  # Restrict to internal
  }
}
```

### Performance Tips

```hcl
# 1. Use count for similar resources
resource "aws_subnet" "public" {
  count = 3
  # ...
}

# 2. Use for_each for maps
resource "aws_iam_user" "users" {
  for_each = toset(["alice", "bob", "charlie"])
  name     = each.key
}

# 3. Use data sources instead of hardcoding
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  # ...
}

# 4. Limit provider calls with depends_on
resource "aws_instance" "app" {
  depends_on = [aws_nat_gateway.main]
}
```

### Code Quality

```bash
# Format code
terraform fmt -recursive

# Validate configuration
terraform validate

# Use tflint for additional checks
tflint --init
tflint

# Security scanning with tfsec
tfsec .

# Cost estimation with infracost
infracost breakdown --path .
```

---

## Summary

| Concept | Purpose |
|---------|---------|
| **Providers** | Connect to cloud platforms |
| **Resources** | Define infrastructure components |
| **State** | Track managed resources |
| **Variables** | Parameterize configurations |
| **Outputs** | Export values for use elsewhere |
| **Modules** | Reusable infrastructure packages |

## Next Steps

1. Complete Lab 1: Terraform Basics
2. Study the ECS module structure
3. Practice with different variable types
4. Explore the Terraform Registry for modules
