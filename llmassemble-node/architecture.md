# LLM Assemble (Node/TypeScript) — Architecture & Key Decisions

Whiteboard-ready architecture and the design decisions you should be able to explain cold.

## High-level architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    Browser (React 19 + Vite 7, Chakra UI)                │
│                                                                          │
│  App.jsx:                                                                │
│    fetch('/api/aggregate/stream', { headers: Bearer token })             │
│    → ReadableStream → parse SSE events → update progressSteps / result   │
│    axios.get('/api/history') / axios.delete('/api/history/:id')          │
│                                                                          │
│  Components: SearchBar, ProgressSteps, ResultCard, HistoryDrawer,        │
│              ScoreRing, ConfidenceBadge, Logo                            │
│                                                                          │
│  Theme: Chakra semantic tokens (light/dark), Framer Motion animations    │
└────────────┬─────────────────────────────────────────────────────────────┘
             │ HTTPS (REST + SSE)
             │
             ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    Express 5 + TypeScript Backend                         │
│                                                                          │
│  Middleware chain:                                                        │
│    Helmet → CORS → JSON parser → Correlation ID (AsyncLocalStorage)      │
│    → Rate Limit (10/min) → API Router                                    │
│                                                                          │
│  Auth: Bearer token middleware (verifyApiKey)                             │
│  Validation: Zod schemas + requestValidator middleware                    │
│  Error handling: Custom error classes → centralized appErrorHandler       │
│  Logging: Winston structured JSON + daily rotation + correlation IDs      │
│                                                                          │
│  ┌─────────────────┐ ┌──────────────────┐ ┌────────────────────────┐    │
│  │ Controllers      │ │ Services          │ │ ML Models (ONNX)      │    │
│  │                  │ │                   │ │                       │    │
│  │ aggregate.*      │ │ llm.service       │ │ DeBERTa NLI           │    │
│  │   - POST /       │ │   5 LLM providers │ │   nli-deberta-v3-small│    │
│  │   - POST /stream │ │   Promise.allSettl│ │                       │    │
│  │                  │ │   + timeouts      │ │ MiniLM Embeddings     │    │
│  │ history.*        │ │                   │ │   all-MiniLM-L6-v2    │    │
│  │   - GET /        │ │ evaluator.service │ │                       │    │
│  │   - DELETE /:id  │ │   consensus+evid  │ │ DistilBERT Sentiment  │    │
│  │                  │ │   +clarity scoring│ │   distilbert-sst-2    │    │
│  │ cache.*          │ │                   │ └────────────────────────┘    │
│  │   - POST /clear  │ │ evidence.service  │                              │
│  │                  │ │   Wikipedia + web  │                              │
│  │ config.*         │ │   → NLI or cosine │                              │
│  │   - POST /overr  │ │                   │                              │
│  └─────────────────┘ │ claim.service      │                              │
│                       │   sentence tokeniz│                              │
│  ┌─────────────────┐ │                   │                              │
│  │ Repositories     │ │ cache.service     │                              │
│  │                  │ │   semantic (0.92) │                              │
│  │ history.repos.   │ │   in-memory + TTL │                              │
│  │   Prisma CRUD    │ │                   │                              │
│  └────────┬─────────┘ │ nli.service       │                              │
│           │           │   DeBERTa classify│                              │
│           ▼           │                   │                              │
│  ┌─────────────────┐ │ embedding.service  │                              │
│  │ SQLite (Prisma)  │ │   MiniLM 384-dim  │                              │
│  │                  │ │                   │                              │
│  │ query_history    │ │ sentiment.service │                              │
│  │  - id (autoincr) │ │   DistilBERT      │                              │
│  │  - prompt        │ │                   │                              │
│  │  - winning_*     │ │ webSearch.service  │                              │
│  │  - scores (3)    │ │   Serper.dev API   │                              │
│  │  - evidence JSON │ └──────────────────┘                              │
│  │  - candidates JSON│                                                   │
│  └─────────────────┘                                                     │
│                                                                          │
│  Graceful shutdown: SIGTERM/SIGINT → close server → disconnect Prisma    │
└──────────────────────────────────────────────────────────────────────────┘
```

## The 11 key architectural decisions

### Decision 1: Transformers.js + ONNX for local ML inference

**What:** Three models loaded at startup via `@xenova/transformers`:
- `Xenova/nli-deberta-v3-small` — NLI cross-encoder
- `Xenova/all-MiniLM-L6-v2` — 384-dim sentence embeddings
- `Xenova/distilbert-base-uncased-finetuned-sst-2-english` — sentiment analysis

All use quantized ONNX models (~300MB total, cached in `.cache/models/`).

**Why:** Running ML models locally means zero inference cost and no external ML API dependency. Just `npm install` and the models are downloaded on first startup. ONNX Runtime in Node.js is fast enough for this use case (single inference, not batch).

**Tradeoff:** ONNX models are quantized (INT8), which slightly reduces quality vs full-precision PyTorch. For NLI and sentiment classification, this is negligible. First startup downloads ~300MB of model weights.

### Decision 2: NLI cross-encoding for evidence verification

**What:** The `nli.service.ts` loads DeBERTa, tokenizes `[evidence, claim]` pairs, runs inference, applies softmax to get `{entailment, contradiction, neutral}` probabilities.

**Why:** This is the core improvement over the initial approach. The first version used cosine similarity between claim and evidence embeddings — which can't distinguish "the sky is blue" from "the sky is not blue" (both have high word overlap). A cross-encoder processes both texts *together* through attention layers, so it genuinely understands semantic relationships.

**Evidence scoring formula:**
```
If entailment snippets exist:
  score = entailmentRatio × 0.6 + avgEntailmentConfidence × 0.4 - contradictionPenalty
