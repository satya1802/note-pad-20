# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Overall system shape: a React 19 SPA calling a FastAPI JSON API over HTTPS, backed by PostgreSQL 16 on AWS, with SendGrid for email. Cross-origin SPA/API deployment drove the choice of server-side opaque-token sessions sent as Authorization: Bearer instead of cookies.

Approved v1 architecture. Lightweight, always-online notepad web app. Frontend: React 19 SPA with live rich-text editor, tickable checklists, tag filtering, full-text search and trash. Backend: FastAPI 0.115 JSON API. Data store: PostgreSQL 16 on AWS RDS. Notes, tags and trash are private per user, stored as structured records; note formatting kept as rich-text JSON; search via PostgreSQL built-in full-text search. Accounts use email/password sign-in with SendGrid for verification/reset emails. Because SPA and API are served from different origins, sign-in uses server-side opaque-token sessions returned in the response body and sent as Authorization: Bearer, not cookies.

### ARCH-002 · approved · source: architecture:component:web_frontend

The Notepad Web SPA is a responsive React 19 single-page app covering sign-in/registration, rich-text editing with checklists, note list, tag filter, full-text search, trash/restore, and auto-save with save/connection feedback.

Component: web_frontend - Notepad Web SPA (React 19). Responsible for: sign-in/registration flows, rich-text note editor with checklists, note list, tag filter, full-text search, trash/restore, auto-save with save/connection feedback. Stores the opaque session token client-side and sends it as Authorization: Bearer on every API call.

**Related:** US-001, US-002

### ARCH-003 · approved · source: architecture:component:api_backend

The Notes API (FastAPI 0.115) is the JSON REST backend handling authentication, session management, note CRUD/auto-save, tags, full-text search and trash lifecycle, strictly scoped to each user's own data.

Component: api_backend - Notes API (FastAPI 0.115). Responsible for: authentication (register, verify, login, logout, password reset), server-side session management with opaque tokens, note CRUD with auto-save, tags and tag filtering, PostgreSQL full-text search, trash/restore/permanent-delete. Enforces that each user only ever accesses their own notes. Sends transactional email via SendGrid.

**Related:** US-001, US-002

### ARCH-004 · approved · source: architecture:component:database

PostgreSQL 16 is the single durable, backed-up store for users, sessions, tokens, notes, tags and tag links, providing full-text search via tsvector and encryption at rest.

Component: database - PostgreSQL Database (PostgreSQL 16). Durable, backed-up store for users, sessions, verification/reset tokens, notes (rich-text JSON and extracted plain text), tags and note-tag links. Provides full-text search over note text via tsvector and encrypts data at rest.

### ARCH-005 · approved · source: architecture:component:email_service

SendGrid delivers email-verification and password-reset messages for the auth flows.

Component: email_service - Transactional Email (SendGrid). Delivers email-verification and password-reset messages reliably to the inbox.

### ARCH-006 · approved · source: architecture:critical_path:sign_in

Sign-in issues an opaque session token stored by the SPA and sent as Authorization: Bearer on later calls. Login failures give a generic message that does not reveal which field was wrong, and unverified accounts are refused with a resend option.

Critical path: Sign in with email and password (opaque-token session). A verified user signs in and receives an opaque session token in the response body; the SPA stores it and sends it as Authorization: Bearer on every subsequent call. Failures return a generic message that does not reveal which field was wrong (NFR-003). Unverified accounts are refused with a resend option (AC-005).

**Related:** NFR-003, AC-005

### ARCH-007 · approved · source: architecture:critical_path:auto_save

The SPA debounces edits and PATCHes the note; the API updates rich-text JSON, extracted plain text and updated_at, and the SPA confirms the save. On network loss the SPA shows changes cannot be saved until reconnected; ownership is enforced on every write.

