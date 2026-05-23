# Drift Detection with Evidently AI

## Introduction

Model performance degrades over time due to changes in data distributions (data drift) and relationships between features and targets (concept drift). This guide covers drift detection strategies and implementation with Evidently AI.

## Types of Drift

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Types of ML Drift                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DATA DRIFT (Covariate Shift)                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Training Data          Production Data                              │   │
│  │  ┌───────────┐          ┌───────────┐                               │   │
│  │  │    ▓▓▓    │          │  ▓▓▓▓▓▓   │  Feature distributions       │   │
│  │  │   ▓▓▓▓▓   │    →     │ ▓▓▓▓▓▓▓▓  │  have changed                │   │
│  │  │  ▓▓▓▓▓▓▓  │          │▓▓▓▓▓▓▓▓▓▓ │                               │   │
│  │  └───────────┘          └───────────┘                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  CONCEPT DRIFT                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Training: Y = f(X)     Production: Y = g(X)                        │   │
│  │                                                                      │   │
│  │  Same features, but the relationship between                        │   │
│  │  features and target has changed                                    │   │
│  │                                                                      │   │
│  │  Example: Customer behavior changed due to                          │   │
│  │  economic conditions, but features look similar                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  LABEL DRIFT (Prior Probability Shift)                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Training: 20% churn    Production: 35% churn                       │   │
│  │                                                                      │   │
│  │  Target distribution has shifted                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  PREDICTION DRIFT                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Model predictions distribution has changed                         │   │
│  │  (may indicate data or concept drift)                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Evidently AI Overview

Evidently is an open-source ML monitoring tool that provides:
- Data drift detection
- Model performance monitoring
- Data quality checks
- Interactive reports and dashboards

### Installation

```bash
pip install evidently
```

## Data Drift Detection

### Basic Drift Report

```python
# drift_detection.py
import pandas as pd
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset, DataQualityPreset
from evidently.metrics import *

def generate_drift_report(reference_data: pd.DataFrame, 
                          current_data: pd.DataFrame,
                          output_path: str = "drift_report.html"):
    """Generate comprehensive drift report"""
    
    report = Report(metrics=[
        DataDriftPreset(),
        DataQualityPreset(),
    ])
    
    report.run(
        reference_data=reference_data,
        current_data=current_data
    )
    
    report.save_html(output_path)
    
    # Get drift results as dict
    results = report.as_dict()
    
    return results

# Example usage
reference = pd.read_csv("data/training_data.csv")
current = pd.read_csv("data/production_data.csv")

results = generate_drift_report(reference, current)
print(f"Dataset drift detected: {results['metrics'][0]['result']['dataset_drift']}")
```

### Column-Level Drift Analysis

```python
# column_drift.py
from evidently.report import Report
from evidently.metrics import (
    ColumnDriftMetric,
    ColumnSummaryMetric,
    ColumnDistributionMetric
)

def analyze_column_drift(reference_data: pd.DataFrame,
                         current_data: pd.DataFrame,
                         columns: list):
    """Analyze drift for specific columns"""
    
    metrics = []
    for col in columns:
        metrics.extend([
            ColumnDriftMetric(column_name=col),
            ColumnSummaryMetric(column_name=col),
            ColumnDistributionMetric(column_name=col)
        ])
    
    report = Report(metrics=metrics)
    report.run(reference_data=reference_data, current_data=current_data)
    
    results = report.as_dict()
    
    drift_summary = {}
    for metric in results['metrics']:
        if 'column_name' in metric['result']:
            col = metric['result']['column_name']
            if col not in drift_summary:
                drift_summary[col] = {}
            
            if 'drift_detected' in metric['result']:
                drift_summary[col]['drift_detected'] = metric['result']['drift_detected']
                drift_summary[col]['drift_score'] = metric['result'].get('drift_score', 0)
    
    return drift_summary

# Usage
columns = ['tenure', 'monthly_charges', 'total_charges', 'contract_type']
drift = analyze_column_drift(reference, current, columns)

for col, info in drift.items():
    status = "⚠️ DRIFT" if info.get('drift_detected') else "✓ OK"
    print(f"{col}: {status} (score: {info.get('drift_score', 0):.4f})")
```

