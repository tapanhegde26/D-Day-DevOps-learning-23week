# MLflow and DVC: Experiment Tracking and Data Versioning

## Introduction

MLflow and DVC are two essential tools in the MLOps toolkit. MLflow handles experiment tracking and model registry, while DVC manages data versioning. Together, they provide complete lineage tracking for ML projects.

## Part 1: MLflow

### What is MLflow?

MLflow is an open-source platform for managing the ML lifecycle, including:
- **Tracking**: Record experiments (parameters, metrics, artifacts)
- **Projects**: Package ML code for reproducibility
- **Models**: Deploy models to various platforms
- **Registry**: Centralized model store with versioning

### MLflow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      MLflow Architecture                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    MLflow Tracking Server                 │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │   │
│  │  │  REST API   │  │   Web UI    │  │  Python API │      │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│              ┌───────────────┼───────────────┐                  │
│              ▼               ▼               ▼                  │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │  Backend Store  │ │ Artifact Store  │ │  Model Registry │   │
│  │  (PostgreSQL)   │ │     (S3)        │ │   (PostgreSQL)  │   │
│  │                 │ │                 │ │                 │   │
│  │  - Experiments  │ │  - Models       │ │  - Versions     │   │
│  │  - Runs         │ │  - Plots        │ │  - Stages       │   │
│  │  - Parameters   │ │  - Data samples │ │  - Transitions  │   │
│  │  - Metrics      │ │  - Configs      │ │  - Annotations  │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### MLflow Tracking Concepts

| Concept | Description |
|---------|-------------|
| **Experiment** | Collection of related runs (e.g., "customer-churn-model") |
| **Run** | Single execution of ML code |
| **Parameter** | Input configuration (hyperparameters) |
| **Metric** | Output measurement (accuracy, loss) |
| **Artifact** | Output file (model, plot, data) |
| **Tag** | Key-value metadata for organization |

### Setting Up MLflow Tracking

```python
# mlflow_config.py
import mlflow
import os

def configure_mlflow():
    """Configure MLflow tracking"""
    
    # Set tracking URI (server or local)
    tracking_uri = os.getenv(
        "MLFLOW_TRACKING_URI",
        "http://mlflow.ml-platform.svc:5000"
    )
    mlflow.set_tracking_uri(tracking_uri)
    
    # Set default artifact location
    artifact_location = os.getenv(
        "MLFLOW_ARTIFACT_ROOT",
        "s3://ml-platform-bucket/mlflow-artifacts"
    )
    
    return tracking_uri, artifact_location

# Usage
tracking_uri, artifact_location = configure_mlflow()
print(f"MLflow tracking: {tracking_uri}")
```

### Experiment Tracking Example

