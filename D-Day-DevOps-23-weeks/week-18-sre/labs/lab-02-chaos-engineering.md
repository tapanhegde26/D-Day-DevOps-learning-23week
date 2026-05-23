# Lab 02: Chaos Engineering with LitmusChaos

## Overview

In this lab, you'll implement chaos engineering practices using LitmusChaos. You'll run controlled experiments to test system resilience, observe how your application responds to failures, and conduct a war room simulation.

## Prerequisites

- Kubernetes cluster (minikube, kind, or cloud-based)
- kubectl configured
- Helm installed
- Completed Lab 01 (SLO Dashboards)
- Prometheus and Grafana running

## Learning Objectives

- Understand chaos engineering principles
- Install and configure LitmusChaos
- Create and run chaos experiments
- Observe system behavior under failure conditions
- Conduct a war room simulation
- Document findings and improvements

## Lab Duration

Estimated time: 2.5 hours

---

## Part 1: Chaos Engineering Fundamentals

### Principles of Chaos Engineering

```
┌─────────────────────────────────────────────────────────────┐
│              Chaos Engineering Principles                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Build a Hypothesis Around Steady State                  │
│     Define what "normal" looks like                         │
│                                                             │
│  2. Vary Real-World Events                                  │
│     Simulate failures that actually happen                  │
│                                                             │
│  3. Run Experiments in Production                           │
│     Test where it matters most                              │
│                                                             │
│  4. Automate Experiments                                    │
│     Run continuously, not just once                         │
│                                                             │
│  5. Minimize Blast Radius                                   │
│     Start small, expand gradually                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Chaos Experiment Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                Chaos Experiment Workflow                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Define Steady State                                     │
│     └── What metrics indicate health?                       │
│                                                             │
│  2. Form Hypothesis                                         │
│     └── "System will maintain SLO during X failure"         │
│                                                             │
│  3. Design Experiment                                       │
│     └── What failure? What scope? What duration?            │
│                                                             │
│  4. Run Experiment                                          │
│     └── Inject failure, observe behavior                    │
│                                                             │
│  5. Analyze Results                                         │
│     └── Did hypothesis hold? What broke?                    │
│                                                             │
│  6. Improve System                                          │
│     └── Fix weaknesses, update runbooks                     │
│                                                             │
│  7. Repeat                                                  │
│     └── Continuous improvement                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Part 2: Install LitmusChaos

### Step 2.1: Install Litmus Operator

```bash
# Add LitmusChaos Helm repository
helm repo add litmuschaos https://litmuschaos.github.io/litmus-helm/
helm repo update

# Create namespace
kubectl create namespace litmus

# Install LitmusChaos
helm install litmus litmuschaos/litmus \
  --namespace litmus \
  --set portal.frontend.service.type=NodePort
```

### Step 2.2: Verify Installation

```bash
# Check Litmus pods
kubectl get pods -n litmus

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod --all -n litmus --timeout=300s

# Get Litmus portal URL
kubectl get svc -n litmus
```

### Step 2.3: Install Chaos Experiments

```bash
# Install generic chaos experiments
kubectl apply -f https://hub.litmuschaos.io/api/chaos/3.0.0?file=charts/generic/experiments.yaml -n litmus

# Verify experiments are installed
kubectl get chaosexperiments -n litmus
```

---

## Part 3: Deploy Target Application

### Step 3.1: Create Test Application

```yaml
# chaos-target-app.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: chaos-app
  labels:
    app: chaos-target
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: chaos-app
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            limits:
              cpu: "200m"
              memory: "128Mi"
            requests:
              cpu: "100m"
              memory: "64Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: chaos-app
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
---
# Load generator
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load-generator
  namespace: chaos-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: load-generator
  template:
    metadata:
      labels:
        app: load-generator
    spec:
      containers:
        - name: load
          image: busybox
          command:
            - /bin/sh
            - -c
            - |
              while true; do
                wget -q -O- --timeout=2 http://nginx-service/ || echo "Request failed"
                sleep 0.5
              done
```

```bash
# Deploy target application
kubectl apply -f chaos-target-app.yaml

# Verify deployment
kubectl get pods -n chaos-app

# Check service is accessible
kubectl run test-curl --rm -it --image=curlimages/curl --restart=Never -n chaos-app -- curl -s http://nginx-service/
```

### Step 3.2: Set Up Monitoring

```yaml
# chaos-monitoring.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: chaos-prometheus-rules
  namespace: monitoring
