# Boto3 Deep Dive

## Introduction

Boto3 is the AWS SDK for Python, providing a Pythonic interface to AWS services. This module covers advanced patterns for production-ready AWS automation.

## 1. Sessions and Credential Management

### 1.1 Understanding Sessions

A session stores configuration state and allows you to create service clients and resources.

```python
import boto3
from botocore.config import Config

# Default session (uses environment/config file credentials)
default_session = boto3.Session()

# Session with explicit profile
dev_session = boto3.Session(profile_name="dev-account")
prod_session = boto3.Session(profile_name="prod-account")

# Session with explicit credentials (avoid in production)
session = boto3.Session(
    aws_access_key_id="AKIA...",
    aws_secret_access_key="...",
    region_name="us-east-1"
)

# Session with assumed role credentials
sts = boto3.client("sts")
assumed_role = sts.assume_role(
    RoleArn="arn:aws:iam::123456789012:role/CrossAccountRole",
    RoleSessionName="audit-session"
)
credentials = assumed_role["Credentials"]

cross_account_session = boto3.Session(
    aws_access_key_id=credentials["AccessKeyId"],
    aws_secret_access_key=credentials["SecretAccessKey"],
    aws_session_token=credentials["SessionToken"]
)
```

### 1.2 Credential Chain

Boto3 searches for credentials in this order:

1. Explicit credentials passed to Session/client
2. Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
3. Shared credentials file (`~/.aws/credentials`)
4. AWS config file (`~/.aws/config`)
5. Assume role provider
6. Boto2 config file
7. Instance metadata (EC2/ECS/Lambda)

```python
import os

def get_session(profile: str = None, region: str = None) -> boto3.Session:
    """Create a boto3 session with proper credential handling."""
    
    # Check for explicit profile
    if profile:
        return boto3.Session(profile_name=profile, region_name=region)
    
    # Check environment variables
    if os.environ.get("AWS_PROFILE"):
        return boto3.Session(region_name=region)
    
    # Check for IAM role (Lambda/EC2)
    if os.environ.get("AWS_EXECUTION_ENV") or os.environ.get("AWS_LAMBDA_FUNCTION_NAME"):
        return boto3.Session(region_name=region)
    
    # Default session
    return boto3.Session(region_name=region)
```

### 1.3 Cross-Account Access Pattern

```python
from dataclasses import dataclass
from typing import Optional
import boto3

@dataclass
class AWSAccount:
    account_id: str
    role_name: str
    external_id: Optional[str] = None
    region: str = "us-east-1"

class CrossAccountManager:
    """Manage cross-account AWS access."""
    
    def __init__(self, source_session: boto3.Session = None):
        self.source_session = source_session or boto3.Session()
        self._sessions: dict[str, boto3.Session] = {}
    
    def get_session(self, account: AWSAccount) -> boto3.Session:
        """Get or create a session for the target account."""
        
        cache_key = f"{account.account_id}:{account.role_name}"
        
        if cache_key not in self._sessions:
            self._sessions[cache_key] = self._assume_role(account)
        
        return self._sessions[cache_key]
    
    def _assume_role(self, account: AWSAccount) -> boto3.Session:
        """Assume role in target account."""
        
        sts = self.source_session.client("sts")
        role_arn = f"arn:aws:iam::{account.account_id}:role/{account.role_name}"
        
        assume_params = {
            "RoleArn": role_arn,
            "RoleSessionName": f"cross-account-{account.account_id}",
            "DurationSeconds": 3600
        }
        
        if account.external_id:
            assume_params["ExternalId"] = account.external_id
        
        response = sts.assume_role(**assume_params)
        credentials = response["Credentials"]
        
        return boto3.Session(
            aws_access_key_id=credentials["AccessKeyId"],
            aws_secret_access_key=credentials["SecretAccessKey"],
            aws_session_token=credentials["SessionToken"],
            region_name=account.region
        )

# Usage
accounts = [
    AWSAccount("111111111111", "AuditRole", region="us-east-1"),
    AWSAccount("222222222222", "AuditRole", region="us-west-2"),
]

manager = CrossAccountManager()
for account in accounts:
    session = manager.get_session(account)
    ec2 = session.client("ec2")
    # Audit resources in this account
```

## 2. Clients vs Resources

### 2.1 Client API (Low-Level)

