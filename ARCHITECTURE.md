# Architecture

> Working name: **Studio Notes**, a learning workspace for design concepts.
> Core loop: **Capture → Organize → Understand → Revise → Apply → Collaborate → Master.**

This document is the technical blueprint. It records the decisions made so far, the reasons for them, and the trade-offs. Feature status lives in [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md).

---

## 1. Key decisions and trade-offs

| Decision | Choice | Why | Trade-off / exit path |
|---|---|---|---|
| Framework | **Next.js 16 (App Router) + React 19 + TypeScript** | Server Components keep data access on the server, and Route Handlers and Server Actions keep secrets server-side. One deployable unit. | Next 16 changes conventions (`proxy.ts`, async request APIs). The bundled docs in `node_modules/next/dist/docs` are the reference. |
| Database | **PostgreSQL** via **Drizzle ORM** | Relational data (workspaces, members, notes, versions) fits SQL well. Postgres provides RLS, full-text search and pgvector (needed for RAG in Phase 5). | Drizzle is thin and explicit. Schema lives in TypeScript, and migrations are SQL files you can review. |
| Local database | **PGlite** (embedded Postgres compiled to WASM), stored in `.data/pglite` | Runs with **zero infrastructure**: no Docker and no Supabase account needed to start building and testing. It is real Postgres, so RLS policies and text search behave the same as in production. | Single process only. For production, set `DATABASE_URL` to Supabase, Neon or any Postgres. The same migrations apply. |
| Auth | **First-party email/password auth**: scrypt hashes, opaque session tokens stored hashed in Postgres, httpOnly cookies | No external credentials needed to run. Sessions can be revoked. The code is small enough to audit. | No OAuth or magic links yet. The auth module is isolated (`src/server/auth`), so Supabase Auth or Auth.js can replace it later without touching features. |
| Authorization | **Two layers**: (1) the server-side Data Access Layer checks membership and role on every call; (2) **Postgres Row Level Security**: every request runs in a transaction as the restricted `app_user` role with `app.user_id` set, so the database itself rejects cross-workspace reads and writes. | Defence in depth. A bug in one layer does not leak data. | Each request is wrapped in one transaction. That is fine at this scale, and documented in DATABASE.md. |
| Rich text | **Tiptap 3** (ProseMirror), content stored as JSON, plus a derived plain-text column | JSON keeps the structure needed later for flashcards, quizzes and slides. Plain text feeds search and AI retrieval. | — |
| Concurrent editing | **Phase 1:** optimistic concurrency. Each note has a `revision` counter. A save carrying a stale revision returns `409`, and the UI shows a conflict panel. **Phase 4:** Yjs live co-editing. | Never silently overwrites another person's work, and needs no websocket infrastructure yet. | Two people typing at the same moment see a conflict prompt rather than merging live. Yjs needs a sync server (Hocuspocus or y-websocket), which is flagged as infrastructure. |
| Search | **Postgres full-text search** (`tsvector` generated column with weighted title/summary/body, GIN index, `ts_headline` snippets) | Fast, ranked, permission-filtered by RLS, no extra service. | No fuzzy or typo matching yet (`pg_trgm` can be added). Semantic search arrives with embeddings in Phase 5. |
| UI system | **Tailwind CSS v4** with **CSS-variable design tokens**, and **Radix primitives** (dialog, dropdown, popover, tooltip) wrapped in our own components | Tokens let the visual theme change in one file (`src/styles/tokens.css`). Radix provides accessible focus management. | shadcn/ui was not used as a generator. Our components follow the same pattern (Radix + Tailwind + variants) without the CLI dependency. |
| Data fetching | Server Components read through the DAL. Mutations use **Server Actions**, except the editor's autosave, which uses a **Route Handler** (`PUT /api/notes/:id`) so it can return `409` and be aborted. | Fewer moving parts than a client cache. | TanStack Query is not used yet. Add it if client-side caching becomes necessary (for example the planner calendar). |
| Validation | **Zod** on every action and route input | One schema per input, server-side. | — |
| AI | **Provider adapter** (`src/server/ai/`) in Phase 5. Server-only, env-configured, OpenAI-compatible and Ollama adapters. | Not locked to one vendor. Core features never depend on AI. | See AI_INTEGRATION.md. |

### Things that need your credentials or infrastructure (flagged)

| Need | When | What to provide |
|---|---|---|
| Production Postgres (Supabase, Neon, RDS…) | Deploying | `DATABASE_URL` |
| Email delivery for invitations | Optional | SMTP or Resend credentials. Until then, invitations are **copyable secure links**. |
| LLM provider | Phase 5 | `LLM_PROVIDER`, `LLM_API_KEY`, `LLM_MODEL`, `LLM_BASE_URL` |
| Embedding model + pgvector | Phase 5 | `EMBEDDING_MODEL`. pgvector is available on Supabase and Neon. |
| Realtime sync server for Yjs | Phase 4 | A Hocuspocus or y-websocket host, or Supabase Realtime |
| Object storage for uploads | Deploying | Local disk (`.data/uploads`) in development. S3 or Supabase Storage in production. |

---

## 2. Module layout

