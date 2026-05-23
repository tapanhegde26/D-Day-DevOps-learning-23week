# Agentic Architecture for Operations

## Introduction

Agentic AI systems go beyond simple question-answering to actively reason about problems, use tools, and take actions. For operations, this means LLM agents that can investigate incidents, gather context, and execute bounded remediation actions.

---

## The ReAct Pattern

### What is ReAct?

ReAct (Reasoning + Acting) is a paradigm where LLMs alternate between reasoning about what to do and taking actions. This creates a loop of:

1. **Reason**: Think about the current situation and what to do next
2. **Act**: Execute a tool or action
3. **Observe**: Process the result
4. **Repeat**: Continue until the task is complete

### ReAct vs Chain-of-Thought

```
Chain-of-Thought (CoT):
  Question → Think → Think → Think → Answer
  - All reasoning, no actions
  - Can't gather new information

ReAct:
  Question → Think → Act → Observe → Think → Act → Observe → Answer
  - Interleaved reasoning and acting
  - Can gather information dynamically
```

### ReAct for Incident Investigation

```
Alert: High CPU on payment-service

Thought 1: I should check the current CPU metrics to understand the severity.
Action 1: get_metrics(service="payment-service", metric="cpu")
Observation 1: CPU at 95% for last 10 minutes

Thought 2: This is critical. I should check for recent deployments that might have caused this.
Action 2: get_recent_deployments(service="payment-service", hours=2)
Observation 2: Deployment at 14:30 - version 2.3.1

Thought 3: There was a recent deployment. Let me check the logs for errors since then.
Action 3: get_logs(service="payment-service", since="14:30", filter="ERROR")
Observation 3: "Memory leak detected in PaymentProcessor.java:142"

Thought 4: Found the issue - memory leak in the new deployment causing high CPU from GC.
Final Answer: Root cause is a memory leak in version 2.3.1 deployed at 14:30. 
              Recommend rollback to 2.3.0.
```

---

## Implementing ReAct in Python

### Basic ReAct Agent

```python
import json
from typing import List, Dict, Callable, Any
from dataclasses import dataclass
from enum import Enum

class AgentState(Enum):
    THINKING = "thinking"
    ACTING = "acting"
    FINISHED = "finished"
    ERROR = "error"

@dataclass
class AgentStep:
    """A single step in the agent's reasoning."""
    thought: str
    action: str = None
    action_input: Dict = None
    observation: str = None

class ReActAgent:
    """ReAct agent for operational tasks."""
    
    SYSTEM_PROMPT = """You are an SRE agent investigating operational issues.
You have access to tools to gather information and take actions.

For each step, you must output in this exact format:
Thought: <your reasoning about what to do next>
Action: <tool_name>
Action Input: <json parameters>

When you have enough information to answer, output:
Thought: <your final reasoning>
Final Answer: <your conclusion and recommendations>

Available tools:
{tool_descriptions}

Remember:
- Gather information before making conclusions
- Consider multiple hypotheses
- Be specific about what you find"""

    def __init__(self, llm_client, tools: Dict[str, Callable]):
        self.llm = llm_client
        self.tools = tools
        self.max_steps = 10
    
    def run(self, task: str) -> Dict:
        """Run the agent on a task."""
        
        steps: List[AgentStep] = []
        tool_descriptions = self._format_tool_descriptions()
        
        system = self.SYSTEM_PROMPT.format(tool_descriptions=tool_descriptions)
        messages = [{"role": "user", "content": f"Task: {task}"}]
        
        for i in range(self.max_steps):
            # Get next action from LLM
            response = self.llm.invoke(
                messages=messages,
                system=system
            )
            
            # Parse response
            step = self._parse_response(response)
            steps.append(step)
            
            # Check if finished
            if "Final Answer" in response:
                return {
                    "status": "success",
                    "answer": self._extract_final_answer(response),
                    "steps": steps
                }
            
            # Execute action
            if step.action and step.action in self.tools:
                try:
                    observation = self.tools[step.action](**step.action_input)
                    step.observation = str(observation)
                except Exception as e:
                    step.observation = f"Error: {str(e)}"
            else:
                step.observation = f"Unknown tool: {step.action}"
            
            # Add to conversation
            messages.append({"role": "assistant", "content": response})
            messages.append({
                "role": "user", 
                "content": f"Observation: {step.observation}"
            })
        
        return {
            "status": "max_steps_reached",
            "steps": steps
        }
    
    def _parse_response(self, response: str) -> AgentStep:
        """Parse LLM response into structured step."""
        
        thought = ""
        action = None
        action_input = {}
        
        # Extract thought
        if "Thought:" in response:
            thought_match = response.split("Thought:")[1]
            thought = thought_match.split("Action:")[0].strip()
        
        # Extract action
        if "Action:" in response and "Final Answer" not in response:
            action_part = response.split("Action:")[1]
            action = action_part.split("Action Input:")[0].strip()
            
            # Extract action input
            if "Action Input:" in response:
                input_part = response.split("Action Input:")[1]
                # Find JSON
                try:
                    json_str = input_part.strip()
                    if json_str.startswith("{"):
                        end = json_str.find("}") + 1
                        action_input = json.loads(json_str[:end])
                except json.JSONDecodeError:
                    action_input = {}
        
        return AgentStep(
            thought=thought,
            action=action,
            action_input=action_input
        )
    
    def _extract_final_answer(self, response: str) -> str:
        """Extract final answer from response."""
        if "Final Answer:" in response:
            return response.split("Final Answer:")[1].strip()
        return response
    
    def _format_tool_descriptions(self) -> str:
        """Format tool descriptions for the prompt."""
        descriptions = []
        for name, func in self.tools.items():
            doc = func.__doc__ or "No description"
            descriptions.append(f"- {name}: {doc}")
        return "\n".join(descriptions)
```