Clients provide 1:1 mapping to AWS service APIs.

```python
import boto3

# Create EC2 client
ec2_client = boto3.client("ec2", region_name="us-east-1")

# Describe instances (returns raw API response)
response = ec2_client.describe_instances(
    Filters=[
        {"Name": "instance-state-name", "Values": ["running"]}
    ]
)

# Navigate nested response structure
for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(f"Instance: {instance['InstanceId']}")
        print(f"Type: {instance['InstanceType']}")
        print(f"State: {instance['State']['Name']}")
```

### 2.2 Resource API (High-Level)

Resources provide object-oriented interface with automatic pagination.

```python
import boto3

# Create EC2 resource
ec2_resource = boto3.resource("ec2", region_name="us-east-1")

# Iterate over instances (automatic pagination)
for instance in ec2_resource.instances.filter(
    Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
):
    print(f"Instance: {instance.id}")
    print(f"Type: {instance.instance_type}")
    print(f"State: {instance.state['Name']}")
    
    # Access related resources
    for volume in instance.volumes.all():
        print(f"  Volume: {volume.id} - {volume.size}GB")
    
    for sg in instance.security_groups:
        print(f"  Security Group: {sg['GroupId']}")
```

### 2.3 When to Use Each

| Use Case | Recommended API |
|----------|-----------------|
| Simple CRUD operations | Resource |
| Iterating over collections | Resource |
| Complex API calls with many parameters | Client |
| Services without Resource support | Client |
| Maximum control over API calls | Client |
| Batch operations | Client |

```python
# Services with Resource support
RESOURCE_SUPPORTED = [
    "cloudformation", "cloudwatch", "dynamodb", "ec2", 
    "glacier", "iam", "opsworks", "s3", "sns", "sqs"
]

def get_service_interface(service_name: str, session: boto3.Session):
    """Get appropriate interface for a service."""
    if service_name in RESOURCE_SUPPORTED:
        return session.resource(service_name)
    return session.client(service_name)
```

## 3. Pagination Patterns

### 3.1 Manual Pagination

```python
import boto3

ec2 = boto3.client("ec2")

def get_all_instances_manual() -> list[dict]:
    """Manually handle pagination."""
    instances = []
    next_token = None
    
    while True:
        params = {"MaxResults": 100}
        if next_token:
            params["NextToken"] = next_token
        
        response = ec2.describe_instances(**params)
        
        for reservation in response["Reservations"]:
            instances.extend(reservation["Instances"])
        
        next_token = response.get("NextToken")
        if not next_token:
            break
    
    return instances
```

### 3.2 Using Paginators (Recommended)

```python
import boto3
from typing import Iterator

ec2 = boto3.client("ec2")

def get_all_instances() -> Iterator[dict]:
    """Use paginator for automatic pagination."""
    paginator = ec2.get_paginator("describe_instances")
    
    for page in paginator.paginate(
        Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
    ):
        for reservation in page["Reservations"]:
            for instance in reservation["Instances"]:
                yield instance

# Usage
for instance in get_all_instances():
    print(instance["InstanceId"])
```

### 3.3 Paginator with Page Size Control

```python
import boto3

s3 = boto3.client("s3")

def list_all_objects(bucket: str, prefix: str = "") -> Iterator[dict]:
    """List all objects with controlled page size."""
    paginator = s3.get_paginator("list_objects_v2")
    
    page_iterator = paginator.paginate(
        Bucket=bucket,
        Prefix=prefix,
        PaginationConfig={
            "MaxItems": 10000,  # Total max items
            "PageSize": 1000   # Items per API call
        }
    )
    
    for page in page_iterator:
        for obj in page.get("Contents", []):
            yield obj

# Count objects efficiently
def count_objects(bucket: str, prefix: str = "") -> int:
    """Count objects without loading all into memory."""
    return sum(1 for _ in list_all_objects(bucket, prefix))
```

### 3.4 JMESPath Filtering with Paginators

```python
import boto3

ec2 = boto3.client("ec2")

def get_instance_ids_by_tag(tag_key: str, tag_value: str) -> list[str]:
    """Use JMESPath to filter paginated results."""
    paginator = ec2.get_paginator("describe_instances")
    
    # JMESPath expression to extract instance IDs
    page_iterator = paginator.paginate(
        Filters=[
            {"Name": f"tag:{tag_key}", "Values": [tag_value]}
        ]
    )
    
    # Use search to flatten results
    instance_ids = page_iterator.search(
        "Reservations[].Instances[].InstanceId"
    )
    
    return list(instance_ids)

# Get all running instance IDs in production
prod_instances = get_instance_ids_by_tag("Environment", "production")
```

