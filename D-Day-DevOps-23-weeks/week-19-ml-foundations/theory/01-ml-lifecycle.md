# ML Lifecycle: A Platform Engineer's Perspective

## Introduction

Machine Learning projects follow a lifecycle that differs significantly from traditional software development. As a platform engineer, understanding this lifecycle helps you build infrastructure that accelerates ML workflows while maintaining reliability and governance.

## The ML Lifecycle Stages

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ML Project Lifecycle                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│   │  Problem │───▶│   Data   │───▶│  Feature │───▶│  Model   │             │
│   │ Framing  │    │Collection│    │Engineering│   │ Training │             │
│   └──────────┘    └──────────┘    └──────────┘    └──────────┘             │
│        │               │               │               │                    │
│        ▼               ▼               ▼               ▼                    │
│   Business        Data Lakes      Feature         Compute                   │
│   Requirements    Pipelines       Stores          Infrastructure            │
│                                                                              │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│   │  Model   │───▶│  Model   │───▶│Production│───▶│Monitoring│             │
│   │Evaluation│    │Deployment│    │ Serving  │    │ & Drift  │             │
│   └──────────┘    └──────────┘    └──────────┘    └──────────┘             │
│        │               │               │               │                    │
│        ▼               ▼               ▼               ▼                    │
│   Validation      CI/CD           Inference       Observability             │
│   Frameworks      Pipelines       Platform        Stack                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Stage 1: Problem Framing

### What Data Scientists Do
- Define business objectives
- Translate to ML problem (classification, regression, etc.)
- Establish success metrics
- Determine feasibility

### Platform Engineer's Role
- Provide access to historical data for feasibility analysis
- Set up collaboration tools (Jupyter environments, notebooks)
- Ensure data governance compliance

### Infrastructure Requirements

```yaml
# JupyterHub deployment for exploration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jupyterhub
  namespace: ml-platform
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jupyterhub
  template:
    metadata:
      labels:
        app: jupyterhub
    spec:
      containers:
      - name: jupyterhub
        image: jupyterhub/jupyterhub:4.0
        ports:
        - containerPort: 8000
        env:
        - name: JUPYTER_ENABLE_LAB
          value: "yes"
        volumeMounts:
        - name: config
          mountPath: /srv/jupyterhub/jupyterhub_config.py
          subPath: jupyterhub_config.py
      volumes:
      - name: config
        configMap:
          name: jupyterhub-config
```

## Stage 2: Data Collection & Preparation

### What Data Scientists Do
- Identify data sources
- Define data requirements
- Clean and preprocess data
- Handle missing values and outliers

### Platform Engineer's Role
- Build and maintain data pipelines
- Ensure data quality and lineage
- Implement data versioning
- Manage storage infrastructure

### Data Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Data Pipeline Architecture                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Sources              Ingestion           Storage                │
│  ┌──────────┐        ┌──────────┐        ┌──────────┐          │
│  │ Databases│───────▶│          │        │  Bronze  │          │
│  └──────────┘        │          │───────▶│  (Raw)   │          │
│  ┌──────────┐        │  Apache  │        └────┬─────┘          │
│  │   APIs   │───────▶│  Kafka   │             │                 │
│  └──────────┘        │    or    │             ▼                 │
│  ┌──────────┐        │  Kinesis │        ┌──────────┐          │
│  │  Files   │───────▶│          │        │  Silver  │          │
│  └──────────┘        └──────────┘        │(Cleaned) │          │
│  ┌──────────┐                            └────┬─────┘          │
│  │ Streams  │────────────────────────────────▶│                 │
│  └──────────┘                                 ▼                 │
│                                          ┌──────────┐          │
│                                          │   Gold   │          │
│                                          │(Features)│          │
│                                          └──────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Data Versioning with DVC

```bash
# Initialize DVC in your project
dvc init

# Add remote storage (S3)
dvc remote add -d myremote s3://my-bucket/dvc-store

# Track a large dataset
dvc add data/training_data.csv

# Commit the .dvc file to Git
git add data/training_data.csv.dvc data/.gitignore
git commit -m "Add training data v1"

# Push data to remote
dvc push
```

## Stage 3: Feature Engineering

### What Data Scientists Do
- Create meaningful features from raw data
- Feature selection and importance analysis
- Handle categorical variables
- Normalize/standardize features

### Platform Engineer's Role
- Build and maintain feature stores
- Ensure feature consistency (training vs serving)
- Implement feature pipelines
- Monitor feature freshness

### Feature Store Architecture