Critical path: Auto-save a note. As the user edits, the SPA debounces changes and PATCHes the note. The API updates the rich-text JSON and the extracted plain text, refreshes updated_at, and the SPA shows a saved confirmation. On network loss the SPA shows that changes cannot be saved until reconnected (NFR-008, AC-024). Ownership is enforced on every write (NFR-006).

**Related:** NFR-006, NFR-008, AC-024

### ARCH-008 · approved · source: architecture:critical_path:search

Searches run a PostgreSQL full-text query over extracted note text, scoped to the signed-in user, returning only matching active notes with a clear no-results state.

Critical path: Full-text search across own notes. The user searches by word or phrase; the API runs a PostgreSQL full-text query over the extracted note text, scoped to the signed-in user, returning only matching active notes and a clear no-results state when none match (AC-038/039/040, NFR-006).

**Related:** NFR-006

### ARCH-009 · approved · source: architecture:entities

Data model covers users, sessions, email tokens, notes (rich-text JSON plus extracted text and search vector), tags and a note-tag join table.

Entities: users(id, email, password_hash, email_verified, created_at); sessions(id, user_id, token_hash, expires_at, revoked_at, created_at); email_tokens(id, user_id, token_hash, purpose, expires_at, used_at, created_at); notes(id, user_id, title, content_json, content_text, search_vector, deleted_at, created_at, updated_at); tags(id, user_id, name, created_at); note_tags(note_id, tag_id).

### ARCH-010 · approved · source: architecture:endpoints:auth

Auth endpoints cover register, email verification and resend, login, logout, and password reset request/confirm, all using single-use time-limited tokens or opaque session tokens.

POST /auth/register - create an account with unused email and a password meeting the rules; stores only the hash and sends a verification email; rejects duplicate email or weak password. POST /auth/verify - confirm email ownership via single-use, time-limited token; activates the account. POST /auth/resend-verification - resend verification email for an unverified account. POST /auth/login - sign in a verified user; returns an opaque session token in the body; generic error message does not reveal which field was wrong; unverified accounts refused with resend offer. POST /auth/logout - end the current session immediately by revoking the token server-side. POST /auth/password-reset/request - request a reset link; always replies 'check your inbox' regardless of whether the email exists. POST /auth/password-reset/confirm - set a new password using a single-use, time-limited reset token; stores only the hash.

**Related:** NFR-003

### ARCH-011 · approved · source: architecture:endpoints:notes_and_tags

Notes endpoints support listing with search/tag/trash filters, creation, fetch, auto-save PATCH, soft-delete, restore and permanent delete; tag endpoints support listing, attaching and removing tags.

GET /notes - list the signed-in user's own notes; supports ?q= full-text search, ?tag= filter, ?trash=true for trash view; returns last-edited time per note. POST /notes - create a new empty note owned by the signed-in user and return it for editing. GET /notes/{id} - fetch one of the user's own notes with full rich-text content, checklists and tags. PATCH /notes/{id} - auto-save endpoint: update title/content; refreshes extracted text and updated_at; returns the new timestamp for the saved confirmation. DELETE /notes/{id} - move a note to trash (soft delete) so it can be restored. POST /notes/{id}/restore - restore a note from trash back to the active list with content, formatting and tags intact. DELETE /notes/{id}/permanent - permanently delete a trashed note after confirmation so it no longer appears anywhere. GET /tags - list the signed-in user's tags for filtering. POST /notes/{id}/tags - attach one or more tag labels to a note, creating tags that do not yet exist for the user. DELETE /notes/{id}/tags/{tag_id} - remove a tag from a note.

**Related:** US-001, US-002

### ARCH-012 · approved · source: architecture:deployment_nodes

Deployment topology: SPA static build on S3+CloudFront, API in a container on ECS Fargate behind an ALB, managed PostgreSQL 16 via RDS with backups/encryption, and SendGrid as an external SaaS email provider.

