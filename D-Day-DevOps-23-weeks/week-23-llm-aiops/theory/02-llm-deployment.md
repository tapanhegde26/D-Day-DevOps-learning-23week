# LLM Deployment for Operations

## Introduction

This module covers the practical aspects of deploying Large Language Models for operational use cases using AWS services. We'll focus on AWS Bedrock for managed inference and SageMaker JumpStart for more customized deployments.

---

## AWS Bedrock Overview

### What is Bedrock?

Amazon Bedrock is a fully managed service that provides access to foundation models from leading AI companies through a single API. For operations teams, it offers:

- **No infrastructure management** - AWS handles scaling, availability, and security
- **Pay-per-use pricing** - No upfront costs or reserved capacity required
- **Multiple model options** - Choose the right model for each use case
- **Enterprise security** - Data stays in your AWS account, not used for training

### Available Models (2024)

| Provider | Model | Best For | Input Cost (1K tokens) |
|----------|-------|----------|------------------------|
| Anthropic | Claude 3 Opus | Complex reasoning | $0.015 |
| Anthropic | Claude 3 Sonnet | Balanced performance | $0.003 |
| Anthropic | Claude 3 Haiku | Fast, simple tasks | $0.00025 |
| Amazon | Titan Text | General text | $0.0008 |
| Meta | Llama 2 | Open-source option | $0.00075 |
| Cohere | Command | Enterprise search | $0.0015 |

### Enabling Bedrock

```python
# Step 1: Request model access in AWS Console
# Bedrock → Model access → Request access for desired models

# Step 2: Verify access via CLI
import boto3

bedrock = boto3.client('bedrock', region_name='us-east-1')

# List available models
response = bedrock.list_foundation_models()
for model in response['modelSummaries']:
    print(f"{model['modelId']}: {model['modelName']}")
```

---

## Bedrock Runtime API

### Basic Invocation

```python
import boto3
import json

class BedrockClient:
    """Client for AWS Bedrock inference."""
    
    def __init__(self, region: str = 'us-east-1'):
        self.client = boto3.client('bedrock-runtime', region_name=region)
        self.default_model = 'anthropic.claude-3-sonnet-20240229-v1:0'
    
    def invoke(
        self,
        prompt: str,
        system: str = None,
        model_id: str = None,
        max_tokens: int = 1024,
        temperature: float = 0.0
    ) -> str:
        """Invoke a Bedrock model with a prompt."""
        
        model_id = model_id or self.default_model
        
        # Build request body (Claude format)
        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": max_tokens,
            "temperature": temperature,
            "messages": [
                {"role": "user", "content": prompt}
            ]
        }
        
        if system:
            body["system"] = system
        
        response = self.client.invoke_model(
            modelId=model_id,
            body=json.dumps(body),
            contentType='application/json',
            accept='application/json'
        )
        
        result = json.loads(response['body'].read())
        return result['content'][0]['text']


# Usage
client = BedrockClient()
response = client.invoke(
    prompt="Summarize this error log: Connection refused to database...",
    system="You are an SRE assistant. Be concise and actionable."
)
```

### Streaming Responses

For longer outputs, streaming provides better user experience:

```python
def invoke_streaming(self, prompt: str, system: str = None) -> Generator[str, None, None]:
    """Stream responses from Bedrock."""
    
    body = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 4096,
        "messages": [{"role": "user", "content": prompt}]
    }
    
    if system:
        body["system"] = system
    
    response = self.client.invoke_model_with_response_stream(
        modelId=self.default_model,
        body=json.dumps(body)
    )
    
    for event in response['body']:
        chunk = json.loads(event['chunk']['bytes'])
        if chunk['type'] == 'content_block_delta':
            yield chunk['delta'].get('text', '')


# Usage
for chunk in client.invoke_streaming("Explain this CloudWatch alarm..."):
    print(chunk, end='', flush=True)
```

### Conversation Management

```python
class ConversationManager:
    """Manage multi-turn conversations with Bedrock."""
    
    def __init__(self, client: BedrockClient, system: str = None):
        self.client = client
        self.system = system
        self.messages = []
    
    def send(self, user_message: str) -> str:
        """Send a message and get a response."""
        
        self.messages.append({
            "role": "user",
            "content": user_message
        })
        
        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 2048,
            "messages": self.messages
        }
        
        if self.system:
            body["system"] = self.system
        
        response = self.client.client.invoke_model(
            modelId=self.client.default_model,
            body=json.dumps(body)
        )
        
        result = json.loads(response['body'].read())
        assistant_message = result['content'][0]['text']
        
        self.messages.append({
            "role": "assistant",
            "content": assistant_message
        })
        
        return assistant_message
    
    def reset(self):
        """Clear conversation history."""
        self.messages = []


# Usage for incident investigation
conversation = ConversationManager(
    client,
    system="You are an SRE helping investigate an incident. Ask clarifying questions."
)

print(conversation.send("We're seeing high latency on the payment service"))
print(conversation.send("The latency started about 30 minutes ago"))
print(conversation.send("Yes, there was a deployment at 2:15 PM"))
```

