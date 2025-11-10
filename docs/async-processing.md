## Service Communication Flow

### Request Flow (Synchronous)

```
Frontend Request
    ↓
API Gateway (Entry Point)
    ↓
┌───────────────────────────────────┐
│ Step 1: JWT Token Validation     │
│ Verify token signature & expiry  │
└───────────────┬───────────────────┘
                ↓
    ┌──────────────────────┐
    │  AuthN Service       │
    │  Validate JWT        │
    └──────────┬───────────┘
               ↓
        [Token Valid?]
               ↓ Yes
┌──────────────────────────────────┐
│ Step 2: Permission Check         │
│ Verify user has required access  │
└───────────────┬──────────────────┘
                ↓
    ┌──────────────────────┐
    │  AuthZ Service       │
    │  Check Permissions   │
    └──────────┬───────────┘
               ↓
        [Has Permission?]
               ↓ Yes
┌──────────────────────────────────┐
│ Step 3: Business Logic Execution │
│ Perform CRUD operations          │
└───────────────┬──────────────────┘
                ↓
    ┌──────────────────────┐
    │  CRUD Service        │
    │  Execute Operation   │
    └──────────┬───────────┘
               ↓
        [Operation Success]
               ↓
┌──────────────────────────────────┐
│ Step 4: Emit Event (if needed)   │
│ Publish to message broker        │
└───────────────┬──────────────────┘
                ↓
           Return Response
                ↓
           API Gateway
                ↓
            Frontend
```

### Event Flow (Asynchronous)

**Pattern 1: Event-Driven (Kafka)**

```
CRUD Service performs operation
    ↓
Emit Event to Kafka/RabbitMQ
    ↓
┌─────────────────────────────────────┐
│         Message Broker              │
│  (Event stored in topic/queue)      │
└────────┬───────────────────┬────────┘
         │                   │
         │ Subscribe         │ Subscribe
         ↓                   ↓
┌──────────────────┐  ┌────────────────────┐
│ Notification     │  │ Worker Service     │
│ Service          │  │ (Kafka Consumer)   │
├──────────────────┤  ├────────────────────┤
│ Consumes Event   │  │ Consumes Event     │
│      ↓           │  │      ↓             │
│ Send Email/SMS   │  │ Process Event      │
│      ↓           │  │      ↓             │
│ Log Result       │  │ Store Result       │
└──────────────────┘  └────────────────────┘
```

**Pattern 2: Task Queue (Celery)**

```
CRUD Service / API Gateway needs heavy processing
    ↓
Invoke Celery Task (async)
    ↓
┌─────────────────────────────────────┐
│      Redis (Celery Broker)          │
│  Task queued with metadata          │
└─────────────┬───────────────────────┘
              │
              │ Pull tasks
              ↓
    ┌─────────────────────┐
    │  Celery Workers     │
    │  (Worker Service)   │
    ├─────────────────────┤
    │  Worker 1: reports  │
    │  Worker 2: exports  │
    │  Worker 3: cleanup  │
    └─────────┬───────────┘
              │
              │ Store result
              ↓
    ┌─────────────────────┐
    │ Redis (Result Store)│
    │  Task ID → Result   │
    └─────────────────────┘
              │
              │ Poll for result
              ↓
    Original Caller (API)
    Returns result to client
```

**Pattern 3: Scheduled Tasks (Celery Beat)**

```
┌─────────────────────────────────────┐
│        Celery Beat Scheduler        │
│  Runs on single worker instance     │
├─────────────────────────────────────┤
│  Schedule:                          │
│  • Daily report: 2 AM daily         │
│  • Cleanup: Every 6 hours           │
│  • Analytics: Hourly                │
│  • Health check: Every 5 minutes    │
└─────────────┬───────────────────────┘
              │
              │ Enqueue tasks at schedule
              ↓
    ┌─────────────────────┐
    │  Redis (Broker)     │
    └─────────┬───────────┘
              │
              │ Workers pick up tasks
              ↓
    ┌─────────────────────┐
    │  Celery Workers     │
    │  Execute scheduled  │
    │  tasks              │
    └─────────────────────┘
```

