### AuthN Service Internal Endpoints

```
Base URL: http://authn-service:8001

POST   /internal/auth/validate-token
POST   /internal/auth/refresh-token
POST   /internal/auth/verify-credentials
POST   /internal/auth/hash-password
POST   /internal/auth/blacklist-token
```

### AuthZ Service Internal Endpoints

```
Base URL: http://authz-service:8002

POST   /internal/authz/check-permission
POST   /internal/authz/check-role
GET    /internal/authz/user-permissions/{user_id}
POST   /internal/authz/validate-access
```

### CRUD Service Internal Endpoints

```
Base URL: http://crud-service:8003

Tickets:
GET    /internal/tickets
POST   /internal/tickets
GET    /internal/tickets/{ticket_id}
PUT    /internal/tickets/{ticket_id}
DELETE /internal/tickets/{ticket_id}

Users:
GET    /internal/users
POST   /internal/users
GET    /internal/users/{user_id}
PUT    /internal/users/{user_id}
DELETE /internal/users/{user_id}
GET    /internal/users/email/{email}

Products:
GET    /internal/products
POST   /internal/products
GET    /internal/products/{product_id}
PUT    /internal/products/{product_id}
DELETE /internal/products/{product_id}
```

---

## Security Architecture

### JWT Token Structure

```
Header:
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload:
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "user",
  "permissions": ["ticket:read", "ticket:create"],
  "iat": 1234567890,
  "exp": 1234571490
}

Signature:
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret_key
)
```

### Permission Model

```
┌────────────────────────────────────────────────────┐
│                  RBAC Structure                     │
├────────────────────────────────────────────────────┤
│                                                     │
│  Roles:                                             │
│  ┌──────────┐   ┌──────────┐   ┌────────────┐     │
│  │  Admin   │   │ Manager  │   │    User    │     │
│  └────┬─────┘   └────┬─────┘   └──────┬─────┘     │
│       │              │                 │           │
│       │ has          │ has             │ has       │
│       ▼              ▼                 ▼           │
│  ┌─────────────────────────────────────────┐      │
│  │           Permissions                    │      │
│  ├─────────────────────────────────────────┤      │
│  │                                          │      │
│  │  Resource:Action format                 │      │
│  │                                          │      │
│  │  • ticket:create                         │      │
│  │  • ticket:read                           │      │
│  │  • ticket:update                         │      │
│  │  • ticket:delete                         │      │
│  │  • ticket:assign                         │      │
│  │  • user:create                           │      │
│  │  • user:read                             │      │
│  │  • user:update                           │      │
│  │  • user:delete                           │      │
│  │  • product:create                        │      │
│  │  • product:read                          │      │
│  │  • product:update                        │      │
│  │  • product:delete                        │      │
│  │  • report:generate                       │      │
│  │  • export:create                         │      │
│  │                                          │      │
│  └─────────────────────────────────────────┘      │
│                                                     │
│  Permission Matrix:                                │
│                                                     │
│  Admin:                                            │
│    • All permissions (*)                           │
│                                                     │
│  Manager:                                          │
│    • ticket:* (all ticket operations)              │
│    • user:read                                     │
│    • product:read, product:update                  │
│    • report:generate                               │
│                                                     │
│  User:                                             │
│    • ticket:create, ticket:read, ticket:update     │
│    • user:read (own profile only)                  │
│    • product:read                                  │
│                                                     │
└────────────────────────────────────────────────────┘
```

---

## Security Best Practices

