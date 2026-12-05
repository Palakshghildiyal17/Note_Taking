# Database

PostgreSQL via Drizzle ORM. Schema: [src/server/db/schema.ts](src/server/db/schema.ts). Migrations: [drizzle/](drizzle/). `0000_init.sql` is generated; `0001_rls.sql` is hand-written (roles, helper functions, policies).

## Tables (Phase 1)

| Table | Purpose | Key columns |
|---|---|---|
| `users` | Account and profile (one table; we own auth) | `email` (unique, case-insensitive), `password_hash` (scrypt), `display_name`, `avatar_color`, `preferences` jsonb |
| `sessions` | Revocable login sessions | `id` = sha256(token), `expires_at` (30-day sliding) |
| `workspaces` | Collaboration boundary | `name`, `created_by` |
| `workspace_members` | Membership + role | PK (`workspace_id`, `user_id`), `role` owner/editor/viewer |
| `workspace_invitations` | Invite links | `token_hash` (sha256, unique), `role`, optional `email`, `expires_at` (7 days), `accepted_at`, `revoked_at` |
| `subjects` → `categories` | Two-level taxonomy | unique name per parent (case-insensitive) |
| `tags`, `note_tags` | Cross-cutting labels | unique per workspace (case-insensitive) |
| `notes` | Notes | `content` jsonb (Tiptap), `content_text`, `summary`, `type`, `visibility` shared/private, `revision` (optimistic concurrency), `archived_at`, `deleted_at` (trash), generated `search` tsvector + GIN index |
| `note_versions` | History snapshots | `revision`, `content`, `reason` (autosnapshot, manual, checkpoint, before_restore, conflict_copy) |
| `note_links` | Related concepts (undirected) | PK (`note_a`, `note_b`), `note_a < note_b` |
| `note_favorites`, `note_visits` | Per-user state | PK (`user_id`, `note_id`) |
| `activity` | Workspace activity history | `actor_id`, `action`, `entity_*`, `is_private` |
| `uploads` | Image uploads | `storage_key`, `mime_type`, `size_bytes` |

Every workspace-owned row has `workspace_id`, timestamps and foreign keys with explicit `ON DELETE` behaviour.

## Row Level Security

App requests run in a transaction as the restricted role `app_user` with `app.user_id` set (`withUserTx` in [client.ts](src/server/db/client.ts)). Policies use `SECURITY DEFINER` helpers: `app_uid()`, `app_is_member(ws)`, `app_can_edit(ws)`, `app_is_owner(ws)`, `app_can_read_note(id)` and `app_can_write_note(id)`.

| Table | Read | Write |
|---|---|---|
| users | self + people sharing a workspace (`password_hash` not granted) | self: name, colour, preferences only |
| sessions | no access (system context only) | no access |
| workspaces | members | insert: creator; update/delete: owner |
| workspace_members | members | owner; a creator may add themself as first owner; members may leave |
| workspace_invitations | owner | owner |
| subjects, categories, tags | members | owner/editor |
| notes | members, and only the author for private notes | insert: editor as author; update: editor (private notes: author only; only the author can make a note private); delete: author or owner |
| note_versions, note_tags, note_links | follow the note's read rule | follow the note's write rule |
| note_favorites, note_visits | own rows | own rows |
| activity | members (private-note activity: actor only) | actor = self |
| uploads | members | owner/editor |

A trigger keeps `notes.author_id` and `notes.workspace_id` immutable.

The **system context** (owner role, RLS bypassed) is used only for sign-up/sign-in, session lookup and invitation-token resolution/acceptance.

Tests in [tests/dal.test.ts](tests/dal.test.ts) prove that a forged context for another workspace can't read or write, viewers can't update even with raw SQL, and `password_hash` and `sessions` are unreadable by `app_user`.

## Production (Supabase / Neon)

Set `DATABASE_URL` and run `npm run db:migrate`. The migration creates `app_user` and runs `GRANT app_user TO CURRENT_USER`, so the connecting role must be allowed to create roles. Supabase's `postgres` user is. On Supabase, the PostgREST `anon` and `authenticated` roles have no policies on these tables, so the Data API can't reach them.

**Backups:** PGlite data is a folder (`.data/pglite`); copy it while the server is stopped. For hosted Postgres, use the provider's point-in-time recovery.