```python
# train_model.py
import mlflow
import mlflow.sklearn
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.metrics import (
    accuracy_score, precision_score, recall_score, 
    f1_score, roc_auc_score, confusion_matrix
)
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np
import json

def train_with_tracking(X, y, experiment_name, run_name=None):
    """Train model with comprehensive MLflow tracking"""
    
    # Set experiment
    mlflow.set_experiment(experiment_name)
    
    # Split data
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42, stratify=y
    )
    
    with mlflow.start_run(run_name=run_name):
        # Log data info
        mlflow.log_params({
            "data_rows": len(X),
            "data_features": X.shape[1],
            "train_size": len(X_train),
            "test_size": len(X_test),
            "positive_class_ratio": y.mean()
        })
        
        # Define hyperparameters
        params = {
            "n_estimators": 100,
            "max_depth": 10,
            "min_samples_split": 5,
            "min_samples_leaf": 2,
            "max_features": "sqrt",
            "random_state": 42,
            "n_jobs": -1
        }
        mlflow.log_params(params)
        
        # Train model
        model = RandomForestClassifier(**params)
        model.fit(X_train, y_train)
        
        # Cross-validation
        cv_scores = cross_val_score(model, X_train, y_train, cv=5)
        mlflow.log_metrics({
            "cv_mean": cv_scores.mean(),
            "cv_std": cv_scores.std()
        })
        
        # Predictions
        y_pred = model.predict(X_test)
        y_prob = model.predict_proba(X_test)[:, 1]
        
        # Calculate metrics
        metrics = {
            "accuracy": accuracy_score(y_test, y_pred),
            "precision": precision_score(y_test, y_pred),
            "recall": recall_score(y_test, y_pred),
            "f1_score": f1_score(y_test, y_pred),
            "roc_auc": roc_auc_score(y_test, y_prob)
        }
        mlflow.log_metrics(metrics)
        
        # Log confusion matrix as artifact
        cm = confusion_matrix(y_test, y_pred)
        plt.figure(figsize=(8, 6))
        sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
        plt.title('Confusion Matrix')
        plt.ylabel('Actual')
        plt.xlabel('Predicted')
        plt.savefig('confusion_matrix.png')
        mlflow.log_artifact('confusion_matrix.png')
        plt.close()
        
        # Log feature importance
        feature_importance = pd.DataFrame({
            'feature': X.columns,
            'importance': model.feature_importances_
        }).sort_values('importance', ascending=False)
        
        plt.figure(figsize=(10, 8))
        sns.barplot(data=feature_importance.head(20), x='importance', y='feature')
        plt.title('Top 20 Feature Importances')
        plt.tight_layout()
        plt.savefig('feature_importance.png')
        mlflow.log_artifact('feature_importance.png')
        plt.close()
        
        # Log model
        mlflow.sklearn.log_model(
            model,
            "model",
            registered_model_name=f"{experiment_name}-model"
        )
        
        # Log tags
        mlflow.set_tags({
            "model_type": "RandomForest",
            "framework": "sklearn",
            "task": "classification",
            "author": "ml-platform"
        })
        
        # Get run info
        run_id = mlflow.active_run().info.run_id
        
        print(f"Run ID: {run_id}")
        print(f"Metrics: {json.dumps(metrics, indent=2)}")
        
        return model, metrics, run_id

# Example usage
if __name__ == "__main__":
    # Load sample data
    from sklearn.datasets import make_classification
    
    X, y = make_classification(
        n_samples=10000,
        n_features=20,
        n_informative=15,
        n_redundant=5,
        random_state=42
    )
    X = pd.DataFrame(X, columns=[f"feature_{i}" for i in range(20)])
    
    model, metrics, run_id = train_with_tracking(
        X, y,
        experiment_name="customer-churn",
        run_name="rf-baseline-v1"
    )
```

### MLflow Model Registry

```python
# model_registry.py
import mlflow
from mlflow.tracking import MlflowClient

class ModelRegistryManager:
    def __init__(self, tracking_uri):
        mlflow.set_tracking_uri(tracking_uri)
        self.client = MlflowClient()
    
    def register_model(self, run_id, model_name, artifact_path="model"):
        """Register a model from a run"""
        model_uri = f"runs:/{run_id}/{artifact_path}"
        
        result = mlflow.register_model(
            model_uri=model_uri,
            name=model_name
        )
        
        print(f"Registered model: {model_name} version {result.version}")
        return result
    
    def transition_model_stage(self, model_name, version, stage):
        """Transition model to a new stage"""
        valid_stages = ["None", "Staging", "Production", "Archived"]
        if stage not in valid_stages:
            raise ValueError(f"Stage must be one of {valid_stages}")
        
        self.client.transition_model_version_stage(
            name=model_name,
            version=version,
            stage=stage
        )
        
        print(f"Transitioned {model_name} v{version} to {stage}")
    
    def get_latest_version(self, model_name, stage=None):
        """Get latest model version, optionally filtered by stage"""
        if stage:
            versions = self.client.get_latest_versions(
                model_name, stages=[stage]
            )
        else:
            versions = self.client.get_latest_versions(model_name)
        
        if not versions:
            return None
        
        return versions[0]
    
    def compare_models(self, model_name, version1, version2):
        """Compare metrics between two model versions"""
        v1 = self.client.get_model_version(model_name, version1)
        v2 = self.client.get_model_version(model_name, version2)
        
        run1 = self.client.get_run(v1.run_id)
        run2 = self.client.get_run(v2.run_id)
        
        comparison = {
            "version_1": {
                "version": version1,
                "metrics": run1.data.metrics,
                "params": run1.data.params
            },
            "version_2": {
                "version": version2,
                "metrics": run2.data.metrics,
                "params": run2.data.params
            }
        }
        
        return comparison
    
    def load_production_model(self, model_name):
        """Load the production model"""
        model_uri = f"models:/{model_name}/Production"
        model = mlflow.pyfunc.load_model(model_uri)
        return model
    
    def add_model_description(self, model_name, version, description):
        """Add description to a model version"""
        self.client.update_model_version(
            name=model_name,
            version=version,
            description=description
        )

# Usage example
if __name__ == "__main__":
    manager = ModelRegistryManager("http://mlflow:5000")
    
    # Register model from run
    result = manager.register_model(
        run_id="abc123",
        model_name="customer-churn-model"
    )
    
    # Add description
    manager.add_model_description(
        model_name="customer-churn-model",
        version=result.version,
        description="Random Forest baseline model with 85% accuracy"
    )
    
    # Promote to staging
    manager.transition_model_stage(
        model_name="customer-churn-model",
        version=result.version,
        stage="Staging"
    )
    
    # After validation, promote to production
    manager.transition_model_stage(
        model_name="customer-churn-model",
        version=result.version,
        stage="Production"
    )
```