### Statistical Tests for Drift

```python
# statistical_drift.py
from evidently.calculations.stattests import StatTest
from evidently.report import Report
from evidently.metrics import ColumnDriftMetric

# Available statistical tests
STAT_TESTS = {
    'ks': 'Kolmogorov-Smirnov test (numerical)',
    'wasserstein': 'Wasserstein distance (numerical)',
    'psi': 'Population Stability Index (numerical/categorical)',
    'jensenshannon': 'Jensen-Shannon divergence (categorical)',
    'chi2': 'Chi-squared test (categorical)',
    'z': 'Z-test for proportions (categorical)',
}

def drift_with_custom_tests(reference: pd.DataFrame,
                            current: pd.DataFrame,
                            numerical_cols: list,
                            categorical_cols: list):
    """Apply different statistical tests based on column type"""
    
    metrics = []
    
    # Numerical columns with Wasserstein distance
    for col in numerical_cols:
        metrics.append(
            ColumnDriftMetric(
                column_name=col,
                stattest='wasserstein',
                stattest_threshold=0.1
            )
        )
    
    # Categorical columns with PSI
    for col in categorical_cols:
        metrics.append(
            ColumnDriftMetric(
                column_name=col,
                stattest='psi',
                stattest_threshold=0.2
            )
        )
    
    report = Report(metrics=metrics)
    report.run(reference_data=reference, current_data=current)
    
    return report.as_dict()
```

## Model Performance Monitoring

### Performance Report

```python
# model_monitoring.py
from evidently.report import Report
from evidently.metric_preset import ClassificationPreset, RegressionPreset
from evidently.metrics import (
    ClassificationQualityMetric,
    ClassificationClassBalance,
    ClassificationConfusionMatrix
)

def monitor_classification_model(reference_data: pd.DataFrame,
                                  current_data: pd.DataFrame,
                                  target_column: str,
                                  prediction_column: str):
    """Monitor classification model performance"""
    
    report = Report(metrics=[
        ClassificationPreset(),
        ClassificationQualityMetric(),
        ClassificationClassBalance(),
        ClassificationConfusionMatrix()
    ])
    
    report.run(
        reference_data=reference_data,
        current_data=current_data,
        column_mapping={
            'target': target_column,
            'prediction': prediction_column
        }
    )
    
    return report

# Usage
reference['prediction'] = model.predict(reference.drop('target', axis=1))
current['prediction'] = model.predict(current.drop('target', axis=1))

report = monitor_classification_model(
    reference, current,
    target_column='churn',
    prediction_column='prediction'
)
report.save_html("model_performance.html")
```

## Evidently Monitoring Service

### Continuous Monitoring Setup