### API Security Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    Security Architecture                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Layer 1: Network Security                                   │
│  • HTTPS/TLS 1.3 only                                        │
│  • Certificate pinning                                       │
│  • VPC isolation for internal services                       │
│  • Firewall rules                                            │
│                                                              │
│  Layer 2: API Gateway Security                               │
│  • Rate limiting per IP and user                             │
│  • DDoS protection                                           │
│  • Request size limits                                       │
│  • CORS policy enforcement                                   │
│  • API key validation (for external clients)                │
│                                                              │
│  Layer 3: Authentication                                     │
│  • JWT tokens with short expiry (30 min)                     │
│  • Refresh tokens with rotation                              │
│  • Password hashing: bcrypt (cost factor: 12)                │
│  • Multi-factor authentication support                       │
│  • Token blacklisting on logout                              │
│                                                              │
│  Layer 4: Authorization                                      │
│  • Role-based access control                                 │
│  • Resource-level permissions                                │
│  • Principle of least privilege                              │
│  • Permission caching with short TTL                         │
│                                                              │
│  Layer 5: Data Security                                      │
│  • Encryption at rest (database)                             │
│  • Encryption in transit (TLS)                               │
│  • PII data masking in logs                                  │
│  • Secrets management (Vault/AWS Secrets Manager)            │
│  • Input validation and sanitization                         │
│  • SQL injection prevention (ORM, parameterized queries)     │
│  • XSS protection                                            │
│                                                              │
│  Layer 6: Audit and Compliance                               │
│  • Request/response logging                                  │
│  • Access logs                                               │
│  • Data modification audit trail                             │
│  • GDPR compliance features                                  │
│  • User consent management                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Rate Limiting Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    Rate Limit Configuration                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Global Limits (per IP):                                     │
│  • 1000 requests per hour                                    │
│  • 100 requests per minute                                   │
│  • 10 requests per second                                    │
│                                                              │
│  Authenticated User Limits:                                  │
│  • Standard tier: 5000 req/hour                              │
│  • Premium tier: 10000 req/hour                              │
│  • Enterprise tier: Unlimited                                │
│                                                              │
│  Endpoint-Specific Limits:                                   │
│  • POST /auth/login: 5 attempts per 15 minutes               │
│  • POST /auth/register: 3 per hour                           │
│  • POST /tickets: 100 per hour                               │
│  • GET /tickets: 1000 per hour                               │
│  • POST /reports/generate: 10 per hour                       │
│                                                              │
│  Implementation:                                             │
│  • Redis-based sliding window                                │
│  • Bucket key: {ip}:{user_id}:{endpoint}                     │
│  • Return headers:                                           │
│    - X-RateLimit-Limit: 1000                                 │
│    - X-RateLimit-Remaining: 847                              │
│    - X-RateLimit-Reset: 1609459200                           │
│  • HTTP 429 response when exceeded                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Configuration Management

### Environment Variables Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    Configuration Hierarchy                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  API Gateway (.env):                                         │
│  • PORT=8000                                                 │
│  • ENVIRONMENT=production                                    │
│  • LOG_LEVEL=INFO                                            │
│  • AUTHN_SERVICE_URL=http://authn-service:8001               │
│  • AUTHZ_SERVICE_URL=http://authz-service:8002               │
│  • CRUD_SERVICE_URL=http://crud-service:8003                 │
│  • REDIS_URL=redis://redis:6379                              │
│  • RATE_LIMIT_ENABLED=true                                   │
│  • CORS_ORIGINS=https://app.example.com                      │
│                                                              │
│  AuthN Service (.env):                                       │
│  • PORT=8001                                                 │
│  • JWT_SECRET_KEY=<secret-from-vault>                        │
│  • JWT_ALGORITHM=HS256                                       │
│  • ACCESS_TOKEN_EXPIRE_MINUTES=30                            │
│  • REFRESH_TOKEN_EXPIRE_DAYS=7                               │
│  • BCRYPT_ROUNDS=12                                          │
│  • CRUD_SERVICE_URL=http://crud-service:8003                 │
│  • REDIS_URL=redis://redis:6379                              │
│                                                              │
│  AuthZ Service (.env):                                       │
│  • PORT=8002                                                 │
│  • CRUD_SERVICE_URL=http://crud-service:8003                 │
│  • REDIS_URL=redis://redis:6379                              │
│  • PERMISSION_CACHE_TTL=300                                  │
│  • ROLE_CACHE_TTL=1800                                       │
│                                                              │
│  CRUD Service (.env):                                        │
│  • PORT=8003                                                 │
│  • DATABASE_URL=postgresql://user:pass@postgres:5432/db      │
│  • DB_POOL_SIZE=20                                           │
│  • DB_MAX_OVERFLOW=10                                        │
│  • DB_POOL_TIMEOUT=30                                        │
│  • KAFKA_BOOTSTRAP_SERVERS=kafka:9092                        │
│  • KAFKA_PRODUCER_COMPRESSION=gzip                           │
│  • REDIS_URL=redis://redis:6379                              │
│  • ENABLE_EVENT_PUBLISHING=true                              │
│                                                              │
│  Notification Service (.env):                                │
│  • KAFKA_BOOTSTRAP_SERVERS=kafka:9092                        │
│  • KAFKA_GROUP_ID=notification-service                       │
│  • KAFKA_TOPICS=ticket.events,user.events                    │
│  • SMTP_HOST=smtp.gmail.com                                  │
│  • SMTP_PORT=587                                             │
│  • SMTP_USER=notifications@example.com                       │
│  • SMTP_PASSWORD=<secret-from-vault>                         │
│  • SMS_PROVIDER=twilio                                       │
│  • SMS_API_KEY=<secret-from-vault>                           │
│  • EMAIL_FROM=noreply@example.com                            │
│                                                              │
│  Worker Service (.env):                                      │
│  • KAFKA_BOOTSTRAP_SERVERS=kafka:9092                        │
│  • KAFKA_GROUP_ID=worker-service                             │
│  • KAFKA_TOPICS=report.events                                │
│  • REDIS_URL=redis://redis:6379                              │
│  • CRUD_SERVICE_URL=http://crud-service:8003                 │
│  • MAX_CONCURRENT_TASKS=10                                   │
│  • TASK_TIMEOUT_SECONDS=300                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Testing Strategy

