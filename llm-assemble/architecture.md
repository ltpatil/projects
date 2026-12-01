# LLM Assemble — Architecture & Key Decisions

This doc exists so that in an interview you can **draw the architecture on a whiteboard without hesitation** and defend every design decision with the reasoning behind it.

## High-level architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        React 19 Frontend (Vite)                           │
│  SearchBar → ProgressSteps (live) → ResultCard (winner + all candidates)  │
└────────────────────────────────┬─────────────────────────────────────────┘
                                 │  POST /api/aggregate/stream
                                 │  Authorization: Bearer <token>
                                 │  Server-Sent Events (one-way stream)
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        FastAPI Backend (Uvicorn, async)                   │
│                                                                            │
│  [Rate Limiter: SlowAPI, 10 req/min/IP]                                    │
│  [Auth: Bearer token middleware]                                           │
│                                                                            │
│          ┌───────────────────────────────────────────────────┐            │
│          │  Semantic Cache (FAISS IndexFlatIP, in-memory)     │            │
│          │  cosine ≥ 0.92 AND age ≤ 3600s → hit               │            │
│          └───────────────────────────────────────────────────┘            │
│                                 │ miss                                     │
│                                 ▼                                          │
│          ┌───────────────────────────────────────────────────┐            │
│          │  LLMProviders.get_all_llm_responses()              │            │
│          │                                                     │            │
│          │   asyncio.gather(                                   │            │
│          │      query_google_gemini(...)   ┐                   │            │
│          │      query_groq(Llama3.3)       │  5 parallel       │            │
│          │      query_groq(GPT-OSS)        │  calls, each      │            │
│          │      query_groq(Llama4-Scout)   │  with 15s         │            │
│          │      query_groq(Qwen3)          ┘  timeout          │            │
│          │   )                                                  │            │
│          └───────────────────────────────────────────────────┘            │
│                                 │                                          │
│                                 ▼                                          │
│          ┌───────────────────────────────────────────────────┐            │
│          │  Evaluator.evaluate_responses()                     │            │
│          │                                                     │            │
│          │  A. Embeddings for all 5 responses (MiniLM-L6-v2)   │            │
│          │                                                     │            │
│          │  B. For each response in parallel:                  │            │
│          │     EvidenceRetriever.get_evidence_and_score()      │            │
│          │      ├─ Extract claims (NLTK + heuristics)          │            │
│          │      ├─ For each claim (thread pool, 4 workers):    │            │
│          │      │   ├─ Wikipedia search (3 titles, 5 sents)    │            │
│          │      │   ├─ If no results → Serper.dev web search   │            │
│          │      │   └─ NLIVerifier.verify_claim_against_evidence│           │
│          │      │        (DeBERTa cross-encoder batch predict) │            │
│          │      └─ Aggregate per-claim scores → evidence_score │            │
│          │                                                     │            │
│          │  C. For each response:                              │            │
│          │     consensus_score = avg cosine(self, others)      │            │
│          │     clarity_score   = DistilBERT sentiment → number │            │
│          │     final_score     = 0.5*E + 0.3*C + 0.2*Clarity   │            │
│          │                                                     │            │
│          │  D. winner = argmax(final_score)                    │            │
│          └───────────────────────────────────────────────────┘            │
│                                 │                                          │
│                                 ▼                                          │
│          Persist:  SQLite (QueryHistory) + Semantic Cache                  │
│                                 │                                          │
│                                 ▼                                          │
│          Stream back to client as final SSE frame                          │
└──────────────────────────────────────────────────────────────────────────┘
```

## The three scoring signals — in detail

The whole project hinges on the scoring formula. If an interviewer probes anywhere, it'll be here. Know these cold.

### Signal 1 — Evidence (weight = 0.5, most important)

**Input:** an LLM response (a block of text).
**Output:** a score in `[0, 1]` representing how well the claims in this response are supported by external evidence.

**Steps:**

1. **Claim extraction** (`claim_extractor.py`):
   - `nltk.sent_tokenize(text)` splits the response into sentences.
   - Filter: keep sentences with >4 words, ending in `.`, that don't start with a question word (`what`, `why`, `how`, `when`, `where`, `who`, `is`, `are`, `do`, `can`).
   - Fallback: if no sentence passes the filter, use any sentence with >3 words.

2. **Evidence gathering** (per claim, in parallel via thread pool):
   - **Wikipedia** first: use `wikipedia.search(claim, results=3)` to get 3 candidate page titles. For each title, use `wikipediaapi.Wikipedia.page(title).summary`, take the first 5 sentences.
   - **Serper.dev fallback**: if Wikipedia returns no pages, POST `{"q": claim, "num": 5}` to `https://google.serper.dev/search`. Extract snippets from `knowledgeGraph.description`, `answerBox.answer`, and top 5 `organic[].snippet`.

