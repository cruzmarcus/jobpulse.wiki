# ADR 0006: Signal Studio Design System & v1 Benchmark UX Enhancements

- **Status:** Accepted
- **Date:** 2026-12-21

## Context
Before scaffolding the React + TypeScript frontend (`Issue #11`, `Issue #15`, `Issue #17`), we wanted a locked visual source of truth in Figma rather than improvising ad-hoc styles in Tailwind. We explored three distinct UI directions in Figma (*Pulse Dark*, *Editorial Daylight*, and *Signal Studio*) and benchmarked commercial trackers (Huntr, Teal, Simplify, Careerflow), open-source local-AI trackers (ApplyPilot, FitScore, Simple-Job-Search-Tracker), and modern SaaS interaction patterns (Attio, Linear, Notion).

## Decision
1. **Lock "Signal Studio" as the v1 Design System in Figma** (`https://www.figma.com/design/mhBeQ36FIFlkJYzHbz2HQ7`):
   - **Visual System:** Dark slate command rail (`#0F172A`) paired with a crisp high-contrast light workspace (`#F3F5F8`), pure white hairline-bordered cards (`#FFFFFF` / `#DDE3EC`), Cobalt Blue primary accent (`#2563EB`), and semantic fit-score signals (Emerald `#059669`, Amber `#D97706`, Crimson `#DC2626`, Violet `#6D28D9` for async analyzing).
   - **Typography & Geometry:** `Inter` (UI) + `JetBrains Mono` (tabular scores, compensation, counts, keyboard hints), sharp `8px` card radius and `6px` control radius.
   - **Single Theme First (Semantic Tokens):** Ship v1 in one theme while authoring all Figma Variables (`Primitives`, `Color`, `Spacing`, `Radius`) with `var(--...)` Web CSS syntax so a Dark Mode override can be added later in a single CSS block.
2. **Adopt 4 High-ROI Benchmark UX Enhancements in v1 (zero extra cost or infra):**
   - **Evidence-Backed AI Fit Rubric:** Extend the Ollama structured JSON output and `job_applications` storage with `matched_skills[]`, `missing_skills[]`, `role_signals[]`, and `prep_questions[]` so every Fit Score cites concrete evidence (inspired by Teal and ApplyPilot).
   - **Follow-Up Nudges & Staleness Indicators:** Add an optional `next_action_at` timestamp on `job_applications` and compute `days_in_stage` from `application_events` to surface stale roles in both the KPI strip and card badges.
   - **Attio-Style Split Slide-Over Detail Drawer & Keyboard Shortcuts:** Open job details in a wide right-side split drawer (left: Evidence-Backed AI Fit Breakdown + Granola Markdown Notes; right: metadata key-value grid + automatic activity timeline) with `⌘K` search, `N` import, `J`/`K` card stepping, and `Esc` close.
   - **One-Click Browser Bookmarklet:** Provide a copy/drag bookmarklet on the Candidate Profile page that opens `/import?url=...&title=...` pre-filled, giving 90% of a Chrome extension's capture speed in v1 without building an extension yet.

## Alternatives Considered
- **Pulse Dark (all-dark workbench):** Sleek for coding, but Signal Studio's dark rail + bright workspace gave stronger visual contrast for reading long job descriptions and Granola meeting notes during the day.
- **Editorial Daylight (warm top-nav):** Calm aesthetic, but lacked the persistent navigation rail and instant executive KPI strip that makes funnel metrics visible at a glance.
- **Shipping Light + Dark modes in v1:** Deferred to keep v1 velocity high; semantic CSS custom properties keep the door open cleanly.
- **Building a Chrome Extension in v1:** Deferred to v2 (Discovery & DOM Capture); the bookmarklet covers v1 URL capture with near-zero maintenance.

## Consequences
- **Positive:** Frontend engineers (and coding agents) implement directly from locked Figma Variables, Component Sets, and 5 Handoff Screens — eliminating design guesswork.
- **Positive:** Every AI Fit Score is explainable and actionable for role screening and interview prep.
- **Trade-off:** Adds 5 small columns (`matched_skills`, `missing_skills`, `role_signals`, `prep_questions`, `next_action_at`) to `job_applications` and corresponding fields in `job.proto` before Slice 1 migrations begin — clean and cheap to add now before any database exists.