## 4. Error Handling

### 4.1 Boto3 Exception Hierarchy

```python
import boto3
from botocore.exceptions import (
    BotoCoreError,
    ClientError,
    NoCredentialsError,
    PartialCredentialsError,
    ProfileNotFound,
    EndpointConnectionError
)

def handle_aws_errors(func):
    """Decorator for comprehensive AWS error handling."""
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        
        except NoCredentialsError:
            print("Error: AWS credentials not found")
            print("Configure credentials via:")
            print("  - Environment variables (AWS_ACCESS_KEY_ID)")
            print("  - AWS credentials file (~/.aws/credentials)")
            print("  - IAM role (EC2/Lambda)")
            raise
        
        except PartialCredentialsError as e:
            print(f"Error: Incomplete credentials - {e}")
            raise
        
        except ProfileNotFound as e:
            print(f"Error: AWS profile not found - {e}")
            raise
        
        except EndpointConnectionError as e:
            print(f"Error: Cannot connect to AWS endpoint - {e}")
            raise
        
        except ClientError as e:
            error_code = e.response["Error"]["Code"]
            error_message = e.response["Error"]["Message"]
            
            if error_code == "AccessDenied":
                print(f"Access denied: {error_message}")
            elif error_code == "InvalidParameterValue":
                print(f"Invalid parameter: {error_message}")
            elif error_code == "Throttling":
                print(f"Rate limited: {error_message}")
            else:
                print(f"AWS Error [{error_code}]: {error_message}")
            raise
        
        except BotoCoreError as e:
            print(f"Boto3 error: {e}")
            raise
    
    return wrapper
```

### 4.2 Service-Specific Error Handling

```python
import boto3
from botocore.exceptions import ClientError

ec2 = boto3.client("ec2")
s3 = boto3.client("s3")

def get_instance_safe(instance_id: str) -> dict | None:
    """Get instance with proper error handling."""
    try:
        response = ec2.describe_instances(InstanceIds=[instance_id])
        if response["Reservations"]:
            return response["Reservations"][0]["Instances"][0]
        return None
    
    except ClientError as e:
        error_code = e.response["Error"]["Code"]
        
        if error_code == "InvalidInstanceID.NotFound":
            return None
        elif error_code == "InvalidInstanceID.Malformed":
            raise ValueError(f"Invalid instance ID format: {instance_id}")
        else:
            raise

def bucket_exists(bucket_name: str) -> bool:
    """Check if S3 bucket exists and is accessible."""
    try:
        s3.head_bucket(Bucket=bucket_name)
        return True
    
    except ClientError as e:
        error_code = e.response["Error"]["Code"]
        
        if error_code == "404":
            return False
        elif error_code == "403":
            # Bucket exists but no access
            print(f"Bucket {bucket_name} exists but access denied")
            return True
        else:
            raise
```

### 4.3 Retry Configuration

```python
import boto3
from botocore.config import Config

# Configure retries
retry_config = Config(
    retries={
        "max_attempts": 5,
        "mode": "adaptive"  # or "standard", "legacy"
    },
    connect_timeout=5,
    read_timeout=30
)

# Apply to client
ec2 = boto3.client("ec2", config=retry_config)

# Custom retry logic for specific errors
from botocore.exceptions import ClientError
import time

def call_with_retry(
    func,
    max_retries: int = 3,
    retry_codes: list[str] = None
) -> any:
    """Call AWS API with custom retry logic."""
    
    retry_codes = retry_codes or ["Throttling", "RequestLimitExceeded"]
    
    for attempt in range(max_retries):
        try:
            return func()
        
        except ClientError as e:
            error_code = e.response["Error"]["Code"]
            
            if error_code in retry_codes and attempt < max_retries - 1:
                wait_time = (2 ** attempt) + (attempt * 0.1)
                print(f"Retrying in {wait_time:.1f}s due to {error_code}")
                time.sleep(wait_time)
            else:
                raise

# Usage
result = call_with_retry(
    lambda: ec2.describe_instances(MaxResults=100)
)
```

