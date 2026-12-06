
# Application Architecture

## Overview

The application architecture describes the main logical components involved in Chromata's AI-assisted HR functionality.

It focuses on the interaction between the application, LLM integration, backend services and database.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Application["Application Layer"]
        A["HR Platform Interface"]
        B["Conversational Interaction"]
    end

    subgraph AI["AI Integration Layer"]
        C["LLM Integration"]
        D["Query Interpretation"]
    end

    subgraph Backend["Backend Layer"]
        E["Python / FastAPI"]
        F["Application Logic"]
    end

    subgraph Data["Data Layer"]
        G["Supabase / PostgreSQL"]
        H["Database Access Controls"]
        I["HR and Employee Information"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> F
    F --> C
    C --> B
```

## Layer Responsibilities

### 1. Application Layer

Provides the interface through which users interact with the HR platform and access AI-assisted functionality.

### 2. AI Integration Layer

Supports LLM-based interactions for HR-related queries, recruitment workflows and employee information retrieval.

### 3. Backend Layer

Python and FastAPI provide the backend application foundation for integrating AI functionality with enterprise data.

### 4. Data Layer

PostgreSQL, accessed through Supabase, provides the database foundation for application information.

Database-level access isolation was also an important consideration in the multi-tenant design.

## Design Considerations

- Separating application logic from AI interactions.
- Integrating LLM functionality with structured enterprise data.
- Maintaining database-level access boundaries.
- Supporting different categories of HR-related information.