### Operational Tools

```python
"""Tools for the ReAct agent."""

import boto3
from datetime import datetime, timedelta
from kubernetes import client, config

class OperationalTools:
    """Tools for operational investigation."""
    
    def __init__(self):
        self.cloudwatch = boto3.client('cloudwatch')
        self.logs = boto3.client('logs')
        
        # Load Kubernetes config
        try:
            config.load_incluster_config()
        except:
            config.load_kube_config()
        self.k8s_apps = client.AppsV1Api()
        self.k8s_core = client.CoreV1Api()
    
    def get_metrics(
        self,
        service: str,
        metric: str,
        minutes: int = 30
    ) -> Dict:
        """Get CloudWatch metrics for a service."""
        
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(minutes=minutes)
        
        response = self.cloudwatch.get_metric_statistics(
            Namespace='AWS/ECS',  # Adjust for your setup
            MetricName=metric,
            Dimensions=[{'Name': 'ServiceName', 'Value': service}],
            StartTime=start_time,
            EndTime=end_time,
            Period=60,
            Statistics=['Average', 'Maximum']
        )
        
        if not response['Datapoints']:
            return {"error": "No data available"}
        
        latest = max(response['Datapoints'], key=lambda x: x['Timestamp'])
        return {
            "service": service,
            "metric": metric,
            "current_value": latest['Average'],
            "max_value": latest['Maximum'],
            "timestamp": latest['Timestamp'].isoformat()
        }
    
    def get_logs(
        self,
        service: str,
        minutes: int = 30,
        filter_pattern: str = None,
        limit: int = 50
    ) -> List[Dict]:
        """Get recent logs for a service."""
        
        log_group = f"/ecs/{service}"  # Adjust for your setup
        
        end_time = int(datetime.utcnow().timestamp() * 1000)
        start_time = end_time - (minutes * 60 * 1000)
        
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
            return [
                {
                    'timestamp': datetime.fromtimestamp(e['timestamp']/1000).isoformat(),
                    'message': e['message'][:500]
                }
                for e in response['events']
            ]
        except Exception as e:
            return [{"error": str(e)}]
    
    def get_deployments(
        self,
        namespace: str = "default",
        hours: int = 24
    ) -> List[Dict]:
        """Get recent Kubernetes deployments."""
        
        deployments = self.k8s_apps.list_namespaced_deployment(namespace)
        
        recent = []
        cutoff = datetime.utcnow() - timedelta(hours=hours)
        
        for dep in deployments.items:
            # Check if recently updated
            if dep.metadata.creation_timestamp.replace(tzinfo=None) > cutoff:
                recent.append({
                    'name': dep.metadata.name,
                    'replicas': dep.spec.replicas,
                    'ready': dep.status.ready_replicas or 0,
                    'image': dep.spec.template.spec.containers[0].image,
                    'created': dep.metadata.creation_timestamp.isoformat()
                })
        
        return recent
    
    def get_pod_status(
        self,
        service: str,
        namespace: str = "default"
    ) -> List[Dict]:
        """Get pod status for a service."""
        
        pods = self.k8s_core.list_namespaced_pod(
            namespace,
            label_selector=f"app={service}"
        )
        
        return [
            {
                'name': pod.metadata.name,
                'status': pod.status.phase,
                'restarts': sum(
                    cs.restart_count 
                    for cs in (pod.status.container_statuses or [])
                ),
                'ready': all(
                    cs.ready 
                    for cs in (pod.status.container_statuses or [])
                )
            }
            for pod in pods.items
        ]
    
    def query_runbooks(self, query: str) -> str:
        """Query the RAG system for relevant runbooks."""
        # Integration with Week 24 RAG system
        from retriever import Retriever
        from generator import Generator
        
        retriever = Retriever()
        generator = Generator()
        
        chunks = retriever.retrieve(query, doc_type='runbook')
        result = generator.generate(query, chunks)
        
        return result['answer']
```

