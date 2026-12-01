# LLM Assemble — Code Walkthrough

File-by-file breakdown of what each module does, the key lines/logic inside it, and what to say if an interviewer opens *that* file and asks "explain this."

## Project structure recap

```
LLM-Assemble/
├── app/
│   ├── main.py                  # FastAPI app, endpoints, SSE streaming
│   ├── database.py              # SQLModel engine (SQLite/Postgres)
│   ├── models.py                # QueryHistory table schema
│   ├── schemas.py               # Pydantic request/response models
│   ├── analysis/
│   │   ├── evaluator.py         # Orchestrates scoring pipeline
│   │   ├── evidence.py          # Wikipedia + web search + NLI scoring
│   │   ├── nli_verifier.py      # DeBERTa cross-encoder wrapper
│   │   ├── sentiment.py         # DistilBERT sentiment wrapper
│   │   ├── claim_extractor.py   # NLTK-based sentence filtering
│   │   └── web_search.py        # Serper.dev async HTTP client
│   ├── providers/
│   │   └── llm_providers.py     # 5 LLM adapters + parallel dispatch
│   └── utils/
│       ├── embeddings.py        # sentence-transformers wrapper
│       └── cache.py             # FAISS-based semantic cache
├── config.py                    # All tunables in one place
├── requirements.txt
└── frontend/ (React 19 + Chakra UI)
```

---

## `config.py` — The knobs

Everything tunable lives here so you don't have to hunt through code to change behavior.

**Key values:**
- `SIMILARITY_THRESHOLD = 0.60` — minimum cosine similarity for a claim-evidence pair to count (only used in the cosine fallback path).
- `NLI_ENTAILMENT_THRESHOLD = 0.5` — minimum entailment probability to count as supporting.
- `CACHE_SIMILARITY_THRESHOLD = 0.92` — two prompts are "same" if their embeddings cosine-similarity ≥ this.
- `CACHE_TTL_SECONDS = 3600` — cache entries expire after 1 hour.
- `WEIGHT_EVIDENCE = 0.5`, `WEIGHT_CONSENSUS = 0.3`, `WEIGHT_CLARITY = 0.2` — final-score weights.
- `WIKIPEDIA_SUGGESTIONS = 3`, `WIKIPEDIA_SENTENCES = 5` — fetch top 3 pages, first 5 sentences each.
- `WEB_SEARCH_FALLBACK = True` — use Serper.dev if Wikipedia fails.
- `USE_NLI = True` — swap to cosine-based scoring if `False` (useful for A/B tests; V1 behavior).

**Interview point:** this kind of centralized config is good engineering. If asked why, say: "Separation of behavior from code — I can flip NLI off and regression-test against V1's cosine scoring without touching the pipeline code."

---

## `app/main.py` — FastAPI app and endpoints

### Lifespan (`main.py:34-51`)
Uses FastAPI's modern `asynccontextmanager` pattern (not the deprecated `@app.on_event("startup")`).

On startup:
1. Creates SQLite tables (`create_db_and_tables`).
2. Eagerly loads three ML models (embeddings, sentiment, NLI) — so first request isn't penalized.
3. Instantiates singletons: `LLMProviders`, `Evaluator`, `SemanticCache` — stored on `app.state`.

**Why `app.state`?** FastAPI convention for per-app singletons. Avoids module-level globals, plays nicely with dependency injection if you later need it.

### Auth (`main.py:71-91`)
`verify_api_key` dependency checks the `Authorization: Bearer <token>` header. Compares against `AGGREGATOR_TOKEN` from env.

**Weak point:** string comparison is not constant-time, so technically vulnerable to timing attacks. In practice, for a dev/demo service this doesn't matter. If an interviewer catches it, say: "Fair point. `secrets.compare_digest()` would be the right primitive — it's a one-line fix."

### `/api/aggregate` (`main.py:97-153`)
Non-streaming endpoint. Same pipeline as streaming but returns full JSON at the end. Kept around for non-browser clients or testing.

**Flow:** validate prompt → cache lookup → if miss, query LLMs → evaluate → persist → return.

### `/api/aggregate/stream` (`main.py:155-236`)
The interesting one. Streams progress over SSE.

**Pattern:** producer/consumer via `asyncio.Queue`:
- `run_pipeline()` pushes `{"step": ..., "detail": ...}` messages as it progresses.
- `event_stream()` generator reads from the queue and yields SSE-formatted strings.
- Terminates when it sees `"done"` or `"error"`.