data:
  chaos-rules.yaml: |
    groups:
      - name: chaos-app-monitoring
        rules:
          - record: chaos_app:request_success_rate:5m
            expr: |
              sum(rate(nginx_http_requests_total{status!~"5.."}[5m]))
              /
              sum(rate(nginx_http_requests_total[5m]))
              
          - alert: ChaosAppHighErrorRate
            expr: |
              (1 - chaos_app:request_success_rate:5m) > 0.1
            for: 1m
            labels:
              severity: warning
            annotations:
              summary: "High error rate during chaos experiment"
```

---

## Part 4: Run Chaos Experiments

### Step 4.1: Pod Delete Experiment

```yaml
# pod-delete-experiment.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-pod-delete
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            # Number of pods to delete
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            # Interval between deletions
            - name: CHAOS_INTERVAL
              value: "10"
            # Force delete
            - name: FORCE
              value: "false"
            # Number of pods to target
            - name: PODS_AFFECTED_PERC
              value: "50"
```

```bash
# Create service account for chaos experiments
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: litmus-admin
  namespace: chaos-app
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: litmus-admin
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/exec", "pods/log", "events", "configmaps", "secrets", "services"]
    verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
    verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
  - apiGroups: ["litmuschaos.io"]
    resources: ["chaosengines", "chaosexperiments", "chaosresults"]
    verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: litmus-admin
subjects:
  - kind: ServiceAccount
    name: litmus-admin
    namespace: chaos-app
roleRef:
  kind: ClusterRole
  name: litmus-admin
  apiGroup: rbac.authorization.k8s.io
EOF

# Run the experiment
kubectl apply -f pod-delete-experiment.yaml

# Watch the experiment
kubectl get chaosengine -n chaos-app -w

# Check chaos results
kubectl get chaosresult -n chaos-app
kubectl describe chaosresult nginx-pod-delete-pod-delete -n chaos-app
```

### Step 4.2: Pod Network Latency Experiment

```yaml
# pod-network-latency.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-network-latency
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-network-latency
      spec:
        components:
          env:
            # Duration of chaos
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            # Network latency to inject (ms)
            - name: NETWORK_LATENCY
              value: "500"
            # Percentage of pods to target
            - name: PODS_AFFECTED_PERC
              value: "100"
            # Container runtime
            - name: CONTAINER_RUNTIME
              value: "containerd"
            # Socket path
            - name: SOCKET_PATH
              value: "/run/containerd/containerd.sock"
```

```bash
# Run network latency experiment
kubectl apply -f pod-network-latency.yaml

# Monitor latency impact
kubectl exec -it load-generator-xxx -n chaos-app -- sh -c "
  while true; do
    START=\$(date +%s%N)
    wget -q -O- --timeout=5 http://nginx-service/ > /dev/null
    END=\$(date +%s%N)
    echo \"Latency: \$(( (END - START) / 1000000 ))ms\"
    sleep 1
  done
"
```

### Step 4.3: Pod CPU Stress Experiment

```yaml
# pod-cpu-stress.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-cpu-stress
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-cpu-hog
      spec:
        components:
          env:
            # Duration of chaos
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            # Number of CPU cores to stress
            - name: CPU_CORES
              value: "1"
            # CPU load percentage
            - name: CPU_LOAD
              value: "80"
            # Percentage of pods to target
            - name: PODS_AFFECTED_PERC
              value: "50"
```

```bash
# Run CPU stress experiment
kubectl apply -f pod-cpu-stress.yaml

# Monitor CPU usage
kubectl top pods -n chaos-app -w
```

### Step 4.4: Node Drain Experiment

```yaml
# node-drain.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: node-drain-chaos
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: node-drain
      spec:
        components:
          env:
            # Duration of chaos
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            # Target node (leave empty for random)
            - name: TARGET_NODE
              value: ""
```

---

## Part 5: Create Chaos Workflow

### Step 5.1: Define Chaos Workflow

```yaml
# chaos-workflow.yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: chaos-workflow
  namespace: litmus
