# Studio Notes

A personal learning workspace for design concepts: **Capture → Organize → Understand → Revise → Apply → Collaborate → Master.**

Write a concept once (say, Hick's Law) and later use it for revision, quizzes, slideshows and AI help. Phase 1, the core note-taking and collaboration platform, is built. See [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md).

## Quick start

Requirements: Node 20+ (tested on Node 24) and npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000 and create an account. No database, Docker or API keys are needed: an embedded Postgres (PGlite) stores data in `.data/pglite` and migrates itself on first run.

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm test` | Integration tests against a real in-memory Postgres (auth, RLS, concurrency, search) |
| `npm run typecheck` | TypeScript check |
| `npm run build && npm start` | Production build |
| `npm run db:generate` | Generate a migration after editing `src/server/db/schema.ts` |
| `npm run db:migrate` | Apply migrations (needed for an external `DATABASE_URL`) |

To reset local data, stop the server and delete the `.data` folder.

## Configuration

Copy `.env.example` to `.env.local`. Every setting is optional for local development.

- `DATABASE_URL`: any Postgres 15+ (Supabase, Neon…). Run `npm run db:migrate` against it once.
- `APP_URL`: used to build invitation links.
- AI settings are placeholders for phase 5. See [AI_INTEGRATION.md](AI_INTEGRATION.md).

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md): decisions, trade-offs and module layout
- [DATABASE.md](DATABASE.md): schema and Row Level Security policies
- [API.md](API.md): route handlers and server actions
- [AI_INTEGRATION.md](AI_INTEGRATION.md): the planned provider-independent AI layer
- [SKILLS.md](SKILLS.md): the planned skill registry
- [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md): what's done, tested and pending

## Design system

The theme is Neo-Brutalist "Acid": paper `#F8F4E8`, ink `#09090B`, acid `#D2E823`, Dela Gothic One for display headings and Space Grotesk for body text, with 2px ink borders and hard offset shadows. All values live in [src/styles/tokens.css](src/styles/tokens.css), and the shared utilities (`brut`, `brut-press`, `brut-lift`, glitch, marquee, float) are in [src/app/globals.css](src/app/globals.css). Illustrations are original inline SVGs in [src/components/illustrations](src/components/illustrations/index.tsx).

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl/⌘ + K | Search notes, tags, subjects and commands |
| Alt + N | New note (Ctrl+N is reserved by browsers) |
| Ctrl/⌘ + S | Save now and keep a named version |
| Ctrl/⌘ + F (inside a note) | Find in note |
| / (in the editor) | Insert a block |
| Esc | Close dialogs and menus |
