# Self-Healing Systems with LLM Agents

## Introduction

Self-healing systems automatically detect, diagnose, and remediate issues without human intervention. When combined with LLMs, these systems can handle a broader range of issues by reasoning about problems rather than relying solely on predefined rules.

---

## The Detect-Decide-Act-Verify Loop

### Overview

```
┌─────────────────────────────────────────────────────────────┐
│              Self-Healing Control Loop                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│     ┌──────────┐                                           │
│     │  DETECT  │◀────────────────────────────┐             │
│     │          │                              │             │
│     │ Monitor  │                              │             │
│     │ alerts   │                              │             │
│     └────┬─────┘                              │             │
│          │                                    │             │
│          ▼                                    │             │
│     ┌──────────┐                              │             │
│     │  DECIDE  │                              │             │
│     │          │                              │             │
│     │ LLM      │                              │             │
│     │ analysis │                              │             │
│     └────┬─────┘                              │             │
│          │                                    │             │
│          ▼                                    │             │
│     ┌──────────┐     ┌──────────┐            │             │
│     │   ACT    │────▶│  VERIFY  │────────────┘             │
│     │          │     │          │                          │
│     │ Execute  │     │ Check    │                          │
│     │ remediation    │ resolution                          │
│     └──────────┘     └────┬─────┘                          │
│                           │                                 │
│              ┌────────────┼────────────┐                   │
│              ▼            ▼            ▼                   │
│         [Resolved]   [Retry]     [Escalate]                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Phase Details

#### 1. DETECT
- Receive alerts from monitoring systems
- Correlate related alerts
- Determine if auto-remediation is appropriate

#### 2. DECIDE
- Gather context (logs, metrics, recent changes)
- Query knowledge base for similar incidents
- LLM determines root cause and remediation

#### 3. ACT
- Validate action is within bounds
- Execute remediation (dry-run first if configured)
- Record action for audit

#### 4. VERIFY
- Wait for system to stabilize
- Check if alert resolves
- Decide: resolved, retry, or escalate

---

## Implementing Self-Healing

### Core Self-Healing Engine

```python
import asyncio
from dataclasses import dataclass
from datetime import datetime, timedelta
from enum import Enum
from typing import Dict, List, Optional, Callable

class RemediationStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    SUCCESS = "success"
    FAILED = "failed"
    ESCALATED = "escalated"

@dataclass
class Alert:
    """An alert from the monitoring system."""
    id: str
    name: str
    severity: str
    service: str
    description: str
    labels: Dict
    started_at: datetime
    
@dataclass
class RemediationAction:
    """A remediation action to execute."""
    action: str
    params: Dict
    confidence: float
    reasoning: str

@dataclass
class RemediationResult:
    """Result of a remediation attempt."""
    alert_id: str
    status: RemediationStatus
    action_taken: Optional[RemediationAction]
    verification_result: Optional[str]
    duration_seconds: float
    error: Optional[str] = None

