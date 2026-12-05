# Implementation status

_Last updated: 2026-11-17. Phase 1 (core platform) is complete._

## Phase 0: inspection and planning ✅

The folder was empty, so this is a greenfield build. The stack and its trade-offs are in [ARCHITECTURE.md](ARCHITECTURE.md), and the schema and RLS policies in [DATABASE.md](DATABASE.md).

## Phase 1: core platform ✅

### Implemented and working

| Area | What works |
|---|---|
| Auth | Sign up, sign in, sign out; scrypt hashes; revocable DB sessions (httpOnly cookie, 30-day sliding); rate limits on sign-in and sign-up; password change signs out other devices |
| Workspaces | Created at sign-up, plus create, switch and rename; roles (owner/editor/viewer); role changes with a last-owner guard; remove member; leave |
| Invitations | Single-use secure links, 7-day expiry, optional email lock, revoke, accept during sign-up or after sign-in |
| Authorization | Data Access Layer role checks **and** Postgres Row Level Security on every workspace query |
| Shell | Sidebar (collapses to a drawer on mobile), workspace switcher, Ctrl/⌘+K command palette, Alt+N new note, honest "Coming next" pages for unbuilt sections |
| Dashboard | Time-of-day greeting with a summary, quick actions (only ones that work), continue learning, streak with a grace day, 7-day activity chart, counts, "needs attention" (concept notes missing a definition or detail), collaborator activity feed, setup checklist, highlights marquee |
| Notes library | Grid cards; views (all, mine, favorites, private, archived); filters (subject, category, tag, type, text); sort; illustrated empty states |
| Taxonomy | Subject → category hierarchy plus tags: create, rename and delete, with counts |
| Editor (Tiptap 3) | Headings, bold/italic/underline/strike/code, lists, checklists, tables (resize, row/column controls), quotes, code blocks, 4 callout styles, toggle sections, images (upload, paste or drop, with captions), YouTube embeds, links (http/https/mailto only), dividers, slash menu, bubble menu, toolbar, find in note, undo/redo |
| Templates | Concept (the brief's sections, with per-section hints), structured, comparison (table), case study, research, revision summary, blank |
| Saving | Debounced autosave with a status indicator, Ctrl+S to save with a named version, local backup with a recovery banner, offline retry with backoff, unsaved-changes guard, saves queued one at a time |
| Concurrency | Revision check, conflict banner with three choices (save mine as a separate note / overwrite, keeping theirs in history / load theirs). Nothing is overwritten silently. |
| Versions | Automatic snapshots (every 10 minutes of editing, when collaborators take turns, before restores and overwrites), preview, restore |
| Note actions | Favorite, duplicate, move, archive, trash, restore, permanent delete (author or owner), related-concept links, Markdown export, print to PDF |
| Search | Postgres full-text plus prefix search with ranking and highlighted snippets across titles, definitions, content, tags, subjects and categories; permission-aware |
| Settings | Profile, illustrated avatar, light/dark/system theme, password, sign out other devices |
| Design system | Neo-Brutalist "Acid" tokens, Dela Gothic One + Space Grotesk, hard shadows, press/lift micro-interactions, glitch, marquee, float, noise overlay, difference-blend cursor; respects reduced motion; original illustration set |

### Tested

- **Automated (15/15 passing, `npm test`)**, against real Postgres with migrations and RLS: authentication, invitation single-use, email binding and revocation; private-note isolation; forged cross-workspace reads and writes blocked by the database; viewers blocked even with raw SQL; `password_hash` and `sessions` unreadable; stale-save conflict detection; forced overwrite keeps the other version; restore snapshots first; tags, favorites, archive, trash, permanent delete; permission-aware search; related links; Markdown export.
- **In the browser (Next 16 dev server):** sign-up → dashboard; subject and category creation; Alt+N → concept note; title, definition, typing, bold, tags, slash-menu callout; persistence after reload; search API with snippets; Markdown export; version list; conflict detection with real typing, then "save mine as a separate note"; invite link → sign out → second user signs up and joins as editor → sees the shared notes and Ana's activity; image upload served, SVG rejected; notes library at 375px wide with no horizontal scroll.
- **`npm run typecheck`** and **`npm run build`**: clean.

### Bugs found and fixed during browser testing

1. Opening a note triggered a save, because Tiptap normalises documents on load. Now only real input counts as an edit.
2. Two autosaves could run at once and conflict with each other. Saves are now queued.
3. Relative times caused hydration mismatches. They now use a hydration-safe `<Ago>` component.
4. Pressing Enter in the definition field could leave focus behind. The editor is now focused synchronously.

### Known limitations

- **Live co-editing is not real-time yet.** Concurrent edits are detected and resolved explicitly (phase 1 design); Yjs live merging comes in phase 4.
- Rate limiting is in memory, per process. Multiple instances need Redis/Upstash.
- Invitation emails aren't sent; owners copy the link. Configuring SMTP is a later task.
- PDF export uses the browser's print dialog.
- Uploads are stored on local disk (`.data/uploads`). Production needs S3 or Supabase Storage.
- Search is exact/prefix (no typo tolerance). Semantic search arrives with embeddings in phase 5.
- The browser tests were manual (driven step by step). Playwright end-to-end tests are planned for phase 7.
- When a browser tab is hidden, the editor mounts only once the tab becomes visible (Tiptap waits for an animation frame).

### Configuration needed

None for local development. For production: `DATABASE_URL` (Postgres 15+), `APP_URL`, `COOKIE_SECURE=true`, and object storage for uploads.

## Next phases

| Phase | Scope | Status |
|---|---|---|
| 2 | Revision engine (FSRS), flashcards from notes, deterministic quiz generation, attempts, mastery | Not started |
| 3 | Slideshows and presentation mode, planner and calendar, reminders when the app opens | Not started |
| 4 | Comments and threads, Yjs co-editing, resources, reference library and glossary, XP, badges, challenges | Not started |
| 5 | AI provider adapter, assistant, RAG with citations | Not started (design in AI_INTEGRATION.md) |
| 6 | Skills registry, floating screen-aware assistant, region capture | Not started (design in SKILLS.md) |
| 7 | Playwright E2E, accessibility audit, performance, deployment | Not started |