**Cleanup** (`main.py:232-234`):
```python
finally:
    if not task.done():
        task.cancel()
```
Cancels the pipeline task if the client disconnects mid-stream. Prevents orphaned tasks consuming resources.

### History endpoints (`main.py:238-261`)
- `GET /api/history?offset=&limit=` — paginated history.
- `DELETE /api/history/{id}` — delete an entry.

Standard CRUD. Uses SQLModel's `select().order_by().offset().limit()` pattern.

### Config override (`main.py:268-281`)
Lets you flip `USE_NLI`, `WEB_SEARCH_FALLBACK`, `SKIP_GEMINI` at runtime via API. Useful for A/B testing and demos.

**Thread-safety catch:** this mutates module-level globals in `config`. The `evidence.py` snapshots them per-request to stay consistent (see architecture.md, Decision 9).

---

## `app/providers/llm_providers.py` — The LLM fan-out

### `SYSTEM_PROMPT` (`llm_providers.py:19-25`)
Shared system prompt instructing every model to answer concisely in plain text. Also tells the model to identify itself and mention LLM Assemble if asked about identity — a branding touch.

### `_strip_think_tags` (`llm_providers.py:27-28`)
```python
return re.sub(r'<think>[\s\S]*?</think>\s*', '', text).strip()
```
Reasoning models (like Qwen3) wrap their chain-of-thought in `<think>...</think>` tags. You strip these so the evaluator scores the actual answer, not the model's scratchpad.

**Interview point:** this is the kind of thing nobody on the surface sees, but it's the difference between a polished system and a broken one. Mention it.

### Provider methods
Each `query_*` method:
1. Short-circuits if no API key.
2. Wraps the async call in `asyncio.wait_for(..., timeout=15)`.
3. On success, returns `LLMResponse(provider_name, text, model_name)`.
4. On timeout or exception, logs and returns `None`.

**Uniform interface** — all five return `Optional[LLMResponse]`. Makes downstream code trivial.

### Gemini-specific safety settings (`llm_providers.py:107-112`)
```python
safety_settings = [
    {"category": "HARM_CATEGORY_HARASSMENT", "threshold": "BLOCK_NONE"},
    ...
]
```
Gemini by default blocks a lot of legitimate prompts. You set all thresholds to `BLOCK_NONE` so it actually responds. This is standard practice for research/demo systems.

**Interview catch:** if asked "is that safe?" the honest answer is: "For a demo it's fine. For production I'd rely on output-side moderation (a filter pass after generation) instead of Google's pre-generation blocking, which is both overzealous and inconsistent."

### `get_all_llm_responses` (`llm_providers.py:170-204`)
Builds the task list dynamically (only includes providers that have keys), wraps each in a progress-callback wrapper, dispatches with `asyncio.gather(*tasks, return_exceptions=True)`, filters down to `LLMResponse` instances.

**`return_exceptions=True` is load-bearing:** without it, one model raising would cancel the whole gather. With it, failures become sentinel values in the results list.

---

## `app/analysis/evaluator.py` — Orchestrates scoring

### `evaluate_responses` (`evaluator.py:38-118`)
The heart of the scoring pipeline.

1. **Embed all responses at once** (`evaluator.py:46`): `self.embeddings_service.get_sentence_embeddings(response_texts)`. Batching is important — one forward pass through MiniLM for all 5 strings is much cheaper than 5 separate calls.

2. **Handle empty embeddings** (`evaluator.py:47-50`): fallback to `np.zeros(384)` if a response embedded to nothing. Defensive.

3. **Parallel evidence gathering** (`evaluator.py:56-60`):
   ```python
   evidence_tasks = [
       self.evidence_retriever.get_evidence_and_score(resp.text)
       for resp in llm_responses
   ]
   evidence_results = await asyncio.gather(*evidence_tasks)
   ```
   All 5 evidence pipelines run in parallel — this is the main V2 latency win over a naive sequential implementation.

