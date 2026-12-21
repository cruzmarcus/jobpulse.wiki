# ADR 0002: PostgreSQL with `pgx`, `sqlc`, `goose` & Go Repository Pattern

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

The Go backend needs durable relational storage for candidate profiles, job applications, Markdown notes, and activity events. Because this project is both a long-lived personal tool (with potential SaaS growth) and a learning project for idiomatic Go, the persistence layer should:
- Support strong relational integrity, arrays, and JSONB (`application_events.payload`).
- Run locally for free and deploy cleanly to free cloud tiers later.
- Teach idiomatic Go architecture — specifically the **Repository Pattern** using Go's implicit interfaces — while exposing widely used Go ecosystem libraries.

## Decision

1. **Database:** **PostgreSQL**, running locally via Docker Compose and compatible with free cloud tiers (Neon / Supabase) when deployed.
2. **Driver & Query Layer:** **`pgx/v5`** + **`sqlc`** (compile-time generation of type-safe Go code from raw SQL queries) + **`goose`** for versioned SQL migrations.
3. **Architecture (Repository Pattern):**
   - `internal/domain/` defines pure domain structs and sentinel errors with no database or transport tags.
   - `internal/service/` defines consumer-owned repository interfaces (e.g., `JobRepository`, `ProfileRepository`, `NoteRepository`).
   - `internal/repository/postgres/` implements those interfaces by wrapping `sqlc`-generated queries and mapping database rows to domain structs.
4. **Concurrency Model:** Database calls execute as normal synchronous-looking Go code (`ctx`-aware `pgx` calls). Unlike Python's `asyncio`, Go's runtime scheduler handles non-blocking I/O automatically across goroutines per request.

## Alternatives Considered

- **SQLite:** Simpler zero-Docker local setup, but diverges in SQL dialect (arrays, JSONB, migrations) if moving to Postgres for SaaS hosting later.
- **GORM (ORM):** Closer to Python's SQLAlchemy/Django ORM, but relies heavily on runtime reflection, tends to leak ORM struct tags into domain models, and hides idiomatic Go error/type handling.
- **Raw `pgx` without `sqlc`:** Full control with no codegen step, but introduces repetitive manual row-scanning boilerplate where column mismatches are only caught at runtime.

## Consequences

- **Positive:** Compile-time SQL safety; clean dependency inversion via Go implicit interfaces (easy to unit-test services with in-memory mocks); production-standard Go stack.
- **Negative:** Requires running Docker for local Postgres and running `sqlc generate` whenever SQL queries change; requires explicit mapping between `sqlc` models and `domain` structs.
