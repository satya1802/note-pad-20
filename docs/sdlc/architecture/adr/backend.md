<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-09

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Serves the lean set of JSON endpoints (auth, note CRUD/auto-save, tags, search, trash) with Pydantic validation and small codebase. Hosts server-side opaque-token sessions and calls SendGrid for transactional email.

## Consequences

Not batteries-included like Django, so auth and sessions are assembled from libraries; this keeps the surface area small and running costs low, which suits a free product.
<!-- sdlc:auto:end adr -->