
# Challenges and Engineering Considerations

## 1. Connecting LLM Interactions with Enterprise Data

**Challenge**

An AI-powered HR assistant needs to work with structured enterprise information rather than rely exclusively on general language model knowledge.

**Approach**

Integrated LLM-based interactions with PostgreSQL-backed application data to support employee information retrieval and HR and finance-related queries.

## 2. Multi-Tenant Data Isolation

**Challenge**

A multi-tenant HR application requires consideration of how information is separated across different tenants.

Database access should respect the boundaries defined for each tenant.

**Approach**

Worked on PostgreSQL schema design and Row-Level Security testing to explore database-level access isolation.

## 3. Background Task Execution

**Engineering Consideration**

Backend applications may need to execute tasks outside the immediate request-response cycle.

**Approach**

Evaluated Celery and FastAPI BackgroundTasks as alternative approaches to background processing.

The evaluation was part of the application's architectural planning.

## 4. Development Environment

**Engineering Consideration**

Maintaining a consistent local development environment is important when working across application and database components.

**Approach**

Established a local Docker-based development environment.

## 5. Cloud Deployment Planning

**Engineering Consideration**

Moving an AI-powered application towards cloud deployment requires consideration of its application and infrastructure requirements.

**Approach**

Worked on Azure deployment planning as part of the infrastructure considerations.

## Lessons Learned

- Enterprise AI applications need to integrate language models with structured data.
- Multi-tenant database design requires careful consideration of access boundaries.
- Database-level security is an important part of enterprise application architecture.
- Background processing choices should reflect application requirements.
- Containerized development helps establish a consistent application environment.