**Hybrid Approach Decision Matrix:**

```
Use Celery When:
• Direct task invocation needed (e.g., API triggers report generation)
• Retry logic with exponential backoff required
• Task prioritization needed
• Task result needed by caller
• Scheduled/periodic tasks
• Task chaining and workflows

Use Kafka When:
• Event notification pattern (fire and forget)
• Multiple consumers need same event
• Event replay capability needed
• High throughput required
• Decoupled architecture preferred
• Audit trail of events needed
```

---

## Celery Architecture

### Celery Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Celery Architecture                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Celery Beat (Scheduler)                 │   │
│  │  • Runs on single worker instance                    │   │
│  │  • Stores schedule in Redis or database              │   │
│  │  • Prevents duplicate scheduled tasks                │   │
│  └─────────────────┬────────────────────────────────────┘   │
│                    │                                         │
│                    │ Enqueues tasks                          │
│                    ▼                                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Redis (Message Broker)                  │   │
│  │                                                      │   │
│  │  Queues:                                             │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ celery (default queue)                         │ │   │
│  │  │  • General purpose tasks                       │ │   │
│  │  │  • Priority: Normal                            │ │   │
│  │  │  • Concurrency: 4 workers                      │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │                                                      │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ reports (high priority)                        │ │   │
│  │  │  • Report generation tasks                     │ │   │
│  │  │  • Priority: High                              │ │   │
│  │  │  • Concurrency: 2 dedicated workers            │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │                                                      │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ exports (medium priority)                      │ │   │
│  │  │  • Data export tasks                           │ │   │
│  │  │  • Priority: Medium                            │ │   │
│  │  │  • Concurrency: 2 workers                      │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │                                                      │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ cleanup (low priority)                         │ │   │
│  │  │  • Maintenance tasks                           │ │   │
│  │  │  • Priority: Low                               │ │   │
│  │  │  • Concurrency: 1 worker                       │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  │                                                      │   │
│  │  ┌────────────────────────────────────────────────┐ │   │
│  │  │ notifications (dedicated)                      │ │   │
│  │  │  • Email/SMS tasks                             │ │   │
│  │  │  • Priority: High                              │ │   │
│  │  │  • Concurrency: 3 workers                      │ │   │
│  │  └────────────────────────────────────────────────┘ │   │
│  └─────────────────┬────────────────────────────────────┘   │
│                    │                                         │
│                    │ Workers pull tasks                      │
│                    ▼                                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Celery Workers Pool                     │   │
│  │                                                      │   │
│  │  Worker 1 (reports queue)                            │   │
│  │  ├─ Process 1: Generating monthly report             │   │
│  │  └─ Process 2: Idle                                  │   │
│  │                                                      │   │
│  │  Worker 2 (exports queue)                            │   │
│  │  ├─ Process 1: Exporting ticket data                 │   │
│  │  └─ Process 2: Idle                                  │   │
│  │                                                      │   │
│  │  Worker 3 (notifications queue)                      │   │
│  │  ├─ Process 1: Sending email batch                   │   │
│  │  ├─ Process 2: Sending SMS                           │   │
│  │  └─ Process 3: Idle                                  │   │
│  │                                                      │   │
│  │  Worker 4 (celery queue - general)                   │   │
│  │  ├─ Process 1: Processing task                       │   │
│  │  ├─ Process 2: Processing task                       │   │
│  │  ├─ Process 3: Idle                                  │   │
│  │  └─ Process 4: Idle                                  │   │
│  │                                                      │   │
│  │  Worker 5 (cleanup queue)                            │   │
│  │  └─ Process 1: Running cleanup job                   │   │
│  └─────────────────┬────────────────────────────────────┘   │
│                    │                                         │
│                    │ Store results                           │
│                    ▼                                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Redis (Result Backend)                       │   │
│  │  • Stores task results                               │   │
│  │  • Stores task state (PENDING, STARTED, SUCCESS)     │   │
│  │  • TTL: 24 hours                                     │   │
│  │  • Key pattern: celery-task-meta-{task_id}           │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Flower (Monitoring Dashboard)                │   │
│  │  • Real-time task monitoring                         │   │
│  │  • Worker status and statistics                      │   │
│  │  • Task history and results                          │   │
│  │  • Queue lengths and throughput                      │   │
│  │  • Task revoke and retry controls                    │   │
│  │  • Available at: http://localhost:5555               │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Celery Task Examples

