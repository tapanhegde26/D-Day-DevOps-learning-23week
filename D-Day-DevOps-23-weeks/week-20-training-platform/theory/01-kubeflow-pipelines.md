# Kubeflow Pipelines on EKS

## Introduction

Kubeflow Pipelines is a platform for building and deploying portable, scalable ML workflows based on Docker containers. It provides a way to orchestrate complex ML pipelines with features like experiment tracking, artifact management, and reproducibility.

## Kubeflow Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Kubeflow Pipelines Architecture                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                            User Interface                               │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   Pipeline   │  │  Experiment  │  │     Run      │                 │ │
│  │  │   Designer   │  │   Manager    │  │   Viewer     │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                          Control Plane                                  │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   Pipeline   │  │   Metadata   │  │  Scheduler   │                 │ │
│  │  │   Service    │  │   Service    │  │   Service    │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  │         │                  │                  │                        │ │
│  │         ▼                  ▼                  ▼                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   MySQL      │  │   ML        │  │   Argo       │                 │ │
│  │  │   Database   │  │   Metadata  │  │   Workflows  │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                          Data Plane                                     │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   Artifact   │  │   Pipeline   │  │   Training   │                 │ │
│  │  │   Storage    │  │   Runners    │  │    Pods      │                 │ │
│  │  │    (S3)      │  │              │  │              │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Installing Kubeflow Pipelines on EKS

### Prerequisites

```bash
# EKS cluster with at least 4 nodes (m5.xlarge or larger)
# kubectl configured
# AWS CLI configured
# Helm 3.x installed
```

### Step 1: Install Kubeflow Pipelines Standalone

```bash
# Set Kubeflow version
export PIPELINE_VERSION=2.0.5

# Deploy Kubeflow Pipelines
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=$PIPELINE_VERSION"
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io

kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic-pns?ref=$PIPELINE_VERSION"

# Wait for deployment
kubectl wait --for=condition=available --timeout=600s deployment/ml-pipeline -n kubeflow
```

### Step 2: Configure S3 Artifact Storage

```yaml
# s3-artifact-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pipeline-install-config
  namespace: kubeflow
data:
  bucketName: "kubeflow-pipeline-artifacts"
  defaultPipelineRoot: "s3://kubeflow-pipeline-artifacts/pipelines"
---
apiVersion: v1
kind: Secret
metadata:
  name: mlpipeline-minio-artifact
  namespace: kubeflow
stringData:
  accesskey: "${AWS_ACCESS_KEY_ID}"
  secretkey: "${AWS_SECRET_ACCESS_KEY}"
```

### Step 3: Configure IRSA for S3 Access

```yaml
# service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pipeline-runner
  namespace: kubeflow
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::${ACCOUNT_ID}:role/kubeflow-pipeline-role
```

```json
// IAM Policy for Kubeflow
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::kubeflow-pipeline-artifacts",
        "arn:aws:s3:::kubeflow-pipeline-artifacts/*"
      ]
    }
  ]
}
```

### Step 4: Expose Kubeflow UI

```yaml
# kubeflow-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kubeflow-pipelines
  namespace: kubeflow
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  rules:
  - host: kubeflow.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ml-pipeline-ui
            port:
              number: 80
```

## Pipeline Concepts

### DAG (Directed Acyclic Graph)

Kubeflow Pipelines represent workflows as DAGs where:
- **Nodes** are pipeline components (containerized tasks)
- **Edges** represent data dependencies
- **Execution** follows topological order