Else:
  score = neutralRatio × 0.2 - contradictionPenalty
```

Where `contradictionPenalty = (contradictions / total) × 0.5`. Clamped to [0, 1].

### Decision 3: SSE streaming for real-time progress

**What:** `POST /api/aggregate/stream` returns `text/event-stream`. Each step (cache check, model queries, evidence verification, scoring, final result) emits a `data: {...}\n\n` event.

**Why:** A full aggregation takes 15-20 seconds. Without streaming, the user stares at a loading spinner for 20 seconds — terrible UX. With SSE, they see each model being queried and each evidence check in real-time.

**Implementation:** The `progressCallback` function is threaded through `getAllLlmResponses()` and `evaluateResponses()`. Each service calls it at key milestones. The controller writes SSE events to the response.

**Why SSE over WebSocket:** SSE is simpler (one-directional), works over regular HTTP, auto-reconnects, and doesn't need a Socket.IO server. For this use case (server pushes updates, client only sends the initial POST), SSE is the right tool.

### Decision 4: Semantic cache with cosine similarity threshold

**What:** In-memory array of `{embedding, result, timestamp, prompt}`. On new query, embed the prompt and find the most similar cached entry. If similarity > 0.92, return cached result.

**Why:** Re-querying 5 LLMs + evidence retrieval + NLI for "what is the capital of France" vs "what's France's capital" is wasteful. Semantic similarity catches paraphrases that exact-string matching would miss.

**TTL:** 3600 seconds (1 hour). After that, even a perfect match is re-evaluated. Prevents stale answers.

**Threshold 0.92:** High enough that only near-identical questions match. "What is the capital of France" and "Who is the president of France" won't match despite sharing "France."

### Decision 5: Zod for runtime validation

**What:** `aggregate.schema.ts` defines `askSchema = z.object({ prompt: z.string().min(1).trim() })`. The `requestValidator` middleware calls `schema.parseAsync(req.body)` and returns 422 on failure.

**Why:** TypeScript types disappear at runtime. Zod gives you runtime validation with TypeScript type inference — `z.infer<typeof askSchema>` gives you the correct type for free. Single source of truth for both validation and types.

### Decision 6: Correlation IDs via AsyncLocalStorage

**What:** `correlation.util.ts` creates a UUID per request and stores it in Node.js `AsyncLocalStorage`. The Winston logger reads `getCorrelationId()` from the store and includes it in every log line.

**Why:** When debugging a failed request in production logs, you need to trace every log line that belongs to that request — across controllers, services, and repositories. The correlation ID makes this possible without threading a `requestId` parameter through every function.

**Why AsyncLocalStorage:** It propagates automatically through `async`/`await` chains without passing it explicitly. It's the Node.js equivalent of Java's ThreadLocal for async code.

### Decision 7: Custom error classes with status codes

**What:** `app.error.ts` defines `BadRequestError(400)`, `UnauthorizedError(401)`, `NotFoundError(404)`, `ServiceUnavailableError(503)`, `InternalServerError(500)`. The centralized `appErrorHandler` reads `statusCode` from the error and returns a consistent `{ success: false, message }` JSON response.

**Why:** Without custom errors, every controller has `try { ... } catch { res.status(???).json({...}) }` with inconsistent shapes. Custom errors let services throw typed errors, and the error handler catches them all in one place.

**Weak point:** The error classes `implement AppError` but don't `extend Error`. This means `instanceof Error` returns `false` and `stack` traces are missing. A small fix: `extends Error implements AppError`.

### Decision 8: Promise.allSettled for LLM queries

**What:** `getAllLlmResponses` dispatches all model queries as `Promise.allSettled(tasks)`, then filters to fulfilled results with non-null responses.

**Why:** `Promise.all` would reject entirely if one model times out. `Promise.allSettled` lets each model succeed or fail independently — you get 4 results even if one model is down.

**Per-model timeouts:** Each query is wrapped in `withTimeout(promise, label)` using `Promise.race` against a 15-second timer. This prevents one slow model from blocking the whole pipeline.

### Decision 9: Layered architecture (config → middleware → controllers → services → repositories)

**What:**
- `config/` — Zod-validated env vars, logger, model configs
- `middleware/` — auth
- `validators/` — Zod request schemas
- `controllers/` — HTTP handlers (no business logic)
- `services/` — business logic (evaluator, evidence, NLI, cache, LLM, etc.)
- `repositories/` — data access (Prisma queries)
- `db/` — Prisma client singleton
- `dto/` — data transfer objects
- `errors/` — typed error classes
- `types/` — shared TypeScript interfaces
- `utils/` — math, correlation IDs, error handler

**Why:** Clean separation of concerns. Controllers handle HTTP. Services handle logic. Repositories handle DB. Each layer only depends on the layer below it. Easy to test in isolation (if you added tests).

### Decision 10: Winston structured logging with daily rotation

**What:** Winston logger outputs JSON with `{level, message, timestamp, correlationId, data}`. Console transport for dev, daily-rotate-file transport for production. Files are gzipped after rotation, kept for 14 days, max 20MB per file.

**Why:** Structured JSON logs are parseable by log aggregators (ELK, Datadog, CloudWatch). The correlation ID in every line enables request tracing. Daily rotation with compression prevents disk bloat.

### Decision 11: Graceful shutdown

**What:** `index.ts` registers `process.on('SIGTERM', shutdown)` and `process.on('SIGINT', shutdown)`. The `shutdown` function closes the HTTP server, disconnects Prisma, and exits.

**Why:** Without graceful shutdown, a process restart drops in-flight requests and leaves DB connections open. The Prisma disconnect ensures the SQLite file isn't corrupted. The HTTP server close stops accepting new connections but lets in-flight requests finish.

## Data flow deep-dives

### Scoring pipeline (per candidate)

```
LLM response text
   ↓
