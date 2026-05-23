# Lab 1: Dockerize a Flask Application

## Lab Overview

In this hands-on lab, you will:
1. Create a production-ready Flask application
2. Write an optimized multi-stage Dockerfile
3. Set up Docker Compose with PostgreSQL
4. Implement health checks and proper logging
5. Test the containerized application locally

**Duration**: 60-90 minutes

**Prerequisites**:
- Docker Desktop installed
- Basic Python knowledge
- Terminal/CLI familiarity

---

## Architecture

```
+-------------------------------------------------------------------------+
|                    LOCAL DEVELOPMENT ARCHITECTURE                        |
+-------------------------------------------------------------------------+
|                                                                          |
|   Docker Compose Network: flask-network                                 |
|   +------------------------------------------------------------------+  |
|   |                                                                   |  |
|   |   +------------------+          +------------------+              |  |
|   |   |   flask-app      |          |   postgres       |              |  |
|   |   |   (Python 3.11)  |  ------> |   (PostgreSQL 15)|              |  |
|   |   |                  |  :5432   |                  |              |  |
|   |   |   Port: 5000     |          |   Port: 5432     |              |  |
|   |   +------------------+          +------------------+              |  |
|   |           |                             |                         |  |
|   |           v                             v                         |  |
|   |   +------------------+          +------------------+              |  |
|   |   |   app-logs       |          |   postgres-data  |              |  |
|   |   |   (volume)       |          |   (volume)       |              |  |
|   |   +------------------+          +------------------+              |  |
|   |                                                                   |  |
|   +------------------------------------------------------------------+  |
|                                                                          |
|   Host: http://localhost:5000                                           |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Step 1: Create Project Structure

```bash
# Create project directory
mkdir -p flask-todo-app/{app,tests}
cd flask-todo-app

# Create file structure
touch app/__init__.py
touch app/models.py
touch app/routes.py
touch app/config.py
touch requirements.txt
touch requirements-dev.txt
touch Dockerfile
touch docker-compose.yml
touch .dockerignore
touch .env.example
```

Final structure:
```
flask-todo-app/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── models.py
│   └── routes.py
├── tests/
│   └── test_routes.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── requirements-dev.txt
├── .dockerignore
└── .env.example
```

---

## Step 2: Create the Flask Application

### app/config.py

```python
import os

class Config:
    """Base configuration."""
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-secret-key-change-in-production')
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    
    # Database
    SQLALCHEMY_DATABASE_URI = os.environ.get(
        'DATABASE_URL',
        'postgresql://postgres:postgres@localhost:5432/todoapp'
    )
    
    # Logging
    LOG_LEVEL = os.environ.get('LOG_LEVEL', 'INFO')


class DevelopmentConfig(Config):
    """Development configuration."""
    DEBUG = True
    LOG_LEVEL = 'DEBUG'


class ProductionConfig(Config):
    """Production configuration."""
    DEBUG = False
    
    # Require SECRET_KEY in production
    @property
    def SECRET_KEY(self):
        key = os.environ.get('SECRET_KEY')
        if not key:
            raise ValueError("SECRET_KEY environment variable is required in production")
        return key


class TestingConfig(Config):
    """Testing configuration."""
    TESTING = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///:memory:'


config = {
    'development': DevelopmentConfig,
    'production': ProductionConfig,
    'testing': TestingConfig,
    'default': DevelopmentConfig
}
```

### app/models.py

```python
from datetime import datetime
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


class Todo(db.Model):
    """Todo item model."""
    __tablename__ = 'todos'
    
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    description = db.Column(db.Text, nullable=True)
    completed = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    def to_dict(self):
        """Convert model to dictionary."""
        return {
            'id': self.id,
            'title': self.title,
            'description': self.description,
            'completed': self.completed,
            'created_at': self.created_at.isoformat(),
            'updated_at': self.updated_at.isoformat()
        }
    
    def __repr__(self):
        return f'<Todo {self.id}: {self.title}>'
```

### app/routes.py

```python
from flask import Blueprint, jsonify, request
from app.models import db, Todo

api = Blueprint('api', __name__)


