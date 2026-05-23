# Lab 01: Build a Kubeflow Training Pipeline

## Lab Overview

Build an end-to-end ML training pipeline with Kubeflow that includes data validation, model training, and model registry integration.

**Duration**: 4 hours

## Prerequisites

- EKS cluster with Kubeflow Pipelines installed
- MLflow deployed (from Week 19)
- kubectl and Python 3.10+ configured
- AWS CLI with S3 access

## Part 1: Environment Setup

### Step 1.1: Install KFP SDK

```bash
pip install kfp==2.4.0 pandas scikit-learn mlflow boto3
```

### Step 1.2: Configure Kubeflow Client

```python
# kfp_config.py
from kfp.client import Client
import os

KFP_HOST = os.getenv("KFP_HOST", "http://localhost:8080")
MLFLOW_URI = os.getenv("MLFLOW_TRACKING_URI", "http://mlflow.mlflow.svc:5000")

def get_kfp_client():
    return Client(host=KFP_HOST)
```

## Part 2: Define Pipeline Components

### Step 2.1: Data Loading Component

```python
# components/load_data.py
from kfp import dsl
from kfp.dsl import Output, Dataset

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "numpy", "boto3"]
)
def load_data(
    data_source: str,
    output_data: Output[Dataset]
):
    """Load training data from S3 or generate sample data"""
    import pandas as pd
    import numpy as np
    
    if data_source.startswith("s3://"):
        df = pd.read_csv(data_source)
    else:
        # Generate sample data for testing
        np.random.seed(42)
        n_samples = 10000
        
        df = pd.DataFrame({
            'tenure': np.random.randint(1, 72, n_samples),
            'monthly_charges': np.random.uniform(20, 100, n_samples),
            'total_charges': np.random.uniform(100, 8000, n_samples),
            'contract_type': np.random.choice([0, 1, 2], n_samples),
            'num_support_tickets': np.random.poisson(2, n_samples),
        })
        
        # Create target
        churn_prob = 0.3 - 0.005 * df['tenure'] + 0.005 * df['monthly_charges']
        df['churn'] = (np.random.random(n_samples) < np.clip(churn_prob, 0.05, 0.95)).astype(int)
    
    df.to_csv(output_data.path, index=False)
    print(f"Loaded {len(df)} samples")
```

### Step 2.2: Data Validation Component

```python
# components/validate_data.py
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Metrics

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "numpy"]
)
def validate_data(
    input_data: Input[Dataset],
    validated_data: Output[Dataset],
    validation_metrics: Output[Metrics]
) -> bool:
    """Validate data quality"""
    import pandas as pd
    import numpy as np
    
    df = pd.read_csv(input_data.path)
    
    validation_results = {
        "total_rows": len(df),
        "null_count": int(df.isnull().sum().sum()),
        "duplicate_count": int(df.duplicated().sum()),
    }
    
    # Check for required columns
    required_columns = ['tenure', 'monthly_charges', 'churn']
    missing_columns = [c for c in required_columns if c not in df.columns]
    validation_results["missing_columns"] = len(missing_columns)
    
    # Check data ranges
    validation_results["invalid_tenure"] = int((df['tenure'] < 0).sum()) if 'tenure' in df.columns else 0
    validation_results["invalid_charges"] = int((df['monthly_charges'] < 0).sum()) if 'monthly_charges' in df.columns else 0
    
    # Log metrics
    for key, value in validation_results.items():
        validation_metrics.log_metric(key, value)
    
    # Determine if validation passed
    is_valid = (
        validation_results["null_count"] == 0 and
        validation_results["missing_columns"] == 0 and
        validation_results["invalid_tenure"] == 0 and
        validation_results["invalid_charges"] == 0 and
        validation_results["total_rows"] >= 100
    )
    
    validation_metrics.log_metric("is_valid", int(is_valid))
    
    if is_valid:
        df.to_csv(validated_data.path, index=False)
        print("Validation PASSED")
    else:
        print(f"Validation FAILED: {validation_results}")
    
    return is_valid
```

### Step 2.3: Feature Engineering Component

