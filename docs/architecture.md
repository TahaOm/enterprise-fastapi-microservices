## System Overview

This document outlines a complete enterprise-grade microservices architecture built with FastAPI, implementing industry-standard patterns for authentication, authorization, data management, and asynchronous processing.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND LAYER                              │
│                         (React / Next.js App)                           │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │ HTTP/REST
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY :8000                             │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • Route Management          • JWT Validation                    │  │
│  │  • Request Forwarding        • Rate Limiting                     │  │
│  │  • Response Aggregation      • API Versioning                    │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└───────┬──────────────────┬──────────────────┬──────────────────────────┘
        │                  │                  │
        │ HTTP             │ HTTP             │ HTTP
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌────────────────────────────────┐
│   AuthN       │  │   AuthZ       │  │      CRUD/Repository           │
│  Service      │  │  Service      │  │         Service                │
│   :8001       │  │   :8002       │  │          :8003                 │
├───────────────┤  ├───────────────┤  ├────────────────────────────────┤
│ • Login       │  │ • Permission  │  │ • Domain Models (Tickets,      │
│ • Register    │  │   Validation  │  │   Users, Products)             │
│ • Password    │  │ • Role Check  │  │ • Full CRUD Operations         │
│   Verify      │  │ • Policy      │  │ • Repository Pattern           │
│ • JWT Issue   │  │   Enforcement │  │ • Event Emission               │
│ • Token       │  │ • RBAC/ABAC   │  │ • Business Logic               │
│   Refresh     │  │   Rules       │  │                                │
└───────────────┘  └───────────────┘  └────────┬───────────────────────┘
                                               │
                                               │ Event Publishing
                                               ▼
                                    ┌──────────────────────┐
                                    │   MESSAGE BROKER     │
                                    │  (Kafka / RabbitMQ)  │
                                    │                      │
                                    │ Topics/Queues:       │
                                    │ • ticket.created     │
                                    │ • ticket.updated     │
                                    │ • ticket.deleted     │
                                    │ • user.registered    │
                                    │ • report.requested   │
                                    └──────┬───────────┬───┘
                                           │           │
                          Event Consuming  │           │  Event Consuming
                                           ▼           ▼
                            ┌──────────────────┐  ┌─────────────────────┐
                            │   Notification   │  │   Background        │
                            │     Service      │  │   Worker Service    │
                            ├──────────────────┤  ├─────────────────────┤
                            │ • Email Sending  │  │ • Celery Workers    │
                            │ • SMS Sending    │  │ • Celery Beat       │
                            │ • Push Notif.    │  │ • Report Generation │
                            │ • Templates      │  │ • Data Export       │
                            └──────────────────┘  │ • Bulk Operations   │
                                                  │ • Scheduled Tasks   │
                                                  │ • Kafka Consumers   │
                                                  └─────────────────────┘
                                                          ▲
                                                          │
                                                   Celery Tasks (Direct)
                                                          │
                            ┌────────────────────────────────────────────┐
                            │         Celery Task Queue                  │
                            │         (Redis as Broker)                  │
                            │                                            │
                            │  Queues:                                   │
                            │  • celery (default)                        │
                            │  • reports (high priority)                 │
                            │  • exports (medium priority)               │
                            │  • cleanup (low priority)                  │
                            └────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                          INFRASTRUCTURE LAYER                            │
