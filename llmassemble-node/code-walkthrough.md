# LLM Assemble (Node/TypeScript) — Code Walkthrough

File-by-file breakdown of the entire codebase. Know where everything lives and what to say about each file.

---

## Project layout

```
backend/
├── prisma/
│   └── schema.prisma                  # SQLite schema: QueryHistory model
├── src/
│   ├── config/
│   │   ├── index.ts                   # Zod-validated env vars → 4 config objects
│   │   ├── logger.config.ts           # Winston structured JSON logger
│   │   └── models.config.ts           # Model names, thresholds, weights, evidence settings
│   ├── controllers/
│   │   ├── aggregate.controller.ts    # POST /aggregate + POST /aggregate/stream
│   │   ├── cache.controller.ts        # POST /cache/clear
│   │   ├── config.controller.ts       # POST /config/override
│   │   └── history.controller.ts      # GET /history + DELETE /history/:id
│   ├── db/
│   │   └── client.ts                  # PrismaClient singleton
│   ├── dto/
│   │   └── history.dto.ts             # CreateHistoryDTO type
│   ├── errors/
│   │   └── app.error.ts               # 5 error classes: 400, 401, 404, 500, 503
│   ├── middleware/
│   │   └── auth.middleware.ts          # Bearer token validation
│   ├── repositories/
│   │   └── history.repository.ts      # Prisma CRUD: create, findMany, delete
│   ├── routes/
│   │   ├── index.router.ts            # /api → v1Router
│   │   └── v1/
│   │       ├── index.router.ts        # aggregateRouter + historyRouter + cacheRouter + configRouter
│   │       ├── aggregate.router.ts    # POST / and POST /stream (auth + validation + handler)
│   │       ├── cache.router.ts
│   │       ├── config.router.ts
│   │       └── history.router.ts
│   ├── services/
│   │   ├── cache.service.ts           # In-memory semantic cache (cosine threshold 0.92, TTL 1h)
│   │   ├── claim.service.ts           # Sentence tokenization + claim extraction
│   │   ├── embedding.service.ts       # MiniLM 384-dim embeddings via Transformers.js
│   │   ├── evaluator.service.ts       # Consensus + evidence + clarity → final score
│   │   ├── evidence.service.ts        # Wikipedia + web search → NLI or cosine scoring
│   │   ├── llm.service.ts             # 5 model providers, parallel queries, timeouts
│   │   ├── nli.service.ts             # DeBERTa cross-encoder for entailment classification
│   │   ├── sentiment.service.ts       # DistilBERT sentiment → clarity proxy
│   │   └── webSearch.service.ts       # Serper.dev API integration
│   ├── types/
│   │   └── index.ts                   # LLMResponse, ScoredCandidate, EvaluationResult, etc.
│   ├── utils/
│   │   ├── correlation.util.ts        # UUID per request via AsyncLocalStorage
│   │   ├── error.util.ts              # Centralized Express error handler
│   │   ├── math.util.ts               # cosineSimilarity, normalize, mean
│   │   └── requestContext.util.ts     # AsyncLocalStorage instance + getter
│   ├── validators/
│   │   ├── aggregate.schema.ts        # Zod schemas for aggregate + config override
│   │   └── requestValidator.ts        # Zod middleware factory
│   └── index.ts                       # Entry point: middleware chain, bootstrap, shutdown
├── .cache/models/                     # ONNX models (downloaded on first run)
├── logs/                              # Winston daily logs (gzipped)
├── package.json
└── tsconfig.json

frontend/
├── src/
│   ├── components/
│   │   ├── ConfidenceBadge.jsx
│   │   ├── HistoryDrawer.jsx
│   │   ├── Logo.jsx
│   │   ├── ProgressSteps.jsx
│   │   ├── ResultCard.jsx
│   │   ├── ScoreRing.jsx
│   │   └── SearchBar.jsx
│   ├── App.jsx                         # Main app: SSE client, state management, layout
│   ├── index.css                       # Global styles
│   ├── main.jsx                        # ReactDOM.createRoot
│   └── theme.js                        # Chakra semantic tokens (light/dark)
├── index.html
├── package.json
└── vite.config.js
```

---

## Backend walkthrough