### Testing Pyramid

```
┌─────────────────────────────────────────────────────────────┐
│                    Testing Levels                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                       ┌─────────┐                            │
│                       │   E2E   │  5%                        │
│                       │  Tests  │                            │
│                   ┌───┴─────────┴───┐                        │
│                   │   Integration   │  15%                   │
│                   │      Tests      │                        │
│               ┌───┴─────────────────┴───┐                    │
│               │      Unit Tests         │  80%               │
│               └─────────────────────────┘                    │
│                                                              │
│  Unit Tests (per service):                                   │
│  • Test individual functions and methods                     │
│  • Mock external dependencies                                │
│  • Fast execution (<1ms per test)                            │
│  • Coverage target: >80%                                     │
│  • Tools: pytest, pytest-asyncio, pytest-mock                │
│  • Run: On every commit                                      │
│                                                              │
│  Integration Tests:                                          │
│  • Test service interactions                                 │
│  • Use test database (PostgreSQL)                            │
│  • Use test message broker (Kafka/RabbitMQ)                  │
│  • Test API endpoints end-to-end within service              │
│  • Tools: pytest, httpx, testcontainers                      │
│  • Run: Before merge to main                                 │
│                                                              │
│  Contract Tests:                                             │
│  • Test API contracts between services                       │
│  • Consumer-driven contracts                                 │
│  • Tools: Pact, pytest                                       │
│  • Run: On contract changes                                  │
│                                                              │
│  End-to-End Tests:                                           │
│  • Test complete user journeys                               │
│  • All services running (Docker Compose)                     │
│  • Real database, message broker                             │
│  • Critical paths only                                       │
│  • Tools: pytest, selenium (if frontend included)            │
│  • Run: Nightly builds, pre-release                          │
│                                                              │
│  Performance Tests:                                          │
│  • Load testing: Simulate normal traffic                     │
│  • Stress testing: Find breaking points                      │
│  • Spike testing: Sudden traffic increases                   │
│  • Tools: Locust, k6, Apache JMeter                          │
│  • Run: Weekly, before major releases                        │
│                                                              │
│  Security Tests:                                             │
│  • OWASP Top 10 vulnerabilities                              │
│  • Dependency scanning                                       │
│  • API security testing                                      │
│  • Tools: OWASP ZAP, Bandit, Safety                          │
│  • Run: Weekly, on dependency changes                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Test Data Management

```
┌─────────────────────────────────────────────────────────────┐
│                    Test Data Strategy                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Fixtures (pytest):                                          │
│  • Database fixtures: Clean DB before each test              │
│  • User fixtures: Pre-created test users                     │
│  • Ticket fixtures: Sample tickets with various states       │
│  • JWT fixtures: Valid/expired/invalid tokens                │
│                                                              │
│  Factories (Factory Boy):                                    │
│  • UserFactory: Generate test users                          │
│  • TicketFactory: Generate test tickets                      │
│  • ProductFactory: Generate test products                    │
│  • Randomized data with Faker                                │
│                                                              │
│  Database Migrations:                                        │
│  • Separate test database                                    │
│  • Run migrations before test suite                          │
│  • Rollback after tests                                      │
│                                                              │
│  Mock Services:                                              │
│  • External APIs mocked                                      │
│  • SMTP server mocked                                        │
│  • SMS provider mocked                                       │
│  • Consistent mock responses                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## CI/CD Pipeline

