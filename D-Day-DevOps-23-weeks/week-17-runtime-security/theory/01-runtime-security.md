# Runtime Security with Falco

## Table of Contents

1. [Introduction to Runtime Security](#introduction-to-runtime-security)
2. [Falco Architecture](#falco-architecture)
3. [Installing Falco](#installing-falco)
4. [Understanding Falco Rules](#understanding-falco-rules)
5. [Writing Custom Rules](#writing-custom-rules)
6. [Alerting and Response](#alerting-and-response)
7. [Advanced Topics](#advanced-topics)

---

## Introduction to Runtime Security

### Why Runtime Security?

Static security measures (scanning, policies) are essential but insufficient. Attackers can exploit zero-day vulnerabilities, misconfigurations, or compromised credentials that bypass pre-deployment checks.

```
┌─────────────────────────────────────────────────────────────┐
│                Security Detection Timeline                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Build Time          Deploy Time         Runtime            │
│  ──────────          ───────────         ───────            │
│  • SAST              • Admission         • Behavior         │
│  • SCA               • Policy            • Anomaly          │
│  • Container Scan    • Network Policy    • Threat           │
│                                                             │
│  ◀──── Known Vulnerabilities ────▶ ◀── Unknown Threats ──▶ │
│                                                             │
│  Prevention Focus                   Detection Focus         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Runtime Threats

| Threat Category | Examples | Detection Method |
|-----------------|----------|------------------|
| Container Escape | CVE exploits, kernel vulnerabilities | Syscall monitoring |
| Cryptomining | Unauthorized CPU usage | Process monitoring |
| Data Exfiltration | Sensitive file access | File access monitoring |
| Lateral Movement | Network scanning, credential theft | Network + process monitoring |
| Privilege Escalation | setuid, capability abuse | Syscall monitoring |
| Persistence | Cron jobs, startup scripts | File system monitoring |

### Defense in Depth

```
┌─────────────────────────────────────────────────────────────┐
│                    Defense in Depth                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Layer 1: Prevention                                        │
│  ├── Image scanning (Trivy)                                │
│  ├── Admission control (Kyverno)                           │
│  └── Network policies                                       │
│                                                             │
│  Layer 2: Detection                                         │
│  ├── Runtime monitoring (Falco)          ◀── This Module   │
│  ├── Audit logging                                         │
│  └── Anomaly detection                                      │
│                                                             │
│  Layer 3: Response                                          │
│  ├── Automated remediation                                  │
│  ├── Incident response                                      │
│  └── Forensics                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Falco Architecture

### What is Falco?

Falco is a cloud-native runtime security tool that detects unexpected behavior, intrusions, and data theft in real-time by monitoring system calls.

### How Falco Works

```
┌─────────────────────────────────────────────────────────────┐
│                    Falco Architecture                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   User Space                         │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────────┐ │   │
│  │  │ Falco   │  │ Rules   │  │ Outputs │  │ Alerts │ │   │
│  │  │ Engine  │◀─│ Engine  │──│ Plugins │──│        │ │   │
│  │  └────┬────┘  └─────────┘  └─────────┘  └────────┘ │   │
│  │       │                                             │   │
│  └───────┼─────────────────────────────────────────────┘   │
│          │                                                  │
│  ┌───────┼─────────────────────────────────────────────┐   │
│  │       ▼           Kernel Space                       │   │
│  │  ┌─────────┐                                        │   │
│  │  │  eBPF   │◀── System Calls ◀── Containers/Pods   │   │
│  │  │  Probe  │                                        │   │
│  │  └─────────┘                                        │   │
│  │                                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Components

| Component | Description |
|-----------|-------------|
| Drivers | eBPF probe or kernel module for syscall capture |
| Falco Engine | Processes events against rules |
| Rules Engine | Evaluates conditions and triggers alerts |
| Output Plugins | Send alerts to various destinations |

### Data Sources

Falco can monitor:

1. **System Calls**: File operations, network, process execution
2. **Kubernetes Audit Logs**: API server events
3. **Cloud Events**: AWS CloudTrail, GCP Audit Logs
4. **Application Logs**: Via plugins

---

## Installing Falco

### Prerequisites

```bash
# Kubernetes cluster
kubectl cluster-info

# Helm 3
helm version
```

### Installation with Helm

```bash
# Add Falco Helm repository
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

# Create namespace
kubectl create namespace falco

# Install Falco with eBPF driver (recommended)
helm install falco falcosecurity/falco \
  --namespace falco \
  --set driver.kind=ebpf \
  --set tty=true \
  --set falcosidekick.enabled=true \
  --set falcosidekick.webui.enabled=true
```

### Verify Installation

```bash
# Check pods
kubectl get pods -n falco

# Check Falco logs
kubectl logs -n falco -l app.kubernetes.io/name=falco -f

# Verify Falco is detecting events
kubectl exec -it $(kubectl get pods -n falco -l app.kubernetes.io/name=falco -o name | head -1) -n falco -- falco --version
```

### Helm Values Configuration

```yaml
# falco-values.yaml
driver:
  kind: ebpf  # or 'module' for kernel module

tty: true

falco:
  grpc:
    enabled: true
  grpc_output:
    enabled: true

  json_output: true
  json_include_output_property: true
  
  rules_file:
    - /etc/falco/falco_rules.yaml
    - /etc/falco/falco_rules.local.yaml
    - /etc/falco/rules.d

  priority: debug

falcosidekick:
  enabled: true
  webui:
    enabled: true
    service:
      type: NodePort
  config:
    slack:
      webhookurl: ""  # Add your Slack webhook
    prometheus:
      enabled: true

customRules:
  custom-rules.yaml: |-
    # Custom rules go here
```

```bash
# Install with custom values
helm install falco falcosecurity/falco \
  --namespace falco \
  -f falco-values.yaml
```

---

## Understanding Falco Rules

### Rule Structure

```yaml
- rule: <rule_name>
  desc: <description>
  condition: <filter_expression>
  output: <output_format>
  priority: <severity_level>
  tags: [<tag1>, <tag2>]
  enabled: true|false
```

### Rule Components

#### Conditions

Conditions use Falco's filter syntax based on system call fields:

```yaml
# Basic condition
condition: evt.type = execve and proc.name = bash

# Complex condition with macros
condition: >
  spawned_process and
  container and
  shell_procs and
  proc.pname exists and
  not proc.pname in (shell_binaries)
```

#### Common Fields

| Field | Description | Example |
|-------|-------------|---------|
| `evt.type` | System call type | `open`, `execve`, `connect` |
| `proc.name` | Process name | `bash`, `python` |
| `proc.pname` | Parent process name | `containerd-shim` |
| `proc.cmdline` | Full command line | `curl http://evil.com` |
| `fd.name` | File descriptor name | `/etc/passwd` |
| `container.id` | Container ID | `abc123...` |
| `container.name` | Container name | `nginx` |
| `k8s.pod.name` | Kubernetes pod name | `web-pod-xyz` |
| `k8s.ns.name` | Kubernetes namespace | `production` |
| `user.name` | Username | `root` |

#### Macros

Macros are reusable condition snippets:

```yaml
- macro: container
  condition: container.id != host

- macro: spawned_process
  condition: evt.type = execve and evt.dir = <

- macro: shell_procs
  condition: proc.name in (shell_binaries)

- macro: sensitive_files
  condition: >
    fd.name startswith /etc and
    (fd.name in (/etc/shadow, /etc/passwd, /etc/sudoers) or
     fd.name startswith /etc/sudoers.d)
```

#### Lists

Lists define sets of values:

```yaml
- list: shell_binaries
  items: [bash, sh, zsh, ksh, csh, tcsh]

- list: sensitive_file_names
  items: [/etc/shadow, /etc/passwd, /etc/sudoers]

- list: allowed_k8s_namespaces
  items: [kube-system, monitoring, logging]
```

### Priority Levels

| Priority | Use Case |
|----------|----------|
| EMERGENCY | System unusable |
| ALERT | Immediate action required |
| CRITICAL | Critical conditions |
| ERROR | Error conditions |
| WARNING | Warning conditions |
| NOTICE | Normal but significant |
| INFORMATIONAL | Informational messages |
| DEBUG | Debug-level messages |

### Default Rules Examples

```yaml
# Detect shell spawned in container
- rule: Terminal shell in container
  desc: A shell was spawned in a container
  condition: >
    spawned_process and
    container and
    shell_procs and
    proc.tty != 0
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name
    shell=%proc.name parent=%proc.pname
    cmdline=%proc.cmdline)
  priority: NOTICE
  tags: [container, shell, mitre_execution]

# Detect sensitive file access
- rule: Read sensitive file untrusted
  desc: Sensitive file opened for reading by untrusted program
  condition: >
    sensitive_files and
    open_read and
    not proc.name in (trusted_readers)
  output: >
    Sensitive file opened
    (user=%user.name file=%fd.name
    program=%proc.name container=%container.name)
  priority: WARNING
  tags: [filesystem, mitre_credential_access]
```

---

## Writing Custom Rules

### Example 1: Detect Cryptocurrency Mining

```yaml
# custom-rules.yaml
- list: miner_processes
  items: [xmrig, minerd, cpuminer, cgminer, bfgminer, ethminer]

- list: miner_domains
  items: [
    "pool.minexmr.com",
    "xmr.pool.minergate.com",
    "stratum.antpool.com",
    "mining.pool.com"
  ]

- rule: Detect Cryptocurrency Miner Process
  desc: Detected a known cryptocurrency mining process
  condition: >
    spawned_process and
    proc.name in (miner_processes)
  output: >
    Cryptocurrency miner detected
    (user=%user.name process=%proc.name
    cmdline=%proc.cmdline container=%container.name
    pod=%k8s.pod.name namespace=%k8s.ns.name)
  priority: CRITICAL
  tags: [cryptomining, mitre_resource_hijacking]

- rule: Detect Mining Pool Connection
  desc: Detected connection to known mining pool
  condition: >
    evt.type = connect and
    fd.sip.name in (miner_domains)
  output: >
    Connection to mining pool detected
    (user=%user.name process=%proc.name
    destination=%fd.sip.name:%fd.sport
    container=%container.name)
  priority: CRITICAL
  tags: [cryptomining, network]
```

### Example 2: Detect Container Escape Attempts

```yaml
- rule: Container Escape via Mount
  desc: Detect attempts to mount host filesystem
  condition: >
    evt.type = mount and
    container and
    evt.arg.source startswith /host
  output: >
    Container escape attempt via mount
    (user=%user.name source=%evt.arg.source
    target=%evt.arg.target container=%container.name)
  priority: CRITICAL
  tags: [container, escape, mitre_privilege_escalation]

- rule: Privileged Container Started
  desc: A privileged container was started
  condition: >
    container_started and
    container.privileged = true
  output: >
    Privileged container started
    (image=%container.image.repository
    container=%container.name pod=%k8s.pod.name)
  priority: WARNING
  tags: [container, privileged]

- rule: Container Escape via nsenter
  desc: Detect nsenter usage which can escape container
  condition: >
    spawned_process and
    proc.name = nsenter
  output: >
    nsenter executed (potential container escape)
    (user=%user.name cmdline=%proc.cmdline
    container=%container.name)
  priority: CRITICAL
  tags: [container, escape]
```

### Example 3: Kubernetes-Specific Rules

```yaml
- rule: Anonymous Request to Kubernetes API
  desc: Detect anonymous requests to K8s API
  condition: >
    kevt and
    ka.user.name = "system:anonymous" and
    not ka.uri startswith "/healthz"
  output: >
    Anonymous K8s API request
    (user=%ka.user.name verb=%ka.verb
    uri=%ka.uri response=%ka.response.code)
  priority: WARNING
  tags: [k8s, authentication]

- rule: Create Privileged Pod
  desc: Detect creation of privileged pods
  condition: >
    kevt and
    ka.verb = create and
    ka.target.resource = pods and
    jevt.value[/requestObject/spec/containers/0/securityContext/privileged] = true
  output: >
    Privileged pod creation attempt
    (user=%ka.user.name pod=%ka.target.name
    namespace=%ka.target.namespace)
  priority: WARNING
  tags: [k8s, privileged]

- rule: Exec into Pod
  desc: Detect kubectl exec into pods
  condition: >
    kevt and
    ka.verb = create and
    ka.target.subresource = exec
  output: >
    Exec into pod detected
    (user=%ka.user.name pod=%ka.target.name
    namespace=%ka.target.namespace)
  priority: NOTICE
  tags: [k8s, exec]
```

### Example 4: Data Exfiltration Detection

```yaml
- list: exfil_tools
  items: [curl, wget, nc, netcat, ncat, scp, rsync]

- rule: Sensitive Data Exfiltration Attempt
  desc: Detect potential data exfiltration
  condition: >
    spawned_process and
    container and
    proc.name in (exfil_tools) and
    (proc.cmdline contains "/etc/passwd" or
     proc.cmdline contains "/etc/shadow" or
     proc.cmdline contains "secret" or
     proc.cmdline contains "token")
  output: >
    Potential data exfiltration
    (user=%user.name process=%proc.name
    cmdline=%proc.cmdline container=%container.name)
  priority: CRITICAL
  tags: [exfiltration, mitre_exfiltration]

- rule: Large Outbound Data Transfer
  desc: Detect large outbound network transfers
  condition: >
    evt.type in (sendto, write) and
    fd.type = ipv4 and
    evt.arg.res > 1048576 and
    container
  output: >
    Large outbound transfer detected
    (process=%proc.name bytes=%evt.arg.res
    destination=%fd.sip container=%container.name)
  priority: WARNING
  tags: [network, exfiltration]
```

### Deploying Custom Rules

```bash
# Create ConfigMap with custom rules
kubectl create configmap falco-custom-rules \
  --from-file=custom-rules.yaml \
  -n falco

# Update Helm values to include custom rules
helm upgrade falco falcosecurity/falco \
  --namespace falco \
  --set "falco.rules_file[0]=/etc/falco/falco_rules.yaml" \
  --set "falco.rules_file[1]=/etc/falco/rules.d/custom-rules.yaml" \
  --set-file "customRules.custom-rules\.yaml=custom-rules.yaml"
```

---

## Alerting and Response

### Falcosidekick

Falcosidekick forwards Falco alerts to various destinations.

```yaml
# falcosidekick configuration
config:
  # Slack
  slack:
    webhookurl: "https://hooks.slack.com/services/XXX/YYY/ZZZ"
    channel: "#security-alerts"
    minimumpriority: "warning"
  
  # PagerDuty
  pagerduty:
    routingkey: "your-routing-key"
    minimumpriority: "critical"
  
  # Prometheus
  prometheus:
    enabled: true
  
  # Elasticsearch
  elasticsearch:
    hostport: "http://elasticsearch:9200"
    index: "falco"
    type: "_doc"
  
  # AWS CloudWatch
  aws:
    cloudwatchlogs:
      loggroup: "/falco/alerts"
      logstream: "alerts"
      region: "us-west-2"
  
  # Webhook (custom)
  webhook:
    address: "http://response-handler:8080/alert"
```

### Alert Response Automation

```yaml
# response-handler deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: falco-response-handler
spec:
  replicas: 1
  selector:
    matchLabels:
      app: response-handler
  template:
    metadata:
      labels:
        app: response-handler
    spec:
      serviceAccountName: response-handler
      containers:
        - name: handler
          image: response-handler:latest
          ports:
            - containerPort: 8080
          env:
            - name: SLACK_WEBHOOK
              valueFrom:
                secretKeyRef:
                  name: response-secrets
                  key: slack-webhook
```

```python
# response_handler.py
from flask import Flask, request
import kubernetes
from kubernetes import client, config
import json

app = Flask(__name__)

# Load in-cluster config
config.load_incluster_config()
v1 = client.CoreV1Api()

@app.route('/alert', methods=['POST'])
def handle_alert():
    alert = request.json
    
    priority = alert.get('priority', '')
    rule = alert.get('rule', '')
    output_fields = alert.get('output_fields', {})
    
    # Auto-response based on rule
    if rule == 'Detect Cryptocurrency Miner Process':
        pod_name = output_fields.get('k8s.pod.name')
        namespace = output_fields.get('k8s.ns.name')
        if pod_name and namespace:
            # Kill the pod
            v1.delete_namespaced_pod(pod_name, namespace)
            return {'action': 'pod_deleted', 'pod': pod_name}
    
    elif rule == 'Terminal shell in container' and priority == 'CRITICAL':
        # Log for investigation
        log_incident(alert)
        notify_security_team(alert)
    
    return {'action': 'logged'}

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### Prometheus Metrics

```yaml
# Prometheus scrape config for Falcosidekick
- job_name: 'falcosidekick'
  static_configs:
    - targets: ['falcosidekick:2801']
```

```promql
# Useful Prometheus queries

# Alert rate by priority
sum(rate(falco_events_total[5m])) by (priority)

# Top 10 triggered rules
topk(10, sum(falco_events_total) by (rule))

# Critical alerts in last hour
sum(increase(falco_events_total{priority="Critical"}[1h]))

# Alerts by namespace
sum(falco_events_total) by (k8s_ns_name)
```

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Falco Security Dashboard",
    "panels": [
      {
        "title": "Alert Rate by Priority",
        "type": "timeseries",
        "targets": [
          {
            "expr": "sum(rate(falco_events_total[5m])) by (priority)"
          }
        ]
      },
      {
        "title": "Top Triggered Rules",
        "type": "table",
        "targets": [
          {
            "expr": "topk(10, sum(falco_events_total) by (rule))"
          }
        ]
      },
      {
        "title": "Alerts by Namespace",
        "type": "piechart",
        "targets": [
          {
            "expr": "sum(falco_events_total) by (k8s_ns_name)"
          }
        ]
      }
    ]
  }
}
```

---

## Advanced Topics

### Tuning and Performance

```yaml
# Performance tuning
falco:
  # Buffer size for syscall events
  syscall_event_drops:
    actions:
      - log
      - alert
    rate: 0.03333
    max_burst: 10
  
  # Output throttling
  outputs:
    rate: 1
    max_burst: 1000
  
  # Buffered outputs
  buffered_outputs: true
  
  # Time format
  time_format_iso_8601: true
```

### Exception Handling

```yaml
# Exceptions for known good behavior
- rule: Terminal shell in container
  exceptions:
    - name: allowed_shells
      fields: [container.image.repository, proc.name]
      comps: [=, =]
      values:
        - [my-debug-image, bash]
        - [ops-toolbox, sh]
```

### Integration with Service Mesh

```yaml
# Detect unauthorized service-to-service communication
- rule: Unauthorized Service Communication
  desc: Detect communication between services not in mesh
  condition: >
    evt.type = connect and
    container and
    not fd.sip.name in (allowed_services) and
    k8s.ns.name != "istio-system"
  output: >
    Unauthorized service communication
    (source=%k8s.pod.name dest=%fd.sip.name:%fd.sport)
  priority: WARNING
  tags: [network, service-mesh]
```

### Tetragon (Alternative/Complement)

Tetragon is an eBPF-based security observability tool that can complement Falco:

```yaml
# Tetragon TracingPolicy
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: detect-privilege-escalation
spec:
  kprobes:
    - call: "security_bprm_check"
      syscall: false
      args:
        - index: 0
          type: "linux_binprm"
      selectors:
        - matchArgs:
            - index: 0
              operator: "Equal"
              values:
                - "/usr/bin/sudo"
                - "/usr/bin/su"
```

---

## Summary

### Key Takeaways

1. **Runtime security** detects threats that bypass static analysis
2. **Falco** monitors system calls to detect malicious behavior
3. **Custom rules** allow tailoring detection to your environment
4. **Alerting integration** enables rapid response to threats
5. **Tuning** is essential for reducing noise and improving performance

### Best Practices

| Practice | Description |
|----------|-------------|
| Start with defaults | Use Falco's default rules as baseline |
| Tune gradually | Add exceptions for known good behavior |
| Monitor performance | Watch for event drops |
| Integrate alerting | Connect to your incident response workflow |
| Regular updates | Keep rules updated for new threats |

### Next Steps

1. Complete the hands-on lab with Falco and Kyverno
2. Learn about policy-as-code in the next theory module
3. Practice writing custom rules for your environment
