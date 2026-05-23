# Lab 01: AWS Bedrock Setup and Cost Optimization Assistant

## Objective

Configure AWS Bedrock and build a practical cost optimization assistant that analyzes your AWS spending and provides actionable recommendations.

## Prerequisites

- AWS account with administrator access
- Python 3.9+
- AWS CLI configured
- Basic understanding of AWS Cost Explorer

## Duration

90 minutes

---

## Part 1: Enable AWS Bedrock (15 minutes)

### Step 1: Request Model Access

1. Navigate to AWS Console → Amazon Bedrock
2. Select "Model access" from the left sidebar
3. Click "Manage model access"
4. Request access to:
   - Anthropic Claude 3 Sonnet
   - Anthropic Claude 3 Haiku
5. Wait for approval (usually instant for these models)

### Step 2: Verify Access via CLI

```bash
# Install/update boto3
pip install boto3 --upgrade

# Test access
python3 << 'EOF'
import boto3

bedrock = boto3.client('bedrock', region_name='us-east-1')
response = bedrock.list_foundation_models(
    byProvider='Anthropic'
)

print("Available Anthropic models:")
for model in response['modelSummaries']:
    print(f"  - {model['modelId']}")
EOF
```

Expected output:
```
Available Anthropic models:
  - anthropic.claude-3-sonnet-20240229-v1:0
  - anthropic.claude-3-haiku-20240307-v1:0
  ...
```

### Step 3: Create IAM Policy for Bedrock

Create a policy that allows Bedrock access with cost controls:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BedrockInvoke",
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": [
                "arn:aws:bedrock:*::foundation-model/anthropic.claude-3-sonnet*",
                "arn:aws:bedrock:*::foundation-model/anthropic.claude-3-haiku*"
            ]
        },
        {
            "Sid": "BedrockList",
            "Effect": "Allow",
            "Action": [
                "bedrock:ListFoundationModels",
                "bedrock:GetFoundationModel"
            ],
            "Resource": "*"
        }
    ]
}
```

---

## Part 2: Build the Cost Optimization Assistant (45 minutes)

### Project Structure

```
cost-optimizer/
├── requirements.txt
├── config.py
├── bedrock_client.py
├── cost_analyzer.py
├── prompts.py
└── main.py
```

### Step 1: Create requirements.txt

```text
boto3>=1.34.0
pandas>=2.0.0
tabulate>=0.9.0
python-dateutil>=2.8.0
```

Install dependencies:
```bash
pip install -r requirements.txt
```

### Step 2: Create config.py

```python
"""Configuration for the cost optimization assistant."""

from dataclasses import dataclass
from typing import Optional

@dataclass
class Config:
    """Application configuration."""
    
    # AWS settings
    aws_region: str = "us-east-1"
    
    # Bedrock settings
    model_id: str = "anthropic.claude-3-sonnet-20240229-v1:0"
    max_tokens: int = 2048
    temperature: float = 0.0
    
    # Cost controls
    max_daily_llm_cost: float = 10.0  # USD
    max_input_tokens: int = 50000
    
    # Analysis settings
    lookback_days: int = 30
    min_savings_threshold: float = 10.0  # USD


# Default configuration
DEFAULT_CONFIG = Config()
```

### Step 3: Create bedrock_client.py

```python
"""Bedrock client with cost tracking and error handling."""

import json
import time
import logging
from datetime import datetime, date
from typing import Optional, Generator
from dataclasses import dataclass, field

import boto3
from botocore.exceptions import ClientError

from config import Config, DEFAULT_CONFIG

logger = logging.getLogger(__name__)


