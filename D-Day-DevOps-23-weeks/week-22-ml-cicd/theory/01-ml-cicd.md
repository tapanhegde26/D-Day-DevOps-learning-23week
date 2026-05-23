# ML CI/CD: Champion/Challenger and Canary Deployments

## Introduction

ML CI/CD extends traditional CI/CD practices to handle the unique challenges of machine learning systems: data dependencies, model versioning, and the need for continuous validation in production.

## ML CI/CD Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ML CI/CD Pipeline                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Triggers                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐                    │
│  │   Code   │  │   Data   │  │ Schedule │  │  Manual  │                    │
│  │  Change  │  │  Change  │  │  (Cron)  │  │ Trigger  │                    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘                    │
│       │             │             │             │                           │
│       └─────────────┴─────────────┴─────────────┘                           │
│                           │                                                  │
│                           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    Continuous Integration                             │   │
│  │                                                                       │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │  │  Lint   │─▶│  Unit   │─▶│  Data   │─▶│  Train  │─▶│ Validate│   │   │
│  │  │  Code   │  │  Tests  │  │ Validate│  │  Model  │  │  Model  │   │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │   │
│  │                                                                       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                           │                                                  │
│                           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    Continuous Deployment                              │   │
│  │                                                                       │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │   │
│  │  │Register │─▶│  Stage  │─▶│ Canary  │─▶│ Promote │─▶│  Full   │   │   │
│  │  │  Model  │  │  Deploy │  │  Test   │  │Champion │  │ Rollout │   │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │   │
│  │                                                                       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## GitHub Actions ML Pipeline

### Complete CI/CD Workflow

```yaml
# .github/workflows/ml-pipeline.yaml
name: ML CI/CD Pipeline

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'data/**'
      - 'models/**'
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * *'  # Daily retraining
  workflow_dispatch:
    inputs:
      force_retrain:
        description: 'Force model retraining'
        required: false
        default: 'false'

env:
  MLFLOW_TRACKING_URI: ${{ secrets.MLFLOW_TRACKING_URI }}
  MODEL_NAME: churn-model
  AWS_REGION: us-west-2

jobs:
  # Stage 1: Code Quality
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pylint black
    
    - name: Lint code
      run: |
        black --check src/
        pylint src/ --fail-under=8.0
    
    - name: Run unit tests
      run: pytest tests/unit/ -v --cov=src/

  # Stage 2: Data Validation
  validate-data:
    runs-on: ubuntu-latest
    needs: lint-and-test
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: pip install -r requirements.txt
    
    - name: Validate data schema
      run: python src/validate_data.py --config config/data_schema.yaml
    
    - name: Check data quality
      run: python src/data_quality.py --threshold 0.95

  # Stage 3: Train Model
  train-model:
    runs-on: ubuntu-latest
    needs: validate-data
    outputs:
      model_version: ${{ steps.train.outputs.model_version }}
      run_id: ${{ steps.train.outputs.run_id }}
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: pip install -r requirements.txt
    
    - name: Train model
      id: train
      run: |
        python src/train.py \
          --experiment-name ${{ env.MODEL_NAME }} \
          --output-format github
    
    - name: Upload model artifact
      uses: actions/upload-artifact@v4
      with:
        name: model-artifact
        path: models/

  # Stage 4: Validate Model
  validate-model:
    runs-on: ubuntu-latest
    needs: train-model
    steps:
    - uses: actions/checkout@v4
    
    - name: Download model artifact
      uses: actions/download-artifact@v4
      with:
        name: model-artifact
        path: models/
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: pip install -r requirements.txt
    
    - name: Validate model performance
      run: |
        python src/validate_model.py \
          --model-path models/model.pkl \
          --min-accuracy 0.80 \
          --min-f1 0.75
    
    - name: Check for bias
      run: python src/bias_check.py --model-path models/model.pkl
    
    - name: Security scan
      run: python src/security_scan.py --model-path models/model.pkl

  # Stage 5: Register Model
  register-model:
    runs-on: ubuntu-latest
    needs: validate-model
    if: github.ref == 'refs/heads/main'
    outputs:
      model_version: ${{ steps.register.outputs.version }}
    steps:
    - uses: actions/checkout@v4
    
    - name: Download model artifact
      uses: actions/download-artifact@v4
      with:
        name: model-artifact
        path: models/
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: pip install mlflow boto3
    
    - name: Register model
      id: register
      run: |
        python src/register_model.py \
          --model-path models/model.pkl \
          --model-name ${{ env.MODEL_NAME }} \
          --stage Staging

  # Stage 6: Deploy Canary
  deploy-canary:
    runs-on: ubuntu-latest
    needs: register-model
    environment: staging
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure kubectl
      uses: azure/k8s-set-context@v3
      with:
        kubeconfig: ${{ secrets.KUBECONFIG }}
    
    - name: Deploy canary
      run: |
        kubectl apply -f k8s/canary-deployment.yaml
        kubectl set image deployment/model-serving-canary \
          model-server=ml-platform/model-server:${{ needs.register-model.outputs.model_version }}
    
    - name: Wait for rollout
      run: kubectl rollout status deployment/model-serving-canary -n ml-serving --timeout=300s

  # Stage 7: Canary Analysis
  analyze-canary:
    runs-on: ubuntu-latest
    needs: deploy-canary
    steps:
    - uses: actions/checkout@v4
    
    - name: Wait for metrics
      run: sleep 300  # 5 minutes of traffic
    
    - name: Analyze canary metrics
      id: analyze
      run: |
        python src/analyze_canary.py \
          --canary-deployment model-serving-canary \
          --baseline-deployment model-serving \
          --prometheus-url ${{ secrets.PROMETHEUS_URL }}
    
    - name: Check analysis result
      run: |
        if [ "${{ steps.analyze.outputs.result }}" != "success" ]; then
          echo "Canary analysis failed, rolling back"
          kubectl rollout undo deployment/model-serving-canary -n ml-serving
          exit 1
        fi

  # Stage 8: Promote to Production
  promote-production:
    runs-on: ubuntu-latest
    needs: analyze-canary
    environment: production
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure kubectl
      uses: azure/k8s-set-context@v3
      with:
        kubeconfig: ${{ secrets.KUBECONFIG }}
    
    - name: Promote model in registry
      run: |
        python src/promote_model.py \
          --model-name ${{ env.MODEL_NAME }} \
          --from-stage Staging \
          --to-stage Production
    
    - name: Update production deployment
      run: |
        kubectl set image deployment/model-serving \
          model-server=ml-platform/model-server:${{ needs.register-model.outputs.model_version }} \
          -n ml-serving
    
    - name: Wait for rollout
      run: kubectl rollout status deployment/model-serving -n ml-serving --timeout=300s
    
    - name: Remove canary
      run: kubectl scale deployment/model-serving-canary --replicas=0 -n ml-serving
```