### `src/index.ts` — Entry point ★

80 lines. Does 5 things:

1. **Middleware chain**: `helmet()` → `cors(ALLOWED_ORIGINS)` → `express.json()` → `attachCorrelationId` → `rateLimit(10/min on /api)` → `apiRouter` → `appErrorHandler`.

2. **Health check**: `GET /` returns `{status, version: "2.0.0"}`.

3. **`bootstrap()`**: connects Prisma, pre-loads all 3 ML models (embedding, sentiment, NLI if enabled), starts listening on PORT.

4. **`shutdown(signal)`**: closes HTTP server, disconnects Prisma, `process.exit(0)`.

5. **Signal handlers**: `SIGTERM` and `SIGINT` both call `shutdown`.

**Interview note:** Pre-loading models at startup means the first request doesn't pay the ~30-second model load penalty. Trade-off: slower cold starts. Production services would use health checks that only go green after models are loaded.

---

### `src/config/index.ts` — Environment validation ★

Uses **Zod** to validate `process.env` at startup:

```typescript
const envSchema = z.object({
    PORT: z.coerce.number().default(8000),
    AGGREGATOR_TOKEN: z.string().min(1, 'AGGREGATOR_TOKEN is required'),
    DATABASE_URL: z.string().default('file:./history.db'),
    GOOGLE_API_KEY: z.string().optional().default(''),
    GROQ_API_KEY: z.string().optional().default(''),
    // ...
});
```

Fails fast: if `AGGREGATOR_TOKEN` is missing, the server exits immediately with a clear error. API keys are optional (defaults to `''`) — the LLM service checks for non-empty keys before creating SDK clients.

Exports 4 config objects: `serverConfig`, `authConfig`, `dbConfig`, `providerConfig`.

**Why this matters:** Fail-fast env validation prevents the "worked on my machine" bug where the server starts but crashes 20 seconds later when someone hits the API and a key is missing.

---

### `src/config/models.config.ts` — ML/LLM configuration

All model names, thresholds, and scoring weights in one place:

- **`modelConfig`**: exact model strings (`gemini-2.5-flash`, `llama-3.3-70b-versatile`, etc.)
- **`embeddingConfig`**: `all-MiniLM-L6-v2`, 384 dimensions, similarity threshold 0.60
- **`nliConfig`**: `nli-deberta-v3-small`, entailment threshold 0.5, `USE_NLI: true`
- **`cacheConfig`**: similarity threshold 0.92, TTL 3600s
- **`scoringConfig`**: evidence 0.5, consensus 0.3, clarity 0.2
- **`evidenceConfig`**: Wikipedia 3 pages/5 sentences, web search 5 results, min 1 claim for evidence
- **`llmConfig`**: timeout 15s, `SKIP_GEMINI: false`

**Interview note:** Having all magic numbers in one file is better than scattering them. But they're still hardcoded constants, not loaded from a config file or env vars. For a configurable system, these would be in `.env` or a YAML file.

---

### `src/services/llm.service.ts` — LLM provider hub ★★

206 lines. The core multi-model querying logic.

**SDK initialization (lines 29-43):**
```typescript
const openaiClient = providerConfig.OPENAI_API_KEY
    ? new OpenAI({ apiKey: providerConfig.OPENAI_API_KEY })
    : null;
```
Each SDK is only instantiated if its API key is present. This is **null-safe** — if you don't set a key, that model is silently skipped. No runtime error.

**System prompt (lines 10-15):**
Forces plain-text output, tells models they're part of LLM Assemble. The prompt includes an identity instruction so models can truthfully say "I'm part of LLM Assemble" if asked who they are.

**`stripThinkTags` (line 21-23):**
Regex removes `<think>...</think>` blocks from responses. Qwen3 model emits chain-of-thought in think tags by default. Without this, the "thinking" text would pollute the actual answer.

**`withTimeout` (lines 45-52):**
`Promise.race` between the actual query and a timer. If the model doesn't respond in 15 seconds, reject with a timeout error. This prevents one slow model from blocking the pipeline.

**`getAllLlmResponses` (lines 173-205):**
Builds a list of tasks (one per enabled model), dispatches with `Promise.allSettled`, filters to successful results. Returns `LLMResponse[]` — only the models that actually responded.