@dataclass
class UsageMetrics:
    """Track LLM usage and costs."""
    
    total_input_tokens: int = 0
    total_output_tokens: int = 0
    total_calls: int = 0
    total_cost: float = 0.0
    calls_today: int = 0
    cost_today: float = 0.0
    last_reset_date: date = field(default_factory=date.today)
    
    # Pricing per 1K tokens
    INPUT_PRICE = 0.003   # Claude 3 Sonnet
    OUTPUT_PRICE = 0.015
    
    def record_call(self, input_tokens: int, output_tokens: int):
        """Record a call and update metrics."""
        
        # Reset daily counters if needed
        if date.today() > self.last_reset_date:
            self.calls_today = 0
            self.cost_today = 0.0
            self.last_reset_date = date.today()
        
        # Calculate cost
        cost = (
            (input_tokens / 1000) * self.INPUT_PRICE +
            (output_tokens / 1000) * self.OUTPUT_PRICE
        )
        
        # Update metrics
        self.total_input_tokens += input_tokens
        self.total_output_tokens += output_tokens
        self.total_calls += 1
        self.total_cost += cost
        self.calls_today += 1
        self.cost_today += cost
        
        return cost


class BedrockClient:
    """AWS Bedrock client with cost tracking."""
    
    def __init__(self, config: Config = DEFAULT_CONFIG):
        self.config = config
        self.client = boto3.client(
            'bedrock-runtime',
            region_name=config.aws_region
        )
        self.metrics = UsageMetrics()
    
    def invoke(
        self,
        prompt: str,
        system: Optional[str] = None,
        max_tokens: Optional[int] = None
    ) -> str:
        """Invoke Bedrock model with cost controls."""
        
        # Check daily budget
        if self.metrics.cost_today >= self.config.max_daily_llm_cost:
            raise BudgetExceededError(
                f"Daily LLM budget of ${self.config.max_daily_llm_cost} exceeded. "
                f"Current spend: ${self.metrics.cost_today:.2f}"
            )
        
        # Check input size
        estimated_tokens = len(prompt) // 4  # Rough estimate
        if estimated_tokens > self.config.max_input_tokens:
            raise InputTooLargeError(
                f"Input too large: ~{estimated_tokens} tokens "
                f"(max: {self.config.max_input_tokens})"
            )
        
        # Build request
        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": max_tokens or self.config.max_tokens,
            "temperature": self.config.temperature,
            "messages": [{"role": "user", "content": prompt}]
        }
        
        if system:
            body["system"] = system
        
        # Make request with retry
        response = self._invoke_with_retry(body)
        
        # Parse response
        result = json.loads(response['body'].read())
        output_text = result['content'][0]['text']
        
        # Track usage
        input_tokens = result['usage']['input_tokens']
        output_tokens = result['usage']['output_tokens']
        cost = self.metrics.record_call(input_tokens, output_tokens)
        
        logger.info(
            f"Bedrock call: {input_tokens} in, {output_tokens} out, ${cost:.4f}"
        )
        
        return output_text
    
    def _invoke_with_retry(self, body: dict, max_retries: int = 3) -> dict:
        """Invoke with exponential backoff retry."""
        
        last_error = None
        
        for attempt in range(max_retries):
            try:
                return self.client.invoke_model(
                    modelId=self.config.model_id,
                    body=json.dumps(body),
                    contentType='application/json',
                    accept='application/json'
                )
            except ClientError as e:
                error_code = e.response['Error']['Code']
                
                if error_code in ['ThrottlingException', 'ServiceUnavailableException']:
                    last_error = e
                    delay = (2 ** attempt) + (time.time() % 1)
                    logger.warning(f"Retrying in {delay:.1f}s: {error_code}")
                    time.sleep(delay)
                    continue
                
                raise
        
        raise last_error
    
    def get_usage_summary(self) -> dict:
        """Get usage summary."""
        return {
            "total_calls": self.metrics.total_calls,
            "total_cost": f"${self.metrics.total_cost:.2f}",
            "calls_today": self.metrics.calls_today,
            "cost_today": f"${self.metrics.cost_today:.2f}",
            "daily_budget_remaining": f"${self.config.max_daily_llm_cost - self.metrics.cost_today:.2f}"
        }


class BudgetExceededError(Exception):
    """Raised when LLM budget is exceeded."""
    pass


class InputTooLargeError(Exception):
    """Raised when input is too large."""
    pass
