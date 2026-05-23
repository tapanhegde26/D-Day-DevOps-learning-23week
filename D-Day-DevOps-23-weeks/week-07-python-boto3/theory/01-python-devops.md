# Python for DevOps Engineers

## Introduction

Python has become the de facto scripting language for DevOps due to its readability, extensive library ecosystem, and first-class support from cloud providers. This module covers Python fundamentals specifically tailored for infrastructure automation.

## 1. Environment Setup

### 1.1 Python Version Management with pyenv

```bash
# Install pyenv (macOS)
brew install pyenv

# Install pyenv (Linux)
curl https://pyenv.run | bash

# Add to shell configuration (~/.bashrc or ~/.zshrc)
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Install Python version
pyenv install 3.11.4
pyenv global 3.11.4

# Verify installation
python --version
```

### 1.2 Virtual Environments

```bash
# Create virtual environment
python -m venv .venv

# Activate (Linux/macOS)
source .venv/bin/activate

# Activate (Windows)
.venv\Scripts\activate

# Deactivate
deactivate
```

### 1.3 Dependency Management with Poetry

```bash
# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -

# Create new project
poetry new my-devops-tool
cd my-devops-tool

# Add dependencies
poetry add boto3 click pyyaml rich

# Add dev dependencies
poetry add --group dev pytest black mypy

# Install dependencies
poetry install

# Run commands in virtual environment
poetry run python script.py
poetry shell  # Activate shell
```

### 1.4 Project Structure for DevOps Tools

```
aws-audit-tool/
├── pyproject.toml
├── README.md
├── src/
│   └── aws_audit/
│       ├── __init__.py
│       ├── cli.py
│       ├── scanners/
│       │   ├── __init__.py
│       │   ├── ec2.py
│       │   ├── s3.py
│       │   └── rds.py
│       ├── reporters/
│       │   ├── __init__.py
│       │   ├── json_reporter.py
│       │   └── html_reporter.py
│       └── utils/
│           ├── __init__.py
│           ├── aws_helpers.py
│           └── logging.py
├── tests/
│   ├── __init__.py
│   ├── test_ec2_scanner.py
│   └── test_s3_scanner.py
└── configs/
    └── audit_rules.yaml
```

## 2. Data Structures for Infrastructure

### 2.1 Lists - Managing Collections

```python
# EC2 instance IDs
instance_ids = ["i-0abc123", "i-0def456", "i-0ghi789"]

# List comprehension - filter running instances
running_instances = [
    instance for instance in instances 
    if instance["State"]["Name"] == "running"
]

# Extract specific fields
instance_types = [i["InstanceType"] for i in instances]

# Nested comprehension - get all security group IDs
sg_ids = [
    sg["GroupId"] 
    for instance in instances 
    for sg in instance.get("SecurityGroups", [])
]
```

### 2.2 Dictionaries - Resource Metadata

```python
# Resource inventory
inventory = {
    "ec2": {
        "us-east-1": ["i-0abc123", "i-0def456"],
        "us-west-2": ["i-0ghi789"]
    },
    "s3": {
        "buckets": ["logs-bucket", "data-bucket"]
    }
}

# Access nested data safely
us_east_instances = inventory.get("ec2", {}).get("us-east-1", [])

# Dictionary comprehension - create tag lookup
tags = [
    {"Key": "Environment", "Value": "prod"},
    {"Key": "Team", "Value": "platform"}
]
tag_dict = {tag["Key"]: tag["Value"] for tag in tags}
# Result: {"Environment": "prod", "Team": "platform"}

# Merge dictionaries
defaults = {"Environment": "dev", "ManagedBy": "terraform"}
overrides = {"Environment": "prod"}
final_tags = {**defaults, **overrides}
# Result: {"Environment": "prod", "ManagedBy": "terraform"}
```

### 2.3 Sets - Unique Values and Comparisons