### Continuous Integration

```
┌─────────────────────────────────────────────────────────────┐
│                    CI Pipeline Stages                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Trigger: Push to any branch                                 │
│                                                              │
│  Stage 1: Code Quality                                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Linting (flake8, pylint, black)                     │ │
│  │  • Type checking (mypy)                                │ │
│  │  • Security scanning (bandit, safety)                  │ │
│  │  • Code complexity analysis (radon)                    │ │
│  │  Duration: ~2 minutes                                  │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Stage 2: Unit Tests                                         │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Run pytest for all services                         │ │
│  │  • Generate coverage reports                           │ │
│  │  • Fail if coverage < 80%                              │ │
│  │  • Parallel execution per service                      │ │
│  │  Duration: ~5 minutes                                  │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Stage 3: Integration Tests                                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Spin up test infrastructure (Docker)                │ │
│  │  • Run integration tests                               │ │
│  │  • Test service-to-service communication              │ │
│  │  Duration: ~10 minutes                                 │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Stage 4: Build Docker Images                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Build all service images                            │ │
│  │  • Tag with commit SHA                                 │ │
│  │  • Push to container registry                          │ │
│  │  • Multi-arch builds (amd64, arm64)                    │ │
│  │  Duration: ~8 minutes                                  │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Stage 5: E2E Tests (main branch only)                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Deploy to staging environment                       │ │
│  │  • Run critical path tests                             │ │
│  │  • Smoke tests                                         │ │
│  │  Duration: ~15 minutes                                 │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Stage 6: Security Scan                                      │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  • Container image scanning (Trivy)                    │ │
│  │  • Dependency vulnerability scan                       │ │
│  │  • Fail on critical vulnerabilities                    │ │
│  │  Duration: ~3 minutes                                  │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Artifacts:                                                  │
│  • Coverage reports                                          │
│  • Test results (JUnit XML)                                  │
│  • Docker images                                             │
│  • Security scan reports                                     │
│                                                              │
│  Notifications:                                              │
│  • Slack on failure                                          │
│  • Email on main branch failure                              │
│  • GitHub status checks                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Continuous Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                    CD Pipeline Stages                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Trigger: Merge to main branch (after CI passes)             │
│                                                              │
│  Environment: Staging                                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Step 1: Deploy to Staging                             │ │
│  │  • Pull latest images from registry                    │ │
│  │  • Update Kubernetes manifests / docker-compose       │ │
│  │  • Rolling update strategy                             │ │
│  │  • Health check validation                             │ │
│  │                                                        │ │
│  │  Step 2: Smoke Tests                                   │ │
│  │  • Basic functionality tests                           │ │
│  │  • API health checks                                   │ │
│  │  • Database connectivity                               │ │
│  │                                                        │ │
│  │  Step 3: Auto-promote to Production                    │ │
│  │  • If all tests pass                                   │ │
│  │  • Or manual approval required                         │ │
│  └────────────────────────────────────────────────────────┘ │
│                    ↓                                          │
│  Environment: Production                                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Step 1: Blue-Green Deployment                         │ │
│  │  ┌──────────┐         ┌──────────┐                     │ │
│  │  │  Blue    │ ◄─100%─ │  Router  │                     │ │
│  │  │ (current)│         └──────────┘                     │ │
│  │  └──────────┘                                          │ │
│  │  ┌──────────┐                                          │ │
│  │  │  Green   │ (deploy new version)                     │ │
│  │  │  (new)   │                                          │ │
│  │  └──────────┘                                          │ │
│  │                                                        │ │
│  │  Step 2: Smoke Tests on Green                          │ │
│  │  • Internal health checks                              │ │
│  │  • Critical endpoint validation                        │ │
│  │                                                        │ │
│  │  Step 3: Gradual Traffic Shift                         │ │
│  │  ┌──────────┐         ┌──────────┐                     │ │
│  │  │  Blue    │ ◄──90%─ │  Router  │                     │ │
│  │  └──────────┘         └────┬─────┘                     │ │
│  │  ┌──────────┐             │                            │ │
│  │  │  Green   │ ◄───────10%─┘                            │ │
│  │  └──────────┘                                          │ │
│  │  • Monitor metrics (5 minutes)                         │ │
│  │  • Increase to 50% (5 minutes)                         │ │
│  │  • Increase to 100% (if no issues)                     │ │
│  │                                                        │ │
│  │  Step 4: Monitoring                                    │ │
│  │  • Error rate tracking                                 │ │
│  │  • Response time monitoring                            │ │
│  │  • Business metrics validation                         │ │
│  │                                                        │ │
│  │  Step 5: Auto-Rollback (if issues detected)            │ │
│  │  • Error rate > 5%: Immediate rollback                 │ │
│  │  • Response time > 2x baseline: Rollback               │ │
│  │  • Manual rollback option available                    │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Post-Deployment:                                            │
│  • Slack notification                                        │
│  • Update deployment tracking                                │
│  • Generate deployment report                                │
│  • Update documentation                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Performance Optimization

### Database Optimization

```
┌─────────────────────────────────────────────────────────────┐
│                    Database Tuning                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Query Optimization:                                         │
│  • Use EXPLAIN ANALYZE for slow queries                      │
│  • Add indexes on frequently queried columns                 │
│  • Avoid N+1 queries (use eager loading)                     │
│  • Limit result sets with pagination                         │
│  • Use database views for complex queries                    │
│                                                              │
│  Connection Pooling:                                         │
│  • Pool size: 20 connections per service instance            │
│  • Max overflow: 10 additional connections                   │
│  • Pool timeout: 30 seconds                                  │
│  • Recycle connections: Every 3600 seconds                   │
│  • Pre-ping: Validate connections before use                 │
│                                                              │
│  Indexing Strategy:                                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Table: tickets                                        │ │
│  │  • PRIMARY KEY: id                                     │ │
│  │  • INDEX: created_at (for time-based queries)          │ │
│  │  • INDEX: status (for filtering)                       │ │
│  │  • INDEX: assigned_to (foreign key)                    │ │
│  │  • INDEX: created_by (foreign key)                     │ │
│  │  • COMPOSITE INDEX: (status, priority, created_at)     │ │
│  │  • FULL-TEXT INDEX: (title, description)               │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Query Patterns:                                             │
│  • Batch inserts instead of individual inserts              │
│  • Use bulk updates where possible                           │
│  • Implement soft deletes for audit trail                   │
│  • Archive old data to separate tables                       │
│                                                              │
│  Monitoring:                                                 │
│  • Track slow queries (>100ms)                               │
│  • Monitor connection pool utilization                       │
│  • Alert on deadlocks                                        │
│  • Track table bloat                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### API Performance