## Champion/Challenger Pattern

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  Champion/Challenger Pattern                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                      ┌──────────────┐                           │
│                      │   Traffic    │                           │
│                      │   Router     │                           │
│                      └──────┬───────┘                           │
│                             │                                    │
│              ┌──────────────┼──────────────┐                    │
│              │              │              │                    │
│              ▼              ▼              ▼                    │
│       ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│       │ Champion │   │Challenger│   │Challenger│              │
│       │  (90%)   │   │ A (5%)   │   │ B (5%)   │              │
│       │  v1.0    │   │  v1.1    │   │  v1.2    │              │
│       └──────────┘   └──────────┘   └──────────┘              │
│              │              │              │                    │
│              └──────────────┼──────────────┘                    │
│                             ▼                                    │
│                      ┌──────────────┐                           │
│                      │   Metrics    │                           │
│                      │  Collector   │                           │
│                      └──────────────┘                           │
│                             │                                    │
│                             ▼                                    │
│                      ┌──────────────┐                           │
│                      │   Analysis   │                           │
│                      │   Engine     │                           │
│                      └──────────────┘                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Istio Configuration

```yaml
# champion-challenger.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  hosts:
  - model-serving
  http:
  - match:
    - headers:
        x-model-version:
          exact: "challenger-a"
    route:
    - destination:
        host: model-serving
        subset: challenger-a
  - match:
    - headers:
        x-model-version:
          exact: "challenger-b"
    route:
    - destination:
        host: model-serving
        subset: challenger-b
  - route:
    - destination:
        host: model-serving
        subset: champion
      weight: 90
    - destination:
        host: model-serving
        subset: challenger-a
      weight: 5
    - destination:
        host: model-serving
        subset: challenger-b
      weight: 5
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  host: model-serving
  subsets:
  - name: champion
    labels:
      version: v1.0
  - name: challenger-a
    labels:
      version: v1.1
  - name: challenger-b
    labels:
      version: v1.2
```