**Key engineering points:**
- Google Gemini has safety settings set to `BLOCK_NONE` — otherwise it blocks many factual questions about sensitive topics.
- Groq hosts 4 different models behind one SDK — the `queryGroq` function takes `model` and `providerLabel` as parameters.
- The `progressCallback` pattern threads progress reporting through the service without coupling it to HTTP/SSE.

---

### `src/services/evaluator.service.ts` — Scoring engine ★★

128 lines. Orchestrates the full scoring pipeline.

**`calculateConsensusScore` (lines 10-25):**
For each candidate, compute the mean cosine similarity of its embedding vs every other candidate's embedding. Reference-free by identity check (`emb !== targetEmbedding`).

**`evaluateResponses` (lines 27-127):**
1. Embed all response texts → `allEmbeddings`
2. For each response, call `getEvidenceAndScore` to get `[snippets, evidenceScore]`
3. Analyze sentiment → map to clarity score
4. Calculate consensus score
5. Compute `finalScore = evidence × 0.5 + consensus × 0.3 + clarity × 0.2`
6. Sort by final score, pick winner
7. Return `{winner, explainability, allCandidates}`

**Clarity scoring logic:**
```typescript
if (sentimentResult.label === 'POSITIVE') clarityScore = sentimentResult.score;
else if (sentimentResult.label === 'NEGATIVE') clarityScore = 1.0 - sentimentResult.score;
else clarityScore = 0.5;
```
A confident positive sentiment → high clarity. A confident negative sentiment → low clarity. The assumption: assertive, positive-toned responses are "clearer." **This is the weakest signal in the pipeline** — an assertive wrong answer scores higher than a hedging correct one.

---

### `src/services/nli.service.ts` — NLI cross-encoder ★★

119 lines. The heart of V2's evidence verification.

**Model loading:** Uses `AutoTokenizer` and `AutoModelForSequenceClassification` from Transformers.js. Loaded once, cached in module-level variables.

**`classifyPair(premise, hypothesis)` (lines 27-46):**
1. Tokenize `[evidence, claim]` pair with padding and truncation
2. Forward pass through DeBERTa → raw logits
3. Apply softmax → `{contradiction, entailment, neutral}` probabilities

**DeBERTa output order:** `[contradiction, entailment, neutral]` — index 0 is contradiction, not entailment. Getting this wrong would invert the scoring. The code correctly maps `scores[0]` to contradiction and `scores[1]` to entailment.

**`verifyClaimAgainstEvidence` (lines 60-118):**
For each evidence snippet, classify the `[snippet, claim]` pair. Track:
- Supporting snippets (entailment above threshold)
- Contradiction count
- Per-verdict counts

Then compute evidence score:
```
score = (entailmentRatio × 0.6 + avgEntailmentConfidence × 0.4) - (contradictionCount / total × 0.5)
```

**Interview note:** The `premise` for NLI is the evidence snippet, and the `hypothesis` is the claim — this is the correct orientation. "Given this evidence (premise), does this claim (hypothesis) follow?" Flipping them would produce different (wrong) scores.

---

### `src/services/evidence.service.ts` — Evidence retrieval ★

148 lines. Orchestrates claim verification.

**Two-tier evidence sourcing:**
1. `searchWikipedia(claim)` — up to 3 pages, first 5 sentences of each summary
2. If Wikipedia returns nothing AND `webSearchFallback` is enabled → `searchWeb(claim)` via Serper.dev

**Dual scoring modes:**
- If NLI is enabled: `scoreClaimWithNli` — DeBERTa cross-encoder
- If NLI is disabled: `scoreClaimWithCosine` — cosine similarity with MiniLM embeddings (the V1 fallback)

The toggle (`useNli`) can be changed at runtime via `POST /api/config/override`.

**`getEvidenceAndScore(responseText)` (lines 113-147):**
1. Extract claims from the response text
2. For each claim, process against evidence (Wikipedia → web search → NLI or cosine)
3. Aggregate: collect all supporting snippets (deduplicated) and compute mean of all scores
4. Return `[uniqueSnippets, meanScore]`