├──────────────────┬──────────────────┬──────────────────┬───────────────┤
│   PostgreSQL     │      Redis       │    Zookeeper     │     Kafka     │
│   :5432          │      :6379       │      :2181       │   :9092/9093  │
├──────────────────┼──────────────────┼──────────────────┼───────────────┤
│ • Tickets Table  │ • Session Cache  │ • Kafka          │ • Event       │
│ • Users Table    │ • JWT Blacklist  │   Coordination   │   Streaming   │
│ • Products Table │ • Rate Limit     │                  │ • Topic Mgmt  │
│ • Relationships  │ • Temp Storage   │                  │ • Pub/Sub     │
└──────────────────┴──────────────────┴──────────────────┴───────────────┘
```

---

## Service Responsibilities

### 1. API Gateway Service

**Purpose**: Single entry point for all client requests

**Responsibilities**:
- Request routing to appropriate microservices
- JWT token validation
- Rate limiting and throttling
- Request/Response transformation
- API versioning management
- Load balancing
- Circuit breaker pattern implementation
- Request logging and monitoring

**Does NOT**:
- Store any data
- Implement business logic
- Manage domain models

**Technology Stack**:
- FastAPI
- Redis (for rate limiting and caching)
- HTTP client library (httpx/aiohttp)

---

### 2. AuthN (Authentication) Service

**Purpose**: Handle user authentication and token management

**Responsibilities**:
- User login/logout
- Password verification and hashing
- JWT token issuance
- Token refresh mechanism
- Password reset flows
- Session management
- Multi-factor authentication

**Does NOT**:
- Store domain models (Tickets, Products)
- Handle authorization/permissions
- Implement business logic

**Technology Stack**:
- FastAPI
- PyJWT for token handling
- Passlib for password hashing
- Redis (for token blacklisting)

---

### 3. AuthZ (Authorization) Service

**Purpose**: Manage permissions and access control

**Responsibilities**:
- Role-based access control (RBAC)
- Attribute-based access control (ABAC)
- Permission validation
- Policy enforcement
- Resource-level access control
- Dynamic permission checking

**Does NOT**:
- Store domain models
- Implement authentication
- Handle business logic

**Technology Stack**:
- FastAPI
- Redis (for permission caching)
- Policy engine

---

### 4. CRUD/Repository Service

**Purpose**: Own all domain models and business logic

**Responsibilities**:
- Define and manage all domain models (Tickets, Users, Products, etc.)
- Full CRUD operations on all entities
- Business logic implementation
- Data validation and integrity
- Database transaction management
- Event consumption from message broker
- Asynchronous job processing

**Does NOT**:
- Handle HTTP requests directly
- Store domain models
- Implement authentication

**Technology Stack**:
- Celery or direct Kafka consumer
- Redis (as broker/backend)
- Kafka/RabbitMQ consumer

---

## Database Architecture

### PostgreSQL Schema Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                        TICKETS_DB                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐         ┌──────────────────┐              │
│  │     USERS       │         │    PRODUCTS      │              │
│  ├─────────────────┤         ├──────────────────┤              │
│  │ id (PK)         │         │ id (PK)          │              │
│  │ email           │         │ name             │              │
│  │ hashed_password │         │ description      │              │
│  │ full_name       │         │ price            │              │
│  │ role            │         │ stock            │              │
│  │ is_active       │         │ category_id (FK) │              │
│  │ created_at      │         │ created_at       │              │
│  │ updated_at      │         │ updated_at       │              │
│  └────────┬────────┘         └──────────────────┘              │
│           │                                                      │
│           │ 1:N                                                  │
│           │                                                      │
│  ┌────────▼────────┐                                            │
│  │    TICKETS      │                                            │
│  ├─────────────────┤                                            │
│  │ id (PK)         │                                            │
│  │ title           │                                            │
│  │ description     │                                            │
│  │ status          │ ◄─── (open, in_progress, closed)          │
│  │ priority        │ ◄─── (low, medium, high, critical)        │
│  │ assigned_to(FK) │                                            │
│  │ created_by (FK) │                                            │
│  │ product_id (FK) │                                            │
│  │ created_at      │                                            │
│  │ updated_at      │                                            │
│  │ closed_at       │                                            │
│  └────────┬────────┘                                            │
│           │                                                      │
│           │ 1:N                                                  │
│           │                                                      │
│  ┌────────▼────────┐         ┌──────────────────┐              │
│  │   COMMENTS      │         │   ATTACHMENTS    │              │
│  ├─────────────────┤         ├──────────────────┤              │
│  │ id (PK)         │         │ id (PK)          │              │
│  │ ticket_id (FK)  │         │ ticket_id (FK)   │              │
│  │ user_id (FK)    │         │ filename         │              │
│  │ content         │         │ file_path        │              │
│  │ created_at      │         │ file_size        │              │
│  └─────────────────┘         │ uploaded_by (FK) │              │
│                               │ created_at       │              │
│                               └──────────────────┘              │
│                                                                  │
│  ┌─────────────────┐                                            │
│  │   CATEGORIES    │                                            │
│  ├─────────────────┤                                            │
│  │ id (PK)         │                                            │
│  │ name            │                                            │
│  │ parent_id (FK)  │ ◄─── Self-referencing for hierarchy       │
│  │ created_at      │                                            │
│  └─────────────────┘                                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Redis Cache Structure

```
Key Patterns:

session:{user_id}                  → User session data
jwt:blacklist:{token_hash}         → Blacklisted tokens
ratelimit:{ip}:{endpoint}          → Rate limiting counters
permissions:{user_id}              → Cached user permissions
cache:ticket:{ticket_id}           → Cached ticket data
cache:user:{user_id}               → Cached user data
lock:{resource}:{id}               → Distributed locks

Celery Keys (Managed by Celery):
celery-task-meta-{task_id}         → Task result metadata
_kombu.binding.*                   → Celery queue bindings
unacked_mutex                      → Celery locks
unacked                            → Unacknowledged tasks

TTL Strategy:
- Sessions: 30 minutes
- JWT Blacklist: Until token expiry
- Rate limits: 1 minute rolling window
- Permissions: 5 minutes
- Data cache: 15 minutes
- Locks: 30 seconds
- Celery results: 24 hours (configurable)
```

---