---

## Tool Calling and Bounded Action Spaces

### Defining Safe Actions

```python
from enum import Enum
from typing import Set

class ActionCategory(Enum):
    READ = "read"           # No side effects
    SAFE_WRITE = "safe"     # Reversible, low impact
    DANGEROUS = "dangerous" # Requires approval
    FORBIDDEN = "forbidden" # Never automated

# Action classification
ACTION_CATEGORIES = {
    # Read operations
    "get_metrics": ActionCategory.READ,
    "get_logs": ActionCategory.READ,
    "get_deployments": ActionCategory.READ,
    "get_pod_status": ActionCategory.READ,
    "query_runbooks": ActionCategory.READ,
    
    # Safe write operations
    "restart_pod": ActionCategory.SAFE_WRITE,
    "scale_deployment": ActionCategory.SAFE_WRITE,
    
    # Dangerous operations
    "rollback_deployment": ActionCategory.DANGEROUS,
    "modify_config": ActionCategory.DANGEROUS,
    
    # Forbidden operations
    "delete_deployment": ActionCategory.FORBIDDEN,
    "delete_namespace": ActionCategory.FORBIDDEN,
}

class BoundedActionSpace:
    """Enforce action boundaries for agents."""
    
    def __init__(
        self,
        allowed_categories: Set[ActionCategory],
        require_approval: Set[ActionCategory] = None
    ):
        self.allowed = allowed_categories
        self.require_approval = require_approval or {ActionCategory.DANGEROUS}
    
    def can_execute(self, action: str) -> tuple[bool, str]:
        """Check if an action can be executed."""
        
        category = ACTION_CATEGORIES.get(action)
        
        if category is None:
            return False, f"Unknown action: {action}"
        
        if category == ActionCategory.FORBIDDEN:
            return False, f"Action {action} is forbidden for automation"
        
        if category not in self.allowed:
            return False, f"Action {action} not in allowed categories"
        
        if category in self.require_approval:
            return False, f"Action {action} requires human approval"
        
        return True, "OK"
    
    def filter_tools(self, tools: Dict) -> Dict:
        """Filter tools to only allowed actions."""
        return {
            name: func 
            for name, func in tools.items()
            if ACTION_CATEGORIES.get(name, ActionCategory.FORBIDDEN) in self.allowed
        }
```

