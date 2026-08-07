# Security Policy

## Supported Versions

Security updates are prioritized for the latest release branch.

## Reporting a Vulnerability

Please report vulnerabilities privately via email rather than opening a public issue.

## Current Security Measures

- Environment variables are expected to remain local and secret.
- API keys should never be committed to source control.
- HTTPS should be used in production deployments.
- Input validation and server-side checks are expected in all AI routes.

## Assumptions

This documentation assumes the project is deployed behind a modern hosting platform with TLS and secret management enabled.
