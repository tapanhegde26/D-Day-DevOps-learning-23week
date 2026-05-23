# Microservices Design Patterns

## Table of Contents
1. [Domain-Driven Design Fundamentals](#domain-driven-design-fundamentals)
2. [Bounded Contexts](#bounded-contexts)
3. [Inter-Service Communication](#inter-service-communication)
4. [Kubernetes Network Policies](#kubernetes-network-policies)
5. [Service Discovery](#service-discovery)

---

## Domain-Driven Design Fundamentals

### What is DDD?

Domain-Driven Design (DDD) is a software development approach that focuses on modeling software to match a domain according to input from domain experts.

### Core Concepts

```
┌─────────────────────────────────────────────────────────────────┐
│                    DDD Building Blocks                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Strategic Design              Tactical Design                   │
│  ─────────────────            ────────────────                  │
│  • Bounded Contexts           • Entities                        │
│  • Context Maps               • Value Objects                   │
│  • Ubiquitous Language        • Aggregates                      │
│  • Subdomains                 • Domain Events                   │
│                               • Repositories                     │
│                               • Services                         │
└─────────────────────────────────────────────────────────────────┘
```

### Entities vs Value Objects

```yaml
# Entity: Has identity, mutable
apiVersion: v1
kind: ConfigMap
metadata:
  name: entity-example
data:
  description: |
    Entity Example: User
    - Has unique ID (identity)
    - Properties can change
    - Equality based on ID
    
    class User:
      id: UUID          # Identity
      email: string     # Can change
      name: string      # Can change

# Value Object: No identity, immutable
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: value-object-example
data:
  description: |
    Value Object Example: Address
    - No unique ID
    - Immutable
    - Equality based on all properties
    
    class Address:
      street: string
      city: string
      zipCode: string
```

### Aggregates

An aggregate is a cluster of domain objects treated as a single unit.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Order Aggregate                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                 Order (Aggregate Root)                   │    │
│  │  ─────────────────────────────────────────────────────  │    │
│  │  • orderId: UUID                                        │    │
│  │  • customerId: UUID                                     │    │
│  │  • status: OrderStatus                                  │    │
│  │  • totalAmount: Money                                   │    │
│  │                                                          │    │
│  │  ┌─────────────────┐  ┌─────────────────┐              │    │
│  │  │   OrderItem     │  │   OrderItem     │              │    │
│  │  │  ───────────    │  │  ───────────    │              │    │
│  │  │  productId      │  │  productId      │              │    │
│  │  │  quantity       │  │  quantity       │              │    │
│  │  │  price          │  │  price          │              │    │
│  │  └─────────────────┘  └─────────────────┘              │    │
│  │                                                          │    │
│  │  ┌─────────────────────────────────────┐                │    │
│  │  │      ShippingAddress (Value Object)  │                │    │
│  │  └─────────────────────────────────────┘                │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  Rules:                                                          │
│  • All access through Aggregate Root                            │
│  • Transactional consistency within aggregate                   │
│  • Reference other aggregates by ID only                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Bounded Contexts

### Definition

A Bounded Context is a logical boundary within which a particular domain model is defined and applicable.

### E-Commerce Bounded Contexts

```
┌─────────────────────────────────────────────────────────────────────┐
│                    E-Commerce Domain                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐ │
│  │  Product Catalog │    │  Order Management │    │   Inventory   │ │
│  │     Context      │    │      Context      │    │    Context    │ │
│  ├──────────────────┤    ├──────────────────┤    ├───────────────┤ │
│  │ • Product        │    │ • Order          │    │ • StockItem   │ │
│  │ • Category       │    │ • OrderItem      │    │ • Warehouse   │ │
│  │ • ProductVariant │    │ • Customer       │    │ • Reservation │ │
│  │ • Price          │    │ • ShippingInfo   │    │ • Movement    │ │
│  └──────────────────┘    └──────────────────┘    └───────────────┘ │
│           │                      │                      │          │
│           └──────────────────────┼──────────────────────┘          │
│                                  │                                  │
│  ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐ │
│  │     Payment      │    │     Shipping     │    │   Customer    │ │
│  │     Context      │    │     Context      │    │    Context    │ │
│  ├──────────────────┤    ├──────────────────┤    ├───────────────┤ │
│  │ • Payment        │    │ • Shipment       │    │ • Customer    │ │
│  │ • Transaction    │    │ • Carrier        │    │ • Address     │ │
│  │ • Refund         │    │ • TrackingInfo   │    │ • Preferences │ │
│  │ • PaymentMethod  │    │ • DeliverySlot   │    │ • LoyaltyPts  │ │
│  └──────────────────┘    └──────────────────┘    └───────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Context Mapping Patterns

```yaml
# Context Map relationships
apiVersion: v1
kind: ConfigMap
metadata:
  name: context-map-patterns
data:
  patterns: |
    1. Partnership
       - Two teams cooperate on integration
       - Shared success/failure
       
    2. Shared Kernel
       - Shared subset of domain model
       - Both teams can modify
       
    3. Customer-Supplier
       - Upstream (supplier) provides
       - Downstream (customer) consumes
       
    4. Conformist
       - Downstream conforms to upstream model
       - No translation layer
       
    5. Anti-Corruption Layer (ACL)
       - Translation layer protects domain
       - Isolates from external models
       
    6. Open Host Service
       - Well-defined protocol/API
       - Multiple consumers
       
    7. Published Language
       - Shared language for integration
       - Often JSON/XML schemas
```

### Kubernetes Namespace per Bounded Context

```yaml
# Namespace for Product Catalog Context
apiVersion: v1
kind: Namespace
metadata:
  name: product-catalog
  labels:
    bounded-context: product-catalog
    team: catalog-team
---
# Namespace for Order Management Context
apiVersion: v1
kind: Namespace
metadata:
  name: order-management
  labels:
    bounded-context: order-management
    team: orders-team
---
# Namespace for Payment Context
apiVersion: v1
kind: Namespace
metadata:
  name: payment
  labels:
    bounded-context: payment
    team: payments-team
---
# Namespace for Inventory Context
apiVersion: v1
kind: Namespace
metadata:
  name: inventory
  labels:
    bounded-context: inventory
    team: warehouse-team
```

---

## Inter-Service Communication

### Communication Patterns Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│              Inter-Service Communication Patterns                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Synchronous                      Asynchronous                       │
│  ────────────                     ────────────                       │
│                                                                      │
│  ┌─────────┐  REST   ┌─────────┐  ┌─────────┐ Event  ┌─────────┐   │
│  │Service A│────────▶│Service B│  │Service A│───────▶│  Queue  │   │
│  └─────────┘         └─────────┘  └─────────┘        └────┬────┘   │
│       │                                                    │        │
│       │              ┌─────────┐                    ┌──────▼──────┐ │
│       │    gRPC      │Service B│                    │  Service B  │ │
│       └─────────────▶│         │                    │  Service C  │ │
│                      └─────────┘                    │  Service D  │ │
│                                                     └─────────────┘ │
│  Pros:                            Pros:                             │
│  • Simple                         • Loose coupling                  │
│  • Immediate response             • Better resilience               │
│  • Easy debugging                 • Scalability                     │
│                                                                      │
│  Cons:                            Cons:                             │
│  • Tight coupling                 • Complexity                      │
│  • Cascading failures             • Eventual consistency            │
│  • Latency accumulation           • Debugging difficulty            │
└─────────────────────────────────────────────────────────────────────┘
```

### REST Communication

```yaml
# Product Service - REST API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: product-catalog
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
      - name: product-service
        image: myregistry/product-service:v1.0.0
        ports:
        - containerPort: 8080
          name: http
        env:
        - name: SERVER_PORT
          value: "8080"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: product-db-credentials
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: product-catalog
spec:
  selector:
    app: product-service
  ports:
  - port: 80
    targetPort: 8080
    name: http
  type: ClusterIP
```

### gRPC Communication

```yaml
# Order Service with gRPC
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: order-management
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: order-service
        image: myregistry/order-service:v1.0.0
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: grpc
        env:
        - name: PRODUCT_SERVICE_URL
          value: "product-service.product-catalog.svc.cluster.local:9090"
        - name: INVENTORY_SERVICE_URL
          value: "inventory-service.inventory.svc.cluster.local:9090"
        - name: GRPC_PORT
          value: "9090"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: order-management
spec:
  selector:
    app: order-service
  ports:
  - port: 80
    targetPort: 8080
    name: http
  - port: 9090
    targetPort: 9090
    name: grpc
  type: ClusterIP
```

### Async Communication with RabbitMQ

```yaml
# RabbitMQ Deployment
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
  namespace: messaging
spec:
  serviceName: rabbitmq
  replicas: 3
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
      - name: rabbitmq
        image: rabbitmq:3.12-management
        ports:
        - containerPort: 5672
          name: amqp
        - containerPort: 15672
          name: management
        - containerPort: 4369
          name: epmd
        - containerPort: 25672
          name: clustering
        env:
        - name: RABBITMQ_ERLANG_COOKIE
          valueFrom:
            secretKeyRef:
              name: rabbitmq-secret
              key: erlang-cookie
        - name: RABBITMQ_DEFAULT_USER
          valueFrom:
            secretKeyRef:
              name: rabbitmq-secret
              key: username
        - name: RABBITMQ_DEFAULT_PASS
          valueFrom:
            secretKeyRef:
              name: rabbitmq-secret
              key: password
        volumeMounts:
        - name: rabbitmq-data
          mountPath: /var/lib/rabbitmq
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
  volumeClaimTemplates:
  - metadata:
      name: rabbitmq-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests:
          storage: 10Gi
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: messaging
spec:
  selector:
    app: rabbitmq
  ports:
  - port: 5672
    targetPort: 5672
    name: amqp
  - port: 15672
    targetPort: 15672
    name: management
  clusterIP: None
```

### Event-Driven Architecture

```yaml
# Domain Event Schema
apiVersion: v1
kind: ConfigMap
metadata:
  name: event-schemas
  namespace: messaging
data:
  order-created.json: |
    {
      "$schema": "http://json-schema.org/draft-07/schema#",
      "title": "OrderCreated",
      "type": "object",
      "properties": {
        "eventId": {
          "type": "string",
          "format": "uuid"
        },
        "eventType": {
          "type": "string",
          "const": "OrderCreated"
        },
        "timestamp": {
          "type": "string",
          "format": "date-time"
        },
        "aggregateId": {
          "type": "string",
          "format": "uuid"
        },
        "payload": {
          "type": "object",
          "properties": {
            "orderId": {"type": "string"},
            "customerId": {"type": "string"},
            "items": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "productId": {"type": "string"},
                  "quantity": {"type": "integer"},
                  "price": {"type": "number"}
                }
              }
            },
            "totalAmount": {"type": "number"}
          }
        }
      },
      "required": ["eventId", "eventType", "timestamp", "aggregateId", "payload"]
    }
```

---

## Kubernetes Network Policies

### Network Policy Fundamentals

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Network Policy Concepts                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Default Behavior (No Network Policies):                            │
│  • All pods can communicate with all other pods                     │
│  • All pods can communicate with external networks                  │
│                                                                      │
│  With Network Policies:                                              │
│  • Policies are additive (union of all policies)                    │
│  • If any policy selects a pod, only allowed traffic is permitted   │
│  • Policies can control ingress, egress, or both                    │
│                                                                      │
│  Policy Types:                                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐ │
│  │   Ingress   │  │   Egress    │  │   Ingress + Egress          │ │
│  │  (incoming) │  │  (outgoing) │  │   (both directions)         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Default Deny All Policy

```yaml
# Default deny all ingress traffic in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: order-management
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
# Default deny all egress traffic in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: order-management
spec:
  podSelector: {}
  policyTypes:
  - Egress
---
# Allow DNS egress (required for service discovery)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: order-management
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

### Service-to-Service Policies

```yaml
# Allow Order Service to communicate with Product Service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-to-product
  namespace: product-catalog
spec:
  podSelector:
    matchLabels:
      app: product-service
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          bounded-context: order-management
      podSelector:
        matchLabels:
          app: order-service
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
---
# Allow Order Service egress to Product Service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-egress-to-product
  namespace: order-management
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          bounded-context: product-catalog
      podSelector:
        matchLabels:
          app: product-service
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
```

### Database Access Policies

```yaml
# Allow only specific services to access database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-access
  namespace: order-management
spec:
  podSelector:
    matchLabels:
      app: order-database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: order-service
    ports:
    - protocol: TCP
      port: 5432
---
# Order service egress to database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-service-to-db
  namespace: order-management
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: order-database
    ports:
    - protocol: TCP
      port: 5432
```

### External Access Policies

```yaml
# Allow ingress from API Gateway only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-gateway-ingress
  namespace: order-management
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          app.kubernetes.io/name: gateway
      podSelector:
        matchLabels:
          app: api-gateway
    ports:
    - protocol: TCP
      port: 8080
---
# Allow egress to external payment provider
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-external-egress
  namespace: payment
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
  - Egress
  egress:
  # Allow to payment provider CIDR
  - to:
    - ipBlock:
        cidr: 203.0.113.0/24
    ports:
    - protocol: TCP
      port: 443
  # Allow DNS
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

### Cilium Network Policies (Advanced)

```yaml
# Cilium L7 Network Policy for HTTP filtering
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: order-api-l7-policy
  namespace: order-management
spec:
  endpointSelector:
    matchLabels:
      app: order-service
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: api-gateway
    toPorts:
    - ports:
      - port: "8080"
        protocol: TCP
      rules:
        http:
        - method: "GET"
          path: "/api/v1/orders.*"
        - method: "POST"
          path: "/api/v1/orders"
        - method: "PUT"
          path: "/api/v1/orders/[0-9]+"
        - method: "DELETE"
          path: "/api/v1/orders/[0-9]+"
---
# Cilium DNS-based policy
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: payment-dns-policy
  namespace: payment
spec:
  endpointSelector:
    matchLabels:
      app: payment-service
  egress:
  - toFQDNs:
    - matchName: "api.stripe.com"
    - matchName: "api.paypal.com"
    toPorts:
    - ports:
      - port: "443"
        protocol: TCP
```

---

## Service Discovery

### Kubernetes DNS

```yaml
# Service discovery via DNS
apiVersion: v1
kind: ConfigMap
metadata:
  name: service-discovery-examples
data:
  dns-patterns: |
    # Within same namespace
    http://order-service:80/api/v1/orders
    
    # Cross-namespace
    http://product-service.product-catalog.svc.cluster.local:80/api/v1/products
    
    # Full FQDN
    http://payment-service.payment.svc.cluster.local:80/api/v1/payments
    
    # Headless service (StatefulSet)
    rabbitmq-0.rabbitmq.messaging.svc.cluster.local:5672
    rabbitmq-1.rabbitmq.messaging.svc.cluster.local:5672
    rabbitmq-2.rabbitmq.messaging.svc.cluster.local:5672
```

### Service Mesh Discovery (Istio)

```yaml
# Istio ServiceEntry for external services
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external-payment-api
  namespace: payment
spec:
  hosts:
  - api.stripe.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
---
# Istio DestinationRule for load balancing
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: product-service-lb
  namespace: product-catalog
spec:
  host: product-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    loadBalancer:
      simple: LEAST_REQUEST
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

---

## Best Practices Summary

### Microservices Design

1. **Single Responsibility**: Each service owns one bounded context
2. **Database per Service**: Avoid shared databases
3. **API First**: Design APIs before implementation
4. **Event-Driven**: Use async communication for loose coupling
5. **Idempotency**: Make operations idempotent for reliability

### Network Policies

1. **Default Deny**: Start with deny-all, then allow specific traffic
2. **Least Privilege**: Only allow necessary communication paths
3. **Label Consistency**: Use consistent labeling for policy selectors
4. **Test Policies**: Verify policies don't break legitimate traffic
5. **Document Flows**: Maintain documentation of allowed traffic flows

### Communication Patterns

| Pattern | Use Case | Pros | Cons |
|---------|----------|------|------|
| REST | CRUD operations | Simple, widely supported | Synchronous, tight coupling |
| gRPC | High-performance internal | Fast, type-safe | Complex setup |
| Events | State changes | Loose coupling | Eventual consistency |
| Saga | Distributed transactions | Maintains consistency | Complex error handling |

---

## Next Steps

Continue to [02-terraform-eks.md](02-terraform-eks.md) to learn about deploying production EKS clusters with Terraform.
