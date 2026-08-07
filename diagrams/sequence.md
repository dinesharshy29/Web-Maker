# Sequence Diagram

```mermaid
sequenceDiagram
    User->>Frontend: Submit prompt
    Frontend->>API: POST /api/generate
    API->>Gemini: Generate content
    Gemini-->>API: Response
    API-->>Frontend: HTML payload
```
