# 10. System Architecture

## Purpose

Describe the high-level technical architecture.

## Overview

The system uses a Next.js frontend backed by API routes that call Gemini and serve generated content to the client side.

## Architecture Diagram

```mermaid
flowchart LR
    U[User] --> FE[Next.js Frontend]
    FE --> API[API Routes]
    API --> AI[Gemini AI Module]
    FE --> State[Zustand State]
```

## Components

- Frontend: React and TypeScript UI
- API Layer: route handlers for generation, cloning, search, and tweaks
- AI Layer: Gemini-powered content and search logic
- State Layer: local UI state and editor context

## Assumptions

A production deployment would add a managed database and authentication layer.
