# NeoCart — Microservices Architecture

> **Stack:** Spring Boot 3 · Spring Cloud · Spring Security (JWT) · MySQL · Docker · Vue.js
> **Repository:** `kautham-thiyagu/Neocart`
> **Branch:** `develop`

---

# Architecture Overview

NeoCart is a microservices-based e-commerce platform built using Spring Boot and Spring Cloud.

All client requests enter through a centralized API Gateway, which validates JWT tokens and routes traffic to backend services using Eureka service discovery.

Each microservice owns its own database and runs independently inside Docker containers connected through a private bridge network.

---

## High-Level Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
├──────────────────────────────────────────────────────────────┤
│  Vue.js SPA                  Browser / Mobile Clients        │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               │ HTTP / HTTPS + JWT
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                     API GATEWAY (8080)                       │
├──────────────────────────────────────────────────────────────┤
│ • Route Resolution                                            │
│ • Load Balancing                                              │
│ • JWT Authentication & Authorization                          │
│ • Request Forwarding                                          │
└──────────────────────────────┬───────────────────────────────┘
                               │
                 Service Discovery via Eureka
                               │
          ┌────────────────────┴────────────────────┐
          ▼                                         ▼
┌──────────────────────┐               ┌──────────────────────┐
│ DISCOVERY SERVER     │               │ CONFIG SERVER        │
│ Eureka (8761)        │               │ Config Server (8888) │
│ Service Registry     │               │ Centralized Config   │
└──────────────────────┘               └──────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                    MICROSERVICES LAYER                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  User Service      Product Service       Cart Service        │
│     8080               8081                 8082             │
│                                                              │
│ • Registration   • Product Catalog    • Cart Management      │
│ • Login          • Search             • Add / Remove Items   │
│ • JWT Issuance   • Inventory          • Product Validation   │
│ • Profile Mgmt                        • Inter-service Calls  │
│                                                              │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                         DATA LAYER                           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   User DB          Product DB            Cart DB             │
│    MySQL             MySQL               MySQL               │
│                                                              │
│ Users/Roles      Products/Catalog     Cart Items             │
│ Credentials      Categories           (Redis Planned)        │
│ Profiles         Inventory                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

# Service Responsibilities

## API Gateway

| Property         | Value                                   |
| ---------------- | --------------------------------------- |
| Port             | `8080`                                  |
| Technology       | Spring Cloud Gateway                    |
| Responsibilities | Routing, Load Balancing, JWT Validation |
| Security         | Spring Security + JWT                   |

### Responsibilities

* Single entry point for all client requests
* Validates JWT tokens before routing
* Routes requests using Eureka service discovery
* Provides centralized security enforcement

---

## Discovery Server

| Property         | Value            |
| ---------------- | ---------------- |
| Port             | `8761`           |
| Technology       | Netflix Eureka   |
| Responsibilities | Service Registry |

### Responsibilities

* Maintains service registry
* Enables dynamic service discovery
* Allows services to register automatically at startup

---

## Config Server

| Property         | Value                     |
| ---------------- | ------------------------- |
| Port             | `8888`                    |
| Technology       | Spring Cloud Config       |
| Responsibilities | Centralized Configuration |

### Responsibilities

* Externalized configuration management
* Centralized application properties
* Consistent configuration across environments

---

## User Service

| Property | Value  |
| -------- | ------ |
| Port     | `8080` |
| Database | MySQL  |

### Responsibilities

* User registration
* User authentication
* JWT token generation
* User profile management
* Role management

---

## Product Service

| Property | Value  |
| -------- | ------ |
| Port     | `8081` |
| Database | MySQL  |

### Responsibilities

* Product catalog management
* Product search
* Inventory management
* Category management

---

## Cart Service

| Property | Value  |
| -------- | ------ |
| Port     | `8082` |
| Database | MySQL  |

### Responsibilities

* Cart creation and management
* Add/remove items
* Product validation
* Cart persistence

---

# Request Flow

```text
Client
   │
   ▼
API Gateway
   │
   ├── JWT Validation
   │
   └── Service Discovery
           │
           ▼
      Target Service
           │
           ▼
        MySQL
```

---

# Inter-Service Communication

Services communicate using RestTemplate and Eureka service discovery.

```text
Cart Service
      │
      │ RestTemplate
      ▼
http://product-service/api/products/{id}
      │
      ▼
Eureka Service Registry
      │
      ▼
Product Service
```

Example:

```java
restTemplate.getForObject(
    "http://product-service/api/products/{id}",
    Product.class,
    productId
);
```

### Future Improvement

Replace RestTemplate with Spring Cloud OpenFeign:

```java
@FeignClient("product-service")
public interface ProductClient {
    @GetMapping("/api/products/{id}")
    Product getProduct(@PathVariable Long id);
}
```

---

# Security Architecture

```text
Client
   │
   │ Authorization: Bearer <JWT>
   ▼
API Gateway
   │
   ├── Valid Token
   │       │
   │       ▼
   │   Route Request
   │
   └── Invalid Token
           │
           ▼
      401 / 403
```

### Security Flow

1. User logs in through User Service
2. User Service generates JWT token
3. Client stores token
4. Client includes token in Authorization header
5. API Gateway validates token
6. Request is forwarded to target service

---

# Docker Architecture

## Startup Order

```text
1. discovery-server
          │
          ▼
2. config-server
          │
          ▼
3. user-service
3. product-service
3. cart-service
```

---

## Docker Network

```yaml
networks:
  neocart-network:
    driver: bridge
```

All containers communicate using Docker internal DNS.

Example:

```text
http://product-service:8081
http://user-service:8080
http://cart-service:8082
```

---

## Docker Compose Summary

| Service          | Port | Depends On                      |
| ---------------- | ---- | ------------------------------- |
| discovery-server | 8761 | -                               |
| config-server    | 8888 | discovery-server                |
| user-service     | 8080 | discovery-server, config-server |
| product-service  | 8081 | discovery-server, config-server |
| cart-service     | 8082 | discovery-server, config-server |

---

# CI/CD Pipeline

```text
Developer
    │
    ▼
Push to GitHub
    │
    ▼
GitHub Actions
    │
    ├── Build Services
    ├── Run Tests
    ├── Package JARs
    └── Future: Build Docker Images
```

### Planned Enhancements

* Docker image publishing
* Automated deployments
* SonarQube integration
* Security scanning

---

# Frontend Architecture

| Property            | Value       |
| ------------------- | ----------- |
| Framework           | Vue.js      |
| Communication       | REST APIs   |
| Backend Entry Point | API Gateway |

### Structure

```text
src/
├── components/
├── pages/
├── utils/
├── assets/
└── router/
```

---

# Future Roadmap

| Area          | Current        | Planned              |
| ------------- | -------------- | -------------------- |
| Cart Storage  | MySQL          | Redis                |
| Service Calls | RestTemplate   | OpenFeign            |
| Observability | None           | Micrometer + Zipkin  |
| Messaging     | None           | Apache Kafka         |
| Monitoring    | Basic Logs     | Prometheus + Grafana |
| Deployment    | Docker Compose | Kubernetes           |
| Resilience    | Basic          | Circuit Breakers     |

---

# Architecture Principles

* API Gateway Pattern
* Database Per Service Pattern
* Service Discovery Pattern
* Centralized Configuration Pattern
* JWT-Based Authentication
* Containerized Deployment
* Independent Service Ownership

---

**Author:** Kautham Thiyagarajan
**Project:** NeoCart
**Architecture Style:** Microservices
