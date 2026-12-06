# Musubi v3

**Evidence-backed institutional memory for AI-assisted engineering.**

Musubi enables AI assistants to discover, understand, and reuse institutional knowledge across independent software projects while preserving evidence, context, and source authority.

## Core capabilities

- Human-approved knowledge retention
- Evidence provenance and material qualifications
- Cross-project knowledge discovery
- Versioned knowledge, corrections, and withdrawal
- Relationships between exact knowledge revisions
- Independent verification of native source documents
- Read-only MCP integration
- Human review and approval Console

## Architecture

Musubi separates institutional knowledge, native source verification, and human approval into distinct trust boundaries.

PostgreSQL provides the authoritative knowledge store and ranked full-text search. Independent MCP services expose retained knowledge and authorized Git documents without granting AI assistants direct database access or mutation authority.

## Technology stack

- Python 3.12
- PostgreSQL 18
- FastMCP and Model Context Protocol
- Psycopg and Pydantic
- Git and Bubblewrap
- Starlette, Uvicorn, and Jinja2

## Development status

Musubi v3 is in active development. The core knowledge lifecycle, retrieval interfaces, native source reader, and human approval workflow have been implemented and verified in synthetic test environments.

Private Console commissioning and production qualification remain in progress. The public repository currently trails the verified implementation.

## Documentation

- [Product](docs/product.md)
- [Architecture](docs/architecture.md)
- [Development](docs/development.md)
- [Design decisions](docs/decisions.md)

---

Part of [VedaOps](https://vedaops.dev).