spec:
  entrypoint: chaos-workflow
  serviceAccountName: argo-chaos
  templates:
    - name: chaos-workflow
      steps:
        # Step 1: Verify steady state
        - - name: verify-steady-state
            template: verify-app-health
            
        # Step 2: Run pod delete chaos
        - - name: pod-delete-chaos
            template: run-pod-delete
            
        # Step 3: Verify recovery
        - - name: verify-recovery
            template: verify-app-health
            
        # Step 4: Run network chaos
        - - name: network-chaos
            template: run-network-latency
            
        # Step 5: Final verification
        - - name: final-verification
            template: verify-app-health

    - name: verify-app-health
      container:
        image: curlimages/curl
        command: ["/bin/sh", "-c"]
        args:
          - |
            for i in $(seq 1 10); do
              if curl -s --max-time 5 http://nginx-service.chaos-app.svc.cluster.local/ > /dev/null; then
                echo "Health check $i: PASS"
              else
                echo "Health check $i: FAIL"
                exit 1
              fi
              sleep 2
            done
            echo "All health checks passed"

    - name: run-pod-delete
      resource:
        action: create
        manifest: |
          apiVersion: litmuschaos.io/v1alpha1
          kind: ChaosEngine
          metadata:
            name: workflow-pod-delete
            namespace: chaos-app
          spec:
            appinfo:
              appns: chaos-app
              applabel: "app=nginx"
              appkind: deployment
            engineState: "active"
            chaosServiceAccount: litmus-admin
            experiments:
              - name: pod-delete
                spec:
                  components:
                    env:
                      - name: TOTAL_CHAOS_DURATION
                        value: "30"
                      - name: CHAOS_INTERVAL
                        value: "10"
                      - name: PODS_AFFECTED_PERC
                        value: "33"

    - name: run-network-latency
      resource:
        action: create
        manifest: |
          apiVersion: litmuschaos.io/v1alpha1
          kind: ChaosEngine
          metadata:
            name: workflow-network-latency
            namespace: chaos-app
          spec:
            appinfo:
              appns: chaos-app
              applabel: "app=nginx"
              appkind: deployment
            engineState: "active"
            chaosServiceAccount: litmus-admin
            experiments:
              - name: pod-network-latency
                spec:
                  components:
                    env:
                      - name: TOTAL_CHAOS_DURATION
                        value: "30"
                      - name: NETWORK_LATENCY
                        value: "200"
                      - name: PODS_AFFECTED_PERC
                        value: "50"
```

---

## Part 6: War Room Simulation

### Step 6.1: Scenario Setup

```yaml
# war-room-scenario.yaml
scenario:
  name: "Production Outage Simulation"
  duration: "30 minutes"
  
  objectives:
    - Test incident response procedures
    - Validate runbooks
    - Practice communication
    - Identify gaps in monitoring
  
  roles:
    incident_commander:
      name: "TBD"
      responsibilities:
        - Coordinate response
        - Make decisions
        - Manage escalations
        
    operations_lead:
      name: "TBD"
      responsibilities:
        - Execute technical response
        - Investigate root cause
        - Implement fixes
        
    communications_lead:
      name: "TBD"
      responsibilities:
        - Update stakeholders
        - Manage status page
        - Document timeline
        
    scribe:
      name: "TBD"
      responsibilities:
        - Record all actions
        - Note timestamps
        - Capture decisions
  
  chaos_sequence:
    - time: "T+0"
      action: "Inject pod failures (50% of replicas)"
      expected_impact: "Increased error rate, some requests fail"
      
    - time: "T+5"
      action: "Add network latency (500ms)"
      expected_impact: "Slow responses, potential timeouts"
      
    - time: "T+10"
      action: "CPU stress on remaining pods"
      expected_impact: "Further degradation, possible cascading failures"
      
    - time: "T+15"
      action: "Remove all chaos"
      expected_impact: "System should recover"
```

### Step 6.2: War Room Execution Script

```bash
#!/bin/bash
# war-room-simulation.sh

echo "=== WAR ROOM SIMULATION ==="
echo "Starting at $(date)"
echo ""

# Phase 1: Baseline
echo "Phase 1: Establishing baseline..."
echo "Checking application health..."
kubectl get pods -n chaos-app
echo ""

# Wait for confirmation
read -p "Press Enter to start chaos injection..."

# Phase 2: Pod Failures
echo ""
echo "Phase 2: Injecting pod failures (T+0)..."
kubectl apply -f - <<EOF
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: warroom-pod-delete
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "300"
            - name: CHAOS_INTERVAL
              value: "30"
            - name: PODS_AFFECTED_PERC
              value: "50"
EOF

echo "Pod failures injected. Monitor dashboards!"
sleep 300

