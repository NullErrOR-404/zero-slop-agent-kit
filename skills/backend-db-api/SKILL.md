---
name: backend-db-api
description: Use when designing or reviewing Postgres/Supabase schemas, RLS policies, Prisma models, reversible migrations, Stripe billing guards, REST/FastAPI endpoints, or atomic idempotency keys.
---

# Backend, Database, Migrations & API Engineering

Build multi-tenant, reversible, race-safe backends and billing pipelines.

## Progressive References
- **Supabase platform & auth patterns:** `references/supabase/SKILL.md`
- **Supabase Postgres & RLS best practices:** `references/supabase-postgres-best-practices/SKILL.md`
- **Stripe + Supabase billing guards & webhook safety:** `references/stripe-supabase-billing-guard.md`
- **Supabase Edge Function caller authentication:** `references/supabase-edge-function-caller-auth.md`
- **Prisma schema & query patterns:** `references/prisma-patterns/SKILL.md`
- **Zero-downtime, reversible database migrations:** `references/database-migrations/SKILL.md`
- **REST/HTTP API design & error contracts:** `references/api-design/SKILL.md`
- **FastAPI architecture & async patterns:** `references/fastapi-patterns/SKILL.md`
- **Atomic idempotency key implementation:** `references/atomic-idempotency-keys.md`

## Non-Negotiable Production Invariants
- Enforce `tenant_id` / `org_id` in both Postgres RLS policies *and* server-side authorization checks.
- Store all monetary values as integer minor units (e.g. cents) or exact `NUMERIC` — never IEEE-754 floats.
- Protect all state-changing billing/write endpoints with atomic idempotency keys and explicit RBAC checks.
- Every schema migration must be reversible (or have an explicit expand-contract rollout plan) and tested locally before claiming done.
