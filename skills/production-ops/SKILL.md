---
name: production-ops
description: Use when instrumenting structured logs/metrics/traces, preparing a production launch checklist and rollback plan, or designing and evaluating Model Context Protocol (MCP) servers.
---

# Production Observability, Launch Readiness & MCP Engineering

Ship observable, rollback-safe production systems and clean MCP tool servers.

## Progressive References
- **Structured logging, metrics, tracing & alerting:** `references/observability-and-instrumentation/SKILL.md`
- **Production shipping, rollout & rollback gates:** `references/shipping-and-launch/SKILL.md`
- **Building & evaluating MCP servers (Node/TS & Python):** `references/mcp-builder/SKILL.md` (and `references/mcp-builder/reference/*`)

## Production Rules
- Never log raw credentials, session tokens, full payment card numbers, or unredacted PII.
- Every release needs: health check verification, reversible DB migration plan, error-rate visibility, and a concrete rollback command tested before traffic shifts.
- MCP tools must validate inputs strictly, return concise structured payloads, and include automated evaluation checks.
