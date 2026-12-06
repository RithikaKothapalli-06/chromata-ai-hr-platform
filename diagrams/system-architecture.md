
# System Architecture

## Overview

Chromata combines an AI-powered interaction layer with an enterprise data layer to support HR-related workflows and employee information retrieval.

The application connects LLM-based interactions with PostgreSQL-backed information while considering database-level access isolation.

## Architecture Diagram

```mermaid
flowchart TD
    A["HR Platform Users"]
    B["Chromata Application"]
    C["AI Assistant"]
    D["LLM Integration"]
    E["Application Backend"]
    F["PostgreSQL / Supabase"]
    G["HR and Recruitment Data"]
    H["Employee and Finance Information"]
    I["Response to User"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> E
    H --> E
    E --> D
    D --> I
    I --> A
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| HR Platform | Provides the application interface |
| AI Assistant | Supports conversational interactions |
| LLM Integration | Processes user queries |
| Backend | Connects application functionality with enterprise data |
| PostgreSQL / Supabase | Stores application information |
| HR Data | Supports recruitment and HR-related workflows |
| Employee Information | Supports employee information retrieval |

## Architecture Considerations

The architecture separates conversational AI capabilities from the underlying application data layer.

This separation is important when building enterprise applications where LLM interactions need to work with structured information rather than operate independently of the application's data and access controls.
