# Decisions

Compact decision register.

## 2026-05-28 — Repo state is durable memory

Decision: treat canonical Markdown files and path conventions as the durable memory layer. Retrieval systems such as QMD may index and surface files, but should not become the source of truth.

Tradeoff: this keeps the template simple and clonable, but requires disciplined wrap-up/consolidation after sessions.