## 5. Waiters

### 5.1 Built-in Waiters

```python
import boto3

ec2 = boto3.client("ec2")

def launch_and_wait(ami_id: str, instance_type: str) -> str:
    """Launch instance and wait for it to be running."""
    
    # Launch instance
    response = ec2.run_instances(
        ImageId=ami_id,
        InstanceType=instance_type,
        MinCount=1,
        MaxCount=1
    )
    instance_id = response["Instances"][0]["InstanceId"]
    print(f"Launched instance: {instance_id}")
    
    # Wait for running state
    waiter = ec2.get_waiter("instance_running")
    print("Waiting for instance to be running...")
    
    waiter.wait(
        InstanceIds=[instance_id],
        WaiterConfig={
            "Delay": 15,      # Seconds between checks
            "MaxAttempts": 40  # Maximum attempts
        }
    )
    
    print(f"Instance {instance_id} is now running")
    return instance_id
```

### 5.2 Custom Waiters

```python
import boto3
import time
from typing import Callable

def wait_for_condition(
    check_func: Callable[[], bool],
    timeout: int = 300,
    interval: int = 10,
    description: str = "condition"
) -> bool:
    """Generic waiter for custom conditions."""
    
    start_time = time.time()
    
    while time.time() - start_time < timeout:
        if check_func():
            return True
        
        elapsed = int(time.time() - start_time)
        print(f"Waiting for {description}... ({elapsed}s elapsed)")
        time.sleep(interval)
    
    raise TimeoutError(f"Timeout waiting for {description}")

# Example: Wait for CloudFormation stack
def wait_for_stack_complete(stack_name: str) -> None:
    """Wait for CloudFormation stack to complete."""
    
    cfn = boto3.client("cloudformation")
    
    def check_stack_status() -> bool:
        response = cfn.describe_stacks(StackName=stack_name)
        status = response["Stacks"][0]["StackStatus"]
        
        if status in ["CREATE_COMPLETE", "UPDATE_COMPLETE"]:
            return True
        elif "FAILED" in status or "ROLLBACK" in status:
            raise Exception(f"Stack {stack_name} failed: {status}")
        
        return False
    
    wait_for_condition(
        check_stack_status,
        timeout=600,
        interval=30,
        description=f"stack {stack_name}"
    )
```

## 6. Multi-Region Operations

### 6.1 Get All Regions

```python
import boto3
from concurrent.futures import ThreadPoolExecutor, as_completed
from typing import Iterator

def get_enabled_regions(service: str = "ec2") -> list[str]:
    """Get all enabled regions for a service."""
    
    ec2 = boto3.client("ec2")
    response = ec2.describe_regions(
        Filters=[{"Name": "opt-in-status", "Values": ["opt-in-not-required", "opted-in"]}]
    )
    
    return [region["RegionName"] for region in response["Regions"]]

def get_all_regions() -> list[str]:
    """Get all AWS regions."""
    
    ec2 = boto3.client("ec2")
    response = ec2.describe_regions(AllRegions=True)
    return [region["RegionName"] for region in response["Regions"]]
```

### 6.2 Parallel Multi-Region Scanning

```python
import boto3
from concurrent.futures import ThreadPoolExecutor, as_completed
from dataclasses import dataclass
from typing import Callable

@dataclass
class RegionResult:
    region: str
    success: bool
    data: any
    error: str = None

def scan_all_regions(
    scan_func: Callable[[str], any],
    regions: list[str] = None,
    max_workers: int = 10
) -> list[RegionResult]:
    """Execute a function across all regions in parallel."""
    
    if regions is None:
        regions = get_enabled_regions()
    
    results = []
    
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        future_to_region = {
            executor.submit(scan_func, region): region 
            for region in regions
        }
        
        for future in as_completed(future_to_region):
            region = future_to_region[future]
            
            try:
                data = future.result()
                results.append(RegionResult(
                    region=region,
                    success=True,
                    data=data
                ))
            except Exception as e:
                results.append(RegionResult(
                    region=region,
                    success=False,
                    data=None,
                    error=str(e)
                ))
    
    return results

# Example: Count EC2 instances in all regions
def count_instances_in_region(region: str) -> int:
    """Count running instances in a region."""
    ec2 = boto3.client("ec2", region_name=region)
    paginator = ec2.get_paginator("describe_instances")
    
    count = 0
    for page in paginator.paginate(
        Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
    ):
        for reservation in page["Reservations"]:
            count += len(reservation["Instances"])
    
    return count

# Run scan
results = scan_all_regions(count_instances_in_region)

total = 0
for result in results:
    if result.success:
        print(f"{result.region}: {result.data} instances")
        total += result.data
    else:
        print(f"{result.region}: Error - {result.error}")

print(f"Total: {total} instances")
```