```python
# Find unique instance types across regions
all_types = set()
for region_instances in inventory["ec2"].values():
    types = {i["InstanceType"] for i in region_instances}
    all_types.update(types)

# Compare security groups between environments
prod_sgs = {"sg-001", "sg-002", "sg-003"}
dev_sgs = {"sg-002", "sg-004"}

# Security groups only in prod
prod_only = prod_sgs - dev_sgs  # {"sg-001", "sg-003"}

# Security groups in both
common = prod_sgs & dev_sgs  # {"sg-002"}

# All unique security groups
all_sgs = prod_sgs | dev_sgs  # {"sg-001", "sg-002", "sg-003", "sg-004"}
```

### 2.4 Named Tuples and Data Classes

```python
from dataclasses import dataclass, field
from typing import List, Optional
from datetime import datetime

@dataclass
class EC2Instance:
    instance_id: str
    instance_type: str
    state: str
    launch_time: datetime
    tags: dict = field(default_factory=dict)
    security_groups: List[str] = field(default_factory=list)
    
    @property
    def name(self) -> Optional[str]:
        return self.tags.get("Name")
    
    @property
    def is_running(self) -> bool:
        return self.state == "running"
    
    def to_dict(self) -> dict:
        return {
            "instance_id": self.instance_id,
            "instance_type": self.instance_type,
            "state": self.state,
            "name": self.name,
            "launch_time": self.launch_time.isoformat()
        }

# Usage
instance = EC2Instance(
    instance_id="i-0abc123",
    instance_type="t3.medium",
    state="running",
    launch_time=datetime.now(),
    tags={"Name": "web-server-1", "Environment": "prod"}
)

print(f"Instance {instance.name} is running: {instance.is_running}")
```

## 3. Working with os and subprocess

### 3.1 Environment Variables

```python
import os

# Get environment variable with default
aws_region = os.environ.get("AWS_REGION", "us-east-1")
aws_profile = os.environ.get("AWS_PROFILE")

# Check if variable exists
if "AWS_ACCESS_KEY_ID" not in os.environ:
    print("Warning: AWS credentials not found in environment")

# Set environment variable (current process only)
os.environ["LOG_LEVEL"] = "DEBUG"

# Get all environment variables
for key, value in os.environ.items():
    if key.startswith("AWS_"):
        print(f"{key}={value[:4]}***")  # Mask sensitive values
```

### 3.2 File System Operations

```python
import os
from pathlib import Path

# Modern approach with pathlib
config_dir = Path.home() / ".aws"
config_file = config_dir / "config"

# Check existence
if config_file.exists():
    content = config_file.read_text()

# Create directories
output_dir = Path("reports") / "2024-01"
output_dir.mkdir(parents=True, exist_ok=True)

# List files with pattern matching
log_files = list(Path("/var/log").glob("*.log"))
python_files = list(Path(".").rglob("*.py"))  # Recursive

# File information
for f in python_files:
    print(f"File: {f.name}")
    print(f"Size: {f.stat().st_size} bytes")
    print(f"Modified: {f.stat().st_mtime}")
```

### 3.3 Running External Commands

```python
import subprocess
from typing import Tuple

def run_command(cmd: list[str], timeout: int = 30) -> Tuple[int, str, str]:
    """Run a command and return exit code, stdout, stderr."""
    try:
        result = subprocess.run(
            cmd,
            capture_output=True,
            text=True,
            timeout=timeout,
            check=False  # Don't raise on non-zero exit
        )
        return result.returncode, result.stdout, result.stderr
    except subprocess.TimeoutExpired:
        return -1, "", f"Command timed out after {timeout}s"
    except FileNotFoundError:
        return -1, "", f"Command not found: {cmd[0]}"

# Example: Get AWS CLI version
exit_code, stdout, stderr = run_command(["aws", "--version"])
if exit_code == 0:
    print(f"AWS CLI: {stdout.strip()}")

# Example: Run terraform plan
def terraform_plan(working_dir: str) -> dict:
    """Run terraform plan and parse output."""
    result = subprocess.run(
        ["terraform", "plan", "-detailed-exitcode", "-no-color"],
        cwd=working_dir,
        capture_output=True,
        text=True
    )
    
    return {
        "has_changes": result.returncode == 2,
        "success": result.returncode in (0, 2),
        "output": result.stdout,
        "errors": result.stderr
    }
```

### 3.4 Streaming Command Output

