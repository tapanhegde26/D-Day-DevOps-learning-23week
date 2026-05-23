# Policy as Code: Kyverno, Pod Security Admission, and CIS Benchmarks

## Table of Contents

1. [Introduction to Policy as Code](#introduction-to-policy-as-code)
2. [Pod Security Admission](#pod-security-admission)
3. [Kyverno Policy Engine](#kyverno-policy-engine)
4. [CIS Kubernetes Benchmarks](#cis-kubernetes-benchmarks)
5. [Policy Strategy](#policy-strategy)

---

## Introduction to Policy as Code

### What is Policy as Code?

Policy as Code (PaC) treats security and compliance policies as version-controlled, testable code that automatically enforces organizational standards.

```
┌─────────────────────────────────────────────────────────────┐
│                   Policy as Code Benefits                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Traditional Policies          Policy as Code               │
│  ────────────────────          ───────────────              │
│  • PDF documents        ──▶    • YAML/Rego files           │
│  • Manual reviews       ──▶    • Automated enforcement     │
│  • Inconsistent         ──▶    • Consistent application    │
│  • Hard to audit        ──▶    • Version controlled        │
│  • Reactive             ──▶    • Preventive                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Policy Enforcement Points

```
┌─────────────────────────────────────────────────────────────┐
│              Kubernetes Policy Enforcement                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  kubectl apply ──▶ API Server ──▶ Admission Controllers    │
│                         │                                   │
│                         ▼                                   │
│              ┌─────────────────────┐                       │
│              │ Mutating Webhooks   │ (modify resources)    │
│              └─────────────────────┘                       │
│                         │                                   │
│                         ▼                                   │
│              ┌─────────────────────┐                       │
│              │ Validating Webhooks │ (accept/reject)       │
│              └─────────────────────┘                       │
│                         │                                   │
│                         ▼                                   │
│              ┌─────────────────────┐                       │
│              │      etcd           │ (persist)             │
│              └─────────────────────┘                       │
│                                                             │
│  Policy Engines: Kyverno, OPA/Gatekeeper, Pod Security     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Pod Security Admission

### Overview

Pod Security Admission (PSA) is Kubernetes' built-in mechanism for enforcing Pod Security Standards. It replaced the deprecated PodSecurityPolicy (PSP).

### Pod Security Standards

| Level | Description | Use Case |
|-------|-------------|----------|
| **Privileged** | Unrestricted | System workloads, trusted apps |
| **Baseline** | Minimally restrictive | Standard workloads |
| **Restricted** | Heavily restricted | Security-sensitive workloads |

### Enforcement Modes

| Mode | Behavior |
|------|----------|
| `enforce` | Reject pods that violate policy |
| `audit` | Log violations but allow |
| `warn` | Show warning but allow |

### Configuring PSA

#### Namespace Labels

```yaml
# Apply restricted policy to namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    # Enforce restricted standard
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    
    # Audit baseline violations
    pod-security.kubernetes.io/audit: baseline
    pod-security.kubernetes.io/audit-version: latest
    
    # Warn on privileged usage
    pod-security.kubernetes.io/warn: privileged
    pod-security.kubernetes.io/warn-version: latest
```

```bash
# Apply via kubectl
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

#### Cluster-Wide Configuration

```yaml
# /etc/kubernetes/admission/admission-configuration.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: PodSecurity
    configuration:
      apiVersion: pod-security.admission.config.k8s.io/v1
      kind: PodSecurityConfiguration
      defaults:
        enforce: "baseline"
        enforce-version: "latest"
        audit: "restricted"
        audit-version: "latest"
        warn: "restricted"
        warn-version: "latest"
      exemptions:
        usernames: []
        runtimeClasses: []
        namespaces:
          - kube-system
          - kube-public
          - istio-system
```

### Pod Security Standards Details

#### Privileged (No Restrictions)

```yaml
# Allowed in Privileged level
apiVersion: v1
kind: Pod
metadata:
  name: privileged-pod
spec:
  hostNetwork: true
  hostPID: true
  hostIPC: true
  containers:
    - name: app
      image: nginx
      securityContext:
        privileged: true
        runAsUser: 0
```

#### Baseline (Prevent Known Privilege Escalations)

```yaml
# Baseline restrictions
# NOT allowed:
# - hostNetwork, hostPID, hostIPC
# - privileged containers
# - hostPath volumes (except specific paths)
# - hostPorts
# - Certain capabilities (NET_RAW allowed)

apiVersion: v1
kind: Pod
metadata:
  name: baseline-pod
spec:
  containers:
    - name: app
      image: nginx
      securityContext:
        # privileged: false (default)
        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE  # Allowed in baseline
```

#### Restricted (Best Practices)

```yaml
# Restricted requirements
apiVersion: v1
kind: Pod
metadata:
  name: restricted-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: nginx
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

### Migration from PSP

```bash
# Check current PSP usage
kubectl get psp
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}: {.metadata.annotations.kubernetes\.io/psp}{"\n"}{end}'

# Dry-run PSA enforcement
kubectl label namespace my-namespace \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# Check for violations
kubectl get events -n my-namespace | grep -i "pod security"
```

---

## Kyverno Policy Engine

### What is Kyverno?

Kyverno is a Kubernetes-native policy engine that uses YAML for policy definitions, making it accessible to Kubernetes users without learning a new language.

### Installation

```bash
# Add Helm repository
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update

# Install Kyverno
helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --create-namespace \
  --set replicaCount=3

# Verify installation
kubectl get pods -n kyverno
```

### Policy Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Validate** | Accept or reject resources | Security enforcement |
| **Mutate** | Modify resources | Add defaults, labels |
| **Generate** | Create new resources | NetworkPolicies, Secrets |
| **VerifyImages** | Verify image signatures | Supply chain security |

### Validate Policies

#### Require Labels

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-labels
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: require-team-label
      match:
        any:
          - resources:
              kinds:
                - Pod
                - Deployment
      validate:
        message: "Label 'team' is required"
        pattern:
          metadata:
            labels:
              team: "?*"
```

#### Restrict Image Registries

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-image-registries
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: validate-registries
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "Images must be from approved registries"
        pattern:
          spec:
            containers:
              - image: "gcr.io/* | ghcr.io/* | docker.io/library/*"
            initContainers:
              - image: "gcr.io/* | ghcr.io/* | docker.io/library/*"
```

#### Require Resource Limits

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: require-limits
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "CPU and memory limits are required"
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    memory: "?*"
                    cpu: "?*"
```

#### Disallow Privileged Containers

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-privileged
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
      validate:
        message: "Privileged containers are not allowed"
        pattern:
          spec:
            containers:
              - securityContext:
                  privileged: "!true"
            =(initContainers):
              - securityContext:
                  privileged: "!true"
```

### Mutate Policies

#### Add Default Labels

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-labels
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
              +(environment): "production"
              +(managed-by): "kyverno"
```

#### Add Security Context

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-security-context
spec:
  background: false
  rules:
    - name: add-securitycontext
      match:
        any:
          - resources:
              kinds:
                - Pod
      mutate:
        patchStrategicMerge:
          spec:
            securityContext:
              +(runAsNonRoot): true
              +(seccompProfile):
                +(type): RuntimeDefault
            containers:
              - (name): "*"
                securityContext:
                  +(allowPrivilegeEscalation): false
                  +(capabilities):
                    +(drop):
                      - ALL
```

#### Add Resource Defaults

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-resources
spec:
  background: false
  rules:
    - name: add-resources
      match:
        any:
          - resources:
              kinds:
                - Pod
      mutate:
        patchStrategicMerge:
          spec:
            containers:
              - (name): "*"
                resources:
                  limits:
                    +(memory): "256Mi"
                    +(cpu): "500m"
                  requests:
                    +(memory): "128Mi"
                    +(cpu): "100m"
```

### Generate Policies

#### Auto-Generate NetworkPolicy

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-networkpolicy
spec:
  background: false
  rules:
    - name: generate-netpol
      match:
        any:
          - resources:
              kinds:
                - Namespace
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny-ingress
        namespace: "{{request.object.metadata.name}}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
```

#### Auto-Generate ResourceQuota

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-resourcequota
spec:
  background: false
  rules:
    - name: generate-quota
      match:
        any:
          - resources:
              kinds:
                - Namespace
              selector:
                matchLabels:
                  type: application
      generate:
        apiVersion: v1
        kind: ResourceQuota
        name: default-quota
        namespace: "{{request.object.metadata.name}}"
        synchronize: true
        data:
          spec:
            hard:
              requests.cpu: "4"
              requests.memory: "8Gi"
              limits.cpu: "8"
              limits.memory: "16Gi"
              pods: "20"
```

### Verify Images

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signatures
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: verify-signature
      match:
        any:
          - resources:
              kinds:
                - Pod
      verifyImages:
        - imageReferences:
            - "ghcr.io/myorg/*"
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/myorg/*"
                    issuer: "https://token.actions.githubusercontent.com"
                    rekor:
                      url: https://rekor.sigstore.dev
```

### Policy Reports

```bash
# View policy reports
kubectl get policyreport -A
kubectl get clusterpolicyreport

# Detailed report
kubectl describe policyreport -n my-namespace

# Get violations
kubectl get policyreport -A -o jsonpath='{range .items[*]}{.metadata.namespace}: {.summary.fail} failures{"\n"}{end}'
```

```yaml
# Example PolicyReport
apiVersion: wgpolicyk8s.io/v1alpha2
kind: PolicyReport
metadata:
  name: polr-ns-default
  namespace: default
results:
  - message: "validation rule 'require-labels' passed"
    policy: require-labels
    result: pass
    rule: require-team-label
    source: kyverno
  - message: "validation rule 'require-limits' failed"
    policy: require-resource-limits
    result: fail
    rule: require-limits
    source: kyverno
summary:
  fail: 1
  pass: 5
  skip: 0
  warn: 0
```

---

## CIS Kubernetes Benchmarks

### What is CIS Benchmark?

The Center for Internet Security (CIS) Kubernetes Benchmark provides prescriptive guidance for establishing a secure configuration for Kubernetes.

### Benchmark Categories

| Section | Focus Area |
|---------|------------|
| 1 | Control Plane Components |
| 2 | etcd |
| 3 | Control Plane Configuration |
| 4 | Worker Nodes |
| 5 | Policies |

### kube-bench

kube-bench is a tool that checks Kubernetes clusters against CIS benchmarks.

#### Installation

```bash
# Run as a Job
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml

# View results
kubectl logs job/kube-bench

# Run locally
curl -L https://github.com/aquasecurity/kube-bench/releases/download/v0.6.15/kube-bench_0.6.15_linux_amd64.tar.gz | tar xz
./kube-bench
```

#### Running kube-bench

```yaml
# kube-bench-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: kube-bench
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
          command: ["kube-bench"]
          volumeMounts:
            - name: var-lib-etcd
              mountPath: /var/lib/etcd
              readOnly: true
            - name: var-lib-kubelet
              mountPath: /var/lib/kubelet
              readOnly: true
            - name: etc-systemd
              mountPath: /etc/systemd
              readOnly: true
            - name: etc-kubernetes
              mountPath: /etc/kubernetes
              readOnly: true
      restartPolicy: Never
      volumes:
        - name: var-lib-etcd
          hostPath:
            path: /var/lib/etcd
        - name: var-lib-kubelet
          hostPath:
            path: /var/lib/kubelet
        - name: etc-systemd
          hostPath:
            path: /etc/systemd
        - name: etc-kubernetes
          hostPath:
            path: /etc/kubernetes
```

#### Output Formats

```bash
# JSON output
kube-bench --json > results.json

# JUnit XML (for CI)
kube-bench --junit > results.xml

# Specific checks
kube-bench run --targets master
kube-bench run --targets node
kube-bench run --targets etcd
```

### Key CIS Checks

#### Control Plane Security

```yaml
# 1.1.1 - Ensure API server pod spec file permissions
# Check: stat -c %a /etc/kubernetes/manifests/kube-apiserver.yaml
# Expected: 644 or more restrictive

# 1.2.1 - Ensure anonymous auth is disabled
# kube-apiserver flag: --anonymous-auth=false

# 1.2.6 - Ensure RBAC is enabled
# kube-apiserver flag: --authorization-mode=RBAC
```

#### etcd Security

```yaml
# 2.1 - Ensure etcd encryption is enabled
# kube-apiserver flag: --encryption-provider-config=/path/to/config

# Encryption config example
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-secret>
      - identity: {}
```

#### Worker Node Security

```yaml
# 4.2.1 - Ensure kubelet authentication is not anonymous
# kubelet config: authentication.anonymous.enabled: false

# 4.2.6 - Ensure protect-kernel-defaults is true
# kubelet flag: --protect-kernel-defaults=true
```

#### Policy Checks

```yaml
# 5.1.1 - Ensure RBAC is used
# 5.2.1 - Minimize privileged containers
# 5.2.2 - Minimize containers with privilege escalation
# 5.3.1 - Ensure default namespace is not used
# 5.7.1 - Create network segmentation using Network Policies
```

### Remediation Examples

#### Disable Anonymous Authentication

```yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
spec:
  containers:
    - name: kube-apiserver
      command:
        - kube-apiserver
        - --anonymous-auth=false
        - --authorization-mode=Node,RBAC
        # ... other flags
```

#### Enable Audit Logging

```yaml
# Audit policy
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps"]
  - level: Request
    resources:
      - group: ""
        resources: ["pods"]
    verbs: ["create", "update", "patch", "delete"]
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["pods/exec", "pods/attach"]
```

```yaml
# kube-apiserver flags
- --audit-policy-file=/etc/kubernetes/audit-policy.yaml
- --audit-log-path=/var/log/kubernetes/audit.log
- --audit-log-maxage=30
- --audit-log-maxbackup=10
- --audit-log-maxsize=100
```

---

## Policy Strategy

### Policy Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    Policy Lifecycle                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Define    ──▶  2. Test    ──▶  3. Deploy (Audit)       │
│                                           │                 │
│                                           ▼                 │
│  6. Iterate   ◀──  5. Monitor  ◀──  4. Enforce             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Gradual Enforcement

```yaml
# Phase 1: Audit mode (observe violations)
spec:
  validationFailureAction: Audit

# Phase 2: Warn mode (alert users)
spec:
  validationFailureAction: Audit
  # Plus: Configure alerts on violations

# Phase 3: Enforce mode (block violations)
spec:
  validationFailureAction: Enforce
```

### Policy Categories

```yaml
# Recommended policy categories
policies:
  security:
    - disallow-privileged-containers
    - require-non-root
    - restrict-host-namespaces
    - restrict-volume-types
    - require-seccomp
    
  best_practices:
    - require-labels
    - require-probes
    - require-resource-limits
    - disallow-latest-tag
    
  compliance:
    - restrict-image-registries
    - require-image-signatures
    - require-network-policies
    
  operational:
    - add-default-labels
    - add-default-resources
    - generate-network-policies
```

### Testing Policies

```bash
# Kyverno CLI for testing
kyverno apply policy.yaml --resource pod.yaml

# Test with dry-run
kubectl apply -f pod.yaml --dry-run=server

# Policy testing in CI
kyverno test ./policies/
```

```yaml
# Kyverno test manifest
apiVersion: cli.kyverno.io/v1alpha1
kind: Test
metadata:
  name: test-require-labels
policies:
  - require-labels.yaml
resources:
  - pod-with-labels.yaml
  - pod-without-labels.yaml
results:
  - policy: require-labels
    rule: require-team-label
    resource: pod-with-labels
    status: pass
  - policy: require-labels
    rule: require-team-label
    resource: pod-without-labels
    status: fail
```

---

## Summary

### Key Takeaways

1. **Pod Security Admission** provides built-in, namespace-level security
2. **Kyverno** offers Kubernetes-native policy management with YAML
3. **CIS Benchmarks** provide industry-standard security guidelines
4. **Gradual enforcement** reduces disruption during policy rollout
5. **Policy reports** enable visibility into compliance status

### Tool Comparison

| Feature | PSA | Kyverno | OPA/Gatekeeper |
|---------|-----|---------|----------------|
| Language | Labels | YAML | Rego |
| Learning Curve | Low | Low | High |
| Mutation | No | Yes | Yes |
| Generation | No | Yes | No |
| Image Verification | No | Yes | Yes |
| Built-in | Yes | No | No |

### Next Steps

1. Complete the hands-on labs
2. Implement policies in your test cluster
3. Run CIS benchmark assessment
4. Design network policies for zero-trust
