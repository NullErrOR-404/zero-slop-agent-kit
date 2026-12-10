# Atomic Idempotency Keys

Accepting an `Idempotency-Key` header is the contract; honouring it atomically is where double-charges and duplicate mutations are prevented.

## 1. Derive Key from Intent, Not Attempt
- **Bad:** `crypto.randomUUID()` per retry, `${userId}:${amount}` (collides valid repeats), `${orderId}:${Date.now()}`.
- **Good:** Client-generated UUID stored with the intent and reused on retry (`req.headers['idempotency-key']`), or deterministic immutable intent key (`charge:v1:${orderId}`).

## 2. Atomic Claim Before Side Effects
Never do read-then-write (`SELECT` then `INSERT`). Claim the key atomically in the database via `INSERT ... ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING *` (or unique constraint catch):
- **New claim:** Record `status = 'in_progress'`, `request_hash = sha256(canonicalBody)`, `expires_at`. Run side effect, then persist `status = 'completed'`, `response_status`, `response_body`.
- **Conflict with `in_progress`:** Return `409 Conflict` with `Retry-After` so concurrent retries wait cleanly instead of executing twice.
- **Conflict with `completed`:** Compare `existing.request_hash === requestHash`.
  - If hashes **mismatch**: fail loudly with `422 Unprocessable Entity` (`IDEMPOTENCY_KEY_REUSED`).
  - If hashes **match**: replay stored `response_status` and `response_body` without re-executing side effects.

## 3. Scope & TTL
- Always scope keys by `(tenant_id, actor_id_or_endpoint, idempotency_key)` so tenants cannot probe or collide across boundaries.
- Retain keys at least 24 hours (longer for billing/settlement workflows) and pair with downstream provider idempotency keys (e.g., Stripe `idempotencyKey`).