```

### Step 4: Create cost_analyzer.py

```python
"""AWS Cost Explorer integration."""

import boto3
from datetime import datetime, timedelta
from typing import List, Dict, Any
import pandas as pd

from config import Config, DEFAULT_CONFIG


class CostAnalyzer:
    """Analyze AWS costs using Cost Explorer."""
    
    def __init__(self, config: Config = DEFAULT_CONFIG):
        self.config = config
        self.client = boto3.client('ce', region_name=config.aws_region)
    
    def get_cost_by_service(
        self,
        days: int = None
    ) -> pd.DataFrame:
        """Get costs grouped by service."""
        
        days = days or self.config.lookback_days
        end_date = datetime.now().date()
        start_date = end_date - timedelta(days=days)
        
        response = self.client.get_cost_and_usage(
            TimePeriod={
                'Start': start_date.isoformat(),
                'End': end_date.isoformat()
            },
            Granularity='MONTHLY',
            Metrics=['UnblendedCost'],
            GroupBy=[
                {'Type': 'DIMENSION', 'Key': 'SERVICE'}
            ]
        )
        
        # Parse results
        data = []
        for result in response['ResultsByTime']:
            period = result['TimePeriod']['Start']
            for group in result['Groups']:
                service = group['Keys'][0]
                cost = float(group['Metrics']['UnblendedCost']['Amount'])
                data.append({
                    'period': period,
                    'service': service,
                    'cost': cost
                })
        
        df = pd.DataFrame(data)
        
        # Aggregate by service
        summary = df.groupby('service')['cost'].sum().reset_index()
        summary = summary.sort_values('cost', ascending=False)
        summary['cost'] = summary['cost'].round(2)
        
        return summary
    
    def get_ec2_usage(self) -> Dict[str, Any]:
        """Get EC2 instance usage details."""
        
        ec2 = boto3.client('ec2', region_name=self.config.aws_region)
        
        # Get all instances
        response = ec2.describe_instances()
        
        instances = []
        for reservation in response['Reservations']:
            for instance in reservation['Instances']:
                instances.append({
                    'instance_id': instance['InstanceId'],
                    'instance_type': instance['InstanceType'],
                    'state': instance['State']['Name'],
                    'launch_time': instance.get('LaunchTime'),
                    'tags': {
                        tag['Key']: tag['Value']
                        for tag in instance.get('Tags', [])
                    }
                })
        
        return {
            'total_instances': len(instances),
            'running': len([i for i in instances if i['state'] == 'running']),
            'stopped': len([i for i in instances if i['state'] == 'stopped']),
            'instances': instances
        }
    
    def get_unused_resources(self) -> Dict[str, List]:
        """Identify potentially unused resources."""
        
        unused = {
            'unattached_ebs_volumes': [],
            'unused_elastic_ips': [],
            'old_snapshots': [],
            'idle_load_balancers': []
        }
        
        # Check for unattached EBS volumes
        ec2 = boto3.client('ec2', region_name=self.config.aws_region)
        
        volumes = ec2.describe_volumes(
            Filters=[{'Name': 'status', 'Values': ['available']}]
        )
        
        for vol in volumes['Volumes']:
            unused['unattached_ebs_volumes'].append({
                'volume_id': vol['VolumeId'],
                'size_gb': vol['Size'],
                'created': vol['CreateTime'].isoformat()
            })
        
        # Check for unused Elastic IPs
        addresses = ec2.describe_addresses()
        
        for addr in addresses['Addresses']:
            if 'InstanceId' not in addr and 'NetworkInterfaceId' not in addr:
                unused['unused_elastic_ips'].append({
                    'allocation_id': addr.get('AllocationId'),
                    'public_ip': addr['PublicIp']
                })
        
        # Check for old snapshots (>90 days)
        snapshots = ec2.describe_snapshots(OwnerIds=['self'])
        cutoff = datetime.now(snapshots['Snapshots'][0]['StartTime'].tzinfo) - timedelta(days=90) if snapshots['Snapshots'] else None
        
        for snap in snapshots.get('Snapshots', []):
            if cutoff and snap['StartTime'] < cutoff:
                unused['old_snapshots'].append({
                    'snapshot_id': snap['SnapshotId'],
                    'size_gb': snap['VolumeSize'],
                    'created': snap['StartTime'].isoformat()
                })
        
        return unused
    
    def get_savings_plans_coverage(self) -> Dict[str, Any]:
        """Check Savings Plans and Reserved Instance coverage."""
        
        end_date = datetime.now().date()
        start_date = end_date - timedelta(days=30)
        
        try:
            response = self.client.get_savings_plans_coverage(
                TimePeriod={
                    'Start': start_date.isoformat(),
                    'End': end_date.isoformat()
                },
                Granularity='MONTHLY'
            )
            
            coverage = response['SavingsPlansCoverages'][0] if response['SavingsPlansCoverages'] else None
            
            if coverage:
                return {
                    'coverage_percentage': float(coverage['Coverage']['CoveragePercentage']),
                    'on_demand_cost': float(coverage['Coverage']['OnDemandCost']),
                    'covered_cost': float(coverage['Coverage']['SpendCoveredBySavingsPlans'])
                }
        except Exception as e:
            return {'error': str(e)}
        
        return {'coverage_percentage': 0, 'on_demand_cost': 0, 'covered_cost': 0}
    
    def generate_cost_report(self) -> str:
        """Generate a comprehensive cost report."""
        
        report_parts = []
        
        # Cost by service
        report_parts.append("## Cost by Service (Last 30 Days)\n")
        costs = self.get_cost_by_service()
        report_parts.append(costs.to_string(index=False))
        report_parts.append(f"\nTotal: ${costs['cost'].sum():.2f}\n")
        
        # EC2 usage
        report_parts.append("\n## EC2 Instance Summary\n")
        ec2_usage = self.get_ec2_usage()
        report_parts.append(f"Total instances: {ec2_usage['total_instances']}")
        report_parts.append(f"Running: {ec2_usage['running']}")
        report_parts.append(f"Stopped: {ec2_usage['stopped']}\n")
        
        # Unused resources
        report_parts.append("\n## Potentially Unused Resources\n")
        unused = self.get_unused_resources()
        report_parts.append(f"Unattached EBS volumes: {len(unused['unattached_ebs_volumes'])}")
        report_parts.append(f"Unused Elastic IPs: {len(unused['unused_elastic_ips'])}")
        report_parts.append(f"Old snapshots (>90 days): {len(unused['old_snapshots'])}\n")
        
        # Savings Plans coverage
        report_parts.append("\n## Savings Plans Coverage\n")
        sp_coverage = self.get_savings_plans_coverage()
        if 'error' not in sp_coverage:
            report_parts.append(f"Coverage: {sp_coverage['coverage_percentage']:.1f}%")
            report_parts.append(f"On-demand cost: ${sp_coverage['on_demand_cost']:.2f}")
        
        return "\n".join(report_parts)