class SelfHealingEngine:
    """Engine for automated incident remediation."""
    
    def __init__(
        self,
        llm_client,
        tools: Dict[str, Callable],
        rag_retriever,
        config: Dict = None
    ):
        self.llm = llm_client
        self.tools = tools
        self.rag = rag_retriever
        
        # Configuration
        self.config = config or {}
        self.max_retries = self.config.get('max_retries', 2)
        self.verification_wait = self.config.get('verification_wait_seconds', 60)
        self.dry_run = self.config.get('dry_run', True)
        self.auto_remediate_severities = self.config.get(
            'auto_remediate_severities', 
            ['warning', 'P3', 'P4']
        )
        
        # State
        self.active_remediations: Dict[str, RemediationResult] = {}
        self.history: List[RemediationResult] = []
    
    async def handle_alert(self, alert: Alert) -> RemediationResult:
        """Handle an incoming alert through the full loop."""
        
        start_time = datetime.utcnow()
        
        # Check if auto-remediation is appropriate
        if not self._should_auto_remediate(alert):
            return RemediationResult(
                alert_id=alert.id,
                status=RemediationStatus.ESCALATED,
                action_taken=None,
                verification_result="Auto-remediation not enabled for this severity",
                duration_seconds=0
            )
        
        # Check if already being handled
        if alert.id in self.active_remediations:
            return self.active_remediations[alert.id]
        
        # Mark as in progress
        self.active_remediations[alert.id] = RemediationResult(
            alert_id=alert.id,
            status=RemediationStatus.IN_PROGRESS,
            action_taken=None,
            verification_result=None,
            duration_seconds=0
        )
        
        try:
            # DECIDE: Determine remediation action
            action = await self._decide(alert)
            
            if action is None:
                return self._complete(alert.id, start_time, 
                    RemediationStatus.ESCALATED,
                    error="Could not determine remediation action"
                )
            
            # ACT: Execute remediation (with retries)
            for attempt in range(self.max_retries + 1):
                success = await self._act(alert, action)
                
                if not success:
                    if attempt < self.max_retries:
                        await asyncio.sleep(10)  # Brief wait before retry
                        continue
                    else:
                        return self._complete(alert.id, start_time,
                            RemediationStatus.FAILED,
                            action_taken=action,
                            error="Remediation action failed after retries"
                        )
                
                # VERIFY: Check if resolved
                await asyncio.sleep(self.verification_wait)
                resolved, verification_msg = await self._verify(alert)
                
                if resolved:
                    return self._complete(alert.id, start_time,
                        RemediationStatus.SUCCESS,
                        action_taken=action,
                        verification_result=verification_msg
                    )
                
                # Not resolved, retry if attempts remain
                if attempt < self.max_retries:
                    continue
            
            # Max retries exhausted
            return self._complete(alert.id, start_time,
                RemediationStatus.ESCALATED,
                action_taken=action,
                verification_result="Issue not resolved after remediation attempts"
            )
            
        except Exception as e:
            return self._complete(alert.id, start_time,
                RemediationStatus.FAILED,
                error=str(e)
            )
    
    def _should_auto_remediate(self, alert: Alert) -> bool:
        """Check if alert severity allows auto-remediation."""
        return alert.severity.lower() in [
            s.lower() for s in self.auto_remediate_severities
        ]
    
    async def _decide(self, alert: Alert) -> Optional[RemediationAction]:
        """Decide on remediation action using LLM."""
        
        # Gather context
        context = await self._gather_context(alert)
        
        # Query RAG for similar incidents
        similar = self.rag.retrieve(
            f"{alert.name} {alert.service}",
            doc_type='postmortem',
            top_k=3
        )
        
        # Build prompt
        prompt = self._build_decision_prompt(alert, context, similar)
        
        # Get LLM decision
        response = self.llm.invoke(prompt, system=self.DECISION_SYSTEM_PROMPT)
        
        # Parse response
        return self._parse_decision(response)
    
    async def _act(self, alert: Alert, action: RemediationAction) -> bool:
        """Execute the remediation action."""
        
        if self.dry_run:
            print(f"[DRY RUN] Would execute: {action.action} with {action.params}")
            return True
        
        tool = self.tools.get(action.action)
        if not tool:
            return False
        
        try:
            result = tool(**action.params)
            return result.get('success', False)
        except Exception as e:
            print(f"Action failed: {e}")
            return False
    
    async def _verify(self, alert: Alert) -> tuple[bool, str]:
        """Verify if the alert is resolved."""
        
        # Check if alert is still firing
        # This would integrate with your alerting system
        is_resolved = await self._check_alert_status(alert.id)
        
        if is_resolved:
            return True, "Alert resolved"
        
        # Check metrics
        metrics = self.tools['get_metrics'](
            service=alert.service,
            metric=alert.labels.get('metric', 'health'),
            minutes=5
        )
        
        if metrics.get('current_value', 100) < metrics.get('threshold', 80):
            return True, f"Metrics returned to normal: {metrics}"
        
        return False, f"Alert still firing, metrics: {metrics}"
    
    async def _check_alert_status(self, alert_id: str) -> bool:
        """Check if alert is still active."""
        # Integration with AlertManager
        # Return True if resolved, False if still firing
        pass
    
    async def _gather_context(self, alert: Alert) -> Dict:
        """Gather context for decision making."""
        
        context = {
            'logs': self.tools['get_logs'](
                service=alert.service,
                minutes=15,
                filter_pattern='ERROR'
            ),
            'metrics': self.tools['get_metrics'](
                service=alert.service,
                metric='cpu',
                minutes=30
            ),
            'pods': self.tools['get_pod_status'](
                service=alert.service
            ),
            'deployments': self.tools['get_deployments'](
                hours=4
            )
        }
        
        return context
    
    def _complete(
        self,
        alert_id: str,
        start_time: datetime,
        status: RemediationStatus,
        action_taken: RemediationAction = None,
        verification_result: str = None,
        error: str = None
    ) -> RemediationResult:
        """Complete a remediation and record result."""
        
        duration = (datetime.utcnow() - start_time).total_seconds()
        
        result = RemediationResult(
            alert_id=alert_id,
            status=status,
            action_taken=action_taken,
            verification_result=verification_result,
            duration_seconds=duration,
            error=error
        )
        
        # Update state
        del self.active_remediations[alert_id]
        self.history.append(result)
        
        return result
    
    DECISION_SYSTEM_PROMPT = """You are an SRE automation system deciding on remediation actions.

Based on the alert, context, and similar past incidents, determine the best remediation action.

You must respond with a JSON object:
{
    "action": "tool_name",
    "params": {"param1": "value1"},
    "confidence": 0.0-1.0,
    "reasoning": "Why this action"
}

Available actions:
- restart_pod: {"service": "name", "pod": "pod_name"}
- scale_deployment: {"service": "name", "replicas": N}
- rollback_deployment: {"service": "name", "revision": N}

Rules:
1. Only suggest actions you're confident about (>0.7)
2. Prefer less disruptive actions (restart < scale < rollback)
3. If unsure, respond with {"action": null, "reasoning": "why"}"""

    def _build_decision_prompt(
        self,
        alert: Alert,
        context: Dict,
        similar_incidents: List
    ) -> str:
        """Build the decision prompt."""
        
        similar_text = "\n".join([
            f"- {inc['content'][:500]}" 
            for inc in similar_incidents
        ])
        
        return f"""Alert:
- Name: {alert.name}
- Service: {alert.service}
- Severity: {alert.severity}
- Description: {alert.description}

Context:
- Recent Logs: {context['logs'][:5]}
- Metrics: {context['metrics']}
- Pod Status: {context['pods']}
- Recent Deployments: {context['deployments']}

Similar Past Incidents:
{similar_text}

What remediation action should be taken?"""

    def _parse_decision(self, response: str) -> Optional[RemediationAction]:
        """Parse LLM decision response."""
        import json
        
        try:
            # Find JSON in response
            start = response.find('{')
            end = response.rfind('}') + 1
            data = json.loads(response[start:end])
            
            if data.get('action') is None:
                return None
            
            return RemediationAction(
                action=data['action'],
                params=data.get('params', {}),
                confidence=data.get('confidence', 0.5),
                reasoning=data.get('reasoning', '')
            )
        except (json.JSONDecodeError, KeyError):
            return None