**Interview note:** Evidence retrieval is **sequential per claim** inside `Promise.allSettled(claims.map(...))`. But each claim's processing involves a Wikipedia API call, then potentially a Serper API call, then NLI inference — all sequential. This is the primary latency bottleneck.

---

### `src/services/claim.service.ts` — Claim extraction

73 lines. Heuristic sentence tokenizer + claim filter.

**`tokenizeSentences(text)` (lines 26-72):**
Character-by-character parser that splits on `.`, `!`, `?` — but handles abbreviations (`Mr.`, `Dr.`, `etc.`), decimal numbers (`3.14`), and sentence boundaries (followed by space or uppercase). Maintains a set of common abbreviations.

**`extractClaims(text)` (lines 1-24):**
Filter sentences to keep only those that:
- Have > 4 words
- End with `.`
- Don't start with question words (what, why, how, etc.)

Fallback: if no claims pass the filter, return any sentence with > 3 words.

**Interview note:** This is heuristic, not linguistic. It won't catch claims embedded in compound sentences ("While X is true, Y is also the case" → should extract both X and Y separately but doesn't). A real system would use dependency parsing or a dedicated claim-detection model.

---

### `src/services/cache.service.ts` — Semantic cache

71 lines. In-memory cache with cosine similarity lookup.

**Storage:** `const entries: CacheEntry[] = []` — a simple array.

**Lookup:** Embed the prompt, normalize, scan all entries for the highest cosine similarity. If > 0.92 AND not expired (TTL 3600s), return the cached result.

**Store:** After a successful evaluation, add the embedding + result to the array.

**Clear:** `entries.length = 0` — truncates the array.

**Interview note:** Linear scan is O(n). For a production system with thousands of cached queries, you'd use an approximate nearest neighbor index (FAISS, Annoy, or Redis VSS). For this project's scale (hundreds of queries max), linear scan is fine.

---

### `src/services/embedding.service.ts` — Sentence embeddings

37 lines. Wraps the `feature-extraction` pipeline from Transformers.js.

**Model:** `Xenova/all-MiniLM-L6-v2`, quantized, 384 dimensions.

**`getEmbedding(text)`:** Returns `number[]` of 384 values. Uses `{pooling: 'mean', normalize: true}`.

**`getSentenceEmbeddings(texts)`:** Loops sequentially — embeds one text at a time. **This is not batched.** For N texts, it makes N separate inference calls. A batched implementation would pass all texts at once.

---

### `src/services/sentiment.service.ts` — Sentiment analysis

48 lines. Wraps the `sentiment-analysis` pipeline.

**Model:** `Xenova/distilbert-base-uncased-finetuned-sst-2-english`, quantized.

**Input truncation:** `text.slice(0, 512)` — DistilBERT's max token length is 512. Truncating by characters is approximate (512 chars ≈ 100-130 tokens), so it won't hit the token limit.

**Output:** `{label: 'POSITIVE'|'NEGATIVE', score: 0.0-1.0}`.

---

### `src/services/webSearch.service.ts` — Serper.dev integration

72 lines. Web search fallback when Wikipedia has no results.

**Three snippet sources from the Serper response:**
1. `knowledgeGraph.description` — the Knowledge Graph panel
2. `answerBox.answer` or `answerBox.snippet` — the featured snippet
3. `organic[].snippet` — regular search results

**Timeout:** `AbortSignal.timeout(10000)` — 10-second hard timeout. Catches `AbortError` specifically.

---

### `src/controllers/aggregate.controller.ts` — Main API handler ★

161 lines. Two handlers: sync (`aggregateHandler`) and streaming (`aggregateStreamHandler`).

**`aggregateHandler` (lines 38-83):**
Standard POST → JSON response. Checks cache → queries LLMs → evaluates → stores in cache and DB → returns JSON.

**`aggregateStreamHandler` (lines 85-160):**
SSE handler. Sets response headers (`text/event-stream`, `no-cache`, `keep-alive`). Creates a `sendEvent` helper that writes `data: {...}\n\n`. Threads a `progressCallback` through all service calls. On error, catches and writes an error SSE event before `res.end()`.

**Serialization:** The controller converts camelCase internal types to snake_case for the API response (`serializeResponse`, `serializeCandidate`, `serializeResult`). This keeps the external API convention consistent with standard REST practices.

