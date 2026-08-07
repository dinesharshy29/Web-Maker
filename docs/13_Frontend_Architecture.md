# 13. Frontend Architecture

## Purpose

Describe the structure and rationale of the client-side experience.

## Overview

The frontend is organized around route-based experience pages and reusable UI components. It uses Next.js App Router for page composition and Zustand for shared state.

## Principles

- Keep UI components composable
- Separate page-level logic from reusable primitives
- Maintain clear state ownership

## Assumptions

The UI is currently optimized for local development and hackathon demos, not yet full-scale multi-tenant enterprise use.
