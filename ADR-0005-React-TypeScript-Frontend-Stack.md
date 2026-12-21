# ADR 0005: Vite, React, TypeScript & UI Architecture

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

The frontend is the author's first TypeScript + React project and needs to provide a fast, practical daily workspace for managing a job hunt:
- Visual pipeline management (**Kanban board**) plus dense sorting/filtering (**Table view**) by AI fit score and stage.
- Structured candidate profile editing (target roles, skills, min salary, remote/timezone/work-style preferences, pasted resume text).
- Rich per-application **Markdown notes** (specifically suited for pasting meeting notes exported from **Granola**) alongside an automatic activity timeline.

## Decision

1. **Build Tool & Core:** **Vite + React + TypeScript** (`strict: true`) as a pure Single Page Application (SPA) communicating exclusively with the Go backend via ConnectRPC.
2. **Styling & Components:** **Tailwind CSS** + **`shadcn/ui`** for accessible, customizable components owned inside the codebase.
3. **Server State & Data Fetching:** **TanStack Query** paired with `@connectrpc/connect-query` for caching, optimistic/invalidated mutations (e.g., Kanban stage moves), and conditional polling of in-progress AI analyses.
4. **Drag-and-Drop:** **`@dnd-kit`** for moving job cards across Kanban pipeline columns.
5. **Views in v1:**
   - **Dashboard:** Toggle between Kanban board and sortable/filterable Table view, plus a quick "Import Job" modal (URL + paste fallback).
   - **Application Detail Drawer/Page:** AI Fit Score + Pros/Cons breakdown, Markdown notes editor/renderer (for Granola notes), and chronological activity timeline.
   - **Profile Page:** Structured preferences form + raw resume textarea.

## Alternatives Considered

- **Next.js (App Router):** Adds Server Components, SSR, and a Node runtime boundary that overlaps awkwardly with a dedicated Go backend and introduces extra framework concepts while learning React + TypeScript fundamentals.
- **Plain CSS / Zero Component Libraries:** Minimizes dependencies, but slows down building a polished Kanban + Table + Drawer UX with accessible dialogs and forms.
- **Kanban-only or Table-only UI:** Kanban is great for stage flow while Table is much better for comparing AI fit scores and salaries; supporting a view toggle gives the best of both worlds and great React state/component composition practice.

## Consequences

- **Positive:** Fast Vite HMR feedback loop; crystal-clear separation between Go API and React SPA; modern, widely adopted React + TS stack; deploys statically for free (Cloudflare Pages / Vercel).
- **Negative:** No built-in SSR/SEO (unnecessary for an authenticated/personal dashboard app); `shadcn/ui` and `@dnd-kit` require initial setup before building the first interactive screens.
