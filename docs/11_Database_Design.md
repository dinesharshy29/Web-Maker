# 11. Database Design

## Purpose

Outline the expected data model for future persistence.

## Current State

The current implementation is primarily local-state-driven and does not yet require a production database.

## Suggested Entities

| Table | Purpose |
| --- | --- |
| users | Identity and metadata |
| projects | Website projects |
| pages | Page structure and content |
| assets | Uploaded or generated media |

## ER Diagram

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    PROJECTS ||--o{ PAGES : contains
    PROJECTS ||--o{ ASSETS : references
```

## Assumptions

Postgres or Supabase is a likely production choice for persistence and relational integrity.
