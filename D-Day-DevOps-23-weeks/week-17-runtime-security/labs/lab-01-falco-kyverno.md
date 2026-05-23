# Lab 01: Deploying Falco and Kyverno

## Overview

In this lab, you'll deploy and configure Falco for runtime threat detection and Kyverno for policy enforcement. You'll also run kube-bench to assess your cluster against CIS benchmarks.

## Prerequisites

- Running Kubernetes cluster (minikube, kind, or cloud-based)
- kubectl configured
- Helm 3 installed
- Cluster admin access

## Learning Objectives

- Deploy Falco with Helm
- Create and test custom Falco rules
- Install and configure Kyverno
- Write validation and mutation policies
- Run CIS benchmark assessment with kube-bench

## Lab Duration

Estimated time: 3 hours

---

## Part 1: Setting Up the Environment

### Step 1.1: Create Test Namespace

```bash
# Create namespaces for testing
kubectl create namespace security-lab
kubectl create namespace production

# Label production namespace with PSA
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted
```

### Step 1.2: Verify Cluster Access

```bash
# Check cluster info
kubectl cluster-info

# Verify you have admin access
kubectl auth can-i '*' '*' --all-namespaces
```

---

## Part 2: Deploy Falco

### Step 2.1: Install Falco with Helm

```bash
# Add Falco Helm repository
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

# Create namespace
kubectl create namespace falco

# Install Falco with eBPF driver
helm install falco falcosecurity/falco \
  --namespace falco \
  --set driver.kind=ebpf \
  --set tty=true \
  --set falcosidekick.enabled=true \
  --set falcosidekick.webui.enabled=true \
  --set falcosidekick.webui.service.type=NodePort
```

### Step 2.2: Verify Falco Installation

```bash
# Check Falco pods
kubectl get pods -n falco

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=falco -n falco --timeout=120s

# Check Falco logs
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=50
```

### Step 2.3: Access Falcosidekick UI

```bash
# Get NodePort for Falcosidekick UI
kubectl get svc -n falco falco-falcosidekick-ui

# For minikube
minikube service falco-falcosidekick-ui -n falco --url

# For kind, port-forward
kubectl port-forward svc/falco-falcosidekick-ui 2802:2802 -n falco
```

Open browser to `http://localhost:2802` to view the Falcosidekick UI.

### Step 2.4: Test Default Falco Rules

```bash
# Create a test pod
kubectl run test-pod --image=nginx -n security-lab

# Wait for pod to be ready
kubectl wait --for=condition=ready pod/test-pod -n security-lab --timeout=60s

# Trigger a shell alert
kubectl exec -it test-pod -n security-lab -- /bin/bash -c "whoami"

# Check Falco logs for the alert
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=20 | grep -i "shell"
```

Expected output:
```
Notice A shell was spawned in a container with an attached terminal (user=root container=test-pod shell=bash ...)
```

### Step 2.5: Create Custom Falco Rules

```yaml
# custom-falco-rules.yaml
customRules:
  custom-rules.yaml: |-
    # Detect cryptocurrency mining
    - list: miner_processes
      items: [xmrig, minerd, cpuminer, cgminer]

    - rule: Detect Crypto Miner
      desc: Detect cryptocurrency mining process
      condition: >
        spawned_process and
        proc.name in (miner_processes)
      output: >
        Cryptocurrency miner detected
        (user=%user.name process=%proc.name
        cmdline=%proc.cmdline container=%container.name
        pod=%k8s.pod.name namespace=%k8s.ns.name)
      priority: CRITICAL
      tags: [cryptomining]

    # Detect sensitive file access
    - rule: Read Sensitive Files in Container
      desc: Detect reading of sensitive files
      condition: >
        open_read and
        container and
        (fd.name startswith /etc/shadow or
         fd.name startswith /etc/passwd or
         fd.name startswith /root/.ssh)
      output: >
        Sensitive file read in container
        (user=%user.name file=%fd.name
        container=%container.name pod=%k8s.pod.name)
      priority: WARNING
      tags: [filesystem, sensitive]

    # Detect outbound connections to suspicious ports
    - rule: Outbound Connection to Suspicious Port
      desc: Detect connections to common C2 ports
      condition: >
        evt.type = connect and
        container and
        fd.sport in (4444, 5555, 6666, 1337, 31337)
      output: >
        Suspicious outbound connection
        (process=%proc.name port=%fd.sport
        destination=%fd.sip container=%container.name)
      priority: WARNING
      tags: [network, c2]

    # Detect package manager usage in container
    - rule: Package Manager in Container
      desc: Detect package installation in running container
      condition: >
        spawned_process and
        container and
        proc.name in (apt, apt-get, yum, dnf, apk, pip, npm)
      output: >
        Package manager executed in container
        (user=%user.name process=%proc.name
        cmdline=%proc.cmdline container=%container.name)
      priority: NOTICE
      tags: [package, container]
```