---

## SageMaker JumpStart

### When to Use JumpStart vs Bedrock

| Criteria | Bedrock | SageMaker JumpStart |
|----------|---------|---------------------|
| Setup complexity | Low | Medium |
| Cost model | Per-token | Per-hour (instance) |
| Customization | Limited | Full fine-tuning |
| Model selection | Curated | Extensive |
| Best for | API access, variable load | High throughput, custom models |

### Deploying a Model with JumpStart

```python
from sagemaker.jumpstart.model import JumpStartModel

def deploy_jumpstart_model(
    model_id: str = "meta-textgeneration-llama-2-7b",
    instance_type: str = "ml.g5.2xlarge"
) -> str:
    """Deploy a JumpStart model and return the endpoint name."""
    
    model = JumpStartModel(model_id=model_id)
    
    predictor = model.deploy(
        initial_instance_count=1,
        instance_type=instance_type,
        endpoint_name=f"ops-llm-{model_id.split('-')[-1]}"
    )
    
    return predictor.endpoint_name


def invoke_jumpstart_endpoint(endpoint_name: str, prompt: str) -> str:
    """Invoke a deployed JumpStart endpoint."""
    
    runtime = boto3.client('sagemaker-runtime')
    
    payload = {
        "inputs": prompt,
        "parameters": {
            "max_new_tokens": 512,
            "temperature": 0.1,
            "do_sample": True
        }
    }
    
    response = runtime.invoke_endpoint(
        EndpointName=endpoint_name,
        ContentType='application/json',
        Body=json.dumps(payload)
    )
    
    result = json.loads(response['Body'].read())
    return result[0]['generated_text']
```

### Cost Comparison Example

```
Scenario: 1000 LLM calls per day, average 2K tokens each

Bedrock (Claude 3 Sonnet):
  - Input: 1000 × 2K × $0.003/1K = $6/day
  - Output: 1000 × 0.5K × $0.015/1K = $7.50/day
  - Total: ~$400/month

SageMaker JumpStart (Llama 2 on g5.2xlarge):
  - Instance: $1.21/hour × 24 × 30 = ~$870/month
  - But: Can handle much higher throughput
  
Break-even: ~2,200 calls/day
```

---

## Prompt Engineering for Operations

### Principles for Operational Prompts

1. **Be specific about the task** - Operations tasks have clear objectives
2. **Provide context** - Include relevant system information
3. **Request structured output** - JSON, markdown tables, or specific formats
4. **Include examples** - Show the expected output format
5. **Set boundaries** - Limit scope to prevent hallucination

### Prompt Templates for Common Tasks

#### Log Analysis Prompt

```python
LOG_ANALYSIS_PROMPT = """You are an SRE analyzing application logs during an incident.

## Context
Service: {service_name}
Environment: {environment}
Incident Start Time: {incident_start}
Current Alert: {alert_description}

## Instructions
Analyze the following logs and provide:
1. **Summary**: One paragraph describing what's happening
2. **Key Errors**: List of unique error messages with counts
3. **Timeline**: When did issues start? Any patterns?
4. **Likely Cause**: Your assessment of the root cause
5. **Recommended Actions**: What should the on-call engineer do next?

## Logs
```
{logs}
```

## Output Format
Respond in markdown with the sections listed above."""


def analyze_logs(
    service_name: str,
    environment: str,
    incident_start: str,
    alert_description: str,
    logs: str
) -> str:
    """Analyze logs using the structured prompt."""
    
    prompt = LOG_ANALYSIS_PROMPT.format(
        service_name=service_name,
        environment=environment,
        incident_start=incident_start,
        alert_description=alert_description,
        logs=logs[:50000]  # Limit log size
    )
    
    return client.invoke(prompt)
```

#### Alert Triage Prompt