```python
# Example: Feast feature store configuration
# feature_store.yaml
project: ml_platform
registry: s3://ml-platform-bucket/feast/registry.db
provider: aws
online_store:
  type: dynamodb
  region: us-west-2
offline_store:
  type: redshift
  cluster_id: ml-cluster
  region: us-west-2
  database: features
  user: feast_user
  s3_staging_location: s3://ml-platform-bucket/feast/staging/
```

```python
# Feature definition
from feast import Entity, Feature, FeatureView, FileSource, ValueType
from datetime import timedelta

# Define entity
customer = Entity(
    name="customer_id",
    value_type=ValueType.INT64,
    description="Customer identifier"
)

# Define feature view
customer_features = FeatureView(
    name="customer_features",
    entities=["customer_id"],
    ttl=timedelta(days=1),
    features=[
        Feature(name="total_purchases", dtype=ValueType.FLOAT),
        Feature(name="avg_order_value", dtype=ValueType.FLOAT),
        Feature(name="days_since_last_order", dtype=ValueType.INT64),
    ],
    online=True,
    source=FileSource(
        path="s3://ml-platform-bucket/features/customer_features.parquet",
        event_timestamp_column="event_timestamp",
    ),
)
```

## Stage 4: Model Training

### What Data Scientists Do
- Select algorithms
- Tune hyperparameters
- Train models
- Cross-validation

### Platform Engineer's Role
- Provide scalable compute (CPU/GPU)
- Manage training job orchestration
- Implement experiment tracking
- Optimize resource utilization

### Training Infrastructure

```yaml
# Kubernetes Job for distributed training
apiVersion: batch/v1
kind: Job
metadata:
  name: model-training-job
  namespace: ml-training
spec:
  parallelism: 4
  completions: 4
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: trainer
        image: ml-platform/trainer:v1.2.0
        resources:
          requests:
            memory: "16Gi"
            cpu: "4"
            nvidia.com/gpu: "1"
          limits:
            memory: "32Gi"
            cpu: "8"
            nvidia.com/gpu: "1"
        env:
        - name: MLFLOW_TRACKING_URI
          value: "http://mlflow.ml-platform.svc:5000"
        - name: EXPERIMENT_NAME
          value: "customer-churn-v2"
        volumeMounts:
        - name: data
          mountPath: /data
        - name: models
          mountPath: /models
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: training-data-pvc
      - name: models
        persistentVolumeClaim:
          claimName: model-artifacts-pvc
      nodeSelector:
        node-type: gpu
      tolerations:
      - key: "nvidia.com/gpu"
        operator: "Exists"
        effect: "NoSchedule"
```

### Experiment Tracking with MLflow

```python
import mlflow
import mlflow.sklearn
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, f1_score

# Set tracking URI
mlflow.set_tracking_uri("http://mlflow.ml-platform.svc:5000")
mlflow.set_experiment("customer-churn-prediction")

# Start experiment run
with mlflow.start_run(run_name="rf-baseline"):
    # Log parameters
    params = {
        "n_estimators": 100,
        "max_depth": 10,
        "min_samples_split": 5,
        "random_state": 42
    }
    mlflow.log_params(params)
    
    # Train model
    model = RandomForestClassifier(**params)
    model.fit(X_train, y_train)
    
    # Evaluate
    predictions = model.predict(X_test)
    accuracy = accuracy_score(y_test, predictions)
    f1 = f1_score(y_test, predictions)
    
    # Log metrics
    mlflow.log_metrics({
        "accuracy": accuracy,
        "f1_score": f1
    })
    
    # Log model
    mlflow.sklearn.log_model(
        model,
        "model",
        registered_model_name="customer-churn-model"
    )
    
    # Log artifacts
    mlflow.log_artifact("feature_importance.png")
```

## Stage 5: Model Evaluation

### What Data Scientists Do
- Evaluate model performance
- Compare against baselines
- Analyze errors
- Validate business metrics

### Platform Engineer's Role
- Implement automated testing pipelines
- Build model validation frameworks
- Create evaluation dashboards
- Ensure reproducibility

### Model Validation Pipeline