### Safe Action Execution

```python
class SafeActionExecutor:
    """Execute actions with safety checks."""
    
    def __init__(
        self,
        action_space: BoundedActionSpace,
        dry_run: bool = True,
        cooldown_seconds: int = 60
    ):
        self.action_space = action_space
        self.dry_run = dry_run
        self.cooldown = cooldown_seconds
        self.last_action_time = {}
    
    def execute(
        self,
        action: str,
        params: Dict,
        tools: Dict
    ) -> Dict:
        """Execute an action with safety checks."""
        
        # Check if action is allowed
        can_exec, reason = self.action_space.can_execute(action)
        if not can_exec:
            return {
                "status": "blocked",
                "reason": reason,
                "action": action
            }
        
        # Check cooldown
        if action in self.last_action_time:
            elapsed = time.time() - self.last_action_time[action]
            if elapsed < self.cooldown:
                return {
                    "status": "cooldown",
                    "reason": f"Action {action} on cooldown for {self.cooldown - elapsed:.0f}s",
                    "action": action
                }
        
        # Dry run mode
        if self.dry_run:
            return {
                "status": "dry_run",
                "action": action,
                "params": params,
                "message": "Would execute (dry-run mode)"
            }
        
        # Execute
        try:
            result = tools[action](**params)
            self.last_action_time[action] = time.time()
            
            return {
                "status": "success",
                "action": action,
                "result": result
            }
        except Exception as e:
            return {
                "status": "error",
                "action": action,
                "error": str(e)
            }
```

---

## Agent Orchestration

### Multi-Step Agent with Guardrails

```python
class GuardedReActAgent(ReActAgent):
    """ReAct agent with safety guardrails."""
    
    def __init__(
        self,
        llm_client,
        tools: Dict,
        action_space: BoundedActionSpace,
        dry_run: bool = True
    ):
        # Filter tools to allowed actions
        safe_tools = action_space.filter_tools(tools)
        super().__init__(llm_client, safe_tools)
        
        self.executor = SafeActionExecutor(
            action_space=action_space,
            dry_run=dry_run
        )
        self.audit_log = []
    
    def run(self, task: str) -> Dict:
        """Run agent with guardrails."""
        
        self.audit_log.append({
            "event": "task_started",
            "task": task,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        result = super().run(task)
        
        self.audit_log.append({
            "event": "task_completed",
            "status": result["status"],
            "steps": len(result.get("steps", [])),
            "timestamp": datetime.utcnow().isoformat()
        })
        
        result["audit_log"] = self.audit_log
        return result
    
    def _execute_action(self, action: str, params: Dict) -> str:
        """Execute action through safe executor."""
        
        result = self.executor.execute(action, params, self.tools)
        
        self.audit_log.append({
            "event": "action_executed",
            "action": action,
            "params": params,
            "result": result,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        if result["status"] == "blocked":
            return f"Action blocked: {result['reason']}"
        elif result["status"] == "dry_run":
            return f"[DRY RUN] Would execute: {action} with {params}"
        elif result["status"] == "error":
            return f"Error: {result['error']}"
        else:
            return str(result.get("result", "Success"))
```

---

## Summary

### Key Takeaways

1. **ReAct enables dynamic investigation** - Agents can gather information iteratively
2. **Bounded action spaces are essential** - Limit what agents can do
3. **Dry-run by default** - Test before executing
4. **Audit everything** - Full trail of agent decisions
5. **Cooldowns prevent runaway actions** - Rate limit dangerous operations

### Agent Design Checklist

- [ ] Define clear action categories (read/safe/dangerous/forbidden)
- [ ] Implement action space boundaries
- [ ] Add dry-run mode for all write operations
- [ ] Include cooldown periods for repeated actions
- [ ] Log all agent decisions and actions
- [ ] Plan for human escalation paths

---

## Next Steps

Continue to [02-self-healing.md](02-self-healing.md) to learn about building self-healing systems with the detect-decide-act-verify pattern.