```bash
# Upgrade Falco with custom rules
helm upgrade falco falcosecurity/falco \
  --namespace falco \
  --reuse-values \
  -f custom-falco-rules.yaml
```

### Step 2.6: Test Custom Rules

```bash
# Test sensitive file access
kubectl exec -it test-pod -n security-lab -- cat /etc/passwd

# Test package manager detection
kubectl exec -it test-pod -n security-lab -- apt-get update 2>/dev/null || true

# Check Falco logs
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=30
```

---

## Part 3: Deploy Kyverno

### Step 3.1: Install Kyverno

```bash
# Add Kyverno Helm repository
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update

# Create namespace
kubectl create namespace kyverno

# Install Kyverno
helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --set replicaCount=1 \
  --set resources.limits.memory=512Mi
```

### Step 3.2: Verify Kyverno Installation

```bash
# Check Kyverno pods
kubectl get pods -n kyverno

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=kyverno -n kyverno --timeout=120s

# Check Kyverno logs
kubectl logs -n kyverno -l app.kubernetes.io/name=kyverno --tail=20
```

### Step 3.3: Create Validation Policies

```yaml
# require-labels-policy.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-labels
  annotations:
    policies.kyverno.io/title: Require Labels
    policies.kyverno.io/description: >-
      Requires all pods to have 'app' and 'owner' labels.
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: require-app-label
      match:
        any:
          - resources:
              kinds:
                - Pod
              namespaces:
                - security-lab
                - production
      validate:
        message: "The label 'app' is required."
        pattern:
          metadata:
            labels:
              app: "?*"
    - name: require-owner-label
      match:
        any:
          - resources:
              kinds:
                - Pod
              namespaces:
                - security-lab
                - production
      validate:
        message: "The label 'owner' is required."
        pattern:
          metadata:
            labels:
              owner: "?*"
```

```bash
# Apply the policy
kubectl apply -f require-labels-policy.yaml

# Verify policy is created
kubectl get clusterpolicy require-labels
```

### Step 3.4: Test Validation Policy

```bash
# This should FAIL (missing labels)
kubectl run fail-pod --image=nginx -n security-lab

# Expected error:
# Error: admission webhook denied the request: The label 'app' is required.

# This should SUCCEED
kubectl run success-pod --image=nginx -n security-lab \
  --labels="app=test,owner=devops"

# Verify pod was created
kubectl get pod success-pod -n security-lab
```

### Step 3.5: Create Security Policies

```yaml
# security-policies.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-privileged
  annotations:
    policies.kyverno.io/title: Disallow Privileged Containers
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: deny-privileged
      match:
        any:
          - resources:
              kinds:
                - Pod
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - falco
      validate:
        message: "Privileged containers are not allowed."
        pattern:
          spec:
            containers:
              - securityContext:
                  privileged: "!true"
            =(initContainers):
              - securityContext:
                  privileged: "!true"
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
  annotations:
    policies.kyverno.io/title: Require Resource Limits
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: require-limits
      match:
        any:
          - resources:
              kinds:
                - Pod
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
      validate:
        message: "CPU and memory limits are required."
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    memory: "?*"
                    cpu: "?*"
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-latest-tag
  annotations:
    policies.kyverno.io/title: Disallow Latest Tag
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: disallow-latest
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "Using 'latest' tag is not allowed. Use specific version tags."
        pattern:
          spec:
            containers:
              - image: "!*:latest"
```

