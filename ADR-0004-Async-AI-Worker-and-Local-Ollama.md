# ADR 0004: Async Go Worker Pool, Local Ollama AI & Smart Polling

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Importing a job posting involves two potentially slow or unreliable I/O operations:
1. Fetching the job page from an external URL (which may be slow, JS-rendered, or protected by login walls/anti-bot rules like LinkedIn).
2. Running an LLM to extract structured job details and compute a **Fit Score + Pros/Cons breakdown** against the user's candidate profile.

Because local LLMs can take 10–30 seconds per analysis and the project must run at **\$0 cost**, blocking the import RPC would degrade UX, while relying on a paid cloud LLM or heavy headless browser would violate the zero-cost / lightweight goals.

## Decision

1. **AI Provider Abstraction:** Define a consumer-side `AIAnalyzer` interface in Go. Implement the v1 adapter against **local Ollama** (requesting structured JSON output), keeping the boundary clean so free-tier cloud providers (e.g., Gemini API or OpenAI-compatible endpoints) can be swapped in later without touching service logic.
2. **Job Page Retrieval (`PageFetcher`):**
   - Implement a best-effort Go `net/http` fetcher with strict `context` timeouts and HTML-to-text extraction for public career pages.
   - Always support a **manual paste fallback** in the UI so login-walled or bot-protected sites (like LinkedIn) work seamlessly without headless browsers or bypassing protections.
3. **Async Execution in Go:**
   - `ImportJob` saves the application immediately with `analysis_status = pending` and returns the created record right away.
   - A buffered Go channel feeds an in-process **goroutine worker pool** that transitions jobs through `analyzing -> completed | failed`, with `context.Context` cancellation and `sync.WaitGroup` draining during graceful shutdown.
4. **Frontend Status Updates:** Use **TanStack Query smart polling** (`refetchInterval` enabled only while one or more jobs are in `pending` or `analyzing` state).

## Alternatives Considered

- **Synchronous `ImportJob` RPC:** Simpler code, but leaves the UI spinning for 10–30+ seconds and misses the opportunity to practice idiomatic Go concurrency (goroutines, channels, worker pools, graceful shutdown).
- **External Queue (Redis / Asynq / RabbitMQ):** Overkill for a single-user v1 and adds extra infrastructure to host for free; can be introduced in v3 SaaS if multi-instance scaling is needed.
- **Headless Browser Scraping (`go-rod` / `chromedp`):** High RAM footprint on local machines and free-tier hosts, and still blocked by login walls/CAPTCHAs.
- **Server-Sent Events (SSE) / gRPC Server Streaming:** Real-time push without polling, but adds connection lifecycle and proxy-buffering complexity for minimal UX gain in v1 compared to conditional polling.

## Consequences

- **Positive:** Snappy import UX; 100% free and private local AI inference; hands-on practice with Go goroutines, channels, interfaces, and graceful shutdown; reliable across free-tier reverse proxies.
- **Negative:** In-process queued jobs are not durable across an abrupt server crash (mitigated by supporting a manual "Re-analyze" action and optionally re-queuing `pending`/`analyzing` rows on startup); local analysis speed depends on host hardware and chosen Ollama model.
