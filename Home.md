# jobpulse Wiki

Welcome to the **jobpulse** architecture & engineering documentation hub!

**jobpulse** is a personal, zero-cost job application tracker and AI fit-scoring platform built with **Go**, **ConnectRPC + Protocol Buffers**, **PostgreSQL**, and **React + TypeScript**.

## Architecture Decision Records (ADRs)

All major architectural decisions are tracked here (and versioned in [`docs/adr/`](https://github.com/cruzmarcus/jobpulse/tree/main/docs/adr)):

| ADR | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [[ADR-0001-Monorepo-and-Phased-Scope\|ADR 0001]] | Monorepo Layout, Zero-Cost Constraint & Phased Scope | Accepted | 2026-12-20 |
| [[ADR-0002-Go-Backend-Repository-Pattern-and-Postgres\|ADR 0002]] | PostgreSQL with `pgx`, `sqlc`, `goose` & Go Repository Pattern | Accepted | 2026-12-20 |
| [[ADR-0003-ConnectRPC-and-Protobuf-API-Contract\|ADR 0003]] | ConnectRPC & Protocol Buffers (`buf`) as the API Contract | Accepted | 2026-12-20 |
| [[ADR-0004-Async-AI-Worker-and-Local-Ollama\|ADR 0004]] | Async Go Worker Pool, Local Ollama AI & Smart Polling | Accepted | 2026-12-20 |
| [[ADR-0005-React-TypeScript-Frontend-Stack\|ADR 0005]] | Vite, React, TypeScript & UI Architecture | Accepted | 2026-12-20 |
| [[ADR-0006-Design-System-and-v1-UX-Enhancements\|ADR 0006]] | Signal Studio Design System & v1 Benchmark UX Enhancements | Accepted | 2026-12-21 |

## Project Tracking

- **v1 MVP Epic:** [#10 — jobpulse v1 MVP](https://github.com/cruzmarcus/jobpulse/issues/10)
- **Figma Design System:** [jobpulse — Design System & UI Handoff](https://www.figma.com/design/mhBeQ36FIFlkJYzHbz2HQ7)
- **Repository:** [cruzmarcus/jobpulse](https://github.com/cruzmarcus/jobpulse)