```python
# components/feature_engineering.py
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Artifact

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn", "joblib"]
)
def feature_engineering(
    input_data: Input[Dataset],
    train_data: Output[Dataset],
    test_data: Output[Dataset],
    scaler_artifact: Output[Artifact],
    test_size: float = 0.2
):
    """Preprocess and split data"""
    import pandas as pd
    from sklearn.model_selection import train_test_split
    from sklearn.preprocessing import StandardScaler
    import joblib
    
    df = pd.read_csv(input_data.path)
    
    X = df.drop('churn', axis=1)
    y = df['churn']
    
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=test_size, random_state=42, stratify=y
    )
    
    scaler = StandardScaler()
    X_train_scaled = scaler.fit_transform(X_train)
    X_test_scaled = scaler.transform(X_test)
    
    train_df = pd.DataFrame(X_train_scaled, columns=X.columns)
    train_df['churn'] = y_train.values
    
    test_df = pd.DataFrame(X_test_scaled, columns=X.columns)
    test_df['churn'] = y_test.values
    
    train_df.to_csv(train_data.path, index=False)
    test_df.to_csv(test_data.path, index=False)
    
    joblib.dump(scaler, scaler_artifact.path)
    
    print(f"Train: {len(train_df)}, Test: {len(test_df)}")
```

### Step 2.4: Model Training Component

```python
# components/train_model.py
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Model, Metrics

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn", "mlflow", "boto3"]
)
def train_model(
    train_data: Input[Dataset],
    model_output: Output[Model],
    training_metrics: Output[Metrics],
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
    
    mlflow.set_tracking_uri(mlflow_tracking_uri)
    mlflow.set_experiment(experiment_name)
    
    df = pd.read_csv(train_data.path)
    X = df.drop('churn', axis=1)
    y = df['churn']
    
    with mlflow.start_run() as run:
        mlflow.log_params({
            "n_estimators": n_estimators,
            "max_depth": max_depth,
            "train_samples": len(X)
        })
        
        model = RandomForestClassifier(
            n_estimators=n_estimators,
            max_depth=max_depth,
            random_state=42,
            n_jobs=-1
        )
        model.fit(X, y)
        
        cv_scores = cross_val_score(model, X, y, cv=5)
        
        metrics = {
            "cv_mean": cv_scores.mean(),
            "cv_std": cv_scores.std()
        }
        mlflow.log_metrics(metrics)
        
        for key, value in metrics.items():
            training_metrics.log_metric(key, value)
        
        with open(model_output.path, 'wb') as f:
            pickle.dump(model, f)
        
        mlflow.sklearn.log_model(model, "model")
        
        print(f"Run ID: {run.info.run_id}")
        print(f"CV Score: {cv_scores.mean():.4f} (+/- {cv_scores.std():.4f})")
```

### Step 2.5: Model Evaluation Component

```python
# components/evaluate_model.py
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Model, Metrics

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["pandas", "scikit-learn"]
)
def evaluate_model(
    model_input: Input[Model],
    test_data: Input[Dataset],
    evaluation_metrics: Output[Metrics]
) -> float:
    """Evaluate model on test data"""
    import pandas as pd
    from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
    import pickle
    
    with open(model_input.path, 'rb') as f:
        model = pickle.load(f)
    
    df = pd.read_csv(test_data.path)
    X_test = df.drop('churn', axis=1)
    y_test = df['churn']
    
    y_pred = model.predict(X_test)
    
    metrics = {
        "accuracy": accuracy_score(y_test, y_pred),
        "precision": precision_score(y_test, y_pred),
        "recall": recall_score(y_test, y_pred),
        "f1_score": f1_score(y_test, y_pred)
    }
    
    for key, value in metrics.items():
        evaluation_metrics.log_metric(key, value)
    
    print(f"Test Metrics: {metrics}")
    
    return metrics["f1_score"]
```

### Step 2.6: Model Registration Component

```python
# components/register_model.py
from kfp import dsl
from kfp.dsl import Input, Model

@dsl.component(
    base_image="python:3.10-slim",
    packages_to_install=["mlflow", "boto3"]
)
def register_model(
    model_input: Input[Model],
    mlflow_tracking_uri: str,
    model_name: str,
    f1_score: float,
    f1_threshold: float = 0.7
) -> str:
    """Register model in MLflow if it meets threshold"""
    import mlflow
    from mlflow.tracking import MlflowClient
    
    if f1_score < f1_threshold:
        print(f"F1 score {f1_score:.4f} below threshold {f1_threshold}")
        return "not_registered"
    
    mlflow.set_tracking_uri(mlflow_tracking_uri)
    client = MlflowClient()
    
    # Register model
    result = mlflow.register_model(
        model_uri=f"file://{model_input.path}",
        name=model_name
    )
    
    # Add description
    client.update_model_version(
        name=model_name,
        version=result.version,
        description=f"F1 Score: {f1_score:.4f}"
    )
    
    # Transition to staging
    client.transition_model_version_stage(
        name=model_name,
        version=result.version,
        stage="Staging"
    )
    
    print(f"Registered {model_name} v{result.version} to Staging")
    
    return f"v{result.version}"
```

## Part 3: Build the Pipeline

