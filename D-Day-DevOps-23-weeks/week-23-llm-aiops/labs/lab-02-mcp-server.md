# Lab 02: Build Custom MCP Server for AWS Operations

## Objective

Build a Model Context Protocol (MCP) server that exposes AWS operations as tools, enabling LLM-powered assistants to interact with your AWS infrastructure safely.

## Prerequisites

- Completed Lab 01 (Bedrock setup)
- Python 3.9+
- Understanding of AWS EC2, CloudWatch basics

## Duration

120 minutes

---

## Part 1: MCP Overview (15 minutes)

### What is MCP?

The Model Context Protocol (MCP) is an open standard for connecting LLMs to external tools and data sources. It provides:

- **Standardized tool interface** - Consistent way to expose capabilities
- **Type safety** - Schema validation for inputs/outputs
- **Security boundaries** - Control what actions LLMs can take

### MCP Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   LLM/AI    │────▶│ MCP Client  │────▶│ MCP Server  │
│  Assistant  │◀────│             │◀────│  (Our Code) │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │     AWS     │
                                        │   Services  │
                                        └─────────────┘
```

---

## Part 2: Project Setup (15 minutes)

### Project Structure

```
aws-mcp-server/
├── requirements.txt
├── server.py
├── tools/
│   ├── __init__.py
│   ├── ec2.py
│   ├── cloudwatch.py
│   └── cost.py
├── auth.py
├── rate_limiter.py
└── config.py
```

### Create requirements.txt

```text
mcp>=1.0.0
boto3>=1.34.0
pydantic>=2.0.0
```

Install:
```bash
pip install -r requirements.txt
```

---

## Part 3: Core Server Implementation (30 minutes)

### Create config.py

```python
"""MCP Server configuration."""

from dataclasses import dataclass
from typing import List

@dataclass
class ServerConfig:
    aws_region: str = "us-east-1"
    max_requests_per_minute: int = 30
    allowed_instance_actions: List[str] = None
    dry_run_by_default: bool = True
    
    def __post_init__(self):
        if self.allowed_instance_actions is None:
            self.allowed_instance_actions = [
                "describe",
                "start",
                "stop"
            ]

CONFIG = ServerConfig()
```

### Create rate_limiter.py

```python
"""Rate limiting for MCP tools."""

import time
from collections import defaultdict
from threading import Lock

class RateLimiter:
    def __init__(self, max_requests: int, window_seconds: int = 60):
        self.max_requests = max_requests
        self.window = window_seconds
        self.requests = defaultdict(list)
        self.lock = Lock()
    
    def is_allowed(self, key: str = "default") -> bool:
        with self.lock:
            now = time.time()
            cutoff = now - self.window
            
            self.requests[key] = [
                t for t in self.requests[key] if t > cutoff
            ]
            
            if len(self.requests[key]) >= self.max_requests:
                return False
            
            self.requests[key].append(now)
            return True
    
    def get_wait_time(self, key: str = "default") -> float:
        with self.lock:
            if not self.requests[key]:
                return 0
            
            oldest = min(self.requests[key])
            wait = (oldest + self.window) - time.time()
            return max(0, wait)
```

### Create tools/ec2.py

```python
"""EC2 tools for MCP server."""

import boto3
from typing import List, Optional, Dict, Any
from pydantic import BaseModel, Field

from config import CONFIG

class InstanceInfo(BaseModel):
    instance_id: str
    instance_type: str
    state: str
    name: Optional[str] = None
    private_ip: Optional[str] = None
    public_ip: Optional[str] = None