```python
import subprocess
import sys

def stream_command(cmd: list[str]) -> int:
    """Stream command output in real-time."""
    process = subprocess.Popen(
        cmd,
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
        text=True,
        bufsize=1  # Line buffered
    )
    
    for line in process.stdout:
        print(line, end="")
        sys.stdout.flush()
    
    process.wait()
    return process.returncode

# Example: Stream docker build output
exit_code = stream_command([
    "docker", "build", "-t", "my-app:latest", "."
])
```

## 4. JSON and YAML Handling

### 4.1 JSON Operations

```python
import json
from pathlib import Path
from datetime import datetime
from decimal import Decimal

# Custom JSON encoder for AWS types
class AWSJSONEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        if isinstance(obj, Decimal):
            return float(obj)
        if isinstance(obj, set):
            return list(obj)
        return super().default(obj)

# Read JSON file
def load_json(filepath: str) -> dict:
    with open(filepath) as f:
        return json.load(f)

# Write JSON file with formatting
def save_json(data: dict, filepath: str) -> None:
    with open(filepath, "w") as f:
        json.dump(data, f, indent=2, cls=AWSJSONEncoder)

# Parse JSON string
response_body = '{"instances": [{"id": "i-123", "type": "t3.micro"}]}'
data = json.loads(response_body)

# Convert to JSON string
inventory = {
    "timestamp": datetime.now(),
    "instances": [
        {"id": "i-123", "type": "t3.micro"}
    ]
}
json_str = json.dumps(inventory, indent=2, cls=AWSJSONEncoder)
```

### 4.2 YAML Operations

```python
import yaml
from pathlib import Path

# Read YAML file
def load_yaml(filepath: str) -> dict:
    with open(filepath) as f:
        return yaml.safe_load(f)

# Write YAML file
def save_yaml(data: dict, filepath: str) -> None:
    with open(filepath, "w") as f:
        yaml.dump(data, f, default_flow_style=False, sort_keys=False)

# Multi-document YAML
def load_yaml_documents(filepath: str) -> list:
    with open(filepath) as f:
        return list(yaml.safe_load_all(f))

# Example: Parse Kubernetes manifest
k8s_manifest = """
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
"""

deployment = yaml.safe_load(k8s_manifest)
print(f"Deployment: {deployment['metadata']['name']}")
print(f"Replicas: {deployment['spec']['replicas']}")
```

### 4.3 Configuration Management Pattern

```python
import yaml
import os
from pathlib import Path
from dataclasses import dataclass
from typing import Optional

@dataclass
class AWSConfig:
    region: str
    profile: Optional[str]
    output_format: str = "json"

@dataclass
class AuditConfig:
    aws: AWSConfig
    services: list[str]
    exclude_tags: dict[str, str]
    output_dir: str

def load_config(config_path: str = "config.yaml") -> AuditConfig:
    """Load configuration with environment variable substitution."""
    
    with open(config_path) as f:
        raw_config = f.read()
    
    # Substitute environment variables
    for key, value in os.environ.items():
        raw_config = raw_config.replace(f"${{{key}}}", value)
    
    config = yaml.safe_load(raw_config)
    
    return AuditConfig(
        aws=AWSConfig(**config["aws"]),
        services=config.get("services", ["ec2", "s3", "rds"]),
        exclude_tags=config.get("exclude_tags", {}),
        output_dir=config.get("output_dir", "./reports")
    )

# Example config.yaml
"""
aws:
  region: ${AWS_REGION}
  profile: ${AWS_PROFILE}
  output_format: json

services:
  - ec2
  - s3
  - rds
  - lambda

exclude_tags:
  Environment: sandbox
  ManagedBy: terraform

output_dir: ./audit-reports
"""
```

## 5. Error Handling Patterns

### 5.1 Custom Exceptions

```python
class AWSAuditError(Exception):
    """Base exception for AWS audit operations."""
    pass

class CredentialsError(AWSAuditError):
    """Raised when AWS credentials are invalid or missing."""
    pass

class RegionError(AWSAuditError):
    """Raised when region is invalid or inaccessible."""
    pass

class RateLimitError(AWSAuditError):
    """Raised when AWS API rate limit is exceeded."""
    def __init__(self, service: str, retry_after: int = 60):
        self.service = service
        self.retry_after = retry_after
        super().__init__(f"Rate limit exceeded for {service}")
```