[1] extractClaims(text):
    - tokenizeSentences(text) with abbreviation handling
    - Filter: > 4 words, ends with '.', doesn't start with question word
    - Fallback: if no claims, use sentences with > 3 words
   ↓
[2] For each claim:
    - searchWikipedia(claim): up to 3 pages, 5 sentences each
    - If no Wikipedia results AND web search enabled:
        searchWeb(claim): Serper.dev, up to 5 snippets
   ↓
[3] For each (claim, evidence) pair:
    - If NLI enabled: DeBERTa cross-encoder → {entailment, contradiction, neutral}
    - Else: cosine similarity with MiniLM embeddings
   ↓
[4] Evidence score = weighted entailment ratio - contradiction penalty
   ↓
[5] Consensus score = mean cosine similarity of this response's embedding vs all others
   ↓
[6] Clarity score = DistilBERT sentiment(response)
    - POSITIVE: score = confidence
    - NEGATIVE: score = 1.0 - confidence
    - else: 0.5
   ↓
[7] Final score = evidence × 0.5 + consensus × 0.3 + clarity × 0.2
```

### SSE event flow

```
Client sends POST /api/aggregate/stream with { prompt }
   ↓
Server sends:
  { step: 'cache', detail: 'Checking semantic cache...' }
  [if hit] { step: 'cache_hit', detail: '...' } → { step: 'done', result: {...} }
  [if miss]:
  { step: 'models', detail: 'Querying AI models in parallel...' }
  { step: 'model_query', detail: 'Querying Google Gemini...' }
  { step: 'model_done', detail: 'Google Gemini responded' }
  { step: 'model_query', detail: 'Querying Groq Llama 3.3...' }
  { step: 'model_done', detail: 'Groq Llama 3.3 responded' }
  ... (for each model)
  { step: 'models_done', detail: '5 models responded' }
  { step: 'evaluate', detail: 'Extracting claims & checking evidence...' }
  { step: 'consensus', detail: 'Computing consensus embeddings...' }
  { step: 'scoring', detail: 'Scoring Google Gemini (1/5)...' }
  ... (for each candidate)
  { step: 'selecting', detail: 'Selecting best answer...' }
  { step: 'done', result: { winner, all_candidates, explainability, prompt } }