```
┌─────────────────────────────────────────────────────────────────┐
│                    Example Training Pipeline DAG                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                      ┌──────────────┐                           │
│                      │  Load Data   │                           │
│                      └──────┬───────┘                           │
│                             │                                    │
│              ┌──────────────┼──────────────┐                    │
│              ▼              ▼              ▼                    │
│       ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│       │ Validate │   │  Split   │   │ Profile  │              │
│       │   Data   │   │   Data   │   │   Data   │              │
│       └────┬─────┘   └────┬─────┘   └──────────┘              │
│            │              │                                     │
│            └──────┬───────┘                                     │
│                   ▼                                             │
│            ┌──────────────┐                                     │
│            │   Feature    │                                     │
│            │ Engineering  │                                     │
│            └──────┬───────┘                                     │
│                   │                                             │
│         ┌─────────┼─────────┐                                   │
│         ▼         ▼         ▼                                   │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐                       │
│   │ Train RF │ │Train XGB │ │Train LR  │                       │
│   └────┬─────┘ └────┬─────┘ └────┬─────┘                       │
│        │            │            │                              │
│        └────────────┼────────────┘                              │
│                     ▼                                           │
│              ┌──────────────┐                                   │
│              │   Evaluate   │                                   │
│              │   & Select   │                                   │
│              └──────┬───────┘                                   │
│                     │                                           │
│                     ▼                                           │
│              ┌──────────────┐                                   │
│              │   Register   │                                   │
│              │    Model     │                                   │
│              └──────────────┘                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Pipeline Components

Components are the building blocks of pipelines. Each component:
- Runs in an isolated container
- Has defined inputs and outputs
- Can be reused across pipelines

```python
# Component definition using KFP SDK v2
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Model, Metrics

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn"]
)
def train_model(
    training_data: Input[Dataset],
    model_output: Output[Model],
    metrics_output: Output[Metrics],
    n_estimators: int = 100,
    max_depth: int = 10
):
    """Train a Random Forest model"""
    import pandas as pd
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.model_selection import cross_val_score
    import pickle
    
    # Load data
    df = pd.read_csv(training_data.path)
    X = df.drop('target', axis=1)
    y = df['target']
    
    # Train model
    model = RandomForestClassifier(
        n_estimators=n_estimators,
        max_depth=max_depth,
        random_state=42
    )
    model.fit(X, y)
    
    # Calculate metrics
    cv_scores = cross_val_score(model, X, y, cv=5)
    
    # Log metrics
    metrics_output.log_metric("cv_mean", cv_scores.mean())
    metrics_output.log_metric("cv_std", cv_scores.std())
    
    # Save model
    with open(model_output.path, 'wb') as f:
        pickle.dump(model, f)
```

### Lightweight Python Components

For simpler tasks, use lightweight components:

```python
from kfp import dsl

@dsl.component
def add_numbers(a: int, b: int) -> int:
    return a + b

@dsl.component
def print_result(result: int):
    print(f"Result: {result}")
```

### Container Components

For complex dependencies, use container components:

```python
from kfp import dsl

@dsl.container_component
def train_pytorch_model(
    data_path: str,
    model_path: str,
    epochs: int
):
    return dsl.ContainerSpec(
        image="pytorch/pytorch:2.0.0-cuda11.7-cudnn8-runtime",
        command=["python", "train.py"],
        args=[
            "--data-path", data_path,
            "--model-path", model_path,
            "--epochs", str(epochs)
        ]
    )
```

## Building Pipelines

### Basic Pipeline Structure

```python
# training_pipeline.py
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Model, Metrics
from kfp import compiler