4. **Score each response** (`evaluator.py:62-96`):
   - Sentiment → clarity score (`evaluator.py:70-75`).
   - `_calculate_consensus_score` — averages cosine similarity with the other 4 embeddings, excluding self via `not np.array_equal(emb, target_embedding)` (a cheap-but-imperfect equality check — if two models happened to produce identical text they'd get the same embedding and one would be excluded as "self"; minor edge case).
   - Final weighted sum.

5. **Pick winner** (`evaluator.py:104`): `sorted(scored_candidates, key=lambda x: x['final_score'], reverse=True)[0]`.
   - Note: you could use `max(..., key=...)` — it's O(n) vs sort's O(n log n). For n=5 this doesn't matter. An interviewer might mention it; acknowledge and move on.

6. **Explanation string** (`evaluator.py:106-112`): the `explainability` field in the response shows the user the sub-scores — "Selected Groq Llama 3.3 (score: 0.84). Evidence: 0.90, Consensus: 0.78, Clarity: 0.72". This is the transparency value-prop of the project.

---

## `app/analysis/evidence.py` — Evidence retrieval + scoring

The most complex file. Three intertwined concerns: (1) get evidence, (2) handle fallbacks, (3) score against NLI or cosine.

### `_search_wikipedia` (`evidence.py:46-68`)
- Calls `wikipedia.search(query, results=3)` for title suggestions.
- For each title, fetches page via `wikipediaapi`, takes first `WIKIPEDIA_SENTENCES` sentences of summary.
- Handles two exception types explicitly:
  - `PageError` — no page found (just return []).
  - `DisambiguationError` — ambiguous query ("Mercury" = planet / element / god); pick first option.
- Broad `except Exception` as safety net to avoid crashing the pipeline on weird Wikipedia API errors.

### `_process_single_claim` (`evidence.py:97-120`)
Per-claim evidence pipeline. Runs in a thread pool (see below).

1. Try Wikipedia.
2. If empty AND web search enabled AND has API key → fall back to Serper.dev.
   - Uses `asyncio.run_coroutine_threadsafe` because we're in a worker thread but `web_search.search()` is async and lives on the main event loop.
3. If still no evidence → return `([], [])`.
4. Otherwise score with NLI or cosine (based on the per-request snapshot in `self._use_nli`).

### `get_evidence_and_score` (`evidence.py:122-163`)
The async entry point called by the evaluator.

1. **Snapshot config** (lines 127-128): `self._use_nli = config.USE_NLI` etc. Explained in architecture.md Decision 9.
2. **Claim extraction**: falls back to using the first 200 chars as a claim if the extractor returns nothing.
3. **Parallel claim processing**:
   ```python
   tasks = [
       loop.run_in_executor(_executor, self._process_single_claim, claim, loop)
       for claim in claims
   ]
   results = await asyncio.gather(*tasks, return_exceptions=True)
   ```
   Thread pool is the shared module-level `_executor = ThreadPoolExecutor(max_workers=4)`.
4. **Deduplicate snippets**: a given Wikipedia page might come up for multiple claims; show each unique snippet only once.
5. **Aggregate to final score**: `float(np.mean(all_scores))`.

---

## `app/analysis/nli_verifier.py` — DeBERTa cross-encoder

### Singleton pattern (`nli_verifier.py:14-21`)
```python
_model = None

@classmethod
def _load_model(cls):
    if cls._model is None:
        cls._model = CrossEncoder(config.NLI_MODEL_NAME)
```
Lazy singleton — one model instance shared by all calls. Loading DeBERTa takes seconds; you don't want to do it repeatedly.

### `verify_claim_against_evidence` (`nli_verifier.py:34-90`)

**The batching optimization** (line 48-49):
```python
pairs = [(snippet, claim) for snippet in evidence_snippets]
all_scores = cls._model.predict(pairs, apply_softmax=True)
```
Build all snippet-claim pairs first, predict in one batch. If you looped and called `classify_pair` N times, you'd pay the Python + PyTorch overhead N times. This matters.

**The label order gotcha** (line 27, 53-56):
```python
# DeBERTa NLI output order: [contradiction, entailment, neutral]
```
Different NLI models use different label orders. `cross-encoder/nli-deberta-v3-small` specifically uses `[contradiction, entailment, neutral]`. Getting this wrong silently scores everything backwards. You have the comment; an interviewer will appreciate that you noted it.

**The aggregation formula** (lines 76-88):
- Entailment ratio weighted 0.6 (how many snippets entail).
- Average entailment confidence weighted 0.4 (how strongly they entail).
- Contradiction penalty = `contradiction_count / total * 0.5` — subtracted.
- If no entailment, partial credit via `neutral_ratio * 0.2`.
- Clamped to `[0, 1]`.

**Interview point**: explain that you *designed* this formula, it didn't come out of a paper. Your logic was: ratio alone doesn't capture confidence (3/3 weak entailments ≠ 3/3 strong); confidence alone doesn't capture breadth (1 strong entailment in 5 snippets is weaker than 3 strong in 5). So you combined both.

---

## `app/analysis/web_search.py` — Serper.dev client

Thin async HTTP client for Google Serper.

### `search` method (`web_search.py:21-67`)
- `httpx.AsyncClient(timeout=10.0)` — async HTTP with a hard timeout.
- Truncates query to 200 chars (Serper has query length limits; claims could be long sentences).
- Extracts snippets in priority order:
  1. `knowledgeGraph.description` (Google's Knowledge Graph, high-quality)
  2. `answerBox.answer` / `answerBox.snippet` (featured snippets)
  3. Top 5 `organic[].snippet` (regular results)
- Degrades gracefully on timeout or HTTP error (returns `[]`).

**Why this ordering?** Knowledge Graph answers are curated from Wikipedia/Wikidata, Answer Box is Google's "best answer," organic results are lowest-quality snippets. Putting them in this order front-loads the most authoritative evidence.

---

## `app/analysis/claim_extractor.py` — NLTK sentence filtering

Dead simple. Three rules:
1. `nltk.sent_tokenize` to split.
2. Keep sentences that are >4 words, end with `.`, and don't start with interrogative words.
3. Fallback: if no sentence passes, accept any >3-word sentence.

**Weak point (be honest):** this misses complex claims. "Einstein, who won the Nobel Prize in 1921 for the photoelectric effect, was born in 1879" contains two claims; this extractor treats it as one. Real claim extraction uses OpenIE, fine-tuned LLMs, or specialized tools like Claimify.

**Interview pivot:** "I used a simple heuristic because it's fast and covers the common case. If I did this project again, I'd replace it with an LLM-based claim extractor or OpenIE. It's the next thing I'd improve."

---

## `app/analysis/sentiment.py` — DistilBERT wrapper

Singleton pattern like NLI. Wraps `pipeline("sentiment-analysis", model="distilbert-base-uncased-finetuned-sst-2-english")`.

### `analyze_sentiment` (`sentiment.py:22-39`)
- Truncates to 512 chars (DistilBERT's tokenizer max, roughly).
- Returns `{"label": "POSITIVE"|"NEGATIVE"|"NEUTRAL"|"ERROR", "score": 0.0-1.0}`.

**Honest critique** (already covered): using a movie-review sentiment model as a "clarity" proxy is a stretch. Weakest signal.

---

## `app/utils/embeddings.py` — sentence-transformers wrapper

Singleton over `SentenceTransformer('all-MiniLM-L6-v2')`. Two methods:
- `get_embedding(text)` — single embedding.
- `get_sentence_embeddings(texts)` — batch embeddings.

### `OMP_NUM_THREADS = "1"` (`embeddings.py:17`)
Set to avoid PyTorch threading contention with async workers. Without this, PyTorch's internal OpenMP parallelism fights with uvicorn's event loop on CPU-bound work. Classic gotcha.

**Interview gold:** this shows you profiled, hit a contention issue, and fixed it. Mention it if performance comes up.

---

## `app/utils/cache.py` — FAISS semantic cache

### Data layout (`cache.py:24-30`)
- `self.index = faiss.IndexFlatIP(384)` — the vector index.
- `self._results: List[Dict]` — parallel list of cached evaluation results.
- `self._timestamps: List[float]` — when each entry was added.
- `self._prompts: List[str]` — original prompts (for logging).

**Index ↔ metadata coupling**: FAISS returns integer indices; you use those as list offsets. Fragile, but works for append-only insertion.

### `lookup` (`cache.py:39-72`)
1. Guard: empty index → no lookup.
2. Embed prompt → normalize → search top-1.
3. Check similarity ≥ threshold (0.92).
4. Check age ≤ TTL (3600s).
5. Sanity check index/metadata in sync.
6. Return cached result.

### `store` (`cache.py:74-87`)
Appends to index and parallel lists under the lock.

### `_lock` — threading.Lock
FAISS index ops aren't thread-safe. Lock guards both read (search) and write (add).

**Interview question you should expect:** "What about async-safety?" Answer: `threading.Lock` works fine here because FastAPI runs handlers in the event loop; concurrent requests share the loop and contest the lock only briefly (during FAISS ops, which are CPU-bound and release the GIL in the C extension).

### What's NOT implemented (weak spot)
- No eviction policy. Expired entries stay in the list forever (just not *returned*). A long-running server leaks memory.
- No persistence. Cache dies on restart.
- Linear metadata list. `self._results.append(...)` is O(1) but search is O(n) — FAISS's IndexFlatIP is also O(n) (brute force). For small n this is fine; for 100k entries you'd swap to HNSW and a real KV store for metadata.

---

## `app/models.py` — QueryHistory table

```python
class QueryHistory(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    timestamp: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    prompt: str
    winning_provider: str
    winning_text: str
    final_score: float
    evidence_score: float
    consensus_score: float
    sentiment_score: float
    evidence_snippets_json: str   # JSON-encoded list of strings
    all_candidates_json: str       # JSON-encoded list of candidate dicts
```

**Design choice:** stashing snippets and all candidates as JSON strings instead of separate tables. For this use case (history browsing, no analytical queries across candidates), it's fine. If you needed to "find all queries where Gemini won and had >0.9 evidence score," you'd want a separate `Candidate` table with proper relations.

---

## `app/database.py` — Engine setup

Small but clever bit:
```python
if DATABASE_URL.startswith("postgres://"):
    DATABASE_URL = DATABASE_URL.replace("postgres://", "postgresql://", 1)
```
Render.com (the deploy platform) provides Postgres URLs as `postgres://...` but SQLAlchemy 2.0+ requires `postgresql://...`. This one-line normalization makes deployment painless.

---

## `app/schemas.py` — Pydantic request/response models

Standard. Worth noting:
- `AskRequest.prompt: str` — no max length enforced at the schema level. You do check `if not ask.prompt.strip()` in the endpoint, but a 10MB prompt would still hit your LLM APIs. Consider a `max_length` validator.
- `ConfigOverrideRequest` uses `Optional[bool] = None` for each field — means "omitted" is distinguishable from "False". Let callers update only the fields they care about.

---

## Frontend — `frontend/src/App.jsx` (and components)

### Streaming consumption (`App.jsx:90-117`)
```javascript
const reader = response.body.getReader()
const decoder = new TextDecoder()
let buffer = ''

while (true) {
    const { done, value } = await reader.read()
    if (done) break
    buffer += decoder.decode(value, { stream: true })
    const lines = buffer.split('\n')
    buffer = lines.pop()   // save incomplete trailing line

    for (const line of lines) {
        if (line.startsWith('data: ')) {
            const msg = JSON.parse(line.slice(6))
            // handle msg.step: 'done' / 'error' / progress
        }
    }
}
```

**Why `buffer = lines.pop()`?** SSE frames are newline-delimited. A chunk might arrive mid-line; you save the incomplete tail and prepend it to the next chunk's content. Classic stream-parsing pattern.

**Interview catch:** you could have used `EventSource` API (built-in SSE client). You used `fetch` + manual parsing instead. Why? Because `EventSource` doesn't support custom headers (including your `Authorization` header). `fetch` does. This is a well-known limitation of `EventSource` — know it.

### State management
`useState` hooks for prompt, loading, result, error, progressSteps, history. No Redux/Zustand — small app, doesn't need it. Good call.

### `useDisclosure` + `useColorMode` (Chakra UI)
Built-in hooks for drawer open/close state and light/dark toggle. Standard Chakra.

### Components (high level)
- `SearchBar` — prompt input + submit button.
- `ProgressSteps` — renders the progress feed from SSE frames.
- `ResultCard` — shows the winner, their evidence snippets, and collapsible sub-scores. Also shows the "all candidates" list with their scores so users can compare.
- `HistoryDrawer` — a Chakra Drawer listing past queries from the `/api/history` endpoint.
- `ScoreRing`, `ConfidenceBadge`, `Logo` — presentational.

---

## Test commentary (what's missing)

You don't have a tests folder. This is honest — thesis projects often skip it. If asked in an interview:

**Bad answer:** "I didn't have time."
**Good answer:** "I didn't write a formal test suite — this is a research/thesis project optimized for iteration speed. I did manual testing with adversarial prompts (contradiction tests, paraphrase cache tests, timeout scenarios). If I productionized it, I'd add: (1) unit tests on the scoring formulas with synthetic inputs, (2) integration tests against mocked LLM responses, (3) an eval harness that runs a fixed set of factual questions and tracks accuracy over time as I tune the formula."

---

## Files you shouldn't dwell on in an interview

- `_removed/` — dead code you can ignore. If asked, "old V1 code I kept in the repo for reference; not imported anywhere."
- `architecture.png` — the visual architecture diagram.
- `history.db` — the SQLite DB. Not secret, but don't open it on-screen during a demo.
- `.env` — NEVER share. `.env.example` is the template you show.
