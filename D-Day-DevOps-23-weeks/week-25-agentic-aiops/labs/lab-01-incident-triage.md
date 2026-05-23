# Lab 01: LLM Agent for Incident Triage

## Objective

Build an LLM-powered incident triage agent that receives alerts from AlertManager, gathers context, queries the RAG knowledge base, and posts triage summaries to Slack.

## Prerequisites

- Completed Weeks 23-24 labs
- AlertManager configured
- Slack workspace with bot permissions
- AWS Lambda access

## Duration

90 minutes

---

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ AlertManager│────▶│   Lambda    │────▶│   Slack     │
│             │     │  (Triage)   │     │  Channel    │
└─────────────┘     └──────┬──────┘     └─────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Bedrock  │ │   RAG    │ │CloudWatch│
        │  Claude  │ │ (Week 24)│ │  Logs    │
        └──────────┘ └──────────┘ └──────────┘
```

---

## Part 1: Project Setup (15 minutes)

### Project Structure

```
incident-triage/
├── requirements.txt
├── handler.py
├── triage_agent.py
├── context_gatherer.py
├── slack_client.py
├── config.py
└── template.yaml  # SAM template
```

### requirements.txt

```text
boto3>=1.34.0
slack-sdk>=3.21.0
requests>=2.31.0
pydantic>=2.0.0
```

### config.py

```python
"""Configuration for incident triage agent."""

import os

class Config:
    # AWS
    AWS_REGION = os.getenv('AWS_REGION', 'us-east-1')
    BEDROCK_MODEL = os.getenv('BEDROCK_MODEL', 'anthropic.claude-3-sonnet-20240229-v1:0')
    
    # Slack
    SLACK_BOT_TOKEN = os.getenv('SLACK_BOT_TOKEN')
    SLACK_CHANNEL = os.getenv('SLACK_CHANNEL', '#incidents')
    
    # RAG
    RAG_API_URL = os.getenv('RAG_API_URL', 'http://localhost:8000')
    
    # Triage settings
    MAX_LOG_LINES = 50
    CONTEXT_WINDOW_MINUTES = 30
```

---

## Part 2: Context Gatherer (20 minutes)

### context_gatherer.py

```python
"""Gather context for incident triage."""

import boto3
from datetime import datetime, timedelta
from typing import Dict, List, Optional
import requests

from config import Config

class ContextGatherer:
    """Gather operational context for an alert."""
    
    def __init__(self):
        self.cloudwatch = boto3.client('cloudwatch', region_name=Config.AWS_REGION)
        self.logs = boto3.client('logs', region_name=Config.AWS_REGION)
        self.ec2 = boto3.client('ec2', region_name=Config.AWS_REGION)
    
    def gather(self, alert: Dict) -> Dict:
        """Gather all context for an alert."""
        
        service = alert.get('labels', {}).get('service', 'unknown')
        
        context = {
            'alert': alert,
            'logs': self._get_logs(service),
            'metrics': self._get_metrics(service, alert),
            'recent_changes': self._get_recent_changes(service),
            'related_alerts': self._get_related_alerts(service),
            'runbook_info': self._query_rag(alert)
        }
        
        return context
    
    def _get_logs(self, service: str) -> List[Dict]:
        """Get recent error logs."""
        
        log_group = f"/aws/ecs/{service}"
        
        end_time = int(datetime.utcnow().timestamp() * 1000)
        start_time = end_time - (Config.CONTEXT_WINDOW_MINUTES * 60 * 1000)
        
        try:
            response = self.logs.filter_log_events(
                logGroupName=log_group,
                startTime=start_time,
                endTime=end_time,
                filterPattern='ERROR',
                limit=Config.MAX_LOG_LINES
            )
            
            return [
                {
                    'timestamp': datetime.fromtimestamp(e['timestamp']/1000).isoformat(),
                    'message': e['message'][:500]
                }
                for e in response.get('events', [])
            ]
        except Exception as e:
            return [{'error': str(e)}]
    
    def _get_metrics(self, service: str, alert: Dict) -> Dict:
        """Get relevant metrics."""
        
        metric_name = alert.get('labels', {}).get('metric', 'CPUUtilization')
        
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(minutes=Config.CONTEXT_WINDOW_MINUTES)
        
        try:
            response = self.cloudwatch.get_metric_statistics(
                Namespace='AWS/ECS',
                MetricName=metric_name,
                Dimensions=[{'Name': 'ServiceName', 'Value': service}],
                StartTime=start_time,
                EndTime=end_time,
                Period=60,
                Statistics=['Average', 'Maximum']
            )
            
            if response['Datapoints']:
                latest = max(response['Datapoints'], key=lambda x: x['Timestamp'])
                return {
                    'metric': metric_name,
                    'current': latest['Average'],
                    'max': latest['Maximum'],
                    'timestamp': latest['Timestamp'].isoformat()
                }
        except Exception as e:
            return {'error': str(e)}
        
        return {}
    
    def _get_recent_changes(self, service: str) -> List[Dict]:
        """Get recent deployments/changes."""
        
        # This would integrate with your deployment system
        # Example: query CodeDeploy, ArgoCD, etc.
        
        return []
    
    def _get_related_alerts(self, service: str) -> List[Dict]:
        """Get other active alerts for the service."""
        
        # This would query AlertManager API
        # Example implementation:
        
        return []
    
    def _query_rag(self, alert: Dict) -> str:
        """Query RAG system for relevant runbook info."""
        
        query = f"{alert.get('alertname', '')} {alert.get('labels', {}).get('service', '')}"
        
        try:
            response = requests.post(
                f"{Config.RAG_API_URL}/query",
                json={
                    'question': f"How do I handle: {query}",
                    'doc_type': 'runbook',
                    'top_k': 3
                },
                timeout=10
            )
            
            if response.ok:
                return response.json().get('answer', 'No runbook found')
        except Exception as e:
            return f"RAG query failed: {e}"
        
        return "No runbook information available"
