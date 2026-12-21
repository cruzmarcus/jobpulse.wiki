# ADR 0001: Monorepo Layout, Zero-Cost Constraint & Phased Scope

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

`jobpulse` is a personal job-application tracker and AI job-fit platform built as a hands-on vehicle to learn **Go** and **TypeScript + React** at a production engineering level.

Key constraints identified during scoping:
- **Zero cost:** Both local development and any initial cloud deployment must run at \$0 (no paid LLM APIs or paid managed services required).
- **Immediate utility vs. future growth:** The app must be useful quickly for a personal job hunt (v1), while leaving clean extension points for automated job discovery (v2) and multi-user SaaS expansion (v3+).
- **Shared API contracts:** Backend and frontend share Protocol Buffer definitions (see [[ADR-0003-ConnectRPC-and-Protobuf-API-Contract|ADR 0003]]).

## Decision

1. **Single Monorepo** under `jobpulse/` with top-level directories:
   - `proto/` — shared `.proto` contracts and `buf` configuration
   - `backend/` — Go API server, worker pool, SQL migrations, and `sqlc` queries
   - `frontend/` — Vite + React + TypeScript SPA
   - `docs/adr/` — Architecture Decision Records
   - Root `docker-compose.yml` (local Postgres) and `Makefile` (common dev/codegen workflows)
2. **Phased Delivery:**
   - **v1 (MVP):** Single-user personal tracker + AI job import (URL/text -> extracted details + fit score/pros/cons) + Markdown notes (Granola-friendly) + activity timeline.
   - **v2 (Discovery):** Automated job discovery via free public APIs, RSS feeds, and ATS boards (e.g., Remotive, Greenhouse, Lever, optional local SearXNG).
   - **v3+ (SaaS):** Multi-user authentication and tenant isolation.
3. **Lightweight Future-Proofing in v1:**
   - Include a `users` table seeded with one default local user so every domain table carries `user_id` from day one without adding auth complexity in v1.
   - Include `source` (`manual` | `discovered`), `external_id`, and a `discovered` pipeline stage on `job_applications` so v2 discovery plugs directly into the existing schema.

## Alternatives Considered

- **Multi-user SaaS from day one:** Rejected for v1 because auth, session management, and tenant onboarding would delay core Go/React/AI learning and personal utility.
- **Full automated web scraping in v1:** Rejected because scraper maintenance and anti-bot handling would overshadow the core tracking and AI-scoring loop.
- **Two separate repositories (`jobpulse-api` and `jobpulse-web`):** Rejected because sharing `.proto` definitions and running coordinated code generation is far simpler in a monorepo.
- **Embedding React build inside the Go binary (`embed.FS`):** Deferred; keeping `backend/` and `frontend/` cleanly separated makes local HMR simpler and maps cleanly to free-tier static hosting (Cloudflare Pages / Vercel) + free backend hosting (Render / Koyeb) + free Postgres (Neon / Supabase).

## Consequences

- **Positive:** Fast path to a usable personal tool; atomic PRs across `.proto`, Go, and TypeScript; zero refactoring needed when adding v2 discovery or v3 multi-tenancy.
- **Negative:** Slightly more initial schema fields (`user_id`, `source`, `external_id`) than a throwaway single-user prototype; deploying frontend and backend separately requires CORS configuration.
