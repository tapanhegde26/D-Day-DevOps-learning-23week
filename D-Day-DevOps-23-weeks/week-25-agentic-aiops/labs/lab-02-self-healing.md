# Lab 02: Self-Healing System with Guardrails

## Objective

Build an automated remediation system that can detect issues, decide on actions using LLM reasoning, execute bounded remediations, and verify resolution—all with proper guardrails and rollback capabilities.

## Prerequisites

- Completed Lab 01 (Incident Triage)
- Kubernetes cluster access
- Understanding of the detect-decide-act-verify loop

## Duration

120 minutes

---

## Part 1: Project Setup (10 minutes)

### Project Structure

```
self-healing/
├── requirements.txt
├── config.py
├── guardrails.py
├── actions.py
├── healing_engine.py
├── handler.py
└── tests/
    └── test_guardrails.py
```

### requirements.txt

```text
boto3>=1.34.0
kubernetes>=29.0.0
slack-sdk>=3.21.0
pydantic>=2.0.0
```

### config.py

```python
"""Self-healing system configuration."""

import os
from dataclasses import dataclass, field
from typing import List

@dataclass
class HealingConfig:
    # Mode
    dry_run: bool = True
    
    # Severities that allow auto-remediation
    auto_heal_severities: List[str] = field(
        default_factory=lambda: ['warning', 'P3', 'P4']
    )
    
    # Guardrails
    min_confidence: float = 0.7
    max_retries: int = 2
    cooldown_seconds: int = 300
    verification_wait_seconds: int = 60
    
    # Blast radius limits
    max_pod_restarts_per_hour: int = 3
    max_scale_replicas: int = 10
    max_rollback_revisions: int = 1
    
    # Approval
    require_approval_actions: List[str] = field(
        default_factory=lambda: ['rollback_deployment', 'scale_deployment']
    )
    
    # AWS/K8s
    aws_region: str = os.getenv('AWS_REGION', 'us-east-1')
    k8s_namespace: str = os.getenv('K8S_NAMESPACE', 'default')

CONFIG = HealingConfig()
```

---

## Part 2: Guardrails Implementation (25 minutes)

### guardrails.py

```python
"""Safety guardrails for self-healing actions."""

from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Dict, List, Tuple, Optional
from collections import defaultdict
import threading

from config import CONFIG

@dataclass
class Action:
    """A remediation action."""
    name: str
    params: Dict
    confidence: float
    reasoning: str

class Guardrail(ABC):
    """Base guardrail interface."""
    
    @abstractmethod
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        """Return (passed, message)."""
        pass

class ConfidenceGuardrail(Guardrail):
    """Require minimum LLM confidence."""
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        if action.confidence < CONFIG.min_confidence:
            return False, f"Confidence {action.confidence:.2f} below threshold {CONFIG.min_confidence}"
        return True, f"Confidence {action.confidence:.2f} OK"

class SeverityGuardrail(Guardrail):
    """Only auto-heal allowed severities."""
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        severity = context.get('alert', {}).get('labels', {}).get('severity', '')
        if severity.lower() not in [s.lower() for s in CONFIG.auto_heal_severities]:
            return False, f"Severity '{severity}' not in auto-heal list"
        return True, f"Severity '{severity}' allowed"

class BlastRadiusGuardrail(Guardrail):
    """Limit impact of actions."""
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        if action.name == 'scale_deployment':
            replicas = action.params.get('replicas', 0)
            if replicas > CONFIG.max_scale_replicas:
                return False, f"Scale to {replicas} exceeds limit {CONFIG.max_scale_replicas}"
        
        if action.name == 'rollback_deployment':
            revisions = action.params.get('revisions_back', 1)
            if revisions > CONFIG.max_rollback_revisions:
                return False, f"Rollback {revisions} revisions exceeds limit"
        
        return True, "Blast radius OK"

class CooldownGuardrail(Guardrail):
    """Enforce cooldown between actions."""
    
    def __init__(self):
        self.last_actions: Dict[str, datetime] = {}
        self.lock = threading.Lock()
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        service = action.params.get('service', 'unknown')
        key = f"{service}:{action.name}"
        
        with self.lock:
            last = self.last_actions.get(key)
            if last:
                elapsed = (datetime.utcnow() - last).total_seconds()
                if elapsed < CONFIG.cooldown_seconds:
                    remaining = CONFIG.cooldown_seconds - elapsed
                    return False, f"Cooldown: {remaining:.0f}s remaining"
        
        return True, "No cooldown active"
    
    def record(self, action: Action):
        service = action.params.get('service', 'unknown')
        key = f"{service}:{action.name}"
        with self.lock:
            self.last_actions[key] = datetime.utcnow()

class RateLimitGuardrail(Guardrail):
    """Limit action frequency."""
    
    def __init__(self):
        self.action_times: Dict[str, List[datetime]] = defaultdict(list)
        self.lock = threading.Lock()
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        if action.name != 'restart_pod':
            return True, "Rate limit N/A"
        
        service = action.params.get('service', 'unknown')
        
        with self.lock:
            now = datetime.utcnow()
            hour_ago = now - timedelta(hours=1)
            
            # Clean old entries
            self.action_times[service] = [
                t for t in self.action_times[service] if t > hour_ago
            ]
            
            if len(self.action_times[service]) >= CONFIG.max_pod_restarts_per_hour:
                return False, f"Rate limit: {CONFIG.max_pod_restarts_per_hour} restarts/hour exceeded"
        
        return True, "Rate limit OK"
    
    def record(self, action: Action):
        if action.name == 'restart_pod':
            service = action.params.get('service', 'unknown')
            with self.lock:
                self.action_times[service].append(datetime.utcnow())

class ApprovalGuardrail(Guardrail):
    """Require approval for certain actions."""
    
    def __init__(self, approval_callback=None):
        self.get_approval = approval_callback
    
    def check(self, action: Action, context: Dict) -> Tuple[bool, str]:
        if action.name not in CONFIG.require_approval_actions:
            return True, "No approval required"
        
        if self.get_approval is None:
            return False, f"Action '{action.name}' requires approval (no callback)"
        
        approved = self.get_approval(action, context)
        if not approved:
            return False, f"Action '{action.name}' not approved"
        
        return True, "Approved"

class GuardrailChain:
    """Chain of guardrails."""
    
    def __init__(self, guardrails: List[Guardrail]):
        self.guardrails = guardrails
    
    def check_all(self, action: Action, context: Dict) -> Tuple[bool, List[str]]:
        """Check all guardrails."""
        messages = []
        all_passed = True
        
        for g in self.guardrails:
            passed, msg = g.check(action, context)
            name = g.__class__.__name__
            messages.append(f"{name}: {msg}")
            if not passed:
                all_passed = False
        
        return all_passed, messages
    
    def record_action(self, action: Action):
        """Record action in stateful guardrails."""
        for g in self.guardrails:
            if hasattr(g, 'record'):
                g.record(action)
```

