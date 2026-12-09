<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-09

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because Hosts the always-online app and a managed PostgreSQL via RDS with automated backups (NFR-007), with CloudFront/S3 for the SPA and ECS Fargate for the API, all in one account with encryption at rest and in transit.

## Consequences

More moving parts than a single PaaS, but managed services keep operational burden and cost modest for a small product.
<!-- sdlc:auto:end adr -->