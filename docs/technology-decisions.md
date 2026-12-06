
# Technology Decisions

## Overview

Chromata involved a combination of backend, database, AI and infrastructure technologies.

The technology choices supported the development of an AI-powered HR platform connected to structured enterprise information.

## Technology Stack

| Technology | Area | Purpose |
|---|---|---|
| Python | Backend | Application development |
| FastAPI | Backend | API and application services |
| LLMs | AI Integration | Conversational HR interactions |
| PostgreSQL | Database | Structured application data |
| Supabase | Database Platform | PostgreSQL-backed data management |
| Row-Level Security | Database Security | Tenant-level access isolation |
| Docker | Development Environment | Local application environment |
| Azure | Cloud Infrastructure | Deployment planning |
| Celery | Background Processing | Evaluated background task approach |
| FastAPI BackgroundTasks | Background Processing | Evaluated background task approach |

## Technology Considerations

### Python and FastAPI

Used for backend application development and integration of AI functionality with application services.

### PostgreSQL and Supabase

Provided the database foundation for enterprise information used by the HR platform.

### Row-Level Security

RLS was explored and tested as part of the multi-tenant database access approach.

### Docker

Used to establish a local development environment.

### Celery and BackgroundTasks

Both approaches were considered for background task execution.

The evaluation formed part of the backend architecture considerations.

### Azure

Azure deployment planning was considered as part of the infrastructure work.

## Architectural Considerations

The project required consideration of:

- Application and database separation.
- Structured enterprise data access.
- Tenant-level access isolation.
- Background task execution.
- Development and deployment environments.