```python
ALERT_TRIAGE_PROMPT = """You are an SRE triaging an alert.

## Alert Details
- Name: {alert_name}
- Severity: {severity}
- Service: {service}
- Description: {description}
- Current Value: {current_value}
- Threshold: {threshold}
- Duration: {duration}

## Recent Context
- Recent Deployments: {recent_deployments}
- Related Alerts (last hour): {related_alerts}
- Service Dependencies: {dependencies}

## Instructions
Provide a triage assessment:

1. **Urgency** (Critical/High/Medium/Low): How urgent is this?
2. **Likely Cause**: What's probably causing this?
3. **Impact Assessment**: What's the user/business impact?
4. **Immediate Actions**: What should be done right now?
5. **Escalation**: Should this be escalated? To whom?

Be concise and actionable. If you're uncertain, say so."""
```

#### Runbook Query Prompt

```python
RUNBOOK_QUERY_PROMPT = """You are a helpful assistant for on-call engineers.

## Available Runbooks
{runbook_summaries}

## Engineer's Question
{question}

## Instructions
1. Identify which runbook(s) are relevant
2. Provide a direct answer to the question
3. Include specific steps if applicable
4. Note any warnings or prerequisites
5. If the question isn't covered by available runbooks, say so clearly

Keep your response focused and actionable."""
```

### Structured Output with JSON

```python
import json
from pydantic import BaseModel
from typing import List, Optional

class AlertAnalysis(BaseModel):
    urgency: str
    likely_cause: str
    impact: str
    immediate_actions: List[str]
    should_escalate: bool
    escalate_to: Optional[str]
    confidence: float


STRUCTURED_ANALYSIS_PROMPT = """Analyze this alert and respond with valid JSON only.

Alert: {alert}

Respond with this exact JSON structure:
{{
    "urgency": "Critical|High|Medium|Low",
    "likely_cause": "string",
    "impact": "string",
    "immediate_actions": ["action1", "action2"],
    "should_escalate": true|false,
    "escalate_to": "team name or null",
    "confidence": 0.0-1.0
}}

JSON response:"""


def analyze_alert_structured(alert: dict) -> AlertAnalysis:
    """Get structured analysis of an alert."""
    
    prompt = STRUCTURED_ANALYSIS_PROMPT.format(alert=json.dumps(alert))
    
    response = client.invoke(prompt, temperature=0.0)
    
    # Parse and validate
    try:
        data = json.loads(response)
        return AlertAnalysis(**data)
    except (json.JSONDecodeError, ValueError) as e:
        # Fallback: try to extract JSON from response
        import re
        json_match = re.search(r'\{.*\}', response, re.DOTALL)
        if json_match:
            data = json.loads(json_match.group())
            return AlertAnalysis(**data)
        raise ValueError(f"Failed to parse LLM response: {e}")
```

---

## Error Handling and Reliability

### Retry Logic

```python
import time
from functools import wraps
from botocore.exceptions import ClientError

def retry_with_backoff(max_retries: int = 3, base_delay: float = 1.0):
    """Decorator for retrying Bedrock calls with exponential backoff."""
    
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except ClientError as e:
                    error_code = e.response['Error']['Code']
                    
                    # Retryable errors
                    if error_code in ['ThrottlingException', 'ServiceUnavailableException']:
                        last_exception = e
                        delay = base_delay * (2 ** attempt)
                        time.sleep(delay)
                        continue
                    
                    # Non-retryable errors
                    raise
                except Exception as e:
                    last_exception = e
                    delay = base_delay * (2 ** attempt)
                    time.sleep(delay)
            
            raise last_exception
        
        return wrapper
    return decorator


class RobustBedrockClient(BedrockClient):
    """Bedrock client with retry logic and error handling."""
    
    @retry_with_backoff(max_retries=3)
    def invoke(self, prompt: str, **kwargs) -> str:
        return super().invoke(prompt, **kwargs)
```

### Timeout Handling

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor, TimeoutError

class TimeoutBedrockClient(BedrockClient):
    """Bedrock client with timeout support."""
    
    def __init__(self, timeout_seconds: int = 30, **kwargs):
        super().__init__(**kwargs)
        self.timeout = timeout_seconds
        self.executor = ThreadPoolExecutor(max_workers=4)
    
    def invoke_with_timeout(self, prompt: str, **kwargs) -> str:
        """Invoke with a timeout."""
        
        future = self.executor.submit(self.invoke, prompt, **kwargs)
        
        try:
            return future.result(timeout=self.timeout)
        except TimeoutError:
            raise TimeoutError(
                f"Bedrock call timed out after {self.timeout} seconds"
            )