---

## Part 3: Action Executors (25 minutes)

### actions.py

```python
"""Remediation action executors."""

from abc import ABC, abstractmethod
from typing import Dict, Optional
from dataclasses import dataclass
from kubernetes import client, config as k8s_config
import boto3

from config import CONFIG

@dataclass
class ActionResult:
    success: bool
    message: str
    pre_state: Optional[Dict] = None
    post_state: Optional[Dict] = None

class ActionExecutor(ABC):
    """Base action executor."""
    
    @abstractmethod
    def execute(self, params: Dict, dry_run: bool = True) -> ActionResult:
        pass
    
    @abstractmethod
    def rollback(self, params: Dict, pre_state: Dict) -> ActionResult:
        pass

class RestartPodExecutor(ActionExecutor):
    """Restart a Kubernetes pod."""
    
    def __init__(self):
        try:
            k8s_config.load_incluster_config()
        except:
            k8s_config.load_kube_config()
        self.v1 = client.CoreV1Api()
    
    def execute(self, params: Dict, dry_run: bool = True) -> ActionResult:
        service = params.get('service')
        namespace = params.get('namespace', CONFIG.k8s_namespace)
        
        # Find pods for service
        pods = self.v1.list_namespaced_pod(
            namespace,
            label_selector=f"app={service}"
        )
        
        if not pods.items:
            return ActionResult(False, f"No pods found for service {service}")
        
        # Get first pod
        pod = pods.items[0]
        pod_name = pod.metadata.name
        
        pre_state = {
            'pod_name': pod_name,
            'restart_count': sum(
                cs.restart_count for cs in (pod.status.container_statuses or [])
            )
        }
        
        if dry_run:
            return ActionResult(
                True,
                f"[DRY RUN] Would delete pod {pod_name}",
                pre_state=pre_state
            )
        
        # Delete pod (will be recreated by deployment)
        self.v1.delete_namespaced_pod(pod_name, namespace)
        
        return ActionResult(
            True,
            f"Deleted pod {pod_name} for restart",
            pre_state=pre_state
        )
    
    def rollback(self, params: Dict, pre_state: Dict) -> ActionResult:
        # Can't un-restart a pod
        return ActionResult(True, "No rollback needed for pod restart")

class ScaleDeploymentExecutor(ActionExecutor):
    """Scale a Kubernetes deployment."""
    
    def __init__(self):
        try:
            k8s_config.load_incluster_config()
        except:
            k8s_config.load_kube_config()
        self.apps = client.AppsV1Api()
    
    def execute(self, params: Dict, dry_run: bool = True) -> ActionResult:
        service = params.get('service')
        replicas = params.get('replicas')
        namespace = params.get('namespace', CONFIG.k8s_namespace)
        
        # Get current state
        deployment = self.apps.read_namespaced_deployment(service, namespace)
        pre_state = {'replicas': deployment.spec.replicas}
        
        if dry_run:
            return ActionResult(
                True,
                f"[DRY RUN] Would scale {service} from {pre_state['replicas']} to {replicas}",
                pre_state=pre_state
            )
        
        # Scale
        deployment.spec.replicas = replicas
        self.apps.patch_namespaced_deployment(service, namespace, deployment)
        
        return ActionResult(
            True,
            f"Scaled {service} from {pre_state['replicas']} to {replicas}",
            pre_state=pre_state,
            post_state={'replicas': replicas}
        )
    
    def rollback(self, params: Dict, pre_state: Dict) -> ActionResult:
        params['replicas'] = pre_state['replicas']
        return self.execute(params, dry_run=False)

class RollbackDeploymentExecutor(ActionExecutor):
    """Rollback a Kubernetes deployment."""
    
    def __init__(self):
        try:
            k8s_config.load_incluster_config()
        except:
            k8s_config.load_kube_config()
        self.apps = client.AppsV1Api()
    
    def execute(self, params: Dict, dry_run: bool = True) -> ActionResult:
        service = params.get('service')
        namespace = params.get('namespace', CONFIG.k8s_namespace)
        
        # Get current revision
        deployment = self.apps.read_namespaced_deployment(service, namespace)
        current_revision = deployment.metadata.annotations.get(
            'deployment.kubernetes.io/revision', '0'
        )
        
        pre_state = {
            'revision': current_revision,
            'image': deployment.spec.template.spec.containers[0].image
        }
        
        if dry_run:
            return ActionResult(
                True,
                f"[DRY RUN] Would rollback {service} from revision {current_revision}",
                pre_state=pre_state
            )
        
        # Rollback using kubectl equivalent
        # In practice, you'd use rollout undo
        self.apps.patch_namespaced_deployment(
            service, namespace,
            {'spec': {'template': {'metadata': {'annotations': {
                'kubectl.kubernetes.io/restartedAt': str(datetime.utcnow())
            }}}}}
        )
        
        return ActionResult(
            True,
            f"Initiated rollback for {service}",
            pre_state=pre_state
        )
    
    def rollback(self, params: Dict, pre_state: Dict) -> ActionResult:
        # Would need to roll forward to previous image
        return ActionResult(False, "Rollback of rollback not implemented")

class ActionRegistry:
    """Registry of available actions."""
    
    def __init__(self):
        self.executors: Dict[str, ActionExecutor] = {
            'restart_pod': RestartPodExecutor(),
            'scale_deployment': ScaleDeploymentExecutor(),
            'rollback_deployment': RollbackDeploymentExecutor()
        }
    
    def get(self, action_name: str) -> Optional[ActionExecutor]:
        return self.executors.get(action_name)
    
    def list_actions(self) -> List[str]:
        return list(self.executors.keys())
```

