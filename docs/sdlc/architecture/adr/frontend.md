<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-09

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Builds the responsive SPA with the live rich-text editor, tickable checklists, auto-save and instant tag filtering; a mature rich-text editor (TipTap) drops in rather than being built from scratch. Packaged with Vite, it reads the API base URL from VITE_API_BASE_URL and stores the opaque session token for Bearer auth.

## Consequences

A client-rendered SPA means first load ships JavaScript; acceptable for this interactive, single-screen editing product and keeps hosting to static assets on S3/CloudFront.
<!-- sdlc:auto:end adr -->