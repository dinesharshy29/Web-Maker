# 16. Security

## Purpose

Summarize the security posture of the product.

## Core Controls

- Secret management for API keys
- HTTPS in deployment
- Input validation on request routes
- Careful error handling to avoid leaking internals

## Threats Considered

- API key leakage
- XSS from generated content
- Prompt injection

## Assumptions

Additional hardening will be introduced as the app moves into production.