---

## Part 4: Healing Engine (30 minutes)

### healing_engine.py

```python
"""Self-healing engine with LLM decision making."""

import json
import boto3
from datetime import datetime
from typing import Dict, Optional, List
from dataclasses import dataclass, field
from enum import Enum

from config import CONFIG
from guardrails import (
    Action, GuardrailChain, ConfidenceGuardrail,
    SeverityGuardrail, BlastRadiusGuardrail,
    CooldownGuardrail, RateLimitGuardrail
)
from actions import ActionRegistry, ActionResult

class HealingStatus(Enum):
    SUCCESS = "success"
    FAILED = "failed"
    BLOCKED = "blocked"
    ESCALATED = "escalated"

@dataclass
class HealingResult:
    alert_id: str
    status: HealingStatus
    action: Optional[Action] = None
    action_result: Optional[ActionResult] = None
    guardrail_messages: List[str] = field(default_factory=list)
    verification: Optional[str] = None
    duration_seconds: float = 0

class SelfHealingEngine:
    """LLM-powered self-healing engine."""
    
    SYSTEM_PROMPT = """You are an automated remediation system.
Based on the alert and context, decide on a remediation action.

Available actions:
- restart_pod: Restart a pod (params: service, namespace)
- scale_deployment: Scale replicas (params: service, replicas, namespace)
- rollback_deployment: Rollback to previous version (params: service, namespace)

Respond with JSON:
{
    "action": "action_name or null",
    "params": {"key": "value"},
    "confidence": 0.0-1.0,
    "reasoning": "why this action"
}

Rules:
1. Only suggest actions you're confident about (>0.7)
2. Prefer less disruptive: restart < scale < rollback
3. If unsure, set action to null"""

    def __init__(self):
        self.bedrock = boto3.client('bedrock-runtime', region_name=CONFIG.aws_region)
        self.actions = ActionRegistry()
        
        # Initialize guardrails
        cooldown = CooldownGuardrail()
        rate_limit = RateLimitGuardrail()
        
        self.guardrails = GuardrailChain([
            ConfidenceGuardrail(),
            SeverityGuardrail(),
            BlastRadiusGuardrail(),
            cooldown,
            rate_limit
        ])
        
        self.cooldown = cooldown
        self.rate_limit = rate_limit
        
        # Audit log
        self.audit_log: List[Dict] = []
    
    def heal(self, alert: Dict, context: Dict) -> HealingResult:
        """Execute the full healing loop."""
        
        start = datetime.utcnow()
        alert_id = alert.get('fingerprint', 'unknown')
        
        self._log('heal_started', alert_id=alert_id)
        
        # DECIDE: Get action from LLM
        action = self._decide(alert, context)
        
        if action is None:
            return HealingResult(
                alert_id=alert_id,
                status=HealingStatus.ESCALATED,
                verification="LLM could not determine action",
                duration_seconds=self._elapsed(start)
            )
        
        # Check guardrails
        passed, messages = self.guardrails.check_all(
            action, {'alert': alert, **context}
        )
        
        if not passed:
            self._log('guardrails_blocked', alert_id=alert_id, messages=messages)
            return HealingResult(
                alert_id=alert_id,
                status=HealingStatus.BLOCKED,
                action=action,
                guardrail_messages=messages,
                duration_seconds=self._elapsed(start)
            )
        
        # ACT: Execute action
        executor = self.actions.get(action.name)
        if not executor:
            return HealingResult(
                alert_id=alert_id,
                status=HealingStatus.FAILED,
                action=action,
                verification=f"Unknown action: {action.name}",
                duration_seconds=self._elapsed(start)
            )
        
        action_result = executor.execute(action.params, dry_run=CONFIG.dry_run)
        
        if not action_result.success:
            self._log('action_failed', alert_id=alert_id, error=action_result.message)
            return HealingResult(
                alert_id=alert_id,
                status=HealingStatus.FAILED,
                action=action,
                action_result=action_result,
                duration_seconds=self._elapsed(start)
            )
        
        # Record in guardrails
        self.guardrails.record_action(action)
        
        self._log('action_executed', alert_id=alert_id, action=action.name)
        
        # VERIFY (skip in dry-run)
        if CONFIG.dry_run:
            return HealingResult(
                alert_id=alert_id,
                status=HealingStatus.SUCCESS,
                action=action,
                action_result=action_result,
                guardrail_messages=messages,
                verification="[DRY RUN] Skipped verification",
                duration_seconds=self._elapsed(start)
            )
        
        # Wait and verify
        import time
        time.sleep(CONFIG.verification_wait_seconds)
        
        verified = self._verify(alert, context)
        
        status = HealingStatus.SUCCESS if verified else HealingStatus.ESCALATED
        
        return HealingResult(
            alert_id=alert_id,
            status=status,
            action=action,
            action_result=action_result,
            guardrail_messages=messages,
            verification="Resolved" if verified else "Not resolved - escalating",
            duration_seconds=self._elapsed(start)
        )
    
    def _decide(self, alert: Dict, context: Dict) -> Optional[Action]:
        """Use LLM to decide on action."""
        
        prompt = f"""Alert:
- Name: {alert.get('alertname')}
- Service: {alert.get('labels', {}).get('service')}
- Severity: {alert.get('labels', {}).get('severity')}
- Description: {alert.get('annotations', {}).get('description')}

Context:
- Logs: {context.get('logs', [])[:5]}
- Metrics: {context.get('metrics', {})}
- Pod Status: {context.get('pods', [])}

What action should be taken?"""

        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 512,
            "temperature": 0,
            "system": self.SYSTEM_PROMPT,
            "messages": [{"role": "user", "content": prompt}]
        }
        
        response = self.bedrock.invoke_model(
            modelId='anthropic.claude-3-sonnet-20240229-v1:0',
            body=json.dumps(body)
        )
        
        result = json.loads(response['body'].read())
        text = result['content'][0]['text']
        
        return self._parse_action(text)
    
    def _parse_action(self, response: str) -> Optional[Action]:
        """Parse LLM response into Action."""
        try:
            start = response.find('{')
            end = response.rfind('}') + 1
            data = json.loads(response[start:end])
            
            if data.get('action') is None:
                return None
            
            return Action(
                name=data['action'],
                params=data.get('params', {}),
                confidence=data.get('confidence', 0.5),
                reasoning=data.get('reasoning', '')
            )
        except:
            return None
    
    def _verify(self, alert: Dict, context: Dict) -> bool:
        """Verify if issue is resolved."""
        # Check if alert is still firing
        # This would integrate with AlertManager API
        return True  # Placeholder
    
    def _elapsed(self, start: datetime) -> float:
        return (datetime.utcnow() - start).total_seconds()
    
    def _log(self, event: str, **kwargs):
        self.audit_log.append({
            'event': event,
            'timestamp': datetime.utcnow().isoformat(),
            **kwargs
        })
```