```

### Step 5: Create prompts.py

```python
"""Prompt templates for the cost optimization assistant."""

SYSTEM_PROMPT = """You are an AWS cost optimization expert assistant. Your role is to:

1. Analyze AWS cost data and identify optimization opportunities
2. Provide specific, actionable recommendations
3. Estimate potential savings for each recommendation
4. Prioritize recommendations by impact and effort

Guidelines:
- Be specific with instance types, service names, and numbers
- Always estimate potential monthly savings when possible
- Consider both immediate wins and longer-term optimizations
- Flag any risks or considerations for each recommendation
- Use clear, concise language suitable for engineering teams

Do NOT:
- Make up numbers or costs that aren't in the provided data
- Recommend changes without considering potential impact
- Suggest overly complex solutions for small savings"""


ANALYSIS_PROMPT = """Analyze the following AWS cost report and provide optimization recommendations.

## Cost Report
{cost_report}

## Analysis Request
Please provide:

1. **Executive Summary** (2-3 sentences)
   - Overall cost health assessment
   - Top spending areas

2. **Quick Wins** (can be done this week)
   - List specific actions with estimated savings
   - Include commands or console steps where applicable

3. **Medium-Term Optimizations** (1-4 weeks)
   - Architectural or configuration changes
   - Reserved capacity recommendations

4. **Long-Term Strategy**
   - Cost governance improvements
   - Monitoring and alerting recommendations

5. **Estimated Total Monthly Savings**
   - Sum up potential savings from all recommendations

Format your response in clear markdown with specific, actionable items."""