### MLflow Projects

```yaml
# MLproject file
name: customer-churn-training

conda_env: conda.yaml

entry_points:
  main:
    parameters:
      data_path: {type: string, default: "data/training.csv"}
      n_estimators: {type: int, default: 100}
      max_depth: {type: int, default: 10}
      test_size: {type: float, default: 0.2}
    command: "python train.py --data-path {data_path} --n-estimators {n_estimators} --max-depth {max_depth} --test-size {test_size}"
  
  validate:
    parameters:
      model_uri: {type: string}
      data_path: {type: string}
    command: "python validate.py --model-uri {model_uri} --data-path {data_path}"
```

```yaml
# conda.yaml
name: customer-churn
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.10
  - pip
  - pip:
    - mlflow>=2.0
    - scikit-learn>=1.0
    - pandas>=1.5
    - numpy>=1.23
    - matplotlib>=3.6
    - seaborn>=0.12
```

### Running MLflow Projects

```bash
# Run locally
mlflow run . -P n_estimators=200 -P max_depth=15

# Run from Git repository
mlflow run https://github.com/org/ml-project.git -P data_path=s3://bucket/data.csv

# Run with specific entry point
mlflow run . -e validate -P model_uri=models:/customer-churn/Production
```

## Part 2: DVC (Data Version Control)

### What is DVC?

DVC extends Git to handle large files, datasets, and ML models. It provides:
- **Data versioning**: Track large files without bloating Git
- **Pipeline management**: Define and reproduce ML pipelines
- **Experiment tracking**: Compare experiments across branches
- **Remote storage**: Store data in S3, GCS, Azure, etc.

### DVC Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       DVC Architecture                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Local Repository                                                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  .git/                    .dvc/                          │   │
│  │  ├── objects/             ├── cache/                     │   │
│  │  ├── refs/                │   └── files/md5/             │   │
│  │  └── ...                  ├── config                     │   │
│  │                           └── .gitignore                 │   │
│  │                                                          │   │
│  │  data/                    data.dvc                       │   │
│  │  └── training.csv  ◀────  (tracked by DVC)              │   │
│  │                                                          │   │
│  │  models/                  models.dvc                     │   │
│  │  └── model.pkl     ◀────  (tracked by DVC)              │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    Remote Storage                         │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐     │   │
│  │  │   S3    │  │   GCS   │  │  Azure  │  │   SSH   │     │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### DVC Setup and Configuration

```bash
# Initialize DVC in a Git repository
cd ml-project
dvc init

# Configure remote storage (S3)
dvc remote add -d myremote s3://ml-platform-bucket/dvc-store

# Configure AWS credentials (if not using IAM roles)
dvc remote modify myremote access_key_id ${AWS_ACCESS_KEY_ID}
dvc remote modify myremote secret_access_key ${AWS_SECRET_ACCESS_KEY}

# Or use IAM role (recommended for EKS)
dvc remote modify myremote profile default

# Set cache location (optional)
dvc cache dir /mnt/dvc-cache
```

### Tracking Data with DVC

```bash
# Add a large dataset
dvc add data/training_data.csv

# This creates:
# - data/training_data.csv.dvc (metadata file, tracked by Git)
# - data/.gitignore (ignores the actual data file)

# Commit the .dvc file to Git
git add data/training_data.csv.dvc data/.gitignore
git commit -m "Add training data v1"

# Push data to remote storage
dvc push

# Pull data on another machine
dvc pull
```

### DVC File Structure

```yaml
# data/training_data.csv.dvc
outs:
- md5: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
  size: 1073741824
  path: training_data.csv
```

### DVC Pipelines