### Champion/Challenger Analysis

```python
# analyze_champion_challenger.py
import pandas as pd
from prometheus_api_client import PrometheusConnect
from scipy import stats
import numpy as np

class ChampionChallengerAnalyzer:
    def __init__(self, prometheus_url):
        self.prom = PrometheusConnect(url=prometheus_url)
    
    def get_metrics(self, version, metric_name, duration="1h"):
        """Get metrics for a specific model version"""
        query = f'{metric_name}{{version="{version}"}}'
        result = self.prom.custom_query_range(
            query=query,
            start_time=pd.Timestamp.now() - pd.Timedelta(duration),
            end_time=pd.Timestamp.now(),
            step="1m"
        )
        
        if result:
            values = [float(v[1]) for v in result[0]['values']]
            return values
        return []
    
    def compare_versions(self, champion_version, challenger_version):
        """Compare champion and challenger performance"""
        metrics = ['prediction_latency_seconds', 'prediction_accuracy', 'error_rate']
        results = {}
        
        for metric in metrics:
            champion_data = self.get_metrics(champion_version, metric)
            challenger_data = self.get_metrics(challenger_version, metric)
            
            if champion_data and challenger_data:
                # Statistical test
                t_stat, p_value = stats.ttest_ind(champion_data, challenger_data)
                
                results[metric] = {
                    'champion_mean': np.mean(champion_data),
                    'challenger_mean': np.mean(challenger_data),
                    'p_value': p_value,
                    'significant': p_value < 0.05,
                    'challenger_better': np.mean(challenger_data) < np.mean(champion_data)
                    if metric in ['prediction_latency_seconds', 'error_rate']
                    else np.mean(challenger_data) > np.mean(champion_data)
                }
        
        return results
    
    def should_promote(self, results, min_improvement=0.05):
        """Determine if challenger should be promoted"""
        # All metrics must be significantly better or not worse
        for metric, data in results.items():
            if data['significant'] and not data['challenger_better']:
                return False, f"Challenger worse on {metric}"
        
        # At least one metric must be significantly better
        improvements = [
            m for m, d in results.items()
            if d['significant'] and d['challenger_better']
        ]
        
        if not improvements:
            return False, "No significant improvements"
        
        return True, f"Improvements in: {', '.join(improvements)}"

# Usage
analyzer = ChampionChallengerAnalyzer("http://prometheus:9090")
results = analyzer.compare_versions("v1.0", "v1.1")
should_promote, reason = analyzer.should_promote(results)
print(f"Promote: {should_promote}, Reason: {reason}")
```

## Canary Deployment with Argo Rollouts

### Argo Rollouts Configuration

```yaml
# argo-rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  replicas: 5
  selector:
    matchLabels:
      app: model-serving
  template:
    metadata:
      labels:
        app: model-serving
    spec:
      containers:
      - name: model-server
        image: ml-platform/model-server:v1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
  strategy:
    canary:
      canaryService: model-serving-canary
      stableService: model-serving-stable
      trafficRouting:
        istio:
          virtualService:
            name: model-serving
            routes:
            - primary
      steps:
      # Step 1: 5% traffic to canary
      - setWeight: 5
      - pause: {duration: 5m}
      
      # Step 2: Analyze metrics
      - analysis:
          templates:
          - templateName: model-success-rate
          args:
          - name: service-name
            value: model-serving-canary
      
      # Step 3: 25% traffic
      - setWeight: 25
      - pause: {duration: 10m}
      
      # Step 4: Another analysis
      - analysis:
          templates:
          - templateName: model-latency
      
      # Step 5: 50% traffic
      - setWeight: 50
      - pause: {duration: 10m}
      
      # Step 6: Final analysis before full rollout
      - analysis:
          templates:
          - templateName: model-comprehensive
      
      # Step 7: Full rollout
      - setWeight: 100
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: model-success-rate
  namespace: ml-serving
spec:
  args:
  - name: service-name
  metrics:
  - name: success-rate
    interval: 1m
    count: 5
    successCondition: result[0] >= 0.95
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          sum(rate(model_predictions_total{service="{{args.service-name}}",status="success"}[5m])) /
          sum(rate(model_predictions_total{service="{{args.service-name}}"}[5m]))
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: model-latency
  namespace: ml-serving
spec:
  metrics:
  - name: latency-p99
    interval: 1m
    count: 5
    successCondition: result[0] <= 0.5
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          histogram_quantile(0.99, sum(rate(model_prediction_latency_bucket[5m])) by (le))
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: model-comprehensive
  namespace: ml-serving
spec:
  metrics:
  - name: success-rate
    interval: 2m
    count: 5
    successCondition: result[0] >= 0.95
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          sum(rate(model_predictions_total{status="success"}[10m])) /
          sum(rate(model_predictions_total[10m]))
  - name: latency-p95
    interval: 2m
    count: 5
    successCondition: result[0] <= 0.3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          histogram_quantile(0.95, sum(rate(model_prediction_latency_bucket[10m])) by (le))
  - name: error-rate
    interval: 2m
    count: 5
    successCondition: result[0] <= 0.01
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          sum(rate(model_predictions_total{status="error"}[10m])) /
          sum(rate(model_predictions_total[10m]))
```