SPA Host: React 19 static build on S3 + CloudFront, serving static assets from the SPA origin. API Host: FastAPI 0.915 (Uvicorn) in a Python 3.12 container on ECS Fargate behind an ALB. Database: Amazon RDS for PostgreSQL 16, managed with automated backups, encryption at rest (KMS), and TLS in transit. Email Provider: SendGrid (SaaS), external transactional email API over HTTPS.

### ARCH-013 · approved · source: architecture:technology:frontend

React 19 (over Vue/Svelte) builds the SPA, chosen so a mature rich-text editor (TipTap) can be dropped in rather than built from scratch; packaged with Vite and reads API base URL from config.

Frontend: React 19 (alternatives considered: Vue, Svelte). Builds the responsive SPA with the live rich-text editor, tickable checklists, auto-save and instant tag filtering; TipTap drops in rather than being built from scratch. Packaged with Vite, reads the API base URL from VITE_API_BASE_URL, and stores the opaque session token for Bearer auth.

### ARCH-014 · approved · source: architecture:technology:backend

FastAPI 0.115 (over Django REST Framework/Flask) serves the lean JSON endpoint set with Pydantic validation, hosting opaque-token sessions and SendGrid calls.

Backend: FastAPI 0.115 (alternatives considered: Django REST Framework, Flask). Serves the lean set of JSON endpoints (auth, note CRUD/auto-save, tags, search, trash) with Pydantic validation and a small codebase. Hosts server-side opaque-token sessions and calls SendGrid for transactional email.

### ARCH-015 · approved · source: architecture:technology:database

PostgreSQL 16 (over MySQL/SQLite) is the single store for users, notes, tags, sessions and trash, with built-in tsvector/tsquery full-text search avoiding a separate search engine.

Database: PostgreSQL 16 (alternatives considered: MySQL, SQLite). One reliable store for users, notes (rich-text JSON in jsonb plus extracted text), tags, sessions and trash. Its built-in full-text search (tsvector/tsquery with a GIN index) covers search-across-notes with no separate search engine, meeting the 'exhaust PostgreSQL first' rule.

### ARCH-016 · approved · source: architecture:technology:cloud

AWS (over Google Cloud/Azure) hosts the always-online app with managed PostgreSQL via RDS and automated backups, CloudFront/S3 for the SPA and ECS Fargate for the API, all in one account with encryption at rest and in transit.

Cloud: AWS (alternatives considered: Google Cloud, Azure). Hosts the always-online app and a managed PostgreSQL via RDS with automated backups (NFR-007), with CloudFront/S3 for the SPA and ECS Fargate for the API, all in one account with encryption at rest and in transit.

**Related:** NFR-007
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_frontend | Notepad Web SPA | React 19 | Responsive single-page app for desktop and mobile browsers: sign-in/registration flows, rich-text note editor with checklists, note list, tag filter, full-text search, trash/restore, auto-save with save/connection feedback. Stores the opaque session token and sends it as Authorization: Bearer on every API call. | api_backend |
| api_backend | Notes API | FastAPI 0.115 | JSON REST API: authentication (register, verify, login, logout, password reset), server-side session management with opaque tokens, note CRUD with auto-save, tags and tag filtering, PostgreSQL full-text search, trash/restore/permanent-delete. Enforces that each user only ever accesses their own notes. Sends transactional email via SendGrid. | database, email_service |
| database | PostgreSQL Database | PostgreSQL 16 | Durable, backed-up store for users, sessions, verification/reset tokens, notes (rich-text JSON and extracted plain text), tags and note-tag links. Provides full-text search over note text via tsvector and encrypts data at rest. | — |
| email_service | Transactional Email (SendGrid) | SendGrid | Delivers email-verification and password-reset messages reliably to the inbox. | — |