```
src/
  app/                         Next.js routes (thin: compose UI + call DAL)
    (auth)/login, signup       Public auth pages
    invite/[token]             Invitation acceptance
    (app)/                     Authenticated shell (sidebar, top bar, ⌘K)
      dashboard/
      notes/ , notes/[id]/ , notes/trash/
      revision/ slides/ planner/ resources/ library/ progress/   (later phases)
      workspace/               Members, invitations, roles
      settings/                Profile, preferences
    api/                       Route handlers (autosave, search, uploads, export)
  server/                      Server-only code ("import 'server-only'")
    db/                        Drizzle schema, client, RLS-scoped transaction helper
    auth/                      Passwords, sessions, current user
    dal/                       Data Access Layer: one file per domain
                               (workspaces, notes, versions, tags, taxonomy,
                                search, activity) — every function takes a Ctx
    validation/                Zod schemas
  lib/                         Isomorphic utilities (tiptap→markdown, text extract,
                               templates, dates, cn)
  components/
    ui/                        Design-system primitives (Button, Input, Dialog…)
    shell/                     Sidebar, TopBar, CommandPalette
    notes/                     Library list, filters, note header, version panel
    editor/                    Tiptap editor, extensions, slash menu, bubble menu
  styles/tokens.css            Design tokens (the one place to re-theme)
```

**Rule:** UI components never import from `src/server/db` directly. Pages and actions call `src/server/dal/*`, which (a) resolves the session, (b) checks membership and role, and (c) runs queries inside `withUserTx(userId, …)`, which applies RLS.

---

## 3. Request lifecycle (authorization)

```
Browser ──cookie──▶ Server Component / Server Action / Route Handler
                        │
                        ▼
              getCurrentUser()  ── sessions table (system context)
                        │
                        ▼
              requireWorkspace(ctx, minRole)   ← DAL check #1 (role, membership)
                        │
                        ▼
              withUserTx(userId, tx => …)
                 BEGIN
                 SELECT set_config('app.user_id', $uid, true)
                 SET LOCAL ROLE app_user                 ← RLS check #2 (database)
                 … queries …
                 COMMIT
```

The system context (no RLS) is used only for authentication itself: sign-up, sign-in, session lookup, and resolving an invitation token. Everything workspace-scoped goes through `withUserTx`.

---

## 4. Information architecture

Primary navigation (sidebar, desktop; drawer, mobile):

1. **Home** (Dashboard): what needs attention and the next action
2. **Notes**: library, editor, trash
3. **Revision**: spaced repetition, flashcards, quizzes *(Phase 2)*
4. **Slides**: note → slideshow, presentation mode *(Phase 3)*
5. **Planner**: tasks, calendar, reminders *(Phase 3)*
6. **Resources**: links, videos, papers *(Phase 4)*
7. **Reference Library**: UX reference sites and glossary *(Phase 4)*
8. **Progress**: XP, streaks, achievements, analytics *(Phase 4)*
9. **Workspace**: members, invitations, roles
10. **Settings**

Sections not yet built are listed under a **"Coming next"** group with an honest status page. They are never presented as working features.

Global affordances: **⌘/Ctrl+K** search and command palette, **Alt+N** new note (Ctrl+N is reserved by browsers for a new window and cannot be reliably intercepted), **Esc** closes the active overlay. The AI assistant button (bottom-left) is added in Phase 5, once it actually works.

---

## 5. Notes domain model (summary)

- **Taxonomy:** `Subject` (e.g. UX Design) → `Category` (e.g. UX Laws) → Note (e.g. Hick's Law), plus free-form **tags**. This two-level hierarchy replaces the overlapping "folders / topics / categories" list in the brief: one structural hierarchy plus tags, which keeps cognitive load low. *Labels* are tags, and *favorites* are per-user.
- **Visibility:** `shared` (every workspace member, subject to role) or `private` (author only, enforced by RLS).
- **Note types:** blank, concept, structured, comparison, case study, research, revision summary. Each type is a starting template (Tiptap JSON). Every section is ordinary editable content, so all of them are optional.
- **Summary field:** a one-line "short definition" stored separately. It feeds the library list, search ranking, and (Phase 2) flashcard fronts.
- **Lifecycle:** active → archived (hidden from the library, restorable) → trashed (`deleted_at`, restorable) → permanently deleted (from Trash only).
- **Versions:** a snapshot is written when a save changes content and either (a) the last snapshot is more than 10 minutes old, (b) a different person is saving, or (c) the user asks with Ctrl+S or "Save version". Restoring snapshots the current state first, so a restore never loses data.
- **Related concepts:** `note_links` (undirected, stored once per pair).

---

## 6. Phase plan

| Phase | Scope | Status |
|---|---|---|
| 0 | Repo inspection, architecture, schema | ✅ |
| 1 | Auth, workspaces, invitations, shell, dashboard, notes library, Tiptap editor, autosave + conflicts, versions, tags/taxonomy, global search, Markdown export | in progress |
| 2 | Revision engine (FSRS), flashcards, deterministic quiz generation, attempts, mastery | — |
| 3 | Slideshows + presentation mode, planner + calendar, website-open reminders | — |
| 4 | Comments/threads, activity history, Yjs co-editing, resources, reference library + glossary, XP/streaks/badges, challenges | — |
| 5 | AI provider adapter, assistant chat, RAG with citations, AI flashcards/quizzes | — |
| 6 | Skills registry and routing, floating screen-aware assistant, region capture | — |
| 7 | Hardening, Playwright E2E, performance, accessibility, deployment docs | — |
