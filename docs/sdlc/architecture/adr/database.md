<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-09

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because One reliable store for users, notes (rich-text JSON in jsonb plus extracted text), tags, sessions and trash. Its built-in full-text search (tsvector/tsquery with a GIN index) covers search-across-notes with no separate search engine, meeting the 'exhaust PostgreSQL first' rule.

## Consequences

Full-text search is good for this scale but less feature-rich than a dedicated engine; entirely sufficient here and far cheaper to operate.
<!-- sdlc:auto:end adr -->