SPECIFIC_QUESTION_PROMPT = """Based on the AWS cost data below, answer the following question.

## Cost Data
{cost_data}

## Question
{question}

Provide a specific, data-driven answer. If the data doesn't contain enough information to answer fully, say so and explain what additional data would be needed."""
```

### Step 6: Create main.py

```python
#!/usr/bin/env python3
"""Cost Optimization Assistant - Main entry point."""

import argparse
import json
import sys
from datetime import datetime

from config import Config, DEFAULT_CONFIG
from bedrock_client import BedrockClient, BudgetExceededError
from cost_analyzer import CostAnalyzer
from prompts import SYSTEM_PROMPT, ANALYSIS_PROMPT, SPECIFIC_QUESTION_PROMPT


def run_analysis(config: Config) -> str:
    """Run full cost analysis and get recommendations."""
    
    print("Gathering AWS cost data...")
    analyzer = CostAnalyzer(config)
    cost_report = analyzer.generate_cost_report()
    
    print("\nCost Report:")
    print("-" * 50)
    print(cost_report)
    print("-" * 50)
    
    print("\nAnalyzing with LLM...")
    client = BedrockClient(config)
    
    prompt = ANALYSIS_PROMPT.format(cost_report=cost_report)
    
    recommendations = client.invoke(prompt, system=SYSTEM_PROMPT)
    
    print("\n" + "=" * 50)
    print("OPTIMIZATION RECOMMENDATIONS")
    print("=" * 50)
    print(recommendations)
    
    # Print usage summary
    print("\n" + "-" * 50)
    print("LLM Usage Summary:")
    for key, value in client.get_usage_summary().items():
        print(f"  {key}: {value}")
    
    return recommendations


def ask_question(question: str, config: Config) -> str:
    """Ask a specific question about costs."""
    
    print("Gathering AWS cost data...")
    analyzer = CostAnalyzer(config)
    cost_report = analyzer.generate_cost_report()
    
    print("Analyzing...")
    client = BedrockClient(config)
    
    prompt = SPECIFIC_QUESTION_PROMPT.format(
        cost_data=cost_report,
        question=question
    )
    
    answer = client.invoke(prompt, system=SYSTEM_PROMPT)
    
    print("\nAnswer:")
    print("-" * 50)
    print(answer)
    
    return answer


def interactive_mode(config: Config):
    """Run in interactive mode."""
    
    print("AWS Cost Optimization Assistant")
    print("=" * 40)
    print("Commands:")
    print("  analyze  - Run full cost analysis")
    print("  ask      - Ask a specific question")
    print("  usage    - Show LLM usage stats")
    print("  quit     - Exit")
    print()
    
    client = BedrockClient(config)
    analyzer = CostAnalyzer(config)
    cost_report = None
    
    while True:
        try:
            command = input("\n> ").strip().lower()
            
            if command == 'quit' or command == 'exit':
                print("Goodbye!")
                break
            
            elif command == 'analyze':
                run_analysis(config)
            
            elif command == 'ask':
                question = input("Question: ").strip()
                if question:
                    ask_question(question, config)
            
            elif command == 'usage':
                print("\nLLM Usage Summary:")
                for key, value in client.get_usage_summary().items():
                    print(f"  {key}: {value}")
            
            else:
                print("Unknown command. Try: analyze, ask, usage, quit")
        
        except BudgetExceededError as e:
            print(f"\nBudget exceeded: {e}")
            print("Increase daily budget in config or wait until tomorrow.")
        
        except KeyboardInterrupt:
            print("\nGoodbye!")
            break
        
        except Exception as e:
            print(f"\nError: {e}")