```
┌─────────────────────────────────────────────────────────────┐
│                    Task Definitions                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Task 1: Generate Report (High Priority)                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.generate_ticket_report                    │ │
│  │  Queue: reports                                        │ │
│  │  Rate Limit: 10/minute                                 │ │
│  │  Soft Timeout: 300 seconds                             │ │
│  │  Hard Timeout: 360 seconds                             │ │
│  │  Max Retries: 3                                        │ │
│  │  Retry Backoff: True (exponential)                     │ │
│  │  Acks Late: True (task acknowledged after completion)  │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Fetch ticket data from CRUD service                │ │
│  │  2. Aggregate and compute statistics                   │ │
│  │  3. Generate PDF/Excel file                            │ │
│  │  4. Upload to S3 or file storage                       │ │
│  │  5. Return download URL                                │ │
│  │  6. Emit event: report.generated                       │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Task 2: Export Data (Medium Priority)                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.export_tickets_csv                        │ │
│  │  Queue: exports                                        │ │
│  │  Rate Limit: 5/minute                                  │ │
│  │  Soft Timeout: 600 seconds                             │ │
│  │  Hard Timeout: 720 seconds                             │ │
│  │  Max Retries: 2                                        │ │
│  │  Bind: True (access task instance)                     │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Query tickets with filters                         │ │
│  │  2. Stream data in batches (pagination)                │ │
│  │  3. Write to CSV file incrementally                    │ │
│  │  4. Update task progress: self.update_state()          │ │
│  │  5. Upload final file                                  │ │
│  │  6. Send notification to user                          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Task 3: Send Bulk Emails (High Priority)                    │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.send_bulk_email                           │ │
│  │  Queue: notifications                                  │ │
│  │  Rate Limit: 100/minute                                │ │
│  │  Soft Timeout: 120 seconds                             │ │
│  │  Max Retries: 5                                        │ │
│  │  Retry Backoff: True                                   │ │
│  │  Autoretry For: (SMTPException, ConnectionError)       │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Chunk recipients into batches                      │ │
│  │  2. Render email template                              │ │
│  │  3. Send batch via SMTP                                │ │
│  │  4. Handle bounces and failures                        │ │
│  │  5. Log delivery status                                │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Task 4: Cleanup Old Data (Low Priority - Scheduled)         │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.cleanup_old_tickets                       │ │
│  │  Queue: cleanup                                        │ │
│  │  Schedule: Every day at 3:00 AM                        │ │
│  │  Soft Timeout: 3600 seconds                            │ │
│  │  Max Retries: 1                                        │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Query tickets older than retention policy          │ │
│  │  2. Archive to cold storage                            │ │
│  │  3. Soft delete or hard delete from main DB            │ │
│  │  4. Emit event: cleanup.completed                      │ │
│  │  5. Log cleanup statistics                             │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Task 5: Analytics Processing (Scheduled)                    │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.compute_analytics                         │ │
│  │  Queue: celery                                         │ │
│  │  Schedule: Every hour                                  │ │
│  │  Soft Timeout: 600 seconds                             │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Aggregate ticket metrics                           │ │
│  │  2. Compute SLA compliance                             │ │
│  │  3. Calculate trends                                   │ │
│  │  4. Store in analytics DB or cache                     │ │
│  │  5. Update dashboard data                              │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Task 6: Health Check (Scheduled)                            │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Name: tasks.health_check_services                     │ │
│  │  Queue: celery                                         │ │
│  │  Schedule: Every 5 minutes                             │ │
│  │  Soft Timeout: 30 seconds                              │ │
│  │                                                        │ │
│  │  Flow:                                                 │ │
│  │  1. Ping all services (AuthN, AuthZ, CRUD)             │ │
│  │  2. Check database connectivity                        │ │
│  │  3. Verify Kafka broker status                         │ │
│  │  4. Send alerts if services down                       │ │
│  │  5. Update service status in monitoring                │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Celery Beat Schedule Configuration

```
┌─────────────────────────────────────────────────────────────┐
│                    Scheduled Tasks                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Schedule Definition:                                        │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Daily Report Generation                         │ │
│  │  Schedule: crontab(hour=2, minute=0)                   │ │
│  │  Task: tasks.generate_daily_report                     │ │
│  │  Args: ['summary', 'all_tickets']                      │ │
│  │  Options: {'queue': 'reports', 'priority': 9}          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Cleanup Old Tickets                             │ │
│  │  Schedule: crontab(hour=3, minute=0)                   │ │
│  │  Task: tasks.cleanup_old_tickets                       │ │
│  │  Options: {'queue': 'cleanup'}                         │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Hourly Analytics                                │ │
│  │  Schedule: crontab(minute=0)  # Every hour             │ │
│  │  Task: tasks.compute_analytics                         │ │
│  │  Options: {'expires': 3300}  # 55 minutes             │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Cache Warmup                                    │ │
│  │  Schedule: crontab(minute='*/15')  # Every 15 min      │ │
│  │  Task: tasks.warmup_cache                              │ │
│  │  Options: {'queue': 'celery'}                          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Service Health Check                            │ │
│  │  Schedule: crontab(minute='*/5')  # Every 5 minutes    │ │
│  │  Task: tasks.health_check_services                     │ │
│  │  Options: {'expires': 240}                             │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Task: Database Backup Verification                    │ │
│  │  Schedule: crontab(hour=4, minute=30, day_of_week=1)  │ │
│  │  Task: tasks.verify_backups                            │ │
│  │  Options: {'queue': 'cleanup', 'priority': 8}          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Schedule Storage:                                           │
│  • Redis-based: celerybeat-schedule key                     │
│  • Persistent across restarts                               │
│  • Single Beat instance (leader election if clustered)      │
│                                                              │
│  Timezone Configuration:                                     │
│  • Default: UTC                                              │
│  • Configurable per deployment                              │
│  • DST handling automatic                                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Task Invocation Patterns