```python
# model_validation.py
import great_expectations as ge
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset, TargetDriftPreset

class ModelValidator:
    def __init__(self, model, reference_data, current_data):
        self.model = model
        self.reference_data = reference_data
        self.current_data = current_data
    
    def validate_data_quality(self):
        """Validate input data quality"""
        df = ge.from_pandas(self.current_data)
        
        # Define expectations
        df.expect_column_values_to_not_be_null("customer_id")
        df.expect_column_values_to_be_between(
            "age", min_value=0, max_value=120
        )
        df.expect_column_values_to_be_in_set(
            "gender", ["M", "F", "Other"]
        )
        
        results = df.validate()
        return results.success
    
    def check_data_drift(self):
        """Check for data drift between reference and current data"""
        report = Report(metrics=[
            DataDriftPreset(),
            TargetDriftPreset()
        ])
        
        report.run(
            reference_data=self.reference_data,
            current_data=self.current_data
        )
        
        return report
    
    def validate_model_performance(self, X_test, y_test, thresholds):
        """Validate model meets performance thresholds"""
        predictions = self.model.predict(X_test)
        
        metrics = {
            "accuracy": accuracy_score(y_test, predictions),
            "f1_score": f1_score(y_test, predictions),
            "precision": precision_score(y_test, predictions),
            "recall": recall_score(y_test, predictions)
        }
        
        validation_passed = all(
            metrics[metric] >= threshold
            for metric, threshold in thresholds.items()
        )
        
        return validation_passed, metrics
```

## Stage 6: Model Deployment

### What Data Scientists Do
- Package model for deployment
- Define serving requirements
- Create inference code

### Platform Engineer's Role
- Build deployment pipelines
- Implement blue-green/canary deployments
- Manage model versioning
- Configure autoscaling

### Deployment Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                    Model Deployment Strategies                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Blue-Green Deployment                                          │
│  ┌──────────────┐         ┌──────────────┐                     │
│  │   Model v1   │ ──────▶ │   Model v2   │                     │
│  │   (Blue)     │   100%  │   (Green)    │                     │
│  └──────────────┘  switch └──────────────┘                     │
│                                                                  │
│  Canary Deployment                                              │
│  ┌──────────────┐                                               │
│  │   Model v1   │◀──── 90% traffic                             │
│  └──────────────┘                                               │
│  ┌──────────────┐                                               │
│  │   Model v2   │◀──── 10% traffic (canary)                    │
│  └──────────────┘                                               │
│                                                                  │
│  Shadow Deployment                                              │
│  ┌──────────────┐                                               │
│  │   Model v1   │◀──── 100% traffic (responses returned)       │
│  └──────────────┘                                               │
│  ┌──────────────┐                                               │
│  │   Model v2   │◀──── 100% traffic (shadow, no response)      │
│  └──────────────┘                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Kubernetes Deployment for Model Serving

```yaml
# Model serving deployment with Istio for traffic splitting
apiVersion: apps/v1
kind: Deployment
metadata:
  name: model-serving-v1
  namespace: ml-serving
  labels:
    app: model-serving
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: model-serving
      version: v1
  template:
    metadata:
      labels:
        app: model-serving
        version: v1
    spec:
      containers:
      - name: model-server
        image: ml-platform/model-server:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: MODEL_URI
          value: "s3://ml-models/customer-churn/v1"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1"
          limits:
            memory: "4Gi"
            cpu: "2"
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
---
# Istio VirtualService for canary deployment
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
        canary:
          exact: "true"
    route:
    - destination:
        host: model-serving
        subset: v2
  - route:
    - destination:
        host: model-serving
        subset: v1
      weight: 90
    - destination:
        host: model-serving
        subset: v2
      weight: 10
```

## Stage 7: Production Serving

### What Data Scientists Do
- Monitor model predictions
- Analyze prediction distributions
- Identify edge cases

### Platform Engineer's Role
- Ensure high availability
- Optimize latency and throughput
- Implement caching strategies
- Manage infrastructure costs

### Serving Infrastructure Patterns

```python
# FastAPI model serving endpoint
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import mlflow
import numpy as np
from prometheus_client import Counter, Histogram, generate_latest

app = FastAPI(title="ML Model Serving API")

# Metrics
PREDICTION_COUNTER = Counter(
    'model_predictions_total',
    'Total number of predictions',
    ['model_version', 'prediction_class']
)
PREDICTION_LATENCY = Histogram(
    'model_prediction_latency_seconds',
    'Prediction latency in seconds',
    ['model_version']
)

# Load model
model = mlflow.pyfunc.load_model("models:/customer-churn-model/Production")

class PredictionRequest(BaseModel):
    features: dict

class PredictionResponse(BaseModel):
    prediction: int
    probability: float
    model_version: str

@app.post("/predict", response_model=PredictionResponse)
async def predict(request: PredictionRequest):
    with PREDICTION_LATENCY.labels(model_version="v1").time():
        try:
            # Prepare features
            features = np.array([list(request.features.values())])
            
            # Make prediction
            prediction = model.predict(features)[0]
            probability = model.predict_proba(features)[0].max()
            
            # Record metrics
            PREDICTION_COUNTER.labels(
                model_version="v1",
                prediction_class=str(prediction)
            ).inc()
            
            return PredictionResponse(
                prediction=int(prediction),
                probability=float(probability),
                model_version="v1"
            )
        except Exception as e:
            raise HTTPException(status_code=500, detail=str(e))

@app.get("/metrics")
async def metrics():
    return generate_latest()

@app.get("/health")
async def health():
    return {"status": "healthy"}
```

