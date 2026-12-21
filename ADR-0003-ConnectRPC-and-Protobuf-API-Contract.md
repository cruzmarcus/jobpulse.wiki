# ADR 0003: ConnectRPC & Protocol Buffers (`buf`) as the API Contract

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

We want to explore **gRPC and Protocol Buffers** in a real, practical way while building a Go backend consumed by a TypeScript + React browser SPA. At the same time, we want to keep local setup and free-tier deployment simple (a single Go service with no extra proxy infrastructure).

## Decision

1. **Schema-first RPC contracts** defined in `proto/jobpulse/v1/*.proto` (`proto3`) and managed with **Buf** (`buf lint`, `buf generate`).
2. **Protocol & Libraries:** **ConnectRPC**:
   - **Backend:** `connectrpc.com/connect` (`connect-go`) handlers mounted on `chi` / stdlib `net/http` with `golang.org/x/net/http2/h2c` (enabling HTTP/2 gRPC locally without TLS).
   - **Frontend:** `@connectrpc/connect`, `@connectrpc/connect-web`, and `@connectrpc/connect-query` integrated directly with TanStack Query.
3. **Observability & Middleware:** Use `log/slog` with Connect interceptors for structured RPC logging and mapping domain errors to standard gRPC/Connect status codes (`NotFound`, `InvalidArgument`, `Internal`, etc.).
4. **Health Check:** Keep a lightweight HTTP `GET /health` route alongside ConnectRPC handlers for container/free-tier platform probes.

## Alternatives Considered

- **Plain REST/JSON (`chi` + hand-written Go & TS DTOs):** Familiar and lightweight, but does not provide exposure to Protocol Buffers or gRPC and requires manually keeping Go structs and TypeScript interfaces in sync.
- **Standard `google.golang.org/grpc` + Envoy gRPC-Web proxy:** Classic browser-gRPC setup, but adds Envoy configuration and an extra container/service to maintain locally and in free-tier deployments.
- **Separate internal `google.golang.org/grpc` AI microservice:** Great for microservice practice, but introduces a second Go binary/process and deployment unit before v1 justifies splitting services. (Still remains an easy future option if the AI/scraper worker is ever extracted.)

## Consequences

- **Positive:** End-to-end compile-time type safety from `.proto` to both Go handlers and React TanStack Query hooks; a single Go server speaks standard gRPC (testable with `grpcurl`), gRPC-Web, and browser-friendly Connect/JSON; zero Envoy proxy overhead.
- **Negative:** Adds `buf` code generation to the developer workflow (`make generate`) and introduces Protobuf-specific conventions (enums with `_UNSPECIFIED` zero values, `google.protobuf.Timestamp`, wrapper/optional fields).
