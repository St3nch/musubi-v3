# Architecture

## Direction

PostgreSQL 18 is the canonical institutional store. Use a small Python/Psycopg application and maintained MCP SDK for bounded semantic access. Qualify the exact SDK release and intended subscription-client transport. The consuming LLM performs reasoning; no resident generative model or metered inference dependency.

Separate trust boundaries:

- Knowledge reader: restricted database read functions, no mutation credentials, project mounts, GitHub credentials or arbitrary execution.
- Trusted approval/apply path: exact canonical payload approval, actor binding, expected revision, replay protection and atomic history. Reuse qualified v2 mechanisms where compatible.
- Independent native reader: separately authorized current source observations. The reasoner composes its results with Musubi evidence. Musubi does not authenticate an observation merely because a caller submits it. Preserve local committed authority views initially; register other views explicitly.
- PostgreSQL: canonical items, revisions, evidence, approvals, history and approved relationships. Derived search representations are rebuildable and revision-keyed; enforce eligibility independently of index freshness.

Use a restrained domain model, distinguishing knowledge kind, retention, epistemic standing, authority, applicability and recorded history. Admit typed relationships for demonstrated use cases, not a universal ontology.

## Discovery

Ranked PostgreSQL full-text search and bounded relationship traversal first. Return compact identifiers, labels and material qualifications; inspect/trace progressively with bounded batching where useful. Evaluate pgvector and local CPU embeddings early against lexical/relational retrieval. Rank is not truth. Never let stale derivatives resurrect withdrawn guidance.

## Deployment

Qualify a dedicated unprivileged systemd service identity, restricted credentials, explicit socket/transport access, bounded resources and useful diagnostics. Launch the native reader independently; evaluate reuse of the v2 adapter before replacement. Do not compose incompatible isolation mechanisms. The intended real client must work end to end.

Exact transport, source-reader implementation, embedding model and final service controls remain qualification choices, not accepted implementation facts.