# Define components
@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "numpy"]
)
def load_data(
    data_url: str,
    output_data: Output[Dataset]
):
    """Load data from URL"""
    import pandas as pd
    
    df = pd.read_csv(data_url)
    df.to_csv(output_data.path, index=False)
    print(f"Loaded {len(df)} rows")

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "great_expectations"]
)
def validate_data(
    input_data: Input[Dataset],
    validated_data: Output[Dataset],
    validation_report: Output[Metrics]
) -> bool:
    """Validate data quality"""
    import pandas as pd
    
    df = pd.read_csv(input_data.path)
    
    # Basic validation
    is_valid = True
    null_counts = df.isnull().sum().sum()
    
    if null_counts > 0:
        print(f"Warning: {null_counts} null values found")
    
    # Check for required columns
    required_cols = ['feature_1', 'feature_2', 'target']
    missing_cols = [c for c in required_cols if c not in df.columns]
    
    if missing_cols:
        is_valid = False
        print(f"Missing columns: {missing_cols}")
    
    # Log validation metrics
    validation_report.log_metric("row_count", len(df))
    validation_report.log_metric("null_count", null_counts)
    validation_report.log_metric("is_valid", int(is_valid))
    
    if is_valid:
        df.to_csv(validated_data.path, index=False)
    
    return is_valid

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn"]
)
def preprocess_data(
    input_data: Input[Dataset],
    train_data: Output[Dataset],
    test_data: Output[Dataset],
    test_size: float = 0.2
):
    """Split and preprocess data"""
    import pandas as pd
    from sklearn.model_selection import train_test_split
    from sklearn.preprocessing import StandardScaler
    
    df = pd.read_csv(input_data.path)
    
    X = df.drop('target', axis=1)
    y = df['target']
    
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=test_size, random_state=42
    )
    
    scaler = StandardScaler()
    X_train_scaled = scaler.fit_transform(X_train)
    X_test_scaled = scaler.transform(X_test)
    
    train_df = pd.DataFrame(X_train_scaled, columns=X.columns)
    train_df['target'] = y_train.values
    
    test_df = pd.DataFrame(X_test_scaled, columns=X.columns)
    test_df['target'] = y_test.values
    
    train_df.to_csv(train_data.path, index=False)
    test_df.to_csv(test_data.path, index=False)
    
    print(f"Train: {len(train_df)}, Test: {len(test_df)}")

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn", "mlflow"]
)
def train_model(
    train_data: Input[Dataset],
    model_output: Output[Model],
    metrics_output: Output[Metrics],
    mlflow_tracking_uri: str,
    experiment_name: str,
    n_estimators: int = 100,
    max_depth: int = 10
):
    """Train model with MLflow tracking"""
    import pandas as pd
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.model_selection import cross_val_score
    import mlflow
    import pickle
    
    # Configure MLflow
    mlflow.set_tracking_uri(mlflow_tracking_uri)
    mlflow.set_experiment(experiment_name)
    
    # Load data
    df = pd.read_csv(train_data.path)
    X = df.drop('target', axis=1)
    y = df['target']
    
    with mlflow.start_run():
        # Log parameters
        mlflow.log_params({
            "n_estimators": n_estimators,
            "max_depth": max_depth
        })
        
        # Train
        model = RandomForestClassifier(
            n_estimators=n_estimators,
            max_depth=max_depth,
            random_state=42
        )
        model.fit(X, y)
        
        # Evaluate
        cv_scores = cross_val_score(model, X, y, cv=5)
        
        # Log metrics
        mlflow.log_metrics({
            "cv_mean": cv_scores.mean(),
            "cv_std": cv_scores.std()
        })
        
        metrics_output.log_metric("cv_mean", cv_scores.mean())
        metrics_output.log_metric("cv_std", cv_scores.std())
        
        # Save model
        with open(model_output.path, 'wb') as f:
            pickle.dump(model, f)
        
        mlflow.sklearn.log_model(model, "model")

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn"]
)
def evaluate_model(
    model_input: Input[Model],
    test_data: Input[Dataset],
    metrics_output: Output[Metrics]
) -> float:
    """Evaluate model on test data"""
    import pandas as pd
    from sklearn.metrics import accuracy_score, f1_score
    import pickle
    
    # Load model
    with open(model_input.path, 'rb') as f:
        model = pickle.load(f)
    
    # Load test data
    df = pd.read_csv(test_data.path)
    X_test = df.drop('target', axis=1)
    y_test = df['target']
    
    # Predict
    y_pred = model.predict(X_test)
    
    # Calculate metrics
    accuracy = accuracy_score(y_test, y_pred)
    f1 = f1_score(y_test, y_pred, average='weighted')
    
    metrics_output.log_metric("test_accuracy", accuracy)
    metrics_output.log_metric("test_f1", f1)
    
    print(f"Accuracy: {accuracy:.4f}, F1: {f1:.4f}")
    
    return accuracy

# Define pipeline
@dsl.pipeline(
    name="ML Training Pipeline",
    description="End-to-end ML training pipeline with validation"
)
def training_pipeline(
    data_url: str,
    mlflow_tracking_uri: str = "http://mlflow.mlflow.svc:5000",
    experiment_name: str = "kubeflow-training",
    n_estimators: int = 100,
    max_depth: int = 10,
    test_size: float = 0.2,
    accuracy_threshold: float = 0.8
):
    # Load data
    load_task = load_data(data_url=data_url)
    
    # Validate data
    validate_task = validate_data(
        input_data=load_task.outputs["output_data"]
    )
    
    # Preprocess (only if validation passes)
    with dsl.Condition(validate_task.output == True):
        preprocess_task = preprocess_data(
            input_data=validate_task.outputs["validated_data"],
            test_size=test_size
        )
        
        # Train model
        train_task = train_model(
            train_data=preprocess_task.outputs["train_data"],
            mlflow_tracking_uri=mlflow_tracking_uri,
            experiment_name=experiment_name,
            n_estimators=n_estimators,
            max_depth=max_depth
        )
        
        # Evaluate model
        evaluate_task = evaluate_model(
            model_input=train_task.outputs["model_output"],
            test_data=preprocess_task.outputs["test_data"]
        )

# Compile pipeline
if __name__ == "__main__":
    compiler.Compiler().compile(
        pipeline_func=training_pipeline,
        package_path="training_pipeline.yaml"
    )
```

### Parameterized Runs

```python
# Run pipeline with different parameters
from kfp.client import Client

client = Client(host="http://kubeflow.example.com")

# Create experiment
experiment = client.create_experiment(
    name="hyperparameter-tuning",
    description="Tuning model hyperparameters"
)

# Run with different parameters
param_grid = [
    {"n_estimators": 50, "max_depth": 5},
    {"n_estimators": 100, "max_depth": 10},
    {"n_estimators": 200, "max_depth": 15},
]