class EC2Tools:
    def __init__(self):
        self.client = boto3.client('ec2', region_name=CONFIG.aws_region)
    
    def list_instances(
        self,
        state_filter: Optional[List[str]] = None,
        name_filter: Optional[str] = None
    ) -> List[InstanceInfo]:
        """List EC2 instances with optional filters."""
        
        filters = []
        if state_filter:
            filters.append({
                'Name': 'instance-state-name',
                'Values': state_filter
            })
        if name_filter:
            filters.append({
                'Name': 'tag:Name',
                'Values': [f"*{name_filter}*"]
            })
        
        kwargs = {'Filters': filters} if filters else {}
        response = self.client.describe_instances(**kwargs)
        
        instances = []
        for reservation in response['Reservations']:
            for inst in reservation['Instances']:
                name = None
                for tag in inst.get('Tags', []):
                    if tag['Key'] == 'Name':
                        name = tag['Value']
                        break
                
                instances.append(InstanceInfo(
                    instance_id=inst['InstanceId'],
                    instance_type=inst['InstanceType'],
                    state=inst['State']['Name'],
                    name=name,
                    private_ip=inst.get('PrivateIpAddress'),
                    public_ip=inst.get('PublicIpAddress')
                ))
        
        return instances
    
    def get_instance(self, instance_id: str) -> Optional[InstanceInfo]:
        """Get details for a specific instance."""
        
        response = self.client.describe_instances(
            InstanceIds=[instance_id]
        )
        
        if not response['Reservations']:
            return None
        
        inst = response['Reservations'][0]['Instances'][0]
        name = None
        for tag in inst.get('Tags', []):
            if tag['Key'] == 'Name':
                name = tag['Value']
                break
        
        return InstanceInfo(
            instance_id=inst['InstanceId'],
            instance_type=inst['InstanceType'],
            state=inst['State']['Name'],
            name=name,
            private_ip=inst.get('PrivateIpAddress'),
            public_ip=inst.get('PublicIpAddress')
        )
    
    def stop_instance(
        self,
        instance_id: str,
        dry_run: bool = True
    ) -> Dict[str, Any]:
        """Stop an EC2 instance."""
        
        if "stop" not in CONFIG.allowed_instance_actions:
            return {"error": "Stop action not allowed by policy"}
        
        try:
            response = self.client.stop_instances(
                InstanceIds=[instance_id],
                DryRun=dry_run
            )
            return {
                "success": True,
                "dry_run": dry_run,
                "instance_id": instance_id,
                "previous_state": response['StoppingInstances'][0]['PreviousState']['Name'],
                "current_state": response['StoppingInstances'][0]['CurrentState']['Name']
            }
        except self.client.exceptions.ClientError as e:
            if 'DryRunOperation' in str(e):
                return {
                    "success": True,
                    "dry_run": True,
                    "message": "Dry run succeeded - stop would work"
                }
            return {"error": str(e)}
    
    def start_instance(
        self,
        instance_id: str,
        dry_run: bool = True
    ) -> Dict[str, Any]:
        """Start an EC2 instance."""
        
        if "start" not in CONFIG.allowed_instance_actions:
            return {"error": "Start action not allowed by policy"}
        
        try:
            response = self.client.start_instances(
                InstanceIds=[instance_id],
                DryRun=dry_run
            )
            return {
                "success": True,
                "dry_run": dry_run,
                "instance_id": instance_id,
                "previous_state": response['StartingInstances'][0]['PreviousState']['Name'],
                "current_state": response['StartingInstances'][0]['CurrentState']['Name']
            }
        except self.client.exceptions.ClientError as e:
            if 'DryRunOperation' in str(e):
                return {
                    "success": True,
                    "dry_run": True,
                    "message": "Dry run succeeded - start would work"
                }
            return {"error": str(e)}
```

### Create tools/cloudwatch.py

```python
"""CloudWatch tools for MCP server."""

import boto3
from datetime import datetime, timedelta
from typing import List, Optional, Dict, Any
from pydantic import BaseModel

from config import CONFIG

class MetricDatapoint(BaseModel):
    timestamp: str
    value: float
    unit: str

class AlarmInfo(BaseModel):
    name: str
    state: str
    metric: str
    threshold: float
    description: Optional[str] = None