```
┌─────────────────────────────────────────────────────────────┐
│                    API Optimization                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Response Optimization:                                      │
│  • Use HTTP caching headers (ETag, Last-Modified)            │
│  • Implement response compression (gzip, brotli)             │
│  • Paginate large result sets                                │
│  • Use field filtering (sparse fieldsets)                    │
│  • Implement data streaming for large exports                │
│                                                              │
│  Request Optimization:                                       │
│  • Request batching for multiple operations                  │
│  • GraphQL for flexible data fetching (optional)             │
│  • Reduce payload size (only send necessary data)            │
│                                                              │
│  Async Processing:                                           │
│  • Move heavy operations to background workers               │
│  • Return 202 Accepted for async operations                  │
│  • Provide status endpoint for tracking                      │
│  • Use webhooks for completion notifications                 │
│                                                              │
│  Connection Management:                                      │
│  • Use HTTP/2 for multiplexing                               │
│  • Keep-alive connections                                    │
│  • Connection pooling for inter-service calls                │
│                                                              │
│  Target Metrics:                                             │
│  • p50 response time: <100ms                                 │
│  • p95 response time: <500ms                                 │
│  • p99 response time: <1000ms                                │
│  • Throughput: 1000 req/sec per instance                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Disaster Recovery

### Backup Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    Backup & Recovery Plan                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Database Backups:                                           │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Full Backup:                                          │ │
│  │  • Frequency: Daily at 2 AM                            │ │
│  │  • Retention: 30 days                                  │ │
│  │  • Storage: S3 / Azure Blob / GCS                      │ │
│  │  • Encryption: AES-256                                 │ │
│  │  • Compression: Enabled                                │ │
│  │                                                        │ │
│  │  Incremental Backup:                                   │ │
│  │  • Frequency: Every hour                               │ │
│  │  • Retention: 7 days                                   │ │
│  │  • WAL archiving: Continuous                           │ │
│  │                                                        │ │
│  │  Point-in-Time Recovery:                               │ │
│  │  • Enabled via WAL archiving                           │ │
│  │  • Can restore to any point in last 30 days           │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Configuration Backups:                                      │
│  • Environment variables: Version controlled                 │
│  • Kubernetes manifests: Git repository                      │
│  • Secrets: Backed up in Vault                               │
│  • Infrastructure as Code: Git repository                    │
│                                                              │
│  Kafka Topic Backups:                                        │
│  • Replication factor: 3                                     │
│  • Message retention: 7 days                                 │
│  • Backup to S3 via Kafka Connect (optional)                 │
│                                                              │
│  Recovery Time Objective (RTO):                              │
│  • Critical services: <15 minutes                            │
│  • Non-critical services: <1 hour                            │
│  • Full system: <4 hours                                     │
│                                                              │
│  Recovery Point Objective (RPO):                             │
│  • Database: <1 hour (incremental backups)                   │
│  • Messages: <5 minutes (Kafka replication)                  │
│                                                              │
│  Disaster Recovery Testing:                                  │
│  • Quarterly full DR drill                                   │
│  • Monthly restore test                                      │
│  • Document all procedures                                   │
│  • Train team on recovery process                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### High Availability Setup

```
┌─────────────────────────────────────────────────────────────┐
│                    HA Architecture                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Multi-Region Deployment (Optional):                         │
│                                                              │
│  ┌──────────────┐              ┌──────────────┐             │
│  │  Region: US  │              │  Region: EU  │             │
│  ├──────────────┤              ├──────────────┤             │
│  │ API Gateway  │              │ API Gateway  │             │
│  │ All Services │              │ All Services │             │
│  │ PostgreSQL   │◄──Replica──►│ PostgreSQL   │             │
│  │ Redis        │              │ Redis        │             │
│  │ Kafka        │◄──Mirror────►│ Kafka        │             │
│  └──────────────┘              └──────────────┘             │
│         │                              │                     │
│         └──────────┬───────────────────┘                     │
│                    │                                         │
│              Global Load Balancer                            │
│           (GeoDNS / CloudFront / CDN)                        │
│                                                              │
│  Single-Region HA:                                           │
│  • Multiple availability zones                               │
│  • Services replicated across zones                          │
│  • Database primary in zone A, standby in zone B             │
│  • Automatic failover configured                             │
│                                                              │
│  Service Redundancy:                                         │
│  • Minimum 2 replicas per service                            │
│  • Load balancing across instances                           │
│  • Health checks every 10 seconds                            │
│  • Automatic restart on failure                              │
│                                                              │
│  Data Redundancy:                                            │
│  • PostgreSQL streaming replication                          │
│  • Redis sentinel for HA                                     │
│  • Kafka replication factor: 3                               │
│                                                              │
│  Network Redundancy:                                         │
│  • Multiple load balancers                                   │
│  • Redundant network paths                                   │
│  • Failover DNS                                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Documentation Standards