### 5.2 Retry Logic

```python
import time
from functools import wraps
from typing import Callable, Type
import logging

logger = logging.getLogger(__name__)

def retry(
    max_attempts: int = 3,
    delay: float = 1.0,
    backoff: float = 2.0,
    exceptions: tuple[Type[Exception], ...] = (Exception,)
) -> Callable:
    """Decorator for retrying failed operations with exponential backoff."""
    
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            current_delay = delay
            
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    if attempt < max_attempts:
                        logger.warning(
                            f"Attempt {attempt}/{max_attempts} failed: {e}. "
                            f"Retrying in {current_delay:.1f}s..."
                        )
                        time.sleep(current_delay)
                        current_delay *= backoff
                    else:
                        logger.error(f"All {max_attempts} attempts failed")
            
            raise last_exception
        
        return wrapper
    return decorator

# Usage
@retry(max_attempts=3, delay=1.0, exceptions=(ConnectionError, TimeoutError))
def fetch_instance_data(instance_id: str) -> dict:
    # API call that might fail
    pass
```

## 6. Logging Best Practices

### 6.1 Structured Logging Setup

```python
import logging
import json
import sys
from datetime import datetime

class JSONFormatter(logging.Formatter):
    """Format log records as JSON for structured logging."""
    
    def format(self, record: logging.LogRecord) -> str:
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        
        # Add extra fields
        for key, value in record.__dict__.items():
            if key not in logging.LogRecord.__dict__ and not key.startswith("_"):
                log_data[key] = value
        
        return json.dumps(log_data)

def setup_logging(level: str = "INFO", json_output: bool = False) -> None:
    """Configure application logging."""
    
    root_logger = logging.getLogger()
    root_logger.setLevel(getattr(logging, level.upper()))
    
    handler = logging.StreamHandler(sys.stdout)
    
    if json_output:
        handler.setFormatter(JSONFormatter())
    else:
        handler.setFormatter(logging.Formatter(
            "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
        ))
    
    root_logger.addHandler(handler)

# Usage
setup_logging(level="DEBUG", json_output=True)
logger = logging.getLogger("aws_audit")

logger.info("Starting audit", extra={"region": "us-east-1", "services": ["ec2", "s3"]})
```

## 7. Type Hints for DevOps Code

```python
from typing import TypedDict, Optional, Literal
from datetime import datetime

# Define structured types for AWS resources
class EC2InstanceDict(TypedDict):
    InstanceId: str
    InstanceType: str
    State: dict
    LaunchTime: datetime
    Tags: list[dict]

class AuditResult(TypedDict):
    resource_type: Literal["ec2", "s3", "rds"]
    resource_id: str
    region: str
    compliance_status: Literal["compliant", "non_compliant", "unknown"]
    findings: list[str]

def audit_instance(
    instance: EC2InstanceDict,
    rules: list[dict]
) -> AuditResult:
    """Audit an EC2 instance against compliance rules."""
    findings = []
    
    # Check for required tags
    tag_dict = {t["Key"]: t["Value"] for t in instance.get("Tags", [])}
    required_tags = ["Environment", "Owner", "CostCenter"]
    
    for tag in required_tags:
        if tag not in tag_dict:
            findings.append(f"Missing required tag: {tag}")
    
    return AuditResult(
        resource_type="ec2",
        resource_id=instance["InstanceId"],
        region="us-east-1",
        compliance_status="non_compliant" if findings else "compliant",
        findings=findings
    )
```

## Summary

This module covered essential Python skills for DevOps:

1. **Environment Setup**: pyenv, virtual environments, Poetry
2. **Data Structures**: Lists, dicts, sets, dataclasses for infrastructure data
3. **System Operations**: os, pathlib, subprocess for system interaction
4. **Configuration**: JSON and YAML parsing with environment substitution
5. **Error Handling**: Custom exceptions, retry logic
6. **Logging**: Structured logging for observability
7. **Type Hints**: Type safety for maintainable code

## Next Steps

Continue to [02-boto3-deep-dive.md](02-boto3-deep-dive.md) to learn AWS SDK patterns for infrastructure automation.