@api.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint for container orchestration."""
    try:
        # Check database connectivity
        db.session.execute('SELECT 1')
        return jsonify({
            'status': 'healthy',
            'database': 'connected'
        }), 200
    except Exception as e:
        return jsonify({
            'status': 'unhealthy',
            'database': 'disconnected',
            'error': str(e)
        }), 503


@api.route('/ready', methods=['GET'])
def readiness_check():
    """Readiness check - is the app ready to receive traffic?"""
    try:
        db.session.execute('SELECT 1')
        return jsonify({'status': 'ready'}), 200
    except Exception:
        return jsonify({'status': 'not ready'}), 503


@api.route('/todos', methods=['GET'])
def get_todos():
    """Get all todos with optional filtering."""
    completed = request.args.get('completed', type=lambda x: x.lower() == 'true')
    
    query = Todo.query
    if completed is not None:
        query = query.filter_by(completed=completed)
    
    todos = query.order_by(Todo.created_at.desc()).all()
    return jsonify({
        'todos': [todo.to_dict() for todo in todos],
        'count': len(todos)
    })


@api.route('/todos', methods=['POST'])
def create_todo():
    """Create a new todo."""
    data = request.get_json()
    
    if not data or 'title' not in data:
        return jsonify({'error': 'Title is required'}), 400
    
    todo = Todo(
        title=data['title'],
        description=data.get('description', '')
    )
    
    db.session.add(todo)
    db.session.commit()
    
    return jsonify(todo.to_dict()), 201


@api.route('/todos/<int:todo_id>', methods=['GET'])
def get_todo(todo_id):
    """Get a specific todo by ID."""
    todo = Todo.query.get_or_404(todo_id)
    return jsonify(todo.to_dict())


@api.route('/todos/<int:todo_id>', methods=['PUT'])
def update_todo(todo_id):
    """Update a todo."""
    todo = Todo.query.get_or_404(todo_id)
    data = request.get_json()
    
    if 'title' in data:
        todo.title = data['title']
    if 'description' in data:
        todo.description = data['description']
    if 'completed' in data:
        todo.completed = data['completed']
    
    db.session.commit()
    return jsonify(todo.to_dict())


@api.route('/todos/<int:todo_id>', methods=['DELETE'])
def delete_todo(todo_id):
    """Delete a todo."""
    todo = Todo.query.get_or_404(todo_id)
    db.session.delete(todo)
    db.session.commit()
    return '', 204
```

### app/__init__.py

```python
import os
import logging
from flask import Flask
from app.config import config
from app.models import db
from app.routes import api


def create_app(config_name=None):
    """Application factory pattern."""
    if config_name is None:
        config_name = os.environ.get('FLASK_ENV', 'default')
    
    app = Flask(__name__)
    app.config.from_object(config[config_name])
    
    # Configure logging
    logging.basicConfig(
        level=getattr(logging, app.config['LOG_LEVEL']),
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    )
    
    # Initialize extensions
    db.init_app(app)
    
    # Register blueprints
    app.register_blueprint(api, url_prefix='/api')
    
    # Create tables
    with app.app_context():
        db.create_all()
    
    app.logger.info(f"Application started in {config_name} mode")
    
    return app


# For gunicorn
app = create_app()
```

### requirements.txt

```
flask==3.0.0
flask-sqlalchemy==3.1.1
psycopg2-binary==2.9.9
gunicorn==21.2.0
```

### requirements-dev.txt

```
-r requirements.txt
pytest==7.4.3
pytest-cov==4.1.0
black==23.11.0
flake8==6.1.0
```

---

## Step 3: Create the Dockerfile (Multi-Stage Build)

### Dockerfile

```dockerfile
# ============================================
# Stage 1: Builder
# Purpose: Install dependencies and build wheels
# ============================================
FROM python:3.11-slim AS builder

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt


# ============================================
# Stage 2: Development
# Purpose: Development environment with dev tools
# ============================================
FROM python:3.11-slim AS development

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_ENV=development

WORKDIR /app

# Install runtime dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install dev dependencies
COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt

# Copy application code
COPY . .

EXPOSE 5000

# Development server with hot reload
CMD ["flask", "run", "--host=0.0.0.0", "--port=5000", "--reload"]


# ============================================
# Stage 3: Production
# Purpose: Minimal, secure production image
# ============================================
FROM python:3.11-slim AS production

# Labels for container metadata
LABEL maintainer="devops@company.com" \
      version="1.0" \
      description="Flask Todo API"

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_ENV=production \
    # Gunicorn settings
    GUNICORN_WORKERS=4 \
    GUNICORN_THREADS=2 \
    GUNICORN_TIMEOUT=30

WORKDIR /app

# Install runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/* \
    # Create non-root user
    && useradd --create-home --shell /bin/bash appuser \
    && chown -R appuser:appuser /app

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy application code
COPY --chown=appuser:appuser app/ ./app/
COPY --chown=appuser:appuser requirements.txt .

# Switch to non-root user
USER appuser

# Expose port
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:5000/api/health || exit 1

# Production server
CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:5000 --workers ${GUNICORN_WORKERS} --threads ${GUNICORN_THREADS} --timeout ${GUNICORN_TIMEOUT} --access-logfile - --error-logfile - 'app:app'"]
```

### .dockerignore

```
# Git
.git
.gitignore

# Python
__pycache__
*.pyc
*.pyo
*.pyd
.Python
venv/
.venv/
*.egg-info/
.pytest_cache/
.coverage
htmlcov/
.mypy_cache/

# IDE
.idea/
.vscode/
*.swp
*.swo

# Docker
Dockerfile*
docker-compose*.yml
.docker/

# Documentation
*.md
docs/

# Local config
.env
.env.*
*.local

# Tests (not needed in production)
tests/
pytest.ini
setup.cfg

# Misc
.DS_Store
*.log
```

---

## Step 4: Create Docker Compose Configuration

### docker-compose.yml

```yaml
version: '3.8'

services:
  # Flask Application
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: development  # Use 'production' for prod builds
    container_name: flask-todo-app
    ports:
      - "5000:5000"
    environment:
      - FLASK_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/todoapp
      - SECRET_KEY=dev-secret-key-change-in-production
      - LOG_LEVEL=DEBUG
    volumes:
      # Bind mount for hot reload in development
      - ./app:/app/app:ro
      - app-logs:/app/logs
    depends_on:
      db:
        condition: service_healthy
    networks:
      - flask-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  # PostgreSQL Database
  db:
    image: postgres:15-alpine
    container_name: flask-todo-db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: todoapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    ports:
      - "5432:5432"  # Expose for local development tools
    networks:
      - flask-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d todoapp"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  # pgAdmin for database management (optional, development only)
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: flask-todo-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin
      PGADMIN_CONFIG_SERVER_MODE: 'False'
    ports:
      - "5050:80"
    depends_on:
      - db
    networks:
      - flask-network
    profiles:
      - tools  # Only start with: docker compose --profile tools up

networks:
  flask-network:
    driver: bridge

volumes:
  postgres-data:
  app-logs:
```

### docker-compose.prod.yml (Production Override)

```yaml
version: '3.8'

services:
  app:
    build:
      target: production
    environment:
      - FLASK_ENV=production
      - LOG_LEVEL=INFO
    volumes:
      # Remove bind mount in production
      - app-logs:/app/logs
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M

  db:
    ports: []  # Don't expose database port in production
```

### init-db.sql (Optional initialization script)

```sql
-- Create extension for UUID support (optional)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Any initial setup can go here
-- The Flask app will create tables via SQLAlchemy
```

### .env.example

```bash
# Flask Configuration
FLASK_ENV=development
SECRET_KEY=your-secret-key-here

# Database
DATABASE_URL=postgresql://postgres:postgres@db:5432/todoapp

# Logging
LOG_LEVEL=DEBUG

# Gunicorn (production)
GUNICORN_WORKERS=4
GUNICORN_THREADS=2
GUNICORN_TIMEOUT=30
```

---

## Step 5: Build and Run

### Development Mode

```bash
# Build and start all services
docker compose up -d --build

# View logs
docker compose logs -f app

# Check service status
docker compose ps

# View app logs only
docker compose logs -f app
```

### Production Mode

```bash
# Build and run with production config
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# Or build production image directly
docker build --target production -t flask-todo-app:1.0 .
```

### Verify the Application

```bash
# Check health endpoint
curl http://localhost:5000/api/health

# Expected response:
# {"database":"connected","status":"healthy"}

# Check readiness
curl http://localhost:5000/api/ready
```

---

## Step 6: Test the API

### Create a Todo

```bash
curl -X POST http://localhost:5000/api/todos \
    -H "Content-Type: application/json" \
    -d '{"title": "Learn Docker", "description": "Complete the Docker fundamentals lab"}'

# Response:
# {
#   "id": 1,
#   "title": "Learn Docker",
#   "description": "Complete the Docker fundamentals lab",
#   "completed": false,
#   "created_at": "2024-01-15T10:30:00",
#   "updated_at": "2024-01-15T10:30:00"
# }
```

### List All Todos

```bash
curl http://localhost:5000/api/todos

# Response:
# {
#   "todos": [...],
#   "count": 1
# }
```

### Update a Todo

```bash
curl -X PUT http://localhost:5000/api/todos/1 \
    -H "Content-Type: application/json" \
    -d '{"completed": true}'
```

### Delete a Todo

```bash
curl -X DELETE http://localhost:5000/api/todos/1
```

---

## Step 7: Inspect and Debug

### View Container Details

```bash
# List running containers
docker ps

# Inspect container
docker inspect flask-todo-app

# View resource usage
docker stats flask-todo-app

# Execute shell in container
docker exec -it flask-todo-app /bin/bash

# View container logs
docker logs flask-todo-app --tail 100 -f
```

### Database Operations

```bash
# Connect to PostgreSQL
docker exec -it flask-todo-db psql -U postgres -d todoapp

# Inside psql:
\dt                    # List tables
SELECT * FROM todos;   # Query todos
\q                     # Exit
```

### Image Analysis

```bash
# View image layers
docker history flask-todo-app:latest

# Check image size
docker images flask-todo-app

# Compare builder vs production size
docker build --target builder -t flask-todo-app:builder .
docker build --target production -t flask-todo-app:production .
docker images | grep flask-todo-app
```

---

## Step 8: Clean Up

```bash
# Stop all services
docker compose down

# Stop and remove volumes (WARNING: deletes data)
docker compose down -v

# Remove unused images
docker image prune -a

# Full cleanup
docker system prune -a --volumes
```

---

## Verification Checklist

Before moving to Lab 2, verify:

- [ ] Application starts without errors
- [ ] Health check endpoint returns 200
- [ ] Can create, read, update, delete todos
- [ ] Database persists data across container restarts
- [ ] Hot reload works in development mode
- [ ] Production build is smaller than development
- [ ] Container runs as non-root user (production)

```bash
# Verify non-root user
docker exec flask-todo-app whoami
# Should output: appuser

# Verify image sizes
docker images | grep flask-todo-app
# Production should be ~200MB, builder ~500MB+
```

---

## Common Issues and Solutions

### Issue: Database connection refused

```bash
# Check if database is healthy
docker compose ps

# View database logs
docker compose logs db

# Ensure depends_on with health check is working
```

### Issue: Permission denied on volumes

```bash
# Fix ownership
sudo chown -R $USER:$USER ./app

# Or use user mapping in docker-compose
```

### Issue: Changes not reflecting (hot reload)

```bash
# Ensure volume mount is correct
docker compose config | grep volumes

# Restart with fresh build
docker compose down && docker compose up -d --build
```

---

## Summary

In this lab, you learned:

| Skill | What You Did |
|-------|--------------|
| **Multi-stage builds** | Created builder, development, and production stages |
| **Docker Compose** | Orchestrated Flask + PostgreSQL + pgAdmin |
| **Health checks** | Implemented /health and /ready endpoints |
| **Volume management** | Used named volumes for persistence |
| **Security** | Ran container as non-root user |
| **Best practices** | Used .dockerignore, layer caching, slim images |

---

## Next Lab

In **Lab 2**, we'll deploy this application to **AWS ECS Fargate** with:
- Application Load Balancer
- AWS Secrets Manager for credentials
- CloudWatch for logging
- Auto-scaling based on CPU utilization