class CloudWatchTools:
    def __init__(self):
        self.client = boto3.client('cloudwatch', region_name=CONFIG.aws_region)
        self.logs = boto3.client('logs', region_name=CONFIG.aws_region)
    
    def get_metric(
        self,
        namespace: str,
        metric_name: str,
        dimensions: Dict[str, str],
        hours: int = 1,
        statistic: str = "Average"
    ) -> List[MetricDatapoint]:
        """Get metric data points."""
        
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(hours=hours)
        
        dim_list = [
            {'Name': k, 'Value': v}
            for k, v in dimensions.items()
        ]
        
        response = self.client.get_metric_statistics(
            Namespace=namespace,
            MetricName=metric_name,
            Dimensions=dim_list,
            StartTime=start_time,
            EndTime=end_time,
            Period=300,
            Statistics=[statistic]
        )
        
        datapoints = []
        for dp in sorted(response['Datapoints'], key=lambda x: x['Timestamp']):
            datapoints.append(MetricDatapoint(
                timestamp=dp['Timestamp'].isoformat(),
                value=round(dp[statistic], 2),
                unit=dp['Unit']
            ))
        
        return datapoints
    
    def get_ec2_cpu(
        self,
        instance_id: str,
        hours: int = 1
    ) -> Dict[str, Any]:
        """Get CPU utilization for an EC2 instance."""
        
        datapoints = self.get_metric(
            namespace="AWS/EC2",
            metric_name="CPUUtilization",
            dimensions={"InstanceId": instance_id},
            hours=hours
        )
        
        if not datapoints:
            return {"error": "No data available"}
        
        values = [dp.value for dp in datapoints]
        return {
            "instance_id": instance_id,
            "period_hours": hours,
            "avg_cpu": round(sum(values) / len(values), 2),
            "max_cpu": round(max(values), 2),
            "min_cpu": round(min(values), 2),
            "datapoints": len(datapoints)
        }
    
    def list_alarms(
        self,
        state_filter: Optional[str] = None
    ) -> List[AlarmInfo]:
        """List CloudWatch alarms."""
        
        kwargs = {}
        if state_filter:
            kwargs['StateValue'] = state_filter
        
        response = self.client.describe_alarms(**kwargs)
        
        alarms = []
        for alarm in response['MetricAlarms']:
            alarms.append(AlarmInfo(
                name=alarm['AlarmName'],
                state=alarm['StateValue'],
                metric=alarm['MetricName'],
                threshold=alarm['Threshold'],
                description=alarm.get('AlarmDescription')
            ))
        
        return alarms
    
    def get_log_events(
        self,
        log_group: str,
        filter_pattern: Optional[str] = None,
        hours: int = 1,
        limit: int = 100
    ) -> List[Dict[str, Any]]:
        """Get recent log events."""
        
        end_time = int(datetime.utcnow().timestamp() * 1000)
        start_time = end_time - (hours * 3600 * 1000)
        
        kwargs = {
            'logGroupName': log_group,
            'startTime': start_time,
            'endTime': end_time,
            'limit': limit
        }
        
        if filter_pattern:
            kwargs['filterPattern'] = filter_pattern
        
        try:
            response = self.logs.filter_log_events(**kwargs)
            
            events = []
            for event in response['events']:
                events.append({
                    'timestamp': datetime.fromtimestamp(
                        event['timestamp'] / 1000
                    ).isoformat(),
                    'message': event['message'][:500]
                })
            
            return events
        except Exception as e:
            return [{"error": str(e)}]
```

---

## Part 4: MCP Server Implementation (30 minutes)

### Create server.py

```python
#!/usr/bin/env python3
"""MCP Server for AWS Operations."""

import json
import logging
from typing import Any

from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

from tools.ec2 import EC2Tools
from tools.cloudwatch import CloudWatchTools
from rate_limiter import RateLimiter
from config import CONFIG

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Initialize tools
ec2_tools = EC2Tools()
cw_tools = CloudWatchTools()
rate_limiter = RateLimiter(CONFIG.max_requests_per_minute)

# Create MCP server
server = Server("aws-ops")

