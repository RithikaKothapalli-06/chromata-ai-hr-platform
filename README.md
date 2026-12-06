
# Chromata – AI-Powered HR Platform

## Overview

Chromata is an AI-powered HR platform designed to support recruitment workflows, employee information retrieval and HR-related operations through LLM-based interactions.

The platform integrates language model capabilities with enterprise data stored in PostgreSQL, enabling users to interact with HR and finance-related information through a conversational interface.

The project focused on bringing AI-assisted information access into HR workflows while working with the underlying database structure and application requirements.

## Problem Statement

HR platforms manage different categories of information, including recruitment data, employee records and operational information.

Accessing this information often involves navigating multiple application screens or relying on manual information retrieval.

Chromata explored the use of LLM-based interactions to make HR information more accessible and support common HR workflows through an AI-powered interface.

## Solution

Developed an AI-powered HR assistant that integrates LLM interactions with enterprise data stored in PostgreSQL.

The platform supported:

- Recruitment-related workflows.
- Employee information retrieval.
- HR-related queries.
- Finance-related queries.
- Database-backed information access.

The development also involved working on database architecture, multi-tenant considerations and access isolation.

## System Architecture

The high-level architecture and component interactions are documented in:

- [System Architecture](diagrams/system-architecture.md)
- [Application Architecture](diagrams/application-architecture.md)
- [HR Workflow](diagrams/hr-workflow.md)

## Technical Stack

| Component | Technology | Purpose |
|---|---|---|
| Backend | Python, FastAPI | Application backend and API development |
| AI Integration | LLMs | Conversational HR interactions |
| Database | PostgreSQL, Supabase | Enterprise data storage |
| Database Security | Row-Level Security (RLS) | Tenant-level data access isolation |
| Containerization | Docker | Local development environment |
| Cloud Planning | Azure | Deployment planning |

## Key Contributions

- Developed an AI-powered HR assistant supporting recruitment workflows and employee information retrieval.
- Integrated LLM-based interactions with enterprise data stored in PostgreSQL.
- Supported HR and finance-related information queries.
- Worked on PostgreSQL schema design and database-level access isolation.
- Explored Row-Level Security for multi-tenant data separation.
- Set up a local Docker-based development environment.
- Evaluated background task execution approaches for application workflows.

## Engineering Considerations

The project involved several application and infrastructure considerations:

- Connecting conversational AI with structured enterprise data.
- Designing database structures for HR-related information.
- Maintaining tenant-level data isolation.
- Evaluating background processing approaches.
- Preparing the application for cloud deployment.

## Research Perspective

Chromata provides an applied engineering context for exploring the use of LLMs in enterprise HR applications.

Potential research areas include:

- Reliable retrieval of employee information through LLM-based interfaces.
- Access-controlled conversational AI for multi-tenant applications.
- Data privacy and tenant isolation in AI-powered enterprise systems.
- Evaluation of LLM responses over structured HR information.
- Human oversight in AI-assisted recruitment workflows.

These are potential research directions rather than claims of completed experiments.

## Repository Structure

```text
chromata-ai-hr-platform/
│
├── diagrams/
│   ├── system-architecture.md
│   ├── application-architecture.md
│   └── hr-workflow.md
│
├── docs/
│   ├── problem-definition.md
│   ├── technical-methodology.md
│   ├── individual-contributions.md
│   ├── technology-decisions.md
│   ├── challenges-and-solutions.md
│   └── research-directions.md
│
└── README.md
```

## Project Context

Chromata was developed as part of professional AI engineering work at Lakarya.

This repository documents the project's engineering approach, architectural considerations and potential research directions.

It does not include proprietary application code, internal employee information, database records, credentials or company-specific configurations.


## Key Achievements

- Developed an AI-powered HR assistant supporting recruitment workflows and employee information retrieval.
- Integrated LLM-based interactions with PostgreSQL-backed enterprise information.
- Worked on database schema design and Row-Level Security testing for multi-tenant data isolation.
- Established a Docker-based local development environment.
- Evaluated background processing approaches, including Celery and FastAPI BackgroundTasks.
- Explored infrastructure considerations for Azure deployment.
- Gained practical experience combining conversational AI, enterprise data management and multi-tenant application architecture.