## ML Governance

### Model Approval Workflow

```yaml
# model-approval.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: model-governance-config
  namespace: ml-platform
data:
  approval-rules.yaml: |
    rules:
      - name: performance-threshold
        description: Model must meet minimum performance
        conditions:
          - metric: accuracy
            operator: gte
            value: 0.85
          - metric: f1_score
            operator: gte
            value: 0.80
      
      - name: bias-check
        description: Model must pass bias checks
        conditions:
          - metric: demographic_parity
            operator: lte
            value: 0.1
          - metric: equalized_odds
            operator: lte
            value: 0.1
      
      - name: security-scan
        description: Model must pass security scan
        conditions:
          - check: no_pii_in_features
            value: true
          - check: no_adversarial_vulnerabilities
            value: true
    
    approvers:
      staging:
        - ml-engineers
      production:
        - ml-engineers
        - data-science-leads
        - security-team
```

### Governance Enforcement

```python
# governance.py
import yaml
from dataclasses import dataclass
from typing import List, Dict, Any

@dataclass
class GovernanceRule:
    name: str
    description: str
    conditions: List[Dict[str, Any]]

class ModelGovernance:
    def __init__(self, config_path: str):
        with open(config_path) as f:
            self.config = yaml.safe_load(f)
        self.rules = [
            GovernanceRule(**rule) for rule in self.config['rules']
        ]
    
    def evaluate_condition(self, condition: Dict, metrics: Dict) -> bool:
        """Evaluate a single condition"""
        if 'metric' in condition:
            metric_value = metrics.get(condition['metric'])
            if metric_value is None:
                return False
            
            op = condition['operator']
            threshold = condition['value']
            
            if op == 'gte':
                return metric_value >= threshold
            elif op == 'lte':
                return metric_value <= threshold
            elif op == 'eq':
                return metric_value == threshold
        
        elif 'check' in condition:
            return metrics.get(condition['check']) == condition['value']
        
        return False
    
    def evaluate_model(self, metrics: Dict) -> Dict[str, Any]:
        """Evaluate model against all governance rules"""
        results = {
            'passed': True,
            'rules': []
        }
        
        for rule in self.rules:
            rule_passed = all(
                self.evaluate_condition(cond, metrics)
                for cond in rule.conditions
            )
            
            results['rules'].append({
                'name': rule.name,
                'passed': rule_passed,
                'description': rule.description
            })
            
            if not rule_passed:
                results['passed'] = False
        
        return results
    
    def get_required_approvers(self, stage: str) -> List[str]:
        """Get required approvers for a stage"""
        return self.config['approvers'].get(stage, [])

# Usage
governance = ModelGovernance('config/governance.yaml')

metrics = {
    'accuracy': 0.87,
    'f1_score': 0.82,
    'demographic_parity': 0.08,
    'equalized_odds': 0.07,
    'no_pii_in_features': True,
    'no_adversarial_vulnerabilities': True
}

result = governance.evaluate_model(metrics)
print(f"Model approved: {result['passed']}")
for rule in result['rules']:
    status = "✓" if rule['passed'] else "✗"
    print(f"  {status} {rule['name']}: {rule['description']}")
```

## Summary

Key ML CI/CD practices:
1. **Automated testing** for code, data, and models
2. **Champion/challenger** for safe model comparison
3. **Canary deployments** for gradual rollouts
4. **Governance gates** for compliance and quality
5. **Automated rollback** on metric degradation

The combination of these practices ensures reliable, safe model deployments while maintaining velocity.