# Phase 3: Network Latency
echo ""
echo "Phase 3: Adding network latency (T+5)..."
kubectl apply -f - <<EOF
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: warroom-network-latency
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-network-latency
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "300"
            - name: NETWORK_LATENCY
              value: "500"
            - name: PODS_AFFECTED_PERC
              value: "100"
EOF

echo "Network latency injected. Observe impact!"
sleep 300

# Phase 4: CPU Stress
echo ""
echo "Phase 4: Adding CPU stress (T+10)..."
kubectl apply -f - <<EOF
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: warroom-cpu-stress
  namespace: chaos-app
spec:
  appinfo:
    appns: chaos-app
    applabel: "app=nginx"
    appkind: deployment
  engineState: "active"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-cpu-hog
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "300"
            - name: CPU_CORES
              value: "1"
            - name: CPU_LOAD
              value: "90"
            - name: PODS_AFFECTED_PERC
              value: "100"
EOF

echo "CPU stress injected. System under maximum load!"
sleep 300

# Phase 5: Recovery
echo ""
echo "Phase 5: Removing all chaos (T+15)..."
kubectl delete chaosengine --all -n chaos-app

echo "Chaos removed. Monitoring recovery..."
sleep 60

# Phase 6: Verification
echo ""
echo "Phase 6: Verifying system recovery..."
kubectl get pods -n chaos-app
echo ""

echo "=== WAR ROOM SIMULATION COMPLETE ==="
echo "Ended at $(date)"
```

### Step 6.3: War Room Debrief Template

```markdown
# War Room Debrief

## Simulation Details
- **Date**: YYYY-MM-DD
- **Duration**: X minutes
- **Participants**: [Names]

## Timeline

| Time | Event | Action Taken | Outcome |
|------|-------|--------------|---------|
| T+0 | Pod failures injected | | |
| T+1 | Alert fired | | |
| T+2 | IC acknowledged | | |
| ... | ... | ... | ... |

## What Went Well
- 
- 
- 

## What Needs Improvement
- 
- 
- 

## Action Items

| Item | Owner | Due Date |
|------|-------|----------|
| | | |
| | | |

## Runbook Updates Needed
- 
- 

## Monitoring Gaps Identified
- 
- 

## Key Learnings
1. 
2. 
3. 
```

---

## Part 7: Cleanup

```bash
# Delete chaos engines
kubectl delete chaosengine --all -n chaos-app

# Delete target application
kubectl delete namespace chaos-app

# Optionally, uninstall LitmusChaos
# helm uninstall litmus -n litmus
# kubectl delete namespace litmus
```

---

## Verification Checklist

After completing this lab, verify:

- [ ] LitmusChaos is installed and running
- [ ] Target application is deployed
- [ ] Pod delete experiment ran successfully
- [ ] Network latency experiment ran successfully
- [ ] CPU stress experiment ran successfully
- [ ] Chaos workflow executed all steps
- [ ] War room simulation completed
- [ ] Debrief document created
- [ ] Action items identified

---

## Chaos Engineering Best Practices

### Experiment Design

```yaml
best_practices:
  start_small:
    - Begin with non-production environments
    - Target single components first
    - Gradually increase blast radius
    
  define_steady_state:
    - Clear success criteria
    - Measurable metrics
    - Baseline measurements
    
  minimize_blast_radius:
    - Use feature flags
    - Implement circuit breakers
    - Have rollback plans
    
  automate:
    - Scheduled experiments
    - CI/CD integration
    - Automated analysis
```

### Safety Mechanisms

```yaml
safety_mechanisms:
  abort_conditions:
    - Error rate > 50%
    - Latency > 5s
    - Manual abort signal
    
  rollback_procedures:
    - Automatic chaos removal
    - Service restart
    - Traffic rerouting
    
  communication:
    - Notify stakeholders before experiments
    - Real-time status updates
    - Post-experiment reports
```

---

## Summary

In this lab, you:

1. Installed and configured LitmusChaos
2. Deployed a target application for chaos testing
3. Ran various chaos experiments (pod delete, network latency, CPU stress)
4. Created a chaos workflow for automated testing
5. Conducted a war room simulation
6. Documented findings and improvements

## Key Takeaways

- Chaos engineering builds confidence in system resilience
- Start small and gradually increase experiment scope
- Always have abort conditions and rollback plans
- War room simulations improve incident response
- Document learnings and implement improvements

## Next Steps

- Integrate chaos experiments into CI/CD pipeline
- Schedule regular chaos testing
- Expand experiments to cover more failure modes
- Build a chaos engineering culture in your team