3. **NLI scoring** (the critical step):
   - For each `(evidence_snippet, claim)` pair, feed to `cross-encoder/nli-deberta-v3-small`.
   - Model outputs softmax probs over `[contradiction, entailment, neutral]`.
   - Classify by argmax: each snippet gets a verdict.
   - **Aggregate**:
     ```
     entailment_ratio    = entailment_count / total_snippets
     neutral_ratio       = neutral_count    / total_snippets
     contradiction_pen   = contradiction_count / total_snippets * 0.5
     avg_entail_conf     = mean(entailment_probs) if any else 0

     if any entailments:
        evidence = (entailment_ratio * 0.6 + avg_entail_conf * 0.4) - contradiction_pen
     else:
        evidence = (neutral_ratio * 0.2) - contradiction_pen   # partial credit

     evidence = clamp(evidence, 0, 1)
     ```
   - **Threshold**: only count entailment if `entailment_prob >= 0.5` (configurable in `config.NLI_ENTAILMENT_THRESHOLD`).

4. **Per-claim → per-response**: average the `evidence_score` across all claims to get the response's final evidence score.

**Why NLI over cosine?** Cosine similarity measures lexical/semantic *overlap*. NLI measures *logical relationship* — does premise P entail hypothesis H? DeBERTa was trained on MNLI/SNLI and actually understands "not", "never", "the opposite of". Cosine doesn't.

### Signal 2 — Consensus (weight = 0.3)

**Input:** this response's embedding + all 5 embeddings.
**Output:** score in `[0, 1]` = average cosine similarity between this response's embedding and every other response's embedding.

**Why 0.3 not 0.5?** You deliberately de-weighted consensus vs. V1 because of the "models hallucinate the same thing" problem. You want evidence to dominate.

**Why still keep it at all?** When all 5 models agree AND the evidence supports it → very high confidence. It's a positive signal when combined with evidence, just not reliable alone.

**Implementation detail:** uses `scipy.spatial.distance.cosine` (returns distance, so `1 - cosine(a, b)` gives similarity). Excludes self when computing mean.

### Signal 3 — Clarity (weight = 0.2, weakest)

**Input:** the response text.
**Output:** number in `[0, 1]` using DistilBERT sentiment output as a proxy for "how confident/clear is this response."

Mapping:
- `POSITIVE` → use raw sentiment score
- `NEGATIVE` → use `1 - score`
- Error/neutral → 0.5

**Be honest about this in interviews.** A negative-sounding response isn't necessarily wrong — "The answer is NOT X" is a clear response. This is the weakest signal and you know it. Calling it "clarity" is aspirational labeling.

## Key architectural decisions (and why)

### Decision 1: Parallel querying with `asyncio.gather`

**What:** All 5 LLM calls fire simultaneously, not sequentially.

**Why:** Total latency = max(5 model latencies), not sum. This is ~5x speedup for I/O-bound calls. LLM calls are network-bound (waiting for server response), not CPU-bound, so async is the right primitive.

**Implementation:** `asyncio.gather(*tasks, return_exceptions=True)` in `llm_providers.py:199`. The `return_exceptions=True` is important — if one model fails, the others still complete.

### Decision 2: `asyncio.wait_for` per-call timeout (15s)

**Why:** Without a timeout, one slow model (or a hung connection) would block the whole pipeline. 15s is generous enough for a legitimate response, tight enough to cut off dead connections.

**Where:** Every provider function (`llm_providers.py:66, 88, 115, 141`).

### Decision 3: Thread pool for Wikipedia I/O

**What:** `concurrent.futures.ThreadPoolExecutor(max_workers=4)` in `evidence.py:19`. Claim processing runs in threads, not async.

