# API

All endpoints require a session cookie (`sn_session`, httpOnly, SameSite=Lax). State-changing route handlers also reject requests whose `Origin` doesn't match the host. Inputs are validated with Zod ([schemas.ts](src/server/validation/schemas.ts)). Errors return `{ error, fieldErrors? }` with 400/401/403/404/409/429.

## Route handlers

| Method | Path | Purpose |
|---|---|---|
| `PUT` | `/api/notes/:id` | Autosave `{ title, summary, content, baseRevision, snapshot?, force? }`. Returns `200 { status: "saved", revision, updatedAt, snapshotted }`, or `409 { status: "conflict", current }` when `baseRevision` is stale (nothing is written). `force: true` overwrites but first stores the other version in history. Rate limit: 240/min/user. |
| `GET` | `/api/notes/:id/versions` | Version list |
| `GET` | `/api/notes/:id/versions/:versionId` | One version's content |
| `GET` | `/api/notes/:id/export` | Markdown download |
| `GET` | `/api/search?q=` | Ranked full-text and prefix search over notes (with highlighted snippet), tags, subjects and categories |
| `POST` | `/api/uploads` | multipart `file`: PNG/JPEG/GIF/WebP only (magic bytes checked, SVG refused), ≤ `UPLOAD_MAX_MB`. Returns `201 { id, url }`. |
| `GET` | `/api/uploads/:id` | Serves an image to workspace members (`nosniff`, sandbox CSP) |

## Server actions

In `src/app/actions/`. Each returns `{ ok: true, data } | { ok: false, error }`.

- **auth.ts:** sign up (optionally accepting an invite), sign in (rate-limited per IP+email), sign out, accept invite, create first workspace, change password (signs out other devices), sign out other sessions.
- **workspace.ts:** switch, create or rename a workspace; create or revoke invitations; change roles; remove a member or leave; update profile and preferences.
- **notes.ts:** create, update metadata (type, subject, category, visibility), set tags, archive/unarchive/trash/restore/delete, duplicate, favorite, link/unlink related notes, find notes by title, restore a version, and manage subjects, categories and tags.

Business rules live in the Data Access Layer (`src/server/dal/*`), not in actions or components.