```

---

## Guardrails and Safety

### Multi-Layer Guardrails

```python
class GuardrailLayer:
    """Base class for guardrail layers."""
    
    def check(self, action: RemediationAction, context: Dict) -> tuple[bool, str]:
        """Check if action passes this guardrail."""
        raise NotImplementedError

class ConfidenceGuardrail(GuardrailLayer):
    """Require minimum confidence for actions."""
    
    def __init__(self, min_confidence: float = 0.7):
        self.min_confidence = min_confidence
    
    def check(self, action: RemediationAction, context: Dict) -> tuple[bool, str]:
        if action.confidence < self.min_confidence:
            return False, f"Confidence {action.confidence} below threshold {self.min_confidence}"
        return True, "OK"

class BlastRadiusGuardrail(GuardrailLayer):
    """Limit the blast radius of actions."""
    
    LIMITS = {
        'restart_pod': 1,      # Max 1 pod at a time
        'scale_deployment': 5,  # Max scale to 5 replicas
        'rollback_deployment': 1  # Max 1 revision back
    }
    
    def check(self, action: RemediationAction, context: Dict) -> tuple[bool, str]:
        limit = self.LIMITS.get(action.action)
        if limit is None:
            return True, "OK"
        
        # Check specific limits
        if action.action == 'scale_deployment':
            if action.params.get('replicas', 0) > limit:
                return False, f"Scale to {action.params['replicas']} exceeds limit of {limit}"
        
        return True, "OK"

class CooldownGuardrail(GuardrailLayer):
    """Enforce cooldown between actions on same service."""
    
    def __init__(self, cooldown_seconds: int = 300):
        self.cooldown = cooldown_seconds
        self.last_action: Dict[str, datetime] = {}
    
    def check(self, action: RemediationAction, context: Dict) -> tuple[bool, str]:
        service = action.params.get('service')
        if not service:
            return True, "OK"
        
        last = self.last_action.get(service)
        if last:
            elapsed = (datetime.utcnow() - last).total_seconds()
            if elapsed < self.cooldown:
                return False, f"Service {service} on cooldown for {self.cooldown - elapsed:.0f}s"
        
        return True, "OK"
    
    def record_action(self, action: RemediationAction):
        service = action.params.get('service')
        if service:
            self.last_action[service] = datetime.utcnow()

class ApprovalGuardrail(GuardrailLayer):
    """Require approval for certain actions."""
    
    REQUIRES_APPROVAL = {'rollback_deployment', 'scale_deployment'}
    
    def __init__(self, approval_callback: Callable):
        self.get_approval = approval_callback
    
    def check(self, action: RemediationAction, context: Dict) -> tuple[bool, str]:
        if action.action not in self.REQUIRES_APPROVAL:
            return True, "OK"
        
        approved = self.get_approval(action, context)
        if not approved:
            return False, f"Action {action.action} requires approval"
        
        return True, "OK"

