# Lab 01: Full ML CI/CD Pipeline

## Lab Overview

Build a complete ML CI/CD pipeline that trains a model, evaluates it, deploys via canary, and monitors for drift.

**Duration**: 4 hours

## Prerequisites

- GitHub repository with ML code
- Kubernetes cluster with Argo Rollouts
- MLflow deployed
- Prometheus/Grafana stack

## Part 1: Project Setup

### Step 1.1: Repository Structure

```
ml-project/
├── .github/
│   └── workflows/
│       └── ml-pipeline.yaml
├── src/
│   ├── train.py
│   ├── evaluate.py
│   ├── validate.py
│   └── monitor.py
├── k8s/
│   ├── rollout.yaml
│   └── monitoring.yaml
├── config/
│   ├── training.yaml
│   └── drift.yaml
├── tests/
│   └── test_model.py
├── requirements.txt
└── README.md
```

### Step 1.2: Training Script

```python
# src/train.py
import mlflow
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
import argparse
import json

def train_model(data_path, experiment_name, params):
    mlflow.set_tracking_uri("http://mlflow:5000")
    mlflow.set_experiment(experiment_name)
    
    df = pd.read_csv(data_path)
    X = df.drop('target', axis=1)
    y = df['target']
    
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    
    with mlflow.start_run():
        mlflow.log_params(params)
        
        model = RandomForestClassifier(**params)
        model.fit(X_train, y_train)
        
        accuracy = model.score(X_test, y_test)
        mlflow.log_metric("accuracy", accuracy)
        
        mlflow.sklearn.log_model(model, "model")
        
        run_id = mlflow.active_run().info.run_id
        
    return run_id, accuracy

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--data-path", required=True)
    parser.add_argument("--experiment", required=True)
    parser.add_argument("--n-estimators", type=int, default=100)
    parser.add_argument("--max-depth", type=int, default=10)
    args = parser.parse_args()
    
    params = {"n_estimators": args.n_estimators, "max_depth": args.max_depth}
    run_id, accuracy = train_model(args.data_path, args.experiment, params)
    
    # Output for GitHub Actions
    print(f"::set-output name=run_id::{run_id}")
    print(f"::set-output name=accuracy::{accuracy}")
```

### Step 1.3: Evaluation Script

```python
# src/evaluate.py
import mlflow
import pandas as pd
from sklearn.metrics import accuracy_score, f1_score, precision_score, recall_score
import argparse
import json

def evaluate_model(run_id, test_data_path, thresholds):
    mlflow.set_tracking_uri("http://mlflow:5000")
    
    model = mlflow.sklearn.load_model(f"runs:/{run_id}/model")
    
    df = pd.read_csv(test_data_path)
    X = df.drop('target', axis=1)
    y = df['target']
    
    predictions = model.predict(X)
    
    metrics = {
        "accuracy": accuracy_score(y, predictions),
        "f1": f1_score(y, predictions),
        "precision": precision_score(y, predictions),
        "recall": recall_score(y, predictions)
    }
    
    # Check thresholds
    passed = all(
        metrics[m] >= thresholds.get(m, 0)
        for m in metrics
    )
    
    return metrics, passed

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--run-id", required=True)
    parser.add_argument("--test-data", required=True)
    parser.add_argument("--min-accuracy", type=float, default=0.8)
    parser.add_argument("--min-f1", type=float, default=0.75)
    args = parser.parse_args()
    
    thresholds = {"accuracy": args.min_accuracy, "f1": args.min_f1}
    metrics, passed = evaluate_model(args.run_id, args.test_data, thresholds)
    
    print(f"Metrics: {json.dumps(metrics, indent=2)}")
    print(f"::set-output name=passed::{str(passed).lower()}")
    
    if not passed:
        exit(1)
```

### Step 1.4: Drift Monitoring Script

```python
# src/monitor.py
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset
import pandas as pd
import argparse
import json

def check_drift(reference_path, current_path, threshold=0.3):
    reference = pd.read_csv(reference_path)
    current = pd.read_csv(current_path)
    
    report = Report(metrics=[DataDriftPreset()])
    report.run(reference_data=reference, current_data=current)
    
    results = report.as_dict()
    drift_share = results['metrics'][0]['result']['drift_share']
    
    drift_detected = drift_share > threshold
    
    return {
        "drift_share": drift_share,
        "drift_detected": drift_detected,
        "threshold": threshold
    }

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--reference", required=True)
    parser.add_argument("--current", required=True)
    parser.add_argument("--threshold", type=float, default=0.3)
    args = parser.parse_args()
    
    result = check_drift(args.reference, args.current, args.threshold)
    print(json.dumps(result, indent=2))
    
    if result["drift_detected"]:
        print("::set-output name=drift::true")
    else:
        print("::set-output name=drift::false")
```

## Part 2: GitHub Actions Pipeline