```mermaid
graph TD
  c_web_frontend["Notepad Web SPA"]
  c_api_backend["Notes API"]
  c_database["PostgreSQL Database"]
  c_email_service["Transactional Email (SendGrid)"]
  c_web_frontend --> c_api_backend
  c_api_backend --> c_database
  c_api_backend --> c_email_service
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign in with email and password (opaque-token session)

A verified user signs in and receives an opaque session token in the response body; the SPA stores it and sends it as Authorization: Bearer on every subsequent call. Failures return a generic message that does not reveal which field was wrong (NFR-003). Unverified accounts are refused with a resend option (AC-005).

- **Components:** web_frontend, api_backend, database
- **Modules:** auth.router, auth.service, security.passwords, security.sessions, repositories.users, repositories.sessions
- **Key functions:** login(email, password), verify_password(plain, hash), create_session(user_id), get_user_by_email(email), require_session(authorization_header)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as Notes API
  participant DB as PostgreSQL
  U->>A: POST /auth/login email, password
  A->>DB: get user by email
  DB-->>A: user row or none
  A->>A: verify password hash
  alt invalid or unverified
    A-->>U: 401 generic error or verify-required
  else valid and verified
    A->>DB: insert session with hashed opaque token and expiry
    A-->>U: 200 token in body
    U->>U: store token, send as Bearer on next calls
  end
```

### Auto-save a note

As the user edits, the SPA debounces changes and PATCHes the note. The API updates the rich-text JSON and the extracted plain text, refreshes updated_at, and the SPA shows a saved confirmation. On network loss the SPA shows that changes cannot be saved until reconnected (NFR-008, AC-024). Ownership is enforced on every write (NFR-006).

- **Components:** web_frontend, api_backend, database
- **Modules:** notes.router, notes.service, repositories.notes, security.sessions
- **Key functions:** update_note(note_id, user_id, content_json, title), extract_plain_text(content_json), touch_updated_at(note), require_session(authorization_header)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as Notes API
  participant DB as PostgreSQL
  U->>U: debounce edits after pause
  U->>A: PATCH /notes/id Bearer token, content
  A->>A: resolve session to user
  A->>DB: update note where id and user_id match
  A->>DB: refresh search text and updated_at
  DB-->>A: updated row
  A-->>U: 200 updated_at timestamp
  U->>U: show Saved indicator
```

### Full-text search across own notes

The user searches by word or phrase; the API runs a PostgreSQL full-text query over the extracted note text, scoped to the signed-in user, returning only matching active notes and a clear no-results state when none match (AC-038/039/040, NFR-006).

- **Components:** web_frontend, api_backend, database
- **Modules:** notes.router, search.service, repositories.notes
- **Key functions:** search_notes(user_id, query, tag, include_trash), build_tsquery(query)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as Notes API
  participant DB as PostgreSQL
  U->>A: GET /notes q=phrase Bearer token
  A->>A: resolve session to user
  A->>DB: select notes where user_id matches and search_vector matches tsquery and not deleted
  DB-->>A: matching rows or empty
  A-->>U: 200 results list
  U->>U: render results or no-results state
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build on S3 + CloudFront | Static assets (served from the SPA origin) | CDN-backed, no app servers | dev |
| API Host | FastAPI 0.115 (Uvicorn) in a container on ECS Fargate behind an ALB | Python 3.12 container | 1 task in dev, horizontally scalable | dev |
| Database | Amazon RDS for PostgreSQL 16 | Managed PostgreSQL 16 with automated backups, encryption at rest (KMS), TLS in transit | Single instance in dev, storage autoscaling | dev |
| Email Provider | SendGrid (SaaS) | External transactional email API over HTTPS | Managed by provider | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Host | API Host | HTTPS |
| API Host | Database | PostgreSQL over TLS |
| API Host | Email Provider | HTTPS |

```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React 19 static build on S3 + CloudFront"]
  n_API_Host["API Host<br/>FastAPI 0.115 (Uvicorn) in a container on ECS Fargate behind an ALB"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Email_Provider["Email Provider<br/>SendGrid (SaaS)"]
  n_SPA_Host -->|"HTTPS"| n_API_Host
  n_API_Host -->|"PostgreSQL over TLS"| n_Database
  n_API_Host -->|"HTTPS"| n_Email_Provider
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