```yaml
# dvc.yaml - Define ML pipeline
stages:
  prepare:
    cmd: python src/prepare.py --input data/raw --output data/prepared
    deps:
      - src/prepare.py
      - data/raw
    params:
      - prepare.split_ratio
      - prepare.seed
    outs:
      - data/prepared

  featurize:
    cmd: python src/featurize.py --input data/prepared --output data/features
    deps:
      - src/featurize.py
      - data/prepared
    params:
      - featurize.max_features
      - featurize.ngrams
    outs:
      - data/features

  train:
    cmd: python src/train.py --features data/features --model models/model.pkl
    deps:
      - src/train.py
      - data/features
    params:
      - train.n_estimators
      - train.max_depth
      - train.min_samples_split
    outs:
      - models/model.pkl
    metrics:
      - metrics/train_metrics.json:
          cache: false

  evaluate:
    cmd: python src/evaluate.py --model models/model.pkl --test data/features/test
    deps:
      - src/evaluate.py
      - models/model.pkl
      - data/features/test
    metrics:
      - metrics/eval_metrics.json:
          cache: false
    plots:
      - plots/confusion_matrix.png
      - plots/roc_curve.png
```

```yaml
# params.yaml - Pipeline parameters
prepare:
  split_ratio: 0.2
  seed: 42

featurize:
  max_features: 1000
  ngrams: 2

train:
  n_estimators: 100
  max_depth: 10
  min_samples_split: 5
```

### Running DVC Pipelines

```bash
# Run entire pipeline
dvc repro

# Run specific stage
dvc repro train

# Force re-run even if dependencies haven't changed
dvc repro -f

# Run pipeline with different parameters
dvc repro -P train.n_estimators=200

# Show pipeline DAG
dvc dag

# Show pipeline status
dvc status
```

### DVC Experiments

```bash
# Run experiment with modified parameters
dvc exp run -S train.n_estimators=200 -S train.max_depth=15

# List experiments
dvc exp show

# Compare experiments
dvc exp diff exp-abc123 exp-def456

# Apply experiment to workspace
dvc exp apply exp-abc123

# Create branch from experiment
dvc exp branch exp-abc123 feature/improved-model

# Remove experiments
dvc exp remove exp-abc123
```

### DVC Metrics and Plots

```bash
# Show metrics
dvc metrics show

# Compare metrics across experiments
dvc metrics diff

# Show plots
dvc plots show

# Compare plots
dvc plots diff
```

## Part 3: Integrating MLflow and DVC

### Combined Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                  MLflow + DVC Integration                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Git Repository                                                  │
│  ├── Code (tracked by Git)                                      │
│  ├── .dvc files (tracked by Git)                                │
│  └── params.yaml (tracked by Git)                               │
│                                                                  │
│  DVC Remote (S3)                                                │
│  ├── Training data                                              │
│  ├── Processed features                                         │
│  └── Large artifacts                                            │
│                                                                  │
│  MLflow Server                                                  │
│  ├── Experiment runs                                            │
│  ├── Parameters & metrics                                       │
│  ├── Model artifacts                                            │
│  └── Model registry                                             │
│                                                                  │
│  Workflow:                                                      │
│  1. DVC tracks data versions                                    │
│  2. DVC pipeline runs training                                  │
│  3. MLflow logs experiments                                     │
│  4. MLflow registers models                                     │
│  5. Git commits reference both                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Integration Script

```python
# train_with_dvc_mlflow.py
import mlflow
import dvc.api
import yaml
import json
from pathlib import Path

def load_dvc_params():
    """Load parameters from DVC params.yaml"""
    with open("params.yaml", "r") as f:
        return yaml.safe_load(f)

def get_data_version():
    """Get current DVC data version"""
    import subprocess
    result = subprocess.run(
        ["git", "log", "-1", "--format=%H", "--", "data/training.csv.dvc"],
        capture_output=True, text=True
    )
    return result.stdout.strip()[:8]

def train_model():
    """Train model with DVC data and MLflow tracking"""
    
    # Load DVC-tracked data
    data_url = dvc.api.get_url(
        path="data/training.csv",
        repo=".",
        rev="HEAD"
    )
    
    # Load parameters
    params = load_dvc_params()
    
    # Get data version for tracking
    data_version = get_data_version()
    
    # Set up MLflow
    mlflow.set_experiment("customer-churn")
    
    with mlflow.start_run():
        # Log data lineage
        mlflow.log_params({
            "data_version": data_version,
            "data_url": data_url
        })
        
        # Log training parameters
        mlflow.log_params(params["train"])
        
        # Load data
        import pandas as pd
        df = pd.read_csv("data/training.csv")
        
        # Train model (simplified)
        from sklearn.ensemble import RandomForestClassifier
        from sklearn.model_selection import train_test_split
        
        X = df.drop("target", axis=1)
        y = df["target"]
        X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
        
        model = RandomForestClassifier(**params["train"])
        model.fit(X_train, y_train)
        
        # Evaluate
        accuracy = model.score(X_test, y_test)
        mlflow.log_metric("accuracy", accuracy)
        
        # Log model
        mlflow.sklearn.log_model(model, "model")
        
        # Save metrics for DVC
        metrics = {"accuracy": accuracy}
        Path("metrics").mkdir(exist_ok=True)
        with open("metrics/train_metrics.json", "w") as f:
            json.dump(metrics, f)
        
        print(f"Training complete. Accuracy: {accuracy:.4f}")
        print(f"Data version: {data_version}")
        print(f"MLflow run ID: {mlflow.active_run().info.run_id}")

if __name__ == "__main__":
    train_model()
```

