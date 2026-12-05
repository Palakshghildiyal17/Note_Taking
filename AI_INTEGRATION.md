# AI integration (planned: phase 5)

> **Status: not implemented.** Nothing in the app calls an AI provider yet, and no AI button is shown. This document is the agreed design.

## Principles

- **Optional.** Notes, search, revision scheduling, flashcards and quizzes must work with AI switched off or unavailable.
- **Server-only.** Keys live in environment variables and are read only in `src/server/ai/*`. Browsers never see them.
- **Provider-independent.** A small adapter interface:

```ts
interface LlmProvider {
  chat(req: { system: string; messages: Msg[]; images?: ImagePart[]; maxTokens: number; signal: AbortSignal }): AsyncIterable<string>;
  embed?(texts: string[]): Promise<number[][]>;
}
```

  Planned adapters: **OpenAI-compatible** (covers many hosted and free-tier providers) and **Ollama** (local models). Others can be added later.
- **Minimum context.** Retrieval sends only the chunks relevant to the question, from notes the user can read. Chunks are fetched through `withUserTx`, so RLS applies to AI retrieval too.
- **Honest answers.** Responses separate *"From your notes"* (with citations linking to the note) from *"General knowledge"*. The assistant never claims something is in your notes when it isn't.

## Configuration (placeholders; check your provider's documentation)

```
LLM_PROVIDER=openai-compatible   # or ollama
LLM_API_KEY=
LLM_MODEL=
LLM_BASE_URL=
EMBEDDING_MODEL=
AI_DAILY_REQUEST_LIMIT=200
```

Free tiers change their limits and models often, so nothing assumes unlimited use.

## Safeguards planned

Request timeouts, retry with backoff on 429/5xx, per-user rate limits and a daily cap, a usage table (`ai_usage`), caching of deterministic outputs (summaries keyed by note revision), and clear errors when quota runs out.

Before any content or screenshot is sent, the UI says which provider receives it. Users can delete their conversation history.

## RAG pipeline

`notes.content_text` is already kept up to date on every save. Phase 5 adds:

1. Chunking (about 500 tokens, split at headings).
2. A `document_chunks` table with a pgvector `embedding` column, filtered by `workspace_id`.
3. Hybrid ranking: the existing full-text `tsvector` plus vector similarity. Without an embedding model it falls back to full-text only.