@server.list_tools()
async def list_tools() -> list[Tool]:
    """List available tools."""
    return [
        Tool(
            name="list_ec2_instances",
            description="List EC2 instances with optional state and name filters",
            inputSchema={
                "type": "object",
                "properties": {
                    "state_filter": {
                        "type": "array",
                        "items": {"type": "string"},
                        "description": "Filter by state: running, stopped, etc."
                    },
                    "name_filter": {
                        "type": "string",
                        "description": "Filter by name (partial match)"
                    }
                }
            }
        ),
        Tool(
            name="get_ec2_instance",
            description="Get details for a specific EC2 instance",
            inputSchema={
                "type": "object",
                "properties": {
                    "instance_id": {
                        "type": "string",
                        "description": "EC2 instance ID (i-xxx)"
                    }
                },
                "required": ["instance_id"]
            }
        ),
        Tool(
            name="stop_ec2_instance",
            description="Stop an EC2 instance (dry-run by default)",
            inputSchema={
                "type": "object",
                "properties": {
                    "instance_id": {
                        "type": "string",
                        "description": "EC2 instance ID to stop"
                    },
                    "dry_run": {
                        "type": "boolean",
                        "description": "If true, validates without executing",
                        "default": True
                    }
                },
                "required": ["instance_id"]
            }
        ),
        Tool(
            name="start_ec2_instance",
            description="Start an EC2 instance (dry-run by default)",
            inputSchema={
                "type": "object",
                "properties": {
                    "instance_id": {
                        "type": "string",
                        "description": "EC2 instance ID to start"
                    },
                    "dry_run": {
                        "type": "boolean",
                        "description": "If true, validates without executing",
                        "default": True
                    }
                },
                "required": ["instance_id"]
            }
        ),
        Tool(
            name="get_ec2_cpu",
            description="Get CPU utilization metrics for an EC2 instance",
            inputSchema={
                "type": "object",
                "properties": {
                    "instance_id": {
                        "type": "string",
                        "description": "EC2 instance ID"
                    },
                    "hours": {
                        "type": "integer",
                        "description": "Hours of data to retrieve",
                        "default": 1
                    }
                },
                "required": ["instance_id"]
            }
        ),
        Tool(
            name="list_alarms",
            description="List CloudWatch alarms",
            inputSchema={
                "type": "object",
                "properties": {
                    "state_filter": {
                        "type": "string",
                        "enum": ["OK", "ALARM", "INSUFFICIENT_DATA"],
                        "description": "Filter by alarm state"
                    }
                }
            }
        ),
        Tool(
            name="get_logs",
            description="Get recent CloudWatch log events",
            inputSchema={
                "type": "object",
                "properties": {
                    "log_group": {
                        "type": "string",
                        "description": "CloudWatch log group name"
                    },
                    "filter_pattern": {
                        "type": "string",
                        "description": "Filter pattern (e.g., 'ERROR')"
                    },
                    "hours": {
                        "type": "integer",
                        "description": "Hours of logs to retrieve",
                        "default": 1
                    },
                    "limit": {
                        "type": "integer",
                        "description": "Max events to return",
                        "default": 100
                    }
                },
                "required": ["log_group"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict[str, Any]) -> list[TextContent]:
    """Execute a tool call."""
    
    # Rate limiting
    if not rate_limiter.is_allowed():
        wait_time = rate_limiter.get_wait_time()
        return [TextContent(
            type="text",
            text=json.dumps({
                "error": "Rate limit exceeded",
                "retry_after_seconds": round(wait_time)
            })
        )]
    
    logger.info(f"Tool call: {name} with args: {arguments}")
    
    try:
        result = await execute_tool(name, arguments)
        return [TextContent(type="text", text=json.dumps(result, default=str))]
    except Exception as e:
        logger.error(f"Tool error: {e}")
        return [TextContent(
            type="text",
            text=json.dumps({"error": str(e)})
        )]

async def execute_tool(name: str, args: dict) -> Any:
    """Route tool calls to implementations."""
    
    if name == "list_ec2_instances":
        instances = ec2_tools.list_instances(
            state_filter=args.get("state_filter"),
            name_filter=args.get("name_filter")
        )
        return [i.model_dump() for i in instances]
    
    elif name == "get_ec2_instance":
        instance = ec2_tools.get_instance(args["instance_id"])
        return instance.model_dump() if instance else {"error": "Not found"}
    
    elif name == "stop_ec2_instance":
        return ec2_tools.stop_instance(
            args["instance_id"],
            dry_run=args.get("dry_run", CONFIG.dry_run_by_default)
        )
    
    elif name == "start_ec2_instance":
        return ec2_tools.start_instance(
            args["instance_id"],
            dry_run=args.get("dry_run", CONFIG.dry_run_by_default)
        )
    
    elif name == "get_ec2_cpu":
        return cw_tools.get_ec2_cpu(
            args["instance_id"],
            hours=args.get("hours", 1)
        )
    
    elif name == "list_alarms":
        alarms = cw_tools.list_alarms(args.get("state_filter"))
        return [a.model_dump() for a in alarms]
    
    elif name == "get_logs":
        return cw_tools.get_log_events(
            args["log_group"],
            filter_pattern=args.get("filter_pattern"),
            hours=args.get("hours", 1),
            limit=args.get("limit", 100)
        )
    
    else:
        return {"error": f"Unknown tool: {name}"}

async def main():
    """Run the MCP server."""
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

### Create tools/__init__.py

```python
"""AWS tools package."""
from .ec2 import EC2Tools
from .cloudwatch import CloudWatchTools

__all__ = ['EC2Tools', 'CloudWatchTools']
```

---

## Part 5: Testing (20 minutes)

### Test Individual Tools

```python
# test_tools.py
import asyncio
from tools.ec2 import EC2Tools
from tools.cloudwatch import CloudWatchTools

def test_ec2():
    ec2 = EC2Tools()
    
    print("Listing instances...")
    instances = ec2.list_instances()
    for inst in instances:
        print(f"  {inst.instance_id}: {inst.name} ({inst.state})")
    
    if instances:
        print(f"\nGetting details for {instances[0].instance_id}...")
        details = ec2.get_instance(instances[0].instance_id)
        print(f"  Type: {details.instance_type}")
        print(f"  State: {details.state}")

def test_cloudwatch():
    cw = CloudWatchTools()
    
    print("\nListing alarms...")
    alarms = cw.list_alarms()
    for alarm in alarms:
        print(f"  {alarm.name}: {alarm.state}")

if __name__ == "__main__":
    test_ec2()
    test_cloudwatch()
```

Run tests:
```bash
python test_tools.py
```

### Configure MCP Client

Add to your MCP client configuration (e.g., Claude Desktop):

```json
{
  "mcpServers": {
    "aws-ops": {
      "command": "python",
      "args": ["/path/to/aws-mcp-server/server.py"],
      "env": {
        "AWS_PROFILE": "your-profile",
        "AWS_REGION": "us-east-1"
      }
    }
  }
}
```

---

## Part 6: Security Considerations (10 minutes)

### Guardrails Implemented

1. **Rate limiting** - Prevents runaway API calls
2. **Dry-run default** - Destructive actions require explicit override
3. **Action allowlist** - Only permitted actions can execute
4. **Input validation** - Pydantic models validate all inputs

### Additional Security Measures

```python
# Add to config.py for production

@dataclass
class ProductionConfig(ServerConfig):
    # Require explicit confirmation for destructive actions
    require_confirmation: bool = True
    
    # Restrict to specific instance tags
    allowed_instance_tags: Dict[str, str] = None
    
    # Audit logging
    audit_log_path: str = "/var/log/mcp-aws-audit.log"
    
    def __post_init__(self):
        super().__post_init__()
        if self.allowed_instance_tags is None:
            self.allowed_instance_tags = {
                "Environment": "development"
            }
```

---

## Verification Checklist

- [ ] MCP server starts without errors
- [ ] list_ec2_instances returns instance data
- [ ] get_ec2_cpu returns metrics
- [ ] stop_instance works in dry-run mode
- [ ] Rate limiting prevents excessive calls
- [ ] Error handling returns useful messages

---

## Next Steps

- Week 24: Add RAG capabilities for runbook queries
- Week 25: Build agentic workflows with this MCP server