## 7. Best Practices

### 7.1 Session Management

```python
import boto3
from contextlib import contextmanager
from typing import Generator

class AWSSessionManager:
    """Centralized session management."""
    
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._sessions = {}
        return cls._instance
    
    def get_client(
        self,
        service: str,
        region: str = None,
        profile: str = None
    ):
        """Get or create a client for a service."""
        
        key = f"{service}:{region}:{profile}"
        
        if key not in self._sessions:
            session = boto3.Session(
                profile_name=profile,
                region_name=region
            )
            self._sessions[key] = session.client(service)
        
        return self._sessions[key]

# Global instance
aws = AWSSessionManager()

# Usage
ec2 = aws.get_client("ec2", region="us-east-1")
s3 = aws.get_client("s3")
```

### 7.2 Resource Tagging Helper

```python
import boto3
from typing import Dict, List

def get_tags_dict(tags: List[Dict]) -> Dict[str, str]:
    """Convert AWS tags list to dictionary."""
    return {tag["Key"]: tag["Value"] for tag in tags or []}

def dict_to_tags(tags_dict: Dict[str, str]) -> List[Dict]:
    """Convert dictionary to AWS tags list."""
    return [{"Key": k, "Value": v} for k, v in tags_dict.items()]

def get_resource_name(tags: List[Dict]) -> str:
    """Extract Name tag from resource."""
    tags_dict = get_tags_dict(tags)
    return tags_dict.get("Name", "unnamed")

def filter_by_tags(
    resources: List[Dict],
    required_tags: Dict[str, str],
    tags_key: str = "Tags"
) -> List[Dict]:
    """Filter resources by required tags."""
    
    filtered = []
    for resource in resources:
        resource_tags = get_tags_dict(resource.get(tags_key, []))
        
        matches = all(
            resource_tags.get(key) == value
            for key, value in required_tags.items()
        )
        
        if matches:
            filtered.append(resource)
    
    return filtered
```

### 7.3 Cost-Aware API Calls

```python
import boto3
from functools import lru_cache
from datetime import datetime, timedelta

class CachedAWSClient:
    """AWS client with response caching."""
    
    def __init__(self, service: str, region: str = None):
        self.client = boto3.client(service, region_name=region)
        self._cache = {}
        self._cache_ttl = timedelta(minutes=5)
    
    def _get_cached(self, key: str):
        """Get cached response if valid."""
        if key in self._cache:
            data, timestamp = self._cache[key]
            if datetime.now() - timestamp < self._cache_ttl:
                return data
        return None
    
    def _set_cached(self, key: str, data: any):
        """Cache response."""
        self._cache[key] = (data, datetime.now())
    
    def describe_instances(self, **kwargs):
        """Cached describe_instances."""
        cache_key = f"describe_instances:{hash(frozenset(kwargs.items()))}"
        
        cached = self._get_cached(cache_key)
        if cached:
            return cached
        
        response = self.client.describe_instances(**kwargs)
        self._set_cached(cache_key, response)
        return response

# Usage
ec2 = CachedAWSClient("ec2", "us-east-1")
# First call hits API
instances1 = ec2.describe_instances()
# Second call uses cache
instances2 = ec2.describe_instances()
```

## Summary

This module covered advanced Boto3 patterns:

1. **Sessions**: Credential management, cross-account access
2. **Clients vs Resources**: When to use each API style
3. **Pagination**: Paginators, JMESPath filtering
4. **Error Handling**: Exception hierarchy, retries
5. **Waiters**: Built-in and custom waiters
6. **Multi-Region**: Parallel scanning patterns
7. **Best Practices**: Session management, caching, tagging

## Next Steps

Apply these patterns in [Lab 01: AWS Audit CLI](../labs/lab-01-aws-audit-cli.md) to build a production-ready audit tool.
