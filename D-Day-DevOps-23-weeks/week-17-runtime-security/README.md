# Week 17: Runtime Security and Zero Trust

## Overview

This week focuses on runtime security and zero-trust networking in Kubernetes environments. You'll learn to detect threats at runtime using Falco, enforce policies with Kyverno and Pod Security Admission, and implement network segmentation with Kubernetes Network Policies.

## Learning Objectives

By the end of this week, you will be able to:

- Deploy and configure Falco for runtime threat detection
- Write custom Falco rules for specific security requirements
- Implement Pod Security Admission for cluster-wide security
- Create and enforce policies with Kyverno
- Run CIS benchmark assessments with kube-bench
- Design and implement zero-trust network policies
- Achieve namespace isolation in multi-tenant clusters

## Prerequisites

- Completed Weeks 1-16 (especially Kubernetes and security content)
- Running Kubernetes cluster (minikube, kind, or cloud-based)
- kubectl configured and working
- Helm installed
- Basic understanding of Kubernetes security concepts

## Content Structure

### Theory

| File | Topics Covered | Duration |
|------|----------------|----------|
| [01-runtime-security.md](theory/01-runtime-security.md) | Falco, Runtime Threat Detection, Custom Rules | 2 hours |
| [02-policy-as-code.md](theory/02-policy-as-code.md) | Kyverno, Pod Security Admission, CIS Benchmarks | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-falco-kyverno.md](labs/lab-01-falco-kyverno.md) | Deploy Falco, Create Kyverno Policies, Run kube-bench | 3 hours |
| [lab-02-network-policies.md](labs/lab-02-network-policies.md) | Zero-Trust Network Policies, Namespace Isolation | 2 hours |

## Key Concepts

### Runtime Security Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Kubernetes Runtime Security Stack                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Application Layer                                 │   │
│  │  • Input validation    • Authentication    • Authorization          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Pod Security Layer                                │   │
│  │  • Pod Security Admission    • Kyverno    • OPA Gatekeeper          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Network Layer                                     │   │
│  │  • Network Policies    • Service Mesh    • mTLS                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Runtime Detection Layer                           │   │
│  │  • Falco    • Tetragon    • Sysdig                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Node/OS Layer                                     │   │
│  │  • SELinux/AppArmor    • Seccomp    • CIS Hardening                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Zero Trust Principles

| Principle | Implementation |
|-----------|----------------|
| Never Trust, Always Verify | mTLS, Network Policies |
| Least Privilege | RBAC, Pod Security Standards |
| Assume Breach | Runtime detection, Audit logging |
| Verify Explicitly | Admission controllers, Policy enforcement |
| Micro-segmentation | Network Policies, Service Mesh |

## Tools Covered

| Tool | Purpose | Category |
|------|---------|----------|
| Falco | Runtime threat detection | Detection |
| Kyverno | Kubernetes-native policy engine | Policy |
| Pod Security Admission | Built-in pod security | Policy |
| kube-bench | CIS benchmark assessment | Compliance |
| Cilium/Calico | Network policy enforcement | Network |
| Tetragon | eBPF-based security observability | Detection |

## Study Schedule

| Day | Focus Area | Activities |
|-----|------------|------------|
| Day 1 | Runtime Security | Read theory/01, understand Falco architecture |
| Day 2 | Policy as Code | Read theory/02, explore Kyverno and PSA |
| Day 3 | Hands-on: Falco & Kyverno | Complete lab-01 |
| Day 4 | Network Policies | Complete lab-02 |
| Day 5 | Review & Practice | Review concepts, experiment with custom rules |

## Quick Reference Commands

```bash
# Falco
helm install falco falcosecurity/falco -n falco --create-namespace
kubectl logs -n falco -l app.kubernetes.io/name=falco -f

# Kyverno
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
kubectl get clusterpolicy
kubectl get policyreport -A

# Pod Security Admission
kubectl label namespace my-ns pod-security.kubernetes.io/enforce=restricted

# kube-bench
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl logs job/kube-bench

# Network Policies
kubectl get networkpolicy -A
kubectl describe networkpolicy <name> -n <namespace>
```

## Resources

### Documentation
- [Falco Documentation](https://falco.org/docs/)
- [Kyverno Documentation](https://kyverno.io/docs/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)

### Additional Reading
- [NIST Zero Trust Architecture](https://www.nist.gov/publications/zero-trust-architecture)
- [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/overview/)
- [eBPF for Security](https://ebpf.io/applications/#security)

## Assessment Checklist

- [ ] Can explain runtime security concepts and threat detection
- [ ] Successfully deployed and configured Falco
- [ ] Can write custom Falco rules
- [ ] Understand Pod Security Admission levels
- [ ] Can create and apply Kyverno policies
- [ ] Successfully ran kube-bench and interpreted results
- [ ] Can design zero-trust network policies
- [ ] Implemented namespace isolation with Network Policies
