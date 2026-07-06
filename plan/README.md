# PulseBoard — Learning Plan

A multi-tenant API Observability & Usage-Metering SaaS, built end to end as a vehicle to cover
modern backend-biased, industry-standard tooling: Node.js + TypeScript + Express, PostgreSQL,
Kafka, Redis, gRPC, Next.js, Docker/Kubernetes, observability, and a real AWS deploy.

See [`../please-read-my-resume-sparkling-bird-plan.md`](#) (the original planning doc) for the
full context and rationale. This folder is the working ticket tree — one markdown file per
checkpoint, grouped by phase. Work through them in order within each phase; phases mostly build
on each other (Phase 2 needs Phase 1's API, Phase 3 needs Phase 2's pipeline, etc.) except where
a phase is explicitly marked optional/stretch.

## How to use this

1. Open the next unstarted ticket in order (`C0.1`, `C0.2`, ... across phases).
2. Read **Goal** and **Why this matters**, then follow **Steps** — write the code yourself, the
   steps tell you what to build and where, not the code itself.
3. Verify against **Acceptance criteria** before considering it done.
4. Bring back what's listed under **Bring back** for review before starting the next ticket.

## Phases

| Phase | Folder | Focus |
|---|---|---|
| 0 | [phase-0-setup](phase-0-setup) | Monorepo, architecture doc, DB schema v1 |
| 1 | [phase-1-core-ingestion-api](phase-1-core-ingestion-api) | Express + TS from scratch, REST CRUD, auth, OpenAPI |
| 2 | [phase-2-async-pipeline](phase-2-async-pipeline) | Kafka (Redpanda), worker, Redis rate limiting/aggregates, alert rules |
| 3 | [phase-3-internal-services-dashboard](phase-3-internal-services-dashboard) | gRPC, WebSockets, Next.js dashboard, NextAuth |
| 4 | [phase-4-billing-security](phase-4-billing-security) | Stripe metered billing, captcha/rate limiting, Postgres partitioning/replica |
| 5 | [phase-5-performance-capacity](phase-5-performance-capacity) | Load testing, horizontal scaling, capacity estimation |
| 6 | [phase-6-containers-orchestration](phase-6-containers-orchestration) | Docker, Kubernetes (kind/minikube), Docker Swarm comparison |
| 7 | [phase-7-observability](phase-7-observability) | Prometheus, Grafana, centralized logs, New Relic comparison |
| 8 | [phase-8-cicd-aws-deploy](phase-8-cicd-aws-deploy) | GitHub Actions, real AWS deploy, capstone hardening |
| 9 | [phase-9-ai-features](phase-9-ai-features) | pgvector + RAG alert insights, LLM analytics assistant with tool use + SSE streaming |

Optional stretch items (serverless variant, WebRTC demo) are noted at the end of Phase 4/8 tickets
where relevant and are not required to consider the project complete.