```
┌─────────────────────────────────────────────────────────────┐
│                    Calling Celery Tasks                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Pattern 1: Fire and Forget (Async)                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  # From CRUD Service or API Gateway                    │ │
│  │  result = tasks.generate_report.delay(                 │ │
│  │      ticket_ids=[1, 2, 3],                             │ │
│  │      format='pdf'                                      │ │
│  │  )                                                     │ │
│  │  # Returns immediately with task_id                    │ │
│  │  return {"task_id": result.id, "status": "pending"}   │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Pattern 2: Check Task Status

---

## Message Broker (Kafka) Architecture

### Topic Structure

```
┌────────────────────────────────────────────────────────────┐
│                      KAFKA TOPICS                           │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  Topic: ticket.events                                       │
│  ├── Partition 0                                            │
│  ├── Partition 1                                            │
│  └── Partition 2                                            │
│                                                             │
│  Events:                                                    │
│  • ticket.created                                           │
│  • ticket.updated                                           │
│  • ticket.deleted                                           │
│  • ticket.status_changed                                    │
│  • ticket.assigned                                          │
│                                                             │
│  Consumers:                                                 │
│  • notification-service (email/sms)                         │
│  • worker-service (analytics)                               │
│                                                             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  Topic: user.events                                         │
│  ├── Partition 0                                            │
│  └── Partition 1                                            │
│                                                             │
│  Events:                                                    │
│  • user.registered                                          │
│  • user.updated                                             │
│  • user.deleted                                             │
│  • user.password_reset                                      │
│                                                             │
│  Consumers:                                                 │
│  • notification-service (welcome email)                     │
│  • worker-service (user analytics)                          │
│                                                             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  Topic: report.events                                       │
│  └── Partition 0                                            │
│                                                             │
│  Events:                                                    │
│  • report.requested                                         │
│  • export.requested                                         │
│                                                             │
│  Consumers:                                                 │
│  • worker-service (heavy processing)                        │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### Event Schema Structure

