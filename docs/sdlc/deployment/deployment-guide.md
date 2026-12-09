# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build on S3 + CloudFront | Static assets (served from the SPA origin) | CDN-backed, no app servers | dev |
| API Host | FastAPI 0.115 (Uvicorn) in a container on ECS Fargate behind an ALB | Python 3.12 container | 1 task in dev, horizontally scalable | dev |
| Database | Amazon RDS for PostgreSQL 16 | Managed PostgreSQL 16 with automated backups, encryption at rest (KMS), TLS in transit | Single instance in dev, storage autoscaling | dev |
| Email Provider | SendGrid (SaaS) | External transactional email API over HTTPS | Managed by provider | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->