```

### Fallback Strategies

```python
class FallbackLLMClient:
    """Client with fallback to simpler models."""
    
    def __init__(self):
        self.client = boto3.client('bedrock-runtime')
        self.models = [
            'anthropic.claude-3-sonnet-20240229-v1:0',  # Primary
            'anthropic.claude-3-haiku-20240307-v1:0',   # Fallback 1
            'amazon.titan-text-express-v1',             # Fallback 2
        ]
    
    def invoke(self, prompt: str, **kwargs) -> str:
        """Try models in order until one succeeds."""
        
        last_error = None
        
        for model_id in self.models:
            try:
                return self._invoke_model(model_id, prompt, **kwargs)
            except ClientError as e:
                last_error = e
                if e.response['Error']['Code'] == 'ThrottlingException':
                    continue
                raise
        
        raise last_error
```

---

## Security Best Practices

### IAM Policies

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BedrockInvokeOnly",
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": [
                "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-sonnet*",
                "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-haiku*"
            ]
        },
        {
            "Sid": "DenyExpensiveModels",
            "Effect": "Deny",
            "Action": "bedrock:InvokeModel",
            "Resource": [
                "arn:aws:bedrock:*::foundation-model/anthropic.claude-3-opus*"
            ]
        }
    ]
}
```

### Input Sanitization

```python
import re

class SecureBedrockClient(BedrockClient):
    """Bedrock client with input sanitization."""
    
    # Patterns that might indicate prompt injection
    SUSPICIOUS_PATTERNS = [
        r'ignore previous instructions',
        r'disregard.*system prompt',
        r'you are now',
        r'new instructions:',
    ]
    
    def sanitize_input(self, text: str) -> str:
        """Remove potentially dangerous content from input."""
        
        # Check for suspicious patterns
        for pattern in self.SUSPICIOUS_PATTERNS:
            if re.search(pattern, text, re.IGNORECASE):
                raise ValueError(f"Suspicious pattern detected in input")
        
        # Limit input length
        max_length = 100000
        if len(text) > max_length:
            text = text[:max_length] + "\n[TRUNCATED]"
        
        return text
    
    def invoke(self, prompt: str, **kwargs) -> str:
        prompt = self.sanitize_input(prompt)
        return super().invoke(prompt, **kwargs)
```

### Audit Logging

```python
import logging
import hashlib
from datetime import datetime

class AuditedBedrockClient(BedrockClient):
    """Bedrock client with audit logging."""
    
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.logger = logging.getLogger('bedrock-audit')
    
    def invoke(self, prompt: str, **kwargs) -> str:
        # Generate request ID
        request_id = hashlib.sha256(
            f"{datetime.utcnow().isoformat()}{prompt[:100]}".encode()
        ).hexdigest()[:16]
        
        # Log request (without full prompt for privacy)
        self.logger.info(
            "Bedrock request",
            extra={
                'request_id': request_id,
                'model': kwargs.get('model_id', self.default_model),
                'prompt_length': len(prompt),
                'prompt_preview': prompt[:200] + '...' if len(prompt) > 200 else prompt,
                'timestamp': datetime.utcnow().isoformat()
            }
        )
        
        start_time = time.time()
        
        try:
            response = super().invoke(prompt, **kwargs)
            
            # Log success
            self.logger.info(
                "Bedrock response",
                extra={
                    'request_id': request_id,
                    'response_length': len(response),
                    'latency_ms': (time.time() - start_time) * 1000,
                    'status': 'success'
                }
            )
            
            return response
            
        except Exception as e:
            # Log failure
            self.logger.error(
                "Bedrock error",
                extra={
                    'request_id': request_id,
                    'error': str(e),
                    'latency_ms': (time.time() - start_time) * 1000,
                    'status': 'error'
                }
            )
            raise
```

---

## Cost Management

### Token Counting