```yaml
# .github/workflows/ml-pipeline.yaml
name: ML CI/CD Pipeline

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  MLFLOW_TRACKING_URI: ${{ secrets.MLFLOW_URI }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    - run: pip install -r requirements.txt
    - run: pytest tests/ -v

  train:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      run_id: ${{ steps.train.outputs.run_id }}
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    - run: pip install -r requirements.txt
    - name: Train model
      id: train
      run: |
        python src/train.py \
          --data-path data/training.csv \
          --experiment churn-model \
          --n-estimators 100 \
          --max-depth 10

  evaluate:
    needs: train
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    - run: pip install -r requirements.txt
    - name: Evaluate model
      run: |
        python src/evaluate.py \
          --run-id ${{ needs.train.outputs.run_id }} \
          --test-data data/test.csv \
          --min-accuracy 0.80 \
          --min-f1 0.75

  register:
    needs: [train, evaluate]
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.register.outputs.version }}
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    - run: pip install mlflow
    - name: Register model
      id: register
      run: |
        python -c "
        import mlflow
        mlflow.set_tracking_uri('${{ env.MLFLOW_TRACKING_URI }}')
        result = mlflow.register_model(
            'runs:/${{ needs.train.outputs.run_id }}/model',
            'churn-model'
        )
        print(f'::set-output name=version::{result.version}')
        "

  deploy-canary:
    needs: register
    runs-on: ubuntu-latest
    environment: staging
    steps:
    - uses: actions/checkout@v4
    - uses: azure/k8s-set-context@v3
      with:
        kubeconfig: ${{ secrets.KUBECONFIG }}
    - name: Deploy canary
      run: |
        kubectl argo rollouts set image model-serving \
          model-server=ml-platform/model-server:v${{ needs.register.outputs.version }} \
          -n ml-serving
    - name: Wait for canary
      run: |
        kubectl argo rollouts status model-serving -n ml-serving --timeout 10m

  promote:
    needs: deploy-canary
    runs-on: ubuntu-latest
    environment: production
    steps:
    - uses: azure/k8s-set-context@v3
      with:
        kubeconfig: ${{ secrets.KUBECONFIG }}
    - name: Promote to production
      run: |
        kubectl argo rollouts promote model-serving -n ml-serving
```

## Part 3: Argo Rollouts Configuration

```yaml
# k8s/rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  replicas: 3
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
        image: ml-platform/model-server:v1
        ports:
        - containerPort: 8080
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: {duration: 5m}
      - analysis:
          templates:
          - templateName: success-rate
      - setWeight: 50
      - pause: {duration: 5m}
      - analysis:
          templates:
          - templateName: success-rate
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: ml-serving
spec:
  metrics:
  - name: success-rate
    interval: 1m
    successCondition: result[0] >= 0.95
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(predictions_total{status="success"}[5m])) /
          sum(rate(predictions_total[5m]))
```

## Part 4: Drift Monitoring Deployment

```yaml
# k8s/monitoring.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: drift-monitor
  namespace: ml-serving
spec:
  schedule: "0 * * * *"  # Hourly
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: monitor
            image: ml-platform/drift-monitor:v1
            command: ["python", "src/monitor.py"]
            args:
            - "--reference=s3://data/reference.csv"
            - "--current=s3://data/production_last_hour.csv"
            - "--threshold=0.3"
            env:
            - name: SLACK_WEBHOOK
              valueFrom:
                secretKeyRef:
                  name: monitoring-secrets
                  key: slack-webhook
          restartPolicy: OnFailure
```

## Part 5: Testing the Pipeline

### Step 5.1: Trigger Pipeline

```bash
# Push code change to trigger pipeline
git add .
git commit -m "Update model parameters"
git push origin main
```

### Step 5.2: Monitor Progress

```bash
# Watch GitHub Actions
gh run watch

# Watch Argo Rollouts
kubectl argo rollouts get rollout model-serving -n ml-serving -w
```

### Step 5.3: Verify Deployment

```bash
# Check canary status
kubectl argo rollouts status model-serving -n ml-serving

# Test endpoint
curl -X POST http://model-serving/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [12, 50.0, 600.0, 1, 2]}'
```

## Lab Checklist

- [ ] Repository structure created
- [ ] Training script working
- [ ] Evaluation gates configured
- [ ] GitHub Actions pipeline running
- [ ] Argo Rollouts canary working
- [ ] Drift monitoring scheduled
- [ ] End-to-end pipeline tested

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Pipeline fails at train | Check MLflow connectivity |
| Evaluation fails | Verify thresholds are realistic |
| Canary stuck | Check analysis template queries |
| Drift alerts false positive | Adjust threshold |

## Summary

You have built a complete ML CI/CD pipeline that:
1. Tests code on every push
2. Trains and evaluates models
3. Registers models in MLflow
4. Deploys via canary with automated analysis
5. Monitors for drift continuously

This pipeline ensures safe, automated model deployments with proper governance.