**Why:** The `wikipedia` and `wikipediaapi` libraries are synchronous (they don't have async versions). Wrapping them in a thread pool lets the event loop do other work while Wikipedia calls block. Specifically `loop.run_in_executor(_executor, self._process_single_claim, ...)`.

**Tricky bit:** inside the threaded function, if it needs to call an async web search fallback, it uses `asyncio.run_coroutine_threadsafe(coro, main_loop)` to schedule the coroutine on the original event loop. This is a common interview trap — know the difference between `run_in_executor` (sync function → async) and `run_coroutine_threadsafe` (async function → run from thread).

### Decision 4: Cross-encoder over bi-encoder for NLI

**What:** Use `cross-encoder/nli-deberta-v3-small` (which takes `(premise, hypothesis)` as a pair and outputs joint scores) instead of a bi-encoder (which encodes them separately and compares embeddings).

**Why:** Cross-encoders are more accurate for pair-wise tasks because they can model the interaction between the two texts via self-attention across both. Bi-encoders are faster but lose that interaction.

**Tradeoff:** Cross-encoders are slower (O(n) predictions needed for n evidence snippets) but you only have a handful of snippets per claim, so the cost is acceptable.

**How batching works:** `cls._model.predict(pairs, apply_softmax=True)` batches all `(snippet, claim)` pairs for one claim in a single call. That's why `nli_verifier.py:49` builds the list of pairs first and calls predict once.

### Decision 5: FAISS IndexFlatIP with normalized vectors

**What:** `faiss.IndexFlatIP(dimension=384)` plus `self._normalize(vec)` before adding/querying.

**Why:** FAISS `IndexFlatIP` computes **inner product**. For L2-normalized vectors, inner product = cosine similarity. So normalizing first gives you cosine search via the inner-product index.

**Alternative considered:** FAISS has HNSW and IVF indexes for approximate search. You went with `IndexFlatIP` (exact brute-force) because the cache is small (hundreds of entries at most). For millions of entries you'd switch to IVF/HNSW.

**Why threshold 0.92 and not 0.85 or 0.95?** Experimentally tuned. Too low → false-positive cache hits (different questions get same answer). Too high → cache never hits for paraphrases. 0.92 was your sweet spot. Own the number; if asked, say "empirically tuned, could be better with more data."

### Decision 6: Server-Sent Events, not WebSockets

**What:** `StreamingResponse(event_stream(), media_type="text/event-stream")` in `main.py:236`.

**Why SSE:**
- Server → client only (frontend doesn't need to send data mid-pipeline)
- Runs over plain HTTP (no upgrade handshake, works through proxies)
- Built-in browser reconnection via `EventSource` (though you're using `fetch` stream API instead)
- Simpler than WebSockets for this use case

**Why not WebSockets:** Would be overkill — you don't need bidirectional communication, you don't need binary framing. SSE is the lightest-weight option that fits.

**Implementation trick:** the pipeline pushes progress messages to an `asyncio.Queue`, and a separate `event_stream()` generator reads from the queue and yields SSE-formatted frames (`f"data: {json.dumps(msg)}\n\n"`). When the pipeline finishes, it pushes a `"done"` message; the generator breaks the loop.

### Decision 7: In-memory state with a single lock

**What:** `SemanticCache` uses a `threading.Lock()` around FAISS index operations.

**Why:** FAISS isn't thread-safe for concurrent writes. Uvicorn with multiple workers would still only have one in-process cache per worker anyway (no cross-worker sharing). For the scale this runs at, in-memory is fine.

**Known limitation:** lose cache on restart. No LRU eviction (just TTL check at lookup time). These are acceptable for a demo/thesis project; in prod you'd use Redis + HNSW or a managed vector DB.

### Decision 8: Eager model loading on startup (`lifespan`)

**What:** In `main.py:34-50`, the FastAPI `lifespan` context loads all three ML models (embeddings, NLI, sentiment) at startup, not lazily on first request.

**Why:** First request wouldn't be penalized with ~500MB of model downloads. Also makes startup-time errors (missing model files) visible immediately instead of during a user request.

**Tradeoff:** slower cold starts. Acceptable for a long-running server.

### Decision 9: Config snapshotting per request

**Subtle detail:** In `evidence.py:127-128`:
```python
self._use_nli = config.USE_NLI
self._web_search_fallback = config.WEB_SEARCH_FALLBACK
```
These are snapshotted at the start of each `get_evidence_and_score` call into instance attributes.

**Why:** The `/api/config/override` endpoint lets you flip `USE_NLI` or `WEB_SEARCH_FALLBACK` at runtime. Without snapshotting, an override mid-pipeline would cause inconsistent behavior (some claims scored with NLI, others with cosine). Snapshotting guarantees one request → one consistent config.

**This is a detail interviewers love.** It shows you think about concurrency edge cases.

### Decision 10: Rate limiting on the API (SlowAPI, 10 req/min)

**Why:** LLM calls cost real money (even free-tier has quotas). Without rate limiting, a user or bot could drain your API keys. 10/min is a reasonable dev-demo limit.

**Implementation:** SlowAPI because it's in-process (no Redis needed) and integrates cleanly with FastAPI dependencies.

## Data flow diagrams for specific scenarios

### Scenario A: Cache hit (fast path, ~50ms)

```
Request → Cache.lookup() → FAISS search returns score=0.94, age=120s → HIT
       → stream {"step": "cache_hit"} + {"step": "done", result: cached}
       → return
```

### Scenario B: Cache miss, happy path (~15s)

```
Request → Cache.lookup() → MISS
       → LLMProviders.get_all_llm_responses()
           → asyncio.gather(5 model calls)  [~5-10s, dominated by slowest]
       → Evaluator.evaluate_responses()
           → embeddings for 5 responses     [~50ms]
           → asyncio.gather(5 evidence pipelines)
               → each: extract claims → parallel Wiki/web → NLI batch
               [~3-8s depending on # of claims and evidence]
           → score each response
           → pick winner
       → Cache.store() + DB.insert()
       → stream done
```

### Scenario C: Model timeout

```
Model X takes > 15s → asyncio.wait_for raises TimeoutError
                   → caught, returns None
                   → filtered out of valid_responses list
                   → pipeline continues with whatever models responded
```

### Scenario D: All models fail

```
valid_responses = [] → raise HTTPException(503, "No valid responses")
                    → frontend shows error Alert
```

## Request lifecycle visualization

For the `/api/aggregate/stream` endpoint, the SSE frames the client receives look like:

```
data: {"step": "cache", "detail": "Checking semantic cache..."}
data: {"step": "models", "detail": "Querying AI models in parallel..."}
data: {"step": "model_query", "detail": "Querying Google Gemini..."}
data: {"step": "model_query", "detail": "Querying Groq Llama 3.3..."}
...
data: {"step": "model_done", "detail": "Google Gemini responded"}
data: {"step": "model_fail", "detail": "Groq Qwen3 failed or timed out"}
data: {"step": "models_done", "detail": "4 models responded"}
data: {"step": "evaluate", "detail": "Extracting claims & checking evidence..."}
data: {"step": "consensus", "detail": "Computing consensus embeddings..."}
data: {"step": "evaluate", "detail": "Verifying evidence for 4 responses..."}
data: {"step": "scoring", "detail": "Scoring Google Gemini (1/4)..."}
...
data: {"step": "selecting", "detail": "Selecting best answer..."}
data: {"step": "done", "result": {...final payload...}}
```

The frontend parses each line (`lines.split('\n')`, look for `data: ` prefix, `JSON.parse` the rest), updates a progress list for each intermediate step, and renders the final result card on `"done"`.

## Scaling / "what if you had 10x users"

Common interview follow-up. Prepared answer:

1. **Move cache to Redis** — currently per-process in memory. Redis with a HNSW-capable module (e.g., Redis Stack) lets all workers share cache.
2. **Switch DB to Postgres** — SQLite won't survive concurrent writes at scale. The code already has `postgres://` → `postgresql://` normalization, so the migration is one env var + one `Session` creation change.
3. **Move heavy models (NLI, embeddings, sentiment) behind a separate model-serving process** — right now they live in-process, competing for CPU with FastAPI. TorchServe, BentoML, or just another FastAPI microservice.
4. **Replace `IndexFlatIP` with HNSW** — at 10k+ entries, brute-force becomes a bottleneck. HNSW gives near-exact search in logarithmic time.
5. **Upgrade rate limiting** — SlowAPI is in-process. Switch to Redis-backed rate limiting so multiple workers share quota.
6. **Observability** — right now you log to stdout. At scale you want Prometheus metrics (latency per model, timeout rate, cache hit rate) and distributed tracing (OpenTelemetry).