```

### Auth flow

```
Frontend sets: Authorization: Bearer <VITE_API_TOKEN>
   ↓
verifyApiKey middleware:
  1. Check header exists → 401 if not
  2. Check starts with 'Bearer ' → 401 if not
  3. Extract token = header.slice(7).trim()
  4. Compare with AGGREGATOR_TOKEN from env → 401 if mismatch
  5. next()
```

**Note:** This is a simple shared-secret token, not JWT. The same token is hardcoded in both frontend and backend `.env`. Sufficient for a personal tool; for multi-user, you'd need proper auth.

## Scaling / "what would you change for production"

1. **Redis for semantic cache.** Move from in-memory array to Redis with vector similarity search (RediSearch VSS). Survives restarts, shareable across instances.
2. **PostgreSQL instead of SQLite.** SQLite is single-writer. Under concurrent load, writes queue behind a lock. Postgres handles concurrent writes natively.
3. **Parallelize evidence retrieval.** Currently claims are processed sequentially inside `getEvidenceAndScore`. Use `Promise.all` across claims for 2-3× speedup.
4. **Add tests.** Unit tests for claim extraction, NLI scoring, cache logic. Integration tests for the full aggregate flow.
5. **Worker threads for ONNX inference.** ML model inference is CPU-bound and blocks the event loop. Offloading to worker threads would keep the API responsive during scoring.
6. **API versioning.** Routes are already under `/api/v1/` (via the router structure) but the version isn't exposed in the URL. Expose it for backward compatibility.
7. **OpenAPI/Swagger docs.** Generate from Zod schemas or write manually.
8. **Proper auth.** JWT or API key management instead of a single shared secret.
9. **Model quality scores.** Track which models win most often and adjust routing or weighting over time.
10. **Retry logic.** Currently a failed model query returns null. A single retry with exponential backoff could recover from transient failures.
