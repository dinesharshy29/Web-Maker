# Architecture Diagram

```mermaid
flowchart LR
    U[User] --> FE[Frontend]
    FE --> API[Routes]
    API --> AI[Gemini AI]
    FE --> STATE[Zustand State]
```