```python
# training_pipeline.py
from kfp import dsl
from kfp import compiler

# Import components
from components.load_data import load_data
from components.validate_data import validate_data
from components.feature_engineering import feature_engineering
from components.train_model import train_model
from components.evaluate_model import evaluate_model
from components.register_model import register_model

@dsl.pipeline(
    name="Customer Churn Training Pipeline",
    description="End-to-end ML pipeline with validation and registry"
)
def training_pipeline(
    data_source: str = "sample",
    mlflow_tracking_uri: str = "http://mlflow.mlflow.svc:5000",
    experiment_name: str = "kubeflow-churn-model",
    model_name: str = "churn-model",
    n_estimators: int = 100,
    max_depth: int = 10,
    test_size: float = 0.2,
    f1_threshold: float = 0.7
):
    # Step 1: Load data
    load_task = load_data(data_source=data_source)
    
    # Step 2: Validate data
    validate_task = validate_data(
        input_data=load_task.outputs["output_data"]
    )
    
    # Step 3: Feature engineering (conditional on validation)
    with dsl.Condition(validate_task.output == True):
        feature_task = feature_engineering(
            input_data=validate_task.outputs["validated_data"],
            test_size=test_size
        )
        
        # Step 4: Train model
        train_task = train_model(
            train_data=feature_task.outputs["train_data"],
            mlflow_tracking_uri=mlflow_tracking_uri,
            experiment_name=experiment_name,
            n_estimators=n_estimators,
            max_depth=max_depth
        )
        
        # Step 5: Evaluate model
        evaluate_task = evaluate_model(
            model_input=train_task.outputs["model_output"],
            test_data=feature_task.outputs["test_data"]
        )
        
        # Step 6: Register model
        register_task = register_model(
            model_input=train_task.outputs["model_output"],
            mlflow_tracking_uri=mlflow_tracking_uri,
            model_name=model_name,
            f1_score=evaluate_task.output,
            f1_threshold=f1_threshold
        )

# Compile pipeline
if __name__ == "__main__":
    compiler.Compiler().compile(
        pipeline_func=training_pipeline,
        package_path="training_pipeline.yaml"
    )
    print("Pipeline compiled to training_pipeline.yaml")
```

## Part 4: Run the Pipeline

### Step 4.1: Submit Pipeline

```python
# run_pipeline.py
from kfp.client import Client

client = Client(host="http://localhost:8080")

# Create experiment
experiment = client.create_experiment(
    name="churn-model-training",
    description="Customer churn model training experiments"
)

# Run pipeline
run = client.create_run_from_pipeline_package(
    pipeline_file="training_pipeline.yaml",
    experiment_name="churn-model-training",
    run_name="training-run-001",
    arguments={
        "data_source": "sample",
        "n_estimators": 100,
        "max_depth": 10
    }
)

print(f"Run ID: {run.run_id}")
print(f"Run URL: http://localhost:8080/#/runs/details/{run.run_id}")
```

### Step 4.2: Monitor Pipeline

```bash
# Watch pipeline status
kubectl get workflows -n kubeflow -w

# View logs
kubectl logs -n kubeflow -l workflows.argoproj.io/workflow=<workflow-name> -f
```

## Part 5: Hyperparameter Tuning

```python
# hyperparameter_tuning.py
from kfp.client import Client

client = Client(host="http://localhost:8080")

# Define parameter grid
param_grid = [
    {"n_estimators": 50, "max_depth": 5},
    {"n_estimators": 100, "max_depth": 10},
    {"n_estimators": 200, "max_depth": 15},
    {"n_estimators": 100, "max_depth": 20},
]

# Submit runs
for i, params in enumerate(param_grid):
    run = client.create_run_from_pipeline_package(
        pipeline_file="training_pipeline.yaml",
        experiment_name="hyperparameter-tuning",
        run_name=f"hp-run-{i+1}",
        arguments={
            "data_source": "sample",
            "n_estimators": params["n_estimators"],
            "max_depth": params["max_depth"]
        }
    )
    print(f"Started run {i+1}: {run.run_id}")
```

## Lab Checklist

- [ ] KFP SDK installed and configured
- [ ] All 6 components defined and tested
- [ ] Pipeline compiled successfully
- [ ] Pipeline executed with sample data
- [ ] Validation component correctly gates pipeline
- [ ] Model registered in MLflow
- [ ] Hyperparameter tuning runs completed

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Component fails to start | Check image pull and dependencies |
| MLflow connection error | Verify service DNS and port |
| Artifact not found | Check S3 permissions and paths |
| Pipeline stuck | Check Argo workflow status |

## Summary

You have built a production-ready ML training pipeline that:
- Validates data quality before training
- Tracks experiments with MLflow
- Evaluates models against thresholds
- Registers successful models automatically