for params in param_grid:
    run = client.create_run_from_pipeline_func(
        training_pipeline,
        experiment_name="hyperparameter-tuning",
        run_name=f"rf-{params['n_estimators']}-{params['max_depth']}",
        arguments={
            "data_url": "s3://bucket/data.csv",
            "n_estimators": params["n_estimators"],
            "max_depth": params["max_depth"]
        }
    )
    print(f"Started run: {run.run_id}")
```

### Recurring Runs (Scheduled Pipelines)

```python
# Create recurring run
from kfp.client import Client
from datetime import datetime

client = Client(host="http://kubeflow.example.com")

# Schedule daily retraining
recurring_run = client.create_recurring_run(
    experiment_id=experiment.id,
    job_name="daily-retraining",
    description="Daily model retraining",
    start_time=datetime.now().isoformat(),
    end_time=None,  # Run indefinitely
    interval_second=86400,  # 24 hours
    cron_expression=None,  # Or use cron: "0 2 * * *"
    max_concurrency=1,
    pipeline_package_path="training_pipeline.yaml",
    params={
        "data_url": "s3://bucket/latest-data.csv"
    }
)
```

## Advanced Pipeline Features

### Conditional Execution

```python
@dsl.pipeline
def conditional_pipeline(accuracy_threshold: float = 0.8):
    train_task = train_model(...)
    evaluate_task = evaluate_model(...)
    
    with dsl.Condition(evaluate_task.output >= accuracy_threshold):
        deploy_task = deploy_model(
            model=train_task.outputs["model"]
        )
    
    with dsl.Condition(evaluate_task.output < accuracy_threshold):
        notify_task = send_notification(
            message="Model accuracy below threshold"
        )
```

### Parallel Execution

```python
@dsl.pipeline
def parallel_training_pipeline():
    load_task = load_data(...)
    
    # Train multiple models in parallel
    with dsl.ParallelFor([
        {"model_type": "rf", "params": {"n_estimators": 100}},
        {"model_type": "xgb", "params": {"n_estimators": 100}},
        {"model_type": "lgb", "params": {"n_estimators": 100}}
    ]) as item:
        train_task = train_model(
            model_type=item.model_type,
            params=item.params
        )
```

### Exit Handlers

```python
@dsl.pipeline
def pipeline_with_cleanup():
    # Main pipeline tasks
    train_task = train_model(...)
    
    # Exit handler runs regardless of success/failure
    with dsl.ExitHandler(cleanup_resources()):
        evaluate_task = evaluate_model(...)
        deploy_task = deploy_model(...)
```

### Resource Requests

```python
@dsl.component
def gpu_training(data: Input[Dataset], model: Output[Model]):
    ...

@dsl.pipeline
def gpu_pipeline():
    train_task = gpu_training(...)
    train_task.set_cpu_limit("4")
    train_task.set_memory_limit("16Gi")
    train_task.set_gpu_limit("1")
    train_task.add_node_selector_constraint(
        "node-type", "gpu"
    )
```

## Best Practices

### 1. Component Design

```python
# Good: Single responsibility, clear inputs/outputs
@dsl.component
def validate_data(data: Input[Dataset]) -> bool:
    ...

@dsl.component
def preprocess_data(data: Input[Dataset], output: Output[Dataset]):
    ...

# Bad: Multiple responsibilities
@dsl.component
def validate_and_preprocess(data: Input[Dataset], output: Output[Dataset]):
    ...
```

### 2. Error Handling

```python
@dsl.component
def robust_component(data: Input[Dataset], output: Output[Dataset]):
    import sys
    
    try:
        # Main logic
        process_data(data, output)
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        # Log error details
        with open("/tmp/error.log", "w") as f:
            f.write(str(e))
        raise
```

### 3. Caching

```python
# Enable caching for expensive operations
@dsl.component
def expensive_computation(data: Input[Dataset], output: Output[Dataset]):
    ...

@dsl.pipeline
def cached_pipeline():
    task = expensive_computation(...)
    task.set_caching_options(enable_caching=True)
```

### 4. Versioning

```python
# Version your components
@dsl.component(
    base_image="myregistry/ml-base:v1.2.0"
)
def versioned_component():
    ...
```

## Summary

Kubeflow Pipelines provides:
- **Orchestration**: DAG-based workflow management
- **Reproducibility**: Versioned pipelines and artifacts
- **Scalability**: Kubernetes-native execution
- **Observability**: Built-in experiment tracking

Key concepts:
- Components are containerized, reusable tasks
- Pipelines define DAG workflows
- Runs are pipeline executions with specific parameters
- Experiments group related runs