```bash
# Apply security policies
kubectl apply -f security-policies.yaml

# Verify policies
kubectl get clusterpolicy
```

### Step 3.6: Create Mutation Policies

```yaml
# mutation-policies.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-securitycontext
  annotations:
    policies.kyverno.io/title: Add Default Security Context
spec:
  background: false
  rules:
    - name: add-security-context
      match:
        any:
          - resources:
              kinds:
                - Pod
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - falco
                - kyverno
      mutate:
        patchStrategicMerge:
          spec:
            securityContext:
              +(runAsNonRoot): true
              +(seccompProfile):
                +(type): RuntimeDefault
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-labels
  annotations:
    policies.kyverno.io/title: Add Default Labels
spec:
  background: false
  rules:
    - name: add-labels
      match:
        any:
          - resources:
              kinds:
                - Pod
      mutate:
        patchStrategicMerge:
          metadata:
            labels:
              +(managed-by): kyverno
              +(environment): "{{request.namespace}}"
```

```bash
# Apply mutation policies
kubectl apply -f mutation-policies.yaml
```

### Step 3.7: Test Mutation Policies

```bash
# Create a pod without security context
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: mutated-pod
  namespace: security-lab
  labels:
    app: test
    owner: devops
spec:
  containers:
    - name: nginx
      image: nginx:1.25
EOF

# Check if security context was added
kubectl get pod mutated-pod -n security-lab -o yaml | grep -A 10 securityContext

# Check if labels were added
kubectl get pod mutated-pod -n security-lab --show-labels
```

### Step 3.8: View Policy Reports

```bash
# Get policy reports
kubectl get policyreport -A

# Describe a policy report
kubectl describe policyreport -n security-lab

# Get cluster-wide policy report
kubectl get clusterpolicyreport
```

---

## Part 4: Run CIS Benchmark with kube-bench

### Step 4.1: Deploy kube-bench Job

```yaml
# kube-bench-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: kube-bench
  namespace: security-lab
spec:
  template:
    metadata:
      labels:
        app: kube-bench
    spec:
      hostPID: true
      containers:
        - name: kube-bench
          image: aquasec/kube-bench:latest
          command: ["kube-bench", "--json"]
          volumeMounts:
            - name: var-lib-kubelet
              mountPath: /var/lib/kubelet
              readOnly: true
            - name: etc-kubernetes
              mountPath: /etc/kubernetes
              readOnly: true
            - name: etc-systemd
              mountPath: /etc/systemd
              readOnly: true
      restartPolicy: Never
      volumes:
        - name: var-lib-kubelet
          hostPath:
            path: /var/lib/kubelet
        - name: etc-kubernetes
          hostPath:
            path: /etc/kubernetes
        - name: etc-systemd
          hostPath:
            path: /etc/systemd
  backoffLimit: 0
```

```bash
# Apply kube-bench job
kubectl apply -f kube-bench-job.yaml

# Wait for job to complete
kubectl wait --for=condition=complete job/kube-bench -n security-lab --timeout=300s

# Get results
kubectl logs job/kube-bench -n security-lab
```

### Step 4.2: Analyze Results

```bash
# Get results in readable format
kubectl logs job/kube-bench -n security-lab | jq '.Controls[] | {id: .id, text: .text, tests: [.tests[] | {section: .section, pass: .pass, fail: .fail}]}'

# Count pass/fail
kubectl logs job/kube-bench -n security-lab | jq '.Totals'
```

### Step 4.3: Run Specific Checks