```

---

## Part 3: Triage Agent (25 minutes)

### triage_agent.py

```python
"""LLM-powered incident triage agent."""

import boto3
import json
from typing import Dict
from dataclasses import dataclass

from config import Config
from context_gatherer import ContextGatherer

@dataclass
class TriageResult:
    """Result of incident triage."""
    severity_assessment: str
    likely_cause: str
    impact: str
    recommended_actions: list
    runbook_reference: str
    confidence: float
    raw_analysis: str

class TriageAgent:
    """Agent for triaging incidents."""
    
    SYSTEM_PROMPT = """You are an expert SRE performing incident triage.

Your job is to quickly assess an alert and provide actionable information for the on-call engineer.

Based on the alert and context provided, determine:
1. Severity Assessment: Is this critical, high, medium, or low?
2. Likely Cause: What's probably causing this issue?
3. Impact: What's the user/business impact?
4. Recommended Actions: What should the on-call do first?
5. Confidence: How confident are you (0-1)?

Be concise and actionable. Focus on what matters most."""

    TRIAGE_PROMPT = """Alert Details:
- Name: {alert_name}
- Severity: {severity}
- Service: {service}
- Description: {description}
- Started: {started_at}

Recent Logs (errors):
{logs}

Current Metrics:
{metrics}

Recent Changes:
{changes}

Related Alerts:
{related}

Runbook Information:
{runbook}

Provide your triage assessment in this JSON format:
{{
    "severity_assessment": "critical|high|medium|low",
    "likely_cause": "brief description",
    "impact": "user/business impact",
    "recommended_actions": ["action 1", "action 2"],
    "confidence": 0.0-1.0
}}"""

    def __init__(self):
        self.bedrock = boto3.client('bedrock-runtime', region_name=Config.AWS_REGION)
        self.context_gatherer = ContextGatherer()
    
    def triage(self, alert: Dict) -> TriageResult:
        """Perform triage on an alert."""
        
        # Gather context
        context = self.context_gatherer.gather(alert)
        
        # Build prompt
        prompt = self._build_prompt(alert, context)
        
        # Get LLM analysis
        response = self._invoke_llm(prompt)
        
        # Parse response
        return self._parse_response(response, context)
    
    def _build_prompt(self, alert: Dict, context: Dict) -> str:
        """Build the triage prompt."""
        
        logs_text = "\n".join([
            f"  {log.get('timestamp', 'N/A')}: {log.get('message', 'N/A')}"
            for log in context.get('logs', [])[:10]
        ]) or "No error logs found"
        
        metrics_text = json.dumps(context.get('metrics', {}), indent=2)
        
        changes_text = "\n".join([
            f"  - {c.get('description', 'Unknown change')}"
            for c in context.get('recent_changes', [])
        ]) or "No recent changes found"
        
        related_text = "\n".join([
            f"  - {a.get('alertname', 'Unknown')}: {a.get('status', 'Unknown')}"
            for a in context.get('related_alerts', [])
        ]) or "No related alerts"
        
        return self.TRIAGE_PROMPT.format(
            alert_name=alert.get('alertname', 'Unknown'),
            severity=alert.get('labels', {}).get('severity', 'Unknown'),
            service=alert.get('labels', {}).get('service', 'Unknown'),
            description=alert.get('annotations', {}).get('description', 'No description'),
            started_at=alert.get('startsAt', 'Unknown'),
            logs=logs_text,
            metrics=metrics_text,
            changes=changes_text,
            related=related_text,
            runbook=context.get('runbook_info', 'No runbook available')
        )
    
    def _invoke_llm(self, prompt: str) -> str:
        """Invoke Bedrock LLM."""
        
        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1024,
            "temperature": 0,
            "system": self.SYSTEM_PROMPT,
            "messages": [{"role": "user", "content": prompt}]
        }
        
        response = self.bedrock.invoke_model(
            modelId=Config.BEDROCK_MODEL,
            body=json.dumps(body)
        )
        
        result = json.loads(response['body'].read())
        return result['content'][0]['text']
    
    def _parse_response(self, response: str, context: Dict) -> TriageResult:
        """Parse LLM response into structured result."""
        
        try:
            # Find JSON in response
            start = response.find('{')
            end = response.rfind('}') + 1
            data = json.loads(response[start:end])
            
            return TriageResult(
                severity_assessment=data.get('severity_assessment', 'unknown'),
                likely_cause=data.get('likely_cause', 'Unknown'),
                impact=data.get('impact', 'Unknown'),
                recommended_actions=data.get('recommended_actions', []),
                runbook_reference=context.get('runbook_info', ''),
                confidence=data.get('confidence', 0.5),
                raw_analysis=response
            )
        except (json.JSONDecodeError, KeyError):
            return TriageResult(
                severity_assessment='unknown',
                likely_cause='Failed to parse LLM response',
                impact='Unknown',
                recommended_actions=['Review alert manually'],
                runbook_reference=context.get('runbook_info', ''),
                confidence=0.0,
                raw_analysis=response
            )