```python
import tiktoken

class CostTracker:
    """Track and estimate LLM costs."""
    
    # Pricing per 1K tokens (update as needed)
    PRICING = {
        'anthropic.claude-3-sonnet-20240229-v1:0': {
            'input': 0.003,
            'output': 0.015
        },
        'anthropic.claude-3-haiku-20240307-v1:0': {
            'input': 0.00025,
            'output': 0.00125
        }
    }
    
    def __init__(self):
        self.encoder = tiktoken.get_encoding("cl100k_base")
        self.total_cost = 0.0
        self.calls = []
    
    def count_tokens(self, text: str) -> int:
        """Count tokens in text."""
        return len(self.encoder.encode(text))
    
    def estimate_cost(
        self,
        input_text: str,
        output_text: str,
        model_id: str
    ) -> float:
        """Estimate cost for a call."""
        
        pricing = self.PRICING.get(model_id, self.PRICING[list(self.PRICING.keys())[0]])
        
        input_tokens = self.count_tokens(input_text)
        output_tokens = self.count_tokens(output_text)
        
        cost = (
            (input_tokens / 1000) * pricing['input'] +
            (output_tokens / 1000) * pricing['output']
        )
        
        return cost
    
    def record_call(
        self,
        input_text: str,
        output_text: str,
        model_id: str
    ):
        """Record a call for tracking."""
        
        cost = self.estimate_cost(input_text, output_text, model_id)
        self.total_cost += cost
        
        self.calls.append({
            'timestamp': datetime.utcnow().isoformat(),
            'model': model_id,
            'input_tokens': self.count_tokens(input_text),
            'output_tokens': self.count_tokens(output_text),
            'cost': cost
        })
    
    def get_summary(self) -> dict:
        """Get cost summary."""
        return {
            'total_cost': self.total_cost,
            'total_calls': len(self.calls),
            'average_cost_per_call': self.total_cost / len(self.calls) if self.calls else 0
        }
```

### Budget Enforcement

```python
class BudgetEnforcedClient(BedrockClient):
    """Bedrock client with budget limits."""
    
    def __init__(
        self,
        hourly_budget: float = 10.0,
        daily_budget: float = 100.0,
        **kwargs
    ):
        super().__init__(**kwargs)
        self.hourly_budget = hourly_budget
        self.daily_budget = daily_budget
        self.cost_tracker = CostTracker()
        self._hourly_spend = 0.0
        self._daily_spend = 0.0
        self._last_hour = datetime.utcnow().hour
        self._last_day = datetime.utcnow().date()
    
    def _reset_if_needed(self):
        """Reset counters if time period has passed."""
        now = datetime.utcnow()
        
        if now.hour != self._last_hour:
            self._hourly_spend = 0.0
            self._last_hour = now.hour
        
        if now.date() != self._last_day:
            self._daily_spend = 0.0
            self._last_day = now.date()
    
    def invoke(self, prompt: str, **kwargs) -> str:
        self._reset_if_needed()
        
        # Estimate cost before calling
        estimated_output_tokens = kwargs.get('max_tokens', 1024)
        estimated_cost = self.cost_tracker.estimate_cost(
            prompt,
            "x" * estimated_output_tokens * 4,  # Rough estimate
            kwargs.get('model_id', self.default_model)
        )
        
        # Check budgets
        if self._hourly_spend + estimated_cost > self.hourly_budget:
            raise BudgetExceededError(
                f"Hourly budget of ${self.hourly_budget} would be exceeded"
            )
        
        if self._daily_spend + estimated_cost > self.daily_budget:
            raise BudgetExceededError(
                f"Daily budget of ${self.daily_budget} would be exceeded"
            )
        
        # Make the call
        response = super().invoke(prompt, **kwargs)
        
        # Track actual cost
        actual_cost = self.cost_tracker.estimate_cost(
            prompt,
            response,
            kwargs.get('model_id', self.default_model)
        )
        
        self._hourly_spend += actual_cost
        self._daily_spend += actual_cost
        self.cost_tracker.record_call(
            prompt,
            response,
            kwargs.get('model_id', self.default_model)
        )
        
        return response


class BudgetExceededError(Exception):
    """Raised when LLM budget is exceeded."""
    pass
```

---

## Summary

### Key Takeaways

1. **Bedrock is the easiest path** for getting started with LLMs in AWS
2. **Prompt engineering matters** - Well-structured prompts dramatically improve results
3. **Always implement cost controls** - LLM costs can spiral quickly
4. **Security is non-negotiable** - Sanitize inputs, audit calls, limit permissions
5. **Plan for failures** - Implement retries, timeouts, and fallbacks

### Production Checklist

- [ ] IAM policies restrict model access appropriately
- [ ] Cost tracking and budgets are in place
- [ ] Retry logic handles transient failures
- [ ] Timeouts prevent hung requests
- [ ] Audit logging captures all LLM interactions
- [ ] Input sanitization prevents prompt injection
- [ ] Fallback models are configured

---

## Next Steps

Continue to the labs:
- [Lab 01: Bedrock Setup](../labs/lab-01-bedrock-setup.md) - Configure Bedrock and build a cost optimization assistant
- [Lab 02: MCP Server](../labs/lab-02-mcp-server.md) - Build a custom MCP server for AWS operations