```yaml
# kube-bench-master.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: kube-bench-master
  namespace: security-lab
spec:
  template:
    spec:
      hostPID: true
      containers:
        - name: kube-bench
          image: aquasec/kube-bench:latest
          command: ["kube-bench", "run", "--targets", "master"]
          volumeMounts:
            - name: var-lib-kubelet
              mountPath: /var/lib/kubelet
              readOnly: true
            - name: etc-kubernetes
              mountPath: /etc/kubernetes
              readOnly: true
      restartPolicy: Never
      volumes:
        - name: var-lib-kubelet
          hostPath:
            path: /var/lib/kubelet
        - name: etc-kubernetes
          hostPath:
            path: /etc/kubernetes
  backoffLimit: 0
```

---

## Part 5: Integration Testing

### Step 5.1: Create a Comprehensive Test

```bash
# Create a test deployment that should pass all policies
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  namespace: security-lab
  labels:
    app: secure-app
    owner: security-team
spec:
  replicas: 2
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
        owner: security-team
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: app
          image: nginx:1.25
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          resources:
            limits:
              cpu: "500m"
              memory: "256Mi"
            requests:
              cpu: "100m"
              memory: "128Mi"
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: cache
              mountPath: /var/cache/nginx
            - name: run
              mountPath: /var/run
      volumes:
        - name: tmp
          emptyDir: {}
        - name: cache
          emptyDir: {}
        - name: run
          emptyDir: {}
EOF
```

### Step 5.2: Verify Deployment

```bash
# Check deployment status
kubectl get deployment secure-app -n security-lab

# Check pods
kubectl get pods -n security-lab -l app=secure-app

# Check policy reports for the namespace
kubectl get policyreport -n security-lab -o yaml
```

### Step 5.3: Test Falco Detection

```bash
# Get a pod name
POD=$(kubectl get pods -n security-lab -l app=secure-app -o jsonpath='{.items[0].metadata.name}')

# Trigger Falco alerts
kubectl exec -it $POD -n security-lab -- /bin/sh -c "cat /etc/passwd"

# Check Falco logs
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=20 | grep -i "sensitive\|shell"
```

---

## Part 6: Cleanup

```bash
# Delete test resources
kubectl delete namespace security-lab

# Optionally, uninstall Falco and Kyverno
# helm uninstall falco -n falco
# helm uninstall kyverno -n kyverno
# kubectl delete namespace falco kyverno
```

---

## Verification Checklist

After completing this lab, verify:

- [ ] Falco is running and detecting events
- [ ] Custom Falco rules are working
- [ ] Falcosidekick UI is accessible
- [ ] Kyverno is installed and policies are active
- [ ] Validation policies block non-compliant resources
- [ ] Mutation policies add default values
- [ ] Policy reports show compliance status
- [ ] kube-bench ran successfully and produced results

---

## Troubleshooting

### Falco Issues

```bash
# Check Falco driver status
kubectl logs -n falco -l app.kubernetes.io/name=falco | grep -i "driver\|probe"

# If eBPF fails, try kernel module
helm upgrade falco falcosecurity/falco \
  --namespace falco \
  --set driver.kind=module
```

### Kyverno Issues

```bash
# Check webhook configuration
kubectl get validatingwebhookconfigurations | grep kyverno
kubectl get mutatingwebhookconfigurations | grep kyverno

# Check Kyverno logs for errors
kubectl logs -n kyverno -l app.kubernetes.io/name=kyverno | grep -i error
```

### kube-bench Issues

```bash
# Check job status
kubectl describe job kube-bench -n security-lab

# Check pod logs
kubectl logs -l job-name=kube-bench -n security-lab
```

---

## Summary

In this lab, you:

1. Deployed Falco for runtime threat detection
2. Created custom Falco rules for specific threats
3. Installed Kyverno for policy enforcement
4. Created validation and mutation policies
5. Ran CIS benchmark assessment with kube-bench
6. Tested the integration of all components

## Next Steps

- Complete Lab 02: Network Policies
- Explore advanced Falco rules
- Create more comprehensive Kyverno policies
- Implement automated remediation