---

## Part 5: Lambda Handler (10 minutes)

### handler.py

```python
"""Lambda handler for self-healing."""

import json
from healing_engine import SelfHealingEngine, HealingStatus

engine = SelfHealingEngine()

def handler(event, context):
    """Handle alert and attempt healing."""
    
    body = json.loads(event.get('body', '{}'))
    alerts = body.get('alerts', [])
    
    results = []
    for alert in alerts:
        if alert.get('status') != 'firing':
            continue
        
        # Gather context (simplified)
        ctx = {'logs': [], 'metrics': {}, 'pods': []}
        
        result = engine.heal(alert, ctx)
        
        results.append({
            'alert': alert.get('alertname'),
            'status': result.status.value,
            'action': result.action.name if result.action else None,
            'verification': result.verification
        })
    
    return {
        'statusCode': 200,
        'body': json.dumps({'results': results})
    }
```

---

## Part 6: Testing (20 minutes)

### tests/test_guardrails.py

```python
"""Test guardrails."""

import pytest
from guardrails import (
    Action, ConfidenceGuardrail, BlastRadiusGuardrail,
    CooldownGuardrail, GuardrailChain
)
from config import CONFIG

def test_confidence_guardrail():
    g = ConfidenceGuardrail()
    
    # Should pass
    action = Action('restart_pod', {}, 0.8, 'test')
    passed, _ = g.check(action, {})
    assert passed
    
    # Should fail
    action = Action('restart_pod', {}, 0.5, 'test')
    passed, _ = g.check(action, {})
    assert not passed

def test_blast_radius():
    g = BlastRadiusGuardrail()
    
    # Should pass
    action = Action('scale_deployment', {'replicas': 5}, 0.9, 'test')
    passed, _ = g.check(action, {})
    assert passed
    
    # Should fail
    action = Action('scale_deployment', {'replicas': 100}, 0.9, 'test')
    passed, _ = g.check(action, {})
    assert not passed

def test_cooldown():
    g = CooldownGuardrail()
    action = Action('restart_pod', {'service': 'test'}, 0.9, 'test')
    
    # First should pass
    passed, _ = g.check(action, {})
    assert passed
    
    # Record and check again
    g.record(action)
    passed, _ = g.check(action, {})
    assert not passed  # On cooldown

def test_guardrail_chain():
    chain = GuardrailChain([
        ConfidenceGuardrail(),
        BlastRadiusGuardrail()
    ])
    
    action = Action('restart_pod', {}, 0.9, 'test')
    passed, messages = chain.check_all(action, {})
    
    assert passed
    assert len(messages) == 2
```

Run tests:
```bash
pytest tests/ -v
```

---

## Verification Checklist

- [ ] Guardrails block low-confidence actions
- [ ] Blast radius limits are enforced
- [ ] Cooldown prevents rapid repeated actions
- [ ] Dry-run mode shows what would happen
- [ ] Actions execute correctly when enabled
- [ ] Audit log captures all decisions

---

## Production Deployment Notes

1. **Start with dry_run=True** - Validate decisions before enabling
2. **Monitor audit logs** - Review all agent decisions
3. **Gradually expand severities** - Start with P4, then P3, etc.
4. **Set up alerting on failures** - Know when healing fails
5. **Regular review of actions** - Ensure agent decisions are appropriate

---

## Congratulations!

You've completed the AIOps bootcamp. You now have:
- LLM infrastructure with cost controls
- RAG system for operational knowledge
- Agentic incident triage
- Self-healing with guardrails

Remember: The goal is augmentation, not replacement. Always maintain human oversight for critical systems.