```python
# monitoring_service.py
from evidently.ui.workspace import Workspace
from evidently.ui.dashboards import DashboardConfig, PanelConfig, ReportConfig
from evidently.metrics import *
from evidently.report import Report
import pandas as pd
from datetime import datetime
import schedule
import time

class MLMonitoringService:
    def __init__(self, workspace_path: str, project_name: str):
        self.workspace = Workspace.create(workspace_path)
        self.project = self.workspace.create_project(project_name)
        self.reference_data = None
    
    def set_reference_data(self, data: pd.DataFrame):
        """Set reference data for drift comparison"""
        self.reference_data = data
    
    def create_monitoring_report(self, current_data: pd.DataFrame,
                                  predictions: pd.Series = None,
                                  actuals: pd.Series = None):
        """Create monitoring report for current batch"""
        
        metrics = [
            DatasetDriftMetric(),
            DatasetMissingValuesMetric(),
        ]
        
        # Add column-level drift for all features
        for col in self.reference_data.columns:
            if col not in ['target', 'prediction']:
                metrics.append(ColumnDriftMetric(column_name=col))
        
        # Add prediction drift if available
        if predictions is not None:
            current_data['prediction'] = predictions
            metrics.append(ColumnDriftMetric(column_name='prediction'))
        
        report = Report(metrics=metrics, timestamp=datetime.now())
        report.run(
            reference_data=self.reference_data,
            current_data=current_data
        )
        
        # Save to workspace
        self.workspace.add_report(self.project.id, report)
        
        return report
    
    def check_drift_alerts(self, report) -> list:
        """Check for drift alerts"""
        alerts = []
        results = report.as_dict()
        
        for metric in results['metrics']:
            result = metric['result']
            
            if 'drift_detected' in result and result['drift_detected']:
                alerts.append({
                    'type': 'drift',
                    'column': result.get('column_name', 'dataset'),
                    'score': result.get('drift_score', 0),
                    'timestamp': datetime.now().isoformat()
                })
        
        return alerts
    
    def run_monitoring_job(self, data_source_fn):
        """Run a single monitoring job"""
        current_data = data_source_fn()
        report = self.create_monitoring_report(current_data)
        alerts = self.check_drift_alerts(report)
        
        if alerts:
            self.send_alerts(alerts)
        
        return report, alerts
    
    def send_alerts(self, alerts: list):
        """Send alerts (implement your notification logic)"""
        for alert in alerts:
            print(f"ALERT: {alert['type']} detected in {alert['column']}")
            # Add Slack, PagerDuty, email notifications here

# Usage
monitor = MLMonitoringService("./monitoring", "churn-model")
monitor.set_reference_data(reference_data)

# Schedule hourly monitoring
def get_current_data():
    # Fetch latest production data
    return pd.read_sql("SELECT * FROM predictions WHERE timestamp > NOW() - INTERVAL 1 HOUR", conn)

schedule.every().hour.do(lambda: monitor.run_monitoring_job(get_current_data))

while True:
    schedule.run_pending()
    time.sleep(60)
```

### Kubernetes Deployment for Monitoring

```yaml
# evidently-monitoring.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ml-monitoring
  namespace: ml-platform
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ml-monitoring
  template:
    metadata:
      labels:
        app: ml-monitoring
    spec:
      containers:
      - name: monitoring
        image: ml-platform/monitoring:v1.0
        ports:
        - containerPort: 8000
        env:
        - name: REFERENCE_DATA_PATH
          value: "s3://ml-data/reference/training_data.parquet"
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc:9090"
        - name: SLACK_WEBHOOK
          valueFrom:
            secretKeyRef:
              name: monitoring-secrets
              key: slack-webhook
        volumeMounts:
        - name: workspace
          mountPath: /workspace
      volumes:
      - name: workspace
        persistentVolumeClaim:
          claimName: monitoring-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: ml-monitoring
  namespace: ml-platform
spec:
  selector:
    app: ml-monitoring
  ports:
  - port: 8000
    targetPort: 8000
```

## Automated Retraining Triggers

### Retraining Decision Logic