### CI/CD Integration

```yaml
# .github/workflows/ml-pipeline.yaml
name: ML Pipeline

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'params.yaml'
      - 'dvc.yaml'
  pull_request:
    branches: [main]

jobs:
  train:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        pip install dvc[s3] mlflow scikit-learn pandas
    
    - name: Configure DVC
      run: |
        dvc remote modify myremote access_key_id ${{ secrets.AWS_ACCESS_KEY_ID }}
        dvc remote modify myremote secret_access_key ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    
    - name: Pull data
      run: dvc pull
    
    - name: Run pipeline
      env:
        MLFLOW_TRACKING_URI: ${{ secrets.MLFLOW_TRACKING_URI }}
      run: dvc repro
    
    - name: Push results
      if: github.ref == 'refs/heads/main'
      run: |
        dvc push
        git add dvc.lock metrics/
        git commit -m "Update pipeline results [skip ci]" || true
        git push
```

## Best Practices

### MLflow Best Practices

1. **Organize experiments logically**
   ```python
   # Use hierarchical experiment names
   mlflow.set_experiment("project/team/model-type")
   ```

2. **Log comprehensive metadata**
   ```python
   mlflow.set_tags({
       "team": "ml-platform",
       "environment": "production",
       "data_source": "warehouse",
       "git_commit": os.getenv("GIT_COMMIT")
   })
   ```

3. **Use model signatures**
   ```python
   from mlflow.models.signature import infer_signature
   
   signature = infer_signature(X_train, model.predict(X_train))
   mlflow.sklearn.log_model(model, "model", signature=signature)
   ```

4. **Implement model validation before promotion**
   ```python
   def validate_before_promotion(model_name, version):
       model = mlflow.pyfunc.load_model(f"models:/{model_name}/{version}")
       # Run validation tests
       assert model.predict(test_data).shape[0] == len(test_data)
       # Check performance thresholds
       accuracy = evaluate_model(model, test_data)
       assert accuracy >= 0.85, f"Accuracy {accuracy} below threshold"
   ```

### DVC Best Practices

1. **Use meaningful remote names**
   ```bash
   dvc remote add production s3://prod-bucket/dvc
   dvc remote add staging s3://staging-bucket/dvc
   ```

2. **Version data with Git tags**
   ```bash
   git tag -a "data-v1.0" -m "Initial training dataset"
   dvc push
   ```

3. **Use DVC plots for experiment comparison**
   ```yaml
   # dvc.yaml
   plots:
     - plots/metrics.csv:
         x: epoch
         y: loss
   ```

4. **Implement data validation in pipelines**
   ```yaml
   stages:
     validate_data:
       cmd: python src/validate_data.py
       deps:
         - data/raw
       outs:
         - data/validated
       metrics:
         - metrics/data_quality.json
   ```

## Summary

| Tool | Primary Use | Storage | Versioning |
|------|-------------|---------|------------|
| **MLflow** | Experiments, models | PostgreSQL + S3 | Run-based |
| **DVC** | Data, pipelines | S3/GCS/Azure | Git-based |
| **Git** | Code, configs | Git server | Commit-based |

Together, MLflow and DVC provide complete lineage tracking:
- **Code**: Git tracks source code changes
- **Data**: DVC tracks dataset versions
- **Experiments**: MLflow tracks training runs
- **Models**: MLflow Registry manages model lifecycle

This combination enables reproducible ML workflows where any model can be traced back to its exact code, data, and parameters.