### API Documentation

```
┌─────────────────────────────────────────────────────────────┐
│                    API Documentation Tools                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  OpenAPI/Swagger:                                            │
│  • Auto-generated from FastAPI                               │
│  • Available at /docs (Swagger UI)                           │
│  • Available at /redoc (ReDoc)                               │
│  • Exported as openapi.json                                  │
│                                                              │
│  Documentation Includes:                                     │
│  • Endpoint descriptions                                     │
│  • Request/response schemas                                  │
│  • Authentication requirements                               │
│  • Example requests/responses                                │
│  • Error codes and meanings                                  │
│  • Rate limits                                               │
│                                                              │
│  Versioning:                                                 │
│  • API version in URL: /api/v1/, /api/v2/                    │
│  • Deprecation notices                                       │
│  • Migration guides                                          │
│  • Changelog                                                 │
│                                                              │
│  Additional Documentation:                                   │
│  • Postman collection                                        │
│  • Integration guides                                        │
│  • Authentication tutorial                                   │
│  • Common use cases                                          │
│  • Troubleshooting guide                                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Code Documentation

```
┌─────────────────────────────────────────────────────────────┐
│                    Code Documentation Standards              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Module-Level:                                               │
│  • Purpose and responsibilities                              │
│  • Dependencies                                              │
│  • Usage examples                                            │
│                                                              │
│  Class-Level:                                                │
│  • Class purpose                                             │
│  • Attributes description                                    │
│  • Relationships with other classes                          │
│                                                              │
│  Function-Level:                                             │
│  • Docstrings (Google or NumPy style)                        │
│  • Parameters and return values                              │
│  • Exceptions raised                                         │
│  • Usage examples                                            │
│                                                              │
│  Architecture Documentation:                                 │
│  • README.md per service                                     │
│  • Architecture decision records (ADRs)                      │
│  • Deployment guides                                         │
│  • Troubleshooting guides                                    │
│  • Runbooks for operations                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Development Workflow