```

---

## Part 4: Slack Integration (15 minutes)

### slack_client.py

```python
"""Slack client for posting triage results."""

from slack_sdk import WebClient
from slack_sdk.errors import SlackApiError
from typing import Dict

from config import Config
from triage_agent import TriageResult

class SlackClient:
    """Post triage results to Slack."""
    
    def __init__(self):
        self.client = WebClient(token=Config.SLACK_BOT_TOKEN)
    
    def post_triage(self, alert: Dict, triage: TriageResult) -> bool:
        """Post triage result to Slack."""
        
        blocks = self._build_blocks(alert, triage)
        
        try:
            self.client.chat_postMessage(
                channel=Config.SLACK_CHANNEL,
                blocks=blocks,
                text=f"Incident Triage: {alert.get('alertname', 'Unknown Alert')}"
            )
            return True
        except SlackApiError as e:
            print(f"Slack error: {e}")
            return False
    
    def _build_blocks(self, alert: Dict, triage: TriageResult) -> list:
        """Build Slack blocks for triage message."""
        
        severity_emoji = {
            'critical': '🔴',
            'high': '🟠',
            'medium': '🟡',
            'low': '🟢'
        }.get(triage.severity_assessment.lower(), '⚪')
        
        actions_text = "\n".join([
            f"• {action}" for action in triage.recommended_actions
        ])
        
        return [
            {
                "type": "header",
                "text": {
                    "type": "plain_text",
                    "text": f"{severity_emoji} Incident Triage: {alert.get('alertname', 'Unknown')}"
                }
            },
            {
                "type": "section",
                "fields": [
                    {
                        "type": "mrkdwn",
                        "text": f"*Service:*\n{alert.get('labels', {}).get('service', 'Unknown')}"
                    },
                    {
                        "type": "mrkdwn",
                        "text": f"*Severity:*\n{triage.severity_assessment.upper()}"
                    }
                ]
            },
            {
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": f"*Likely Cause:*\n{triage.likely_cause}"
                }
            },
            {
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": f"*Impact:*\n{triage.impact}"
                }
            },
            {
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": f"*Recommended Actions:*\n{actions_text}"
                }
            },
            {
                "type": "context",
                "elements": [
                    {
                        "type": "mrkdwn",
                        "text": f"Confidence: {triage.confidence:.0%} | <{alert.get('generatorURL', '#')}|View in AlertManager>"
                    }
                ]
            },
            {
                "type": "divider"
            }
        ]
