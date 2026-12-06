
# Technical Methodology

## Overview

The development approach focused on integrating LLM-based functionality into an HR application backed by structured enterprise data.

The methodology covered application development, database integration and multi-tenant architecture considerations.

## 1. AI-Powered HR Interactions

LLM-based interactions were integrated into the HR platform to support:

- Recruitment workflows.
- Employee information retrieval.
- HR-related queries.
- Finance-related queries.

The intention was to make HR information accessible through a conversational application experience.

## 2. Backend and Database Integration

Python and FastAPI were used for backend development.

PostgreSQL, accessed through Supabase, provided the database foundation for enterprise information.

The integration connected AI-powered application functionality with structured database-backed information.

## 3. Multi-Tenant Database Considerations

The project involved working on database schema design and Row-Level Security considerations.

RLS was explored and tested as a mechanism for enforcing database-level access boundaries in a multi-tenant environment.

## 4. Development Environment

A local Docker-based development environment was established to support application development.

## 5. Background Processing Considerations

Different approaches to background task execution were evaluated, including Celery and FastAPI BackgroundTasks.

The consideration was part of the application's backend and infrastructure planning.

## 6. Cloud Deployment Planning

Azure deployment planning was considered as part of the application's infrastructure work.

This documentation describes deployment planning and does not claim a completed production Azure deployment.

## Methodological Considerations

The project involved balancing conversational AI functionality with database structure, access isolation and application-level requirements.