class GuardrailChain:
    """Chain multiple guardrails together."""
    
    def __init__(self, guardrails: List[GuardrailLayer]):
        self.guardrails = guardrails
    
    def check_all(self, action: RemediationAction, context: Dict) -> tuple[bool, List[str]]:
        """Check all guardrails, return overall result and messages."""
        
        messages = []
        all_passed = True
        
        for guardrail in self.guardrails:
            passed, msg = guardrail.check(action, context)
            messages.append(f"{guardrail.__class__.__name__}: {msg}")
            if not passed:
                all_passed = False
        
        return all_passed, messages
```

### Dry-Run Mode

```python
class DryRunExecutor:
    """Execute actions in dry-run mode."""
    
    def __init__(self, real_executor: Callable):
        self.real_executor = real_executor
        self.dry_run_log: List[Dict] = []
    
    def execute(
        self,
        action: RemediationAction,
        dry_run: bool = True
    ) -> Dict:
        """Execute action, optionally in dry-run mode."""
        
        if dry_run:
            result = {
                'status': 'dry_run',
                'action': action.action,
                'params': action.params,
                'would_execute': True,
                'timestamp': datetime.utcnow().isoformat()
            }
            self.dry_run_log.append(result)
            return result
        
        return self.real_executor(action)
    
    def get_dry_run_summary(self) -> Dict:
        """Get summary of dry-run actions."""
        return {
            'total_actions': len(self.dry_run_log),
            'actions_by_type': self._count_by_type(),
            'log': self.dry_run_log
        }
    
    def _count_by_type(self) -> Dict[str, int]:
        counts = {}
        for entry in self.dry_run_log:
            action = entry['action']
            counts[action] = counts.get(action, 0) + 1
        return counts
```

---

## Rollback Capability

### Automatic Rollback

```python
class RollbackManager:
    """Manage rollback of remediation actions."""
    
    def __init__(self, tools: Dict[str, Callable]):
        self.tools = tools
        self.action_stack: List[Dict] = []
    
    def record_action(self, action: RemediationAction, pre_state: Dict):
        """Record an action for potential rollback."""
        self.action_stack.append({
            'action': action,
            'pre_state': pre_state,
            'timestamp': datetime.utcnow()
        })
    
    def rollback_last(self) -> Dict:
        """Rollback the last action."""
        if not self.action_stack:
            return {'status': 'nothing_to_rollback'}
        
        last = self.action_stack.pop()
        return self._rollback_action(last)
    
    def rollback_all(self) -> List[Dict]:
        """Rollback all recorded actions in reverse order."""
        results = []
        while self.action_stack:
            result = self.rollback_last()
            results.append(result)
        return results
    
    def _rollback_action(self, record: Dict) -> Dict:
        """Rollback a specific action."""
        
        action = record['action']
        pre_state = record['pre_state']
        
        if action.action == 'scale_deployment':
            # Restore previous replica count
            return self.tools['scale_deployment'](
                service=action.params['service'],
                replicas=pre_state.get('replicas', 1)
            )
        
        elif action.action == 'restart_pod':
            # Can't really "un-restart" a pod
            return {'status': 'no_rollback_needed', 'action': 'restart_pod'}
        
        elif action.action == 'rollback_deployment':
            # Roll forward to the version we rolled back from
            return self.tools['rollback_deployment'](
                service=action.params['service'],
                revision=pre_state.get('revision')
            )
        
        return {'status': 'unknown_action', 'action': action.action}
```

---

## Summary

### Key Takeaways

1. **Detect-Decide-Act-Verify** is the core loop for self-healing
2. **LLMs enable flexible decision-making** beyond predefined rules
3. **Multiple guardrail layers** prevent dangerous actions
4. **Dry-run mode** is essential for testing
5. **Rollback capability** provides safety net
6. **Escalation paths** ensure humans handle edge cases

### Self-Healing Checklist

- [ ] Define which alert severities allow auto-remediation
- [ ] Implement confidence thresholds for LLM decisions
- [ ] Add blast radius limits for each action type
- [ ] Configure cooldown periods between actions
- [ ] Set up approval workflows for dangerous actions
- [ ] Enable dry-run mode by default
- [ ] Implement rollback for all write actions
- [ ] Create escalation paths to human operators

---

## Next Steps

Continue to the labs:
- [Lab 01: Incident Triage](../labs/lab-01-incident-triage.md) - Build an LLM agent for incident triage
- [Lab 02: Self-Healing](../labs/lab-02-self-healing.md) - Implement automated remediation with guardrails
