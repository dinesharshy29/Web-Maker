# 20. Deployment

## Purpose

Describe how the project is intended to be deployed.

## Proposed Deployment Flow

```mermaid
flowchart LR
    A[GitHub] --> B[CI Pipeline]
    B --> C[Build]
    C --> D[Deploy to Vercel]
```

## Recommendations

- Use Vercel for the Next.js app
- Store secrets in environment configuration
- Enable preview deployments for testing

## Assumptions

The current setup is optimized for local development and Vercel-style deployment.