### Local Development Setup

```
┌─────────────────────────────────────────────────────────────┐
│                    Developer Environment                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Prerequisites:                                              │
│  • Docker and Docker Compose                                 │
│  • Python 3.11+                                              │
│  • Git                                                       │
│  • IDE (VS Code / PyCharm recommended)                       │
│                                                              │
│  Setup Steps:                                                │
│  1. Clone repository                                         │
│  2. Copy .env.example to .env for each service               │
│  3. Run: docker-compose up -d (infrastructure)               │
│  4. Run: make install-deps (all services)                    │
│  5. Run: make migrate (CRUD service)                         │
│  6. Run: make seed-data (optional test data)                 │
│  7. Run: make run-all (start all services)                   │
│                                                              │
│  Development Commands (Makefile):                            │
│  • make test: Run all tests                                  │
│  • make test-unit: Run unit tests only                       │
│  • make test-integration: Run integration tests              │
│  • make lint: Run linters                                    │
│  • make format: Format code                                  │
│  • make migrate: Run database migrations                     │
│  • make shell: Open Python shell with context                │
│  • make logs: View service logs                              │
│  • make clean: Clean up containers and volumes               │
│                                                              │
│  IDE Configuration:                                          │
│  • Python interpreter: Virtual environment                   │
│  • Linters: flake8, mypy, black                              │
│  • Debugging: Attach to running containers                   │
│  • Environment variables: Load from .env files               │
│                                                              │
│  Hot Reload:                                                 │
│  • FastAPI auto-reload enabled in development                │
│  • Mount source code as volumes in docker-compose            │
│  • Changes reflected immediately                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Git Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    Branching Strategy                        │
├───────────────────────────────────────────────── emission after operations
- Repository pattern implementation
- Complex queries and aggregations

**Domain Models**:
- Tickets
- Users
- Products
- Orders
- Categories
- Comments
- Attachments

**Technology Stack**:
- FastAPI
- SQLAlchemy (ORM)
- PostgreSQL
- Alembic (migrations)
- Kafka/RabbitMQ producer
- Pydantic for validation

---

### 5. Notification Service

**Purpose**: Handle all outbound communications

**Responsibilities**:
- Email notification sending
- SMS notification sending
- Push notifications
- Template management
- Notification history tracking
- Retry logic for failed sends
- Event consumption from message broker

**Does NOT**:
- Store domain models
- Implement business logic
- Handle authentication

**Technology Stack**:
- FastAPI
- SMTP client (for email)
- SMS gateway integration
- Kafka/RabbitMQ consumer
- Jinja2 (for templates)

---

### 6. Background Worker Service

**Purpose**: Execute long-running and scheduled tasks

**Responsibilities**:
- Report generation
- Data export operations
- Bulk data processing
- Scheduled cleanup tasks
- Analytics computation
- Event