```

---

## Part 5: Lambda Handler (10 minutes)

### handler.py

```python
"""Lambda handler for AlertManager webhook."""

import json
from typing import Dict

from triage_agent import TriageAgent
from slack_client import SlackClient

# Initialize outside handler for reuse
triage_agent = TriageAgent()
slack_client = SlackClient()

def handler(event: Dict, context) -> Dict:
    """Handle AlertManager webhook."""
    
    # Parse AlertManager payload
    try:
        body = json.loads(event.get('body', '{}'))
    except json.JSONDecodeError:
        return {
            'statusCode': 400,
            'body': json.dumps({'error': 'Invalid JSON'})
        }
    
    alerts = body.get('alerts', [])
    
    results = []
    for alert in alerts:
        # Only triage firing alerts
        if alert.get('status') != 'firing':
            continue
        
        # Perform triage
        triage_result = triage_agent.triage(alert)
        
        # Post to Slack
        posted = slack_client.post_triage(alert, triage_result)
        
        results.append({
            'alert': alert.get('alertname'),
            'severity': triage_result.severity_assessment,
            'posted_to_slack': posted
        })
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'processed': len(results),
            'results': results
        })
    }
```

### template.yaml (SAM)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Parameters:
  SlackBotToken:
    Type: String
    NoEcho: true
  SlackChannel:
    Type: String
    Default: '#incidents'

Resources:
  TriageFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: handler.handler
      Runtime: python3.11
      Timeout: 60
      MemorySize: 512
      Environment:
        Variables:
          SLACK_BOT_TOKEN: !Ref SlackBotToken
          SLACK_CHANNEL: !Ref SlackChannel
      Policies:
        - Version: '2012-10-17'
          Statement:
            - Effect: Allow
              Action:
                - bedrock:InvokeModel
              Resource: '*'
            - Effect: Allow
              Action:
                - logs:FilterLogEvents
                - cloudwatch:GetMetricStatistics
              Resource: '*'
      Events:
        AlertWebhook:
          Type: Api
          Properties:
            Path: /webhook
            Method: POST

Outputs:
  WebhookUrl:
    Value: !Sub 'https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/webhook'
```

---

## Part 6: Testing (5 minutes)

### Test Locally

```python
# test_triage.py
from handler import handler

test_event = {
    'body': json.dumps({
        'alerts': [{
            'status': 'firing',
            'alertname': 'HighCPU',
            'labels': {
                'service': 'payment-gateway',
                'severity': 'warning'
            },
            'annotations': {
                'description': 'CPU usage above 80%'
            },
            'startsAt': '2024-01-15T10:00:00Z'
        }]
    })
}

result = handler(test_event, None)
print(json.dumps(result, indent=2))
```

### Deploy

```bash
sam build
sam deploy --guided
```

### Configure AlertManager

```yaml
# alertmanager.yml
receivers:
  - name: 'triage-agent'
    webhook_configs:
      - url: 'https://your-api-gateway-url/webhook'
        send_resolved: false

route:
  receiver: 'triage-agent'
```

---

## Verification Checklist

- [ ] Lambda receives AlertManager webhooks
- [ ] Context is gathered from CloudWatch
- [ ] RAG system returns relevant runbook info
- [ ] LLM provides structured triage
- [ ] Slack message is formatted correctly
- [ ] Error handling works for failures

---

## Next Steps

Continue to [Lab 02: Self-Healing](lab-02-self-healing.md) to add automated remediation capabilities.