## Stage 8: Monitoring & Drift Detection

### What Data Scientists Do
- Define monitoring metrics
- Set drift thresholds
- Analyze model degradation

### Platform Engineer's Role
- Implement monitoring infrastructure
- Build alerting systems
- Automate retraining triggers
- Maintain feedback loops

### Monitoring Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ML Monitoring Architecture                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Model      │───▶│  Prometheus  │───▶│   Grafana    │      │
│  │   Serving    │    │              │    │  Dashboards  │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         │                                       │               │
│         ▼                                       ▼               │
│  ┌──────────────┐                        ┌──────────────┐      │
│  │  Prediction  │                        │   Alerts     │      │
│  │    Logs      │                        │  (PagerDuty) │      │
│  └──────────────┘                        └──────────────┘      │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Evidently  │───▶│    Drift     │───▶│  Retraining  │      │
│  │   Reports    │    │   Detected   │    │   Trigger    │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Key Metrics to Monitor

| Category | Metric | Description |
|----------|--------|-------------|
| **Performance** | Latency (p50, p95, p99) | Response time percentiles |
| | Throughput | Requests per second |
| | Error rate | Failed predictions |
| **Model Quality** | Prediction distribution | Class balance over time |
| | Confidence scores | Model certainty |
| | Feature distributions | Input data patterns |
| **Drift** | Data drift | Input feature changes |
| | Concept drift | Relationship changes |
| | Label drift | Target distribution changes |
| **Infrastructure** | CPU/Memory usage | Resource utilization |
| | GPU utilization | Training efficiency |
| | Storage growth | Data/model storage |

## Platform Engineer Responsibilities Summary

```
┌─────────────────────────────────────────────────────────────────┐
│              Platform Engineer ML Responsibilities               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Infrastructure Layer                                           │
│  ├── Kubernetes cluster management                              │
│  ├── GPU node provisioning                                      │
│  ├── Storage systems (S3, EFS)                                  │
│  └── Network configuration                                      │
│                                                                  │
│  Data Layer                                                     │
│  ├── Data pipeline orchestration                                │
│  ├── Feature store infrastructure                               │
│  ├── Data versioning (DVC)                                      │
│  └── Data quality monitoring                                    │
│                                                                  │
│  Training Layer                                                 │
│  ├── Experiment tracking (MLflow)                               │
│  ├── Training job orchestration                                 │
│  ├── Hyperparameter tuning infrastructure                       │
│  └── Model registry management                                  │
│                                                                  │
│  Serving Layer                                                  │
│  ├── Model deployment pipelines                                 │
│  ├── Inference infrastructure                                   │
│  ├── Autoscaling configuration                                  │
│  └── A/B testing infrastructure                                 │
│                                                                  │
│  Operations Layer                                               │
│  ├── Monitoring and alerting                                    │
│  ├── Drift detection systems                                    │
│  ├── Automated retraining pipelines                             │
│  └── Cost optimization                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Best Practices for Platform Engineers

### 1. Reproducibility
- Version everything: code, data, models, configurations
- Use containerization for consistent environments
- Document dependencies explicitly

### 2. Scalability
- Design for horizontal scaling
- Use spot instances for training
- Implement efficient data loading

### 3. Security
- Encrypt data at rest and in transit
- Implement RBAC for model access
- Audit model predictions

### 4. Cost Management
- Use spot instances for training
- Implement autoscaling for serving
- Monitor and optimize resource usage

### 5. Collaboration
- Provide self-service tools for data scientists
- Standardize project templates
- Create clear documentation

## Summary

The ML lifecycle requires close collaboration between data scientists and platform engineers. While data scientists focus on model development and evaluation, platform engineers ensure the infrastructure supports:

- **Reproducibility**: Every experiment can be recreated
- **Scalability**: Training and serving scale with demand
- **Reliability**: Models serve predictions with high availability
- **Observability**: Issues are detected and resolved quickly
- **Governance**: Models are tracked, versioned, and auditable

Understanding both perspectives enables building ML platforms that accelerate innovation while maintaining operational excellence.