```
Base Event Structure:
{
  "event_id": "uuid",
  "event_type": "ticket.created",
  "timestamp": "ISO8601 datetime",
  "version": "1.0",
  "source_service": "crud-service",
  "correlation_id": "uuid",
  "metadata": {},
  "payload": {
    // Event-specific data
  }
}

Example: ticket.created
{
  "event_id": "123e4567-e89b-12d3-a456-426614174000",
  "event_type": "ticket.created",
  "timestamp": "2025-01-15T10:30:00Z",
  "version": "1.0",
  "source_service": "crud-service",
  "correlation_id": "req-123456",
  "metadata": {
    "user_id": "user-789",
    "ip_address": "192.168.1.1"
  },
  "payload": {
    "ticket_id": "ticket-001",
    "title": "System Error",
    "priority": "high",
    "assigned_to": "user-456",
    "created_by": "user-789"
  }
}
```

---

## Project Folder Structure

```
enterprise-fastapi-microservices/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── Makefile
│
├── docs/
│   ├── architecture.md
│   ├── api-specifications.md
│   ├── deployment-guide.md
│   └── development-guide.md
│
├── scripts/
│   ├── init-db.sh
│   ├── setup-kafka-topics.sh
│   └── run-migrations.sh
│
└── services/
    │
    ├── api-gateway/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── start.sh
    │   └── app/
    │       ├── __init__.py
    │       ├── main.py
    │       ├── core/
    │       │   ├── __init__.py
    │       │   ├── config.py
    │       │   ├── security.py
    │       │   └── dependencies.py
    │       ├── api/
    │       │   ├── __init__.py
    │       │   ├── routes.py
    │       │   └── middleware.py
    │       ├── services/
    │       │   ├── __init__.py
    │       │   ├── auth_client.py
    │       │   ├── authz_client.py
    │       │   └── crud_client.py
    │       └── schemas/
    │           ├── __init__.py
    │           └── responses.py
    │
    ├── authn-service/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── start.sh
    │   └── app/
    │       ├── __init__.py
    │       ├── main.py
    │       ├── core/
    │       │   ├── __init__.py
    │       │   ├── config.py
    │       │   └── security.py
    │       ├── api/
    │       │   ├── __init__.py
    │       │   └── routes.py
    │       ├── services/
    │       │   ├── __init__.py
    │       │   └── auth_service.py
    │       └── schemas/
    │           ├── __init__.py
    │           ├── auth.py
    │           └── token.py
    │
    ├── authz-service/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── start.sh
    │   └── app/
    │       ├── __init__.py
    │       ├── main.py
    │       ├── core/
    │       │   ├── __init__.py
    │       │   ├── config.py
    │       │   └── permissions.py
    │       ├── api/
    │       │   ├── __init__.py
    │       │   └── routes.py
    │       ├── services/
    │       │   ├── __init__.py
    │       │   └── authz_service.py
    │       └── schemas/
    │           ├── __init__.py
    │           └── authz.py
    │
    ├── crud-service/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── alembic.ini
    │   ├── start.sh
    │   ├── migrations/
    │   │   ├── env.py
    │   │   ├── script.py.mako
    │   │   └── versions/
    │   └── app/
    │       ├── __init__.py
    │       ├── main.py
    │       ├── core/
    │       │   ├── __init__.py
    │       │   ├── config.py
    │       │   └── database.py
    │       ├── models/
    │       │   ├── __init__.py
    │       │   ├── base.py
    │       │   ├── ticket.py
    │       │   ├── user.py
    │       │   ├── product.py
    │       │   ├── comment.py
    │       │   ├── attachment.py
    │       │   └── category.py
    │       ├── schemas/
    │       │   ├── __init__.py
    │       │   ├── ticket.py
    │       │   ├── user.py
    │       │   ├── product.py
    │       │   ├── comment.py
    │       │   ├── attachment.py
    │       │   └── category.py
    │       ├── repositories/
    │       │   ├── __init__.py
    │       │   ├── base.py
    │       │   ├── ticket_repo.py
    │       │   ├── user_repo.py
    │       │   ├── product_repo.py
    │       │   ├── comment_repo.py
    │       │   └── attachment_repo.py
    │       ├── services/
    │       │   ├── __init__.py
    │       │   ├── ticket_service.py
    │       │   ├── user_service.py
    │       │   ├── product_service.py
    │       │   └── event_publisher.py
    │       ├── api/
    │       │   ├── __init__.py
    │       │   ├── tickets.py
    │       │   ├── users.py
    │       │   ├── products.py
    │       │   └── comments.py
    │       └── messaging/
    │           ├── __init__.py
    │           ├── kafka_producer.py
    │           ├── rabbitmq_producer.py
    │           └── events.py
    │
    ├── notification-service/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── start.sh
    │   ├── templates/
    │   │   ├── email/
    │   │   │   ├── ticket_created.html
    │   │   │   ├── ticket_assigned.html
    │   │   │   └── user_welcome.html
    │   │   └── sms/
    │   │       ├── ticket_urgent.txt
    │   │       └── password_reset.txt
    │   └── app/
    │       ├── __init__.py
    │       ├── main.py
    │       ├── core/
    │       │   ├── __init__.py
    │       │   └── config.py
    │       ├── services/
    │       │   ├── __init__.py
    │       │   ├── email_service.py
    │       │   ├── sms_service.py
    │       │   └── template_service.py
    │       ├── messaging/
    │       │   ├── __init__.py
    │       │   ├── kafka_consumer.py
    │       │   └── event_handlers.py
    │       └── schemas/
    │           ├── __init__.py
    │           └── notification.py
    │
    └── worker-service/
        ├── Dockerfile
        ├── requirements.txt
        ├── .env.example
        ├── start.sh
        └── app/
            ├── __init__.py
            ├── main.py
            ├── core/
            │   ├── __init__.py
            │   └── config.py
            ├── tasks/
            │   ├── __init__.py
            │   ├── report_tasks.py
            │   ├── export_tasks.py
            │   └── analytics_tasks.py
            ├── messaging/
            │   ├── __init__.py
            │   ├── kafka_consumer.py
            │   └── event_handlers.py
            └── schemas/
                ├── __init__.py
                └── task.py
```

---

## API Endpoint Structure

### API Gateway Endpoints

```
Base URL: http://localhost:8000

Authentication:
POST   /api/v1/auth/login
POST   /api/v1/auth/register
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout

Tickets:
GET    /api/v1/tickets
POST   /api/v1/tickets
GET    /api/v1/tickets/{ticket_id}
PUT    /api/v1/tickets/{ticket_id}
PATCH  /api/v1/tickets/{ticket_id}
DELETE /api/v1/tickets/{ticket_id}
GET    /api/v1/tickets/{ticket_id}/comments
POST   /api/v1/tickets/{ticket_id}/comments
POST   /api/v1/tickets/{ticket_id}/assign

Users:
GET    /api/v1/users
GET    /api/v1/users/{user_id}
PUT    /api/v1/users/{user_id}
DELETE /api/v1/users/{user_id}
GET    /api/v1/users/me

Products:
GET    /api/v1/products
POST   /api/v1/products
GET    /api/v1/products/{product_id}
PUT    /api/v1/products/{product_id}
DELETE /api/v1/products/{product_id}

Reports:
POST   /api/v1/reports/generate
GET    /api/v1/reports/{report_id}
POST   /api/v1/exports/tickets
GET    /api/v1/exports/{export_id}
```