def main():
    parser = argparse.ArgumentParser(
        description="AWS Cost Optimization Assistant"
    )
    parser.add_argument(
        '--analyze',
        action='store_true',
        help='Run full cost analysis'
    )
    parser.add_argument(
        '--ask',
        type=str,
        help='Ask a specific question'
    )
    parser.add_argument(
        '--region',
        type=str,
        default='us-east-1',
        help='AWS region'
    )
    parser.add_argument(
        '--budget',
        type=float,
        default=10.0,
        help='Daily LLM budget in USD'
    )
    parser.add_argument(
        '--interactive',
        action='store_true',
        help='Run in interactive mode'
    )
    
    args = parser.parse_args()
    
    # Create config
    config = Config(
        aws_region=args.region,
        max_daily_llm_cost=args.budget
    )
    
    if args.analyze:
        run_analysis(config)
    elif args.ask:
        ask_question(args.ask, config)
    elif args.interactive:
        interactive_mode(config)
    else:
        # Default to interactive mode
        interactive_mode(config)


if __name__ == '__main__':
    main()
```

---

## Part 3: Test the Assistant (20 minutes)

### Step 1: Run Basic Analysis

```bash
cd cost-optimizer
python main.py --analyze
```

### Step 2: Ask Specific Questions

```bash
python main.py --ask "Which service has the highest cost and what can I do about it?"
```

### Step 3: Interactive Mode

```bash
python main.py --interactive
```

Try these questions:
- "What are my top 3 cost optimization opportunities?"
- "How much could I save by using Reserved Instances?"
- "Are there any resources I should delete?"

---

## Part 4: Extend the Assistant (10 minutes)

### Add CloudWatch Metrics Integration

```python
# Add to cost_analyzer.py

def get_ec2_utilization(self, instance_id: str, days: int = 7) -> Dict:
    """Get CPU utilization for an EC2 instance."""
    
    cloudwatch = boto3.client('cloudwatch', region_name=self.config.aws_region)
    
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(days=days)
    
    response = cloudwatch.get_metric_statistics(
        Namespace='AWS/EC2',
        MetricName='CPUUtilization',
        Dimensions=[
            {'Name': 'InstanceId', 'Value': instance_id}
        ],
        StartTime=start_time,
        EndTime=end_time,
        Period=3600,  # 1 hour
        Statistics=['Average', 'Maximum']
    )
    
    if not response['Datapoints']:
        return {'error': 'No data available'}
    
    avg_cpu = sum(d['Average'] for d in response['Datapoints']) / len(response['Datapoints'])
    max_cpu = max(d['Maximum'] for d in response['Datapoints'])
    
    return {
        'instance_id': instance_id,
        'avg_cpu_percent': round(avg_cpu, 2),
        'max_cpu_percent': round(max_cpu, 2),
        'recommendation': 'Consider downsizing' if avg_cpu < 10 else 'Appropriately sized'
    }
```

---

## Verification Checklist

- [ ] Bedrock model access is enabled
- [ ] IAM policy restricts to approved models
- [ ] Cost tracking is working
- [ ] Budget limits prevent overspending
- [ ] Analysis provides actionable recommendations
- [ ] Error handling works for API failures

---

## Troubleshooting

### "Access Denied" Error
- Verify model access is approved in Bedrock console
- Check IAM policy includes bedrock:InvokeModel permission

### "Throttling" Errors
- The retry logic should handle this automatically
- If persistent, reduce request frequency

### Empty Cost Data
- Ensure Cost Explorer is enabled (takes 24 hours to activate)
- Check you have cost data in the specified region

---

## Next Steps

Continue to [Lab 02: MCP Server](lab-02-mcp-server.md) to build a custom MCP server for AWS operations.