**History persistence:** Wrapped in try-catch — if DB write fails, the API still returns successfully. The result isn't lost just because the history didn't save. Good defensive pattern.

---

### `src/controllers/config.controller.ts` — Runtime config toggle

36 lines. `POST /api/config/override` accepts `{use_nli, web_search, skip_gemini}` booleans. Calls module-level setters that change the behavior of evidence.service and llm.service in real-time without restart.

**Interview note:** This is a feature toggle system. Useful for debugging — if NLI is producing bad scores on a specific query, you can disable it temporarily via API call.

---

### `src/middleware/auth.middleware.ts` — Bearer token auth

24 lines. Checks `Authorization: Bearer <token>` against `AGGREGATOR_TOKEN`.

**Three failure modes:**
1. No `Authorization` header → 401
2. Doesn't start with `Bearer ` → 401
3. Token doesn't match → 401

All throw `UnauthorizedError`, which the centralized error handler catches and returns as `{success: false, message}`.

---

### `src/utils/requestContext.util.ts` + `correlation.util.ts` — Request tracing

**`requestContext.util.ts`** (13 lines): Creates an `AsyncLocalStorage<{correlationId: string}>` instance and exports a `getCorrelationId()` getter.

**`correlation.util.ts`** (12 lines): Express middleware that generates a UUID (or reads from `X-Correlation-Id` header) and runs the next middleware inside `asyncLocalStorage.run({correlationId}, next)`.

**How it works:** Every `async` function downstream of this middleware can call `getCorrelationId()` to get the current request's ID. Winston's logger format calls this automatically, so every log line includes the correlation ID.

---

### `src/validators/` — Zod schemas

**`aggregate.schema.ts`**: `askSchema = z.object({ prompt: z.string().min(1).trim() })`. Also defines `configOverrideSchema` for the config endpoint.

**`requestValidator.ts`**: Factory function that takes a Zod schema and returns Express middleware. Calls `schema.parseAsync(req.body)` — if it fails, returns 422 with the Zod error.

---

### `prisma/schema.prisma` — Database schema

Single model: `QueryHistory`. Fields: `id`, `timestamp`, `prompt`, `winningProvider`, `winningText`, `finalScore`, `evidenceScore`, `consensusScore`, `sentimentScore`, `evidenceSnippetsJson`, `allCandidatesJson`.

**JSON-as-string:** `evidenceSnippetsJson` and `allCandidatesJson` are stored as JSON strings in SQLite text columns. Prisma doesn't support JSON columns on SQLite, so this is the standard pattern.

**`@@map("query_history")`**: Maps the model name to a snake_case table name.

---

## Frontend walkthrough

### `src/App.jsx` — Main app component ★

310 lines. Core logic:

**SSE client (lines 78-125):**
Uses `fetch()` with `ReadableStream` to consume SSE events. Parses `data:` lines, dispatches based on `step`:
- `done` → set result + refresh history
- `error` → set error
- anything else → append to `progressSteps`

**History (lines 44-65, 127-157):**
Axios for standard REST calls. `loadHistoryItem` reconstructs a result object from the history record's JSON strings so the UI can display it as if it were a fresh result.

**Dark mode (lines 36, 196-204):**
Chakra's `useColorMode` toggle. Semantic tokens in `theme.js` handle color switching.

**Layout:**
- Sticky header with logo, version badge, dark mode toggle, history button
- Hero section (hidden when results are showing)
- SearchBar → ProgressSteps → ResultCard
- HistoryDrawer (Chakra Drawer component)

### Components

- **`SearchBar.jsx`**: Input + submit button. Disabled during loading.
- **`ProgressSteps.jsx`**: Animated list of SSE events with step icons.
- **`ResultCard.jsx`**: Winner display with ScoreRing, evidence snippets, expandable candidates.
- **`ScoreRing.jsx`**: SVG circular progress ring showing the confidence score.
- **`ConfidenceBadge.jsx`**: Color-coded badge (green/yellow/red based on score).
- **`HistoryDrawer.jsx`**: Side drawer with paginated history list, delete buttons.
- **`Logo.jsx`**: SVG logo component.