```python
# retraining_trigger.py
from dataclasses import dataclass
from typing import Optional
from datetime import datetime, timedelta
import json

@dataclass
class RetrainingConfig:
    drift_threshold: float = 0.3
    performance_threshold: float = 0.05
    min_samples: int = 1000
    max_days_since_training: int = 30
    cooldown_hours: int = 24

class RetrainingTrigger:
    def __init__(self, config: RetrainingConfig):
        self.config = config
        self.last_retrain_time: Optional[datetime] = None
    
    def should_retrain(self, 
                       drift_score: float,
                       performance_drop: float,
                       sample_count: int,
                       days_since_training: int) -> tuple[bool, str]:
        """Determine if retraining should be triggered"""
        
        # Check cooldown
        if self.last_retrain_time:
            hours_since_retrain = (datetime.now() - self.last_retrain_time).total_seconds() / 3600
            if hours_since_retrain < self.config.cooldown_hours:
                return False, f"In cooldown period ({hours_since_retrain:.1f}h < {self.config.cooldown_hours}h)"
        
        # Check minimum samples
        if sample_count < self.config.min_samples:
            return False, f"Insufficient samples ({sample_count} < {self.config.min_samples})"
        
        reasons = []
        
        # Check drift threshold
        if drift_score > self.config.drift_threshold:
            reasons.append(f"High drift score ({drift_score:.3f} > {self.config.drift_threshold})")
        
        # Check performance drop
        if performance_drop > self.config.performance_threshold:
            reasons.append(f"Performance degradation ({performance_drop:.3f} > {self.config.performance_threshold})")
        
        # Check time since last training
        if days_since_training > self.config.max_days_since_training:
            reasons.append(f"Scheduled retrain ({days_since_training} > {self.config.max_days_since_training} days)")
        
        if reasons:
            return True, "; ".join(reasons)
        
        return False, "No retraining needed"
    
    def trigger_retrain(self, reason: str):
        """Trigger retraining pipeline"""
        self.last_retrain_time = datetime.now()
        
        # Trigger Kubeflow pipeline or GitHub Action
        payload = {
            "reason": reason,
            "timestamp": self.last_retrain_time.isoformat(),
            "triggered_by": "drift_detection"
        }
        
        # Example: Trigger GitHub Action
        import requests
        requests.post(
            "https://api.github.com/repos/org/ml-project/dispatches",
            headers={"Authorization": f"token {GITHUB_TOKEN}"},
            json={
                "event_type": "retrain",
                "client_payload": payload
            }
        )
        
        return payload

# Integration with monitoring
def monitoring_callback(drift_report, performance_metrics):
    config = RetrainingConfig(
        drift_threshold=0.3,
        performance_threshold=0.05,
        min_samples=1000,
        max_days_since_training=30
    )
    
    trigger = RetrainingTrigger(config)
    
    drift_score = drift_report['metrics'][0]['result'].get('drift_share', 0)
    performance_drop = performance_metrics.get('accuracy_drop', 0)
    sample_count = len(current_data)
    days_since_training = (datetime.now() - last_training_date).days
    
    should_retrain, reason = trigger.should_retrain(
        drift_score, performance_drop, sample_count, days_since_training
    )
    
    if should_retrain:
        trigger.trigger_retrain(reason)
        print(f"Retraining triggered: {reason}")
```

### Prometheus Metrics for Drift

```python
# drift_metrics.py
from prometheus_client import Gauge, Counter, start_http_server

# Define metrics
DRIFT_SCORE = Gauge(
    'ml_drift_score',
    'Current drift score',
    ['model', 'feature']
)

DRIFT_DETECTED = Counter(
    'ml_drift_detected_total',
    'Total drift detections',
    ['model', 'feature']
)

RETRAIN_TRIGGERED = Counter(
    'ml_retrain_triggered_total',
    'Total retraining triggers',
    ['model', 'reason']
)

def update_drift_metrics(model_name: str, drift_results: dict):
    """Update Prometheus metrics from drift results"""
    
    for feature, info in drift_results.items():
        DRIFT_SCORE.labels(model=model_name, feature=feature).set(
            info.get('drift_score', 0)
        )
        
        if info.get('drift_detected'):
            DRIFT_DETECTED.labels(model=model_name, feature=feature).inc()

def record_retrain(model_name: str, reason: str):
    """Record retraining trigger"""
    RETRAIN_TRIGGERED.labels(model=model_name, reason=reason).inc()

# Start metrics server
start_http_server(8000)
```

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "ML Drift Monitoring",
    "panels": [
      {
        "title": "Drift Score by Feature",
        "type": "timeseries",
        "targets": [
          {
            "expr": "ml_drift_score{model=\"churn-model\"}",
            "legendFormat": "{{feature}}"
          }
        ]
      },
      {
        "title": "Drift Detections",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(increase(ml_drift_detected_total{model=\"churn-model\"}[24h]))"
          }
        ]
      },
      {
        "title": "Retraining Triggers",
        "type": "table",
        "targets": [
          {
            "expr": "increase(ml_retrain_triggered_total[7d])",
            "format": "table"
          }
        ]
      }
    ]
  }
}
```

## Summary

Key drift detection practices:

1. **Monitor multiple drift types**: data, concept, label, prediction
2. **Use appropriate statistical tests** for different data types
3. **Set meaningful thresholds** based on business impact
4. **Automate retraining** with proper safeguards
5. **Integrate with observability stack** for alerting

Evidently AI provides a comprehensive toolkit for implementing these practices with minimal custom code.
