# LLM Assemble — Weak Spots (Attack Surface)

A sharp interviewer will poke at weaknesses. The goal of this doc is to make sure you see every weak spot *before they do*, and to give you a clean response for each.

**Principle:** never defend a weakness. Always acknowledge it honestly, explain the tradeoff you made, and tell them what you'd do to fix it. Confidence comes from owning your code, not pretending it's perfect.

---

## 1. The "clarity" signal is a stretch

**The problem:** You use `DistilBERT sentiment` (trained on SST-2 movie reviews) as a proxy for response clarity. A confident-wrong answer scores POSITIVE and gets high clarity. A nuanced "this is disputed" answer with hedging words scores NEGATIVE and gets low clarity. The signal is measuring something close to *assertiveness*, not *clarity* or *correctness*.

**Why you kept it:** It's cheap, it's fast, it's already loaded, and at 20% weight it only nudges the final score. Removing it would require re-tuning the other weights.

**How to respond:** "Yeah — sentiment-as-clarity is aspirational labeling. Honest answer: it's the weakest signal in the pipeline. At 20% weight it doesn't dominate, but I wouldn't defend it on theoretical grounds. If I rebuilt this I'd replace it with a dedicated response-quality model — something fine-tuned on human-rated LLM outputs — or drop the signal entirely and just use evidence + consensus."

---

## 2. V2 is 50× slower than V1

**The problem:** V1 returned in ~0.3s. V2 takes 15-20s. Consumer-facing "ask AI" products are sub-second; 20 seconds is a product-breaking UX unless you stream progress (which you do).

**Why:** NLI on every claim-evidence pair is expensive. With 5 responses × ~3 claims each × ~5 evidence snippets each, that's potentially 75 cross-encoder forward passes, plus the 5 LLM calls, plus Wikipedia latency.

**How to respond:** "Right — V2 traded latency for correctness. SSE progress streaming makes the 20 seconds tolerable during a demo, but it's not a general-purpose solution. Three things would bring it down: (1) distill a smaller domain-tuned NLI model, (2) add a cheap pre-filter so only suspicious claims go through NLI, (3) cache NLI results per (claim, snippet) pair. Latency is the biggest known regression; I accepted it for the thesis because correctness was the point."

---

## 3. Consensus can still mislead

**The problem:** Even with NLI fixing the evidence layer, the consensus signal has the original V1 weakness — if 5 models are trained on overlapping data, they hallucinate the same wrong answer and agree strongly. Consensus is high, evidence might be low, final score is mid. Not a disaster, but the signal isn't what it looks like.

**How to respond:** "Fair — which is why I dropped consensus weight from V1's 0.5 to V2's 0.3 and let evidence dominate. Consensus is useful as a tiebreaker between responses that evidence scored similarly. It's not a truth signal on its own. If I wanted to go further, I'd only consider consensus among models with different base architectures (not all Llama variants), but that's hard when everything is Llama-lineage on free tiers."

---

## 4. Claim extraction is primitive

**The problem:** NLTK sentence tokenization + heuristics. Misses compound claims. Misses claims embedded in subordinate clauses. Misses claims phrased as rhetorical questions. Doesn't understand causality or conditionals.

**How to respond:** "The claim extractor is the cheapest-thing-that-works. It tokenizes into sentences and filters for declarative-looking ones. It misses cases like 'Einstein, who won the Nobel in 1921, was born in 1879' — that's two claims in one sentence, and my extractor treats it as one. If I iterated, I'd use OpenIE for subject-predicate-object extraction, or a fine-tuned LLM-based extractor. It's my top TODO."

---

## 5. No test suite

**The problem:** No `tests/` directory. Zero automated tests. On a production engineering interview this is a red flag.

**How to respond:** "This is a thesis/research project optimized for iteration speed, not productization — I didn't write a formal test suite. I did extensive manual testing with adversarial prompts, especially negation cases and timeout scenarios. For a production codebase I'd add: unit tests on the scoring formula with synthetic inputs (easy to parameterize), integration tests against mocked LLM providers, and most importantly an eval harness with a fixed factual-QA set that runs on every change and tracks accuracy regressions."

---

## 6. Auth is weak

**The problem:**
- Shared bearer token, hardcoded via env var. One secret for all clients.
- `token != config.AGGREGATOR_TOKEN` — not constant-time, timing-attack vulnerable.
- No token rotation mechanism.
- No user concept at all; rate limits are per-IP.

**How to respond:** "Weakest at the production-readiness axis, not correctness. Shared bearer token is fine for a single-user demo but doesn't scale — every legitimate user and every abuser has the same key. For production I'd switch to per-user API keys or short-lived JWT tokens, use `secrets.compare_digest` for constant-time comparison, and move rate limiting to per-user quotas backed by Redis. IP-based rate limiting is defeatable by proxies; per-user is what you actually want."

---

## 7. No input validation on prompts

**The problem:** `AskRequest.prompt: str` has no `max_length`. Someone could send megabytes of prompt. Your code would dutifully forward it to Gemini/Groq and burn your API quota.

**How to respond:** "Correct — there's no length cap at the Pydantic layer. `Field(max_length=2000)` or similar would reject large payloads at validation time. Easy fix, and yes, I should add it. Currently a safeguard exists only in that long prompts would get rate-limited away by SlowAPI, but that's after the damage."

---

## 8. Cache memory grows unbounded

**The problem:** The `SemanticCache` has TTL check on lookup, not on insert or in a background sweep. Entries older than TTL are never returned but still take memory in `self._results`, `self._timestamps`, `self._prompts`, and the FAISS index. Long-running server = growing memory.

**How to respond:** "True — there's no eviction; expired entries stay in memory. For a single-user demo it doesn't matter. For production: either (a) a periodic compaction task that rebuilds the FAISS index filtering expired entries, or (b) move to Redis with native TTL, which is also what I'd do for multi-worker sharing anyway."

---

## 9. Cache is process-local

**The problem:** Each uvicorn worker has its own in-memory FAISS cache. No sharing across workers. Restart = cold cache.

**How to respond:** "Single-instance dev assumption. For multi-worker deployment, swap to Redis Stack (supports vector indexes via RediSearch) or a managed vector DB like Pinecone. The cache interface is narrow — `lookup`/`store`/`clear` — so it's a ~100-line change to switch backends."

---

## 10. `HARM_CATEGORY_*: BLOCK_NONE` for Gemini

**The problem:** You disable Gemini's pre-generation safety filters entirely. In a production consumer product this is a liability — the model could generate harmful content that your app passes through.

**How to respond:** "A deliberate choice for research — Gemini's pre-filters block many legitimate factual queries, making research outputs inconsistent. I moved safety to my own output moderation, which for this demo doesn't exist but would in production. Post-generation moderation is more controllable than pre-generation blocking anyway. In a consumer product I'd add a moderation pass after each model response and before returning to the user."

---

## 11. SQLite in a server context

**The problem:** SQLite with `check_same_thread=False` works, but it's single-writer. Under load, writes will serialize and latency will spike. Also SQLite doesn't love network filesystems, which some PaaS providers use.

**How to respond:** "SQLite was the zero-config default. The code normalizes `postgres://` to `postgresql://` for platforms like Render, so switching to Postgres is an env-var change. For anything beyond dev, Postgres."

---

## 12. Storing candidates as JSON blobs in the DB

**The problem:** `evidence_snippets_json` and `all_candidates_json` are `TEXT` columns holding JSON strings. You can't query them — no "find all queries where Gemini won with evidence > 0.9."

**How to respond:** "Intentional tradeoff. The use case is read-display, not analytics — the frontend deserializes JSON and renders it. If I needed analytical queries, I'd normalize: a `Candidate` table with foreign key to `QueryHistory`, fields for provider/text/scores, and so on. Simple to migrate; the Pydantic schemas are already shaped right."

---

## 13. Race on `config.USE_NLI` / `SKIP_GEMINI`

**The problem:** The `/api/config/override` endpoint mutates module-level globals in `config`. If request A starts with `USE_NLI=True`, and mid-pipeline someone calls override to `False`, request A could partially run with both settings.

**Why it's mostly safe:** You snapshot `config.USE_NLI` into `self._use_nli` at the start of each `get_evidence_and_score` call (`evidence.py:127`). But the pattern isn't applied everywhere — the LLM dispatcher reads `config.SKIP_GEMINI` fresh each time.

**How to respond:** "There's a subtle consistency bug — `config.SKIP_GEMINI` is read fresh per request, so changing it during a pipeline would cause partial inconsistency. For the NLI and web-search flags I snapshot them per-request into instance attributes to avoid this. Better design would be a request-scoped `Config` object passed down the pipeline so mutations never race. That's the production-ready pattern."

---

## 14. No OpenTelemetry / no metrics

**The problem:** You log with `logging` but there's no structured metrics. No way to see "p95 latency for Wikipedia calls last hour" or "cache hit rate this week."

**How to respond:** "For a thesis project stdout logs were sufficient. For production I'd add: Prometheus metrics on per-provider latency, timeout rate, cache hit rate, NLI scoring time; OpenTelemetry traces to see where time goes in a single request; structured logging (JSON) so log aggregation works."

---

## 15. Frontend rebuilds full progress list on every SSE frame

**The problem:** In `App.jsx`, `setProgressSteps(prev => [...prev, msg])` copies the full array on every event. For a request with 30+ progress events, this is `O(n²)` total work. At this scale it's negligible.

**How to respond (if pushed on perf):** "Yeah, that's the naive append-and-copy pattern. At 30 events over 20 seconds, it's invisible. If progress frames were high-frequency, I'd use a ref-stored mutable array with a re-render throttle, or a single update at end-of-stream."

---

## 16. Demo-time flaky modes

Practical failure modes that hit you in live demos — be prepared.

1. **Groq free-tier rate limit (429).** If you've been prepping heavily, demo requests will 429. Mitigation: cold-start the demo, or have a pre-cached query ready.
2. **Gemini occasional "blocked response."** Even with `BLOCK_NONE`, some queries still get filtered. Mitigation: curated demo prompts that you've pre-tested.
3. **Wikipedia disambiguation surprises.** "Mercury" returns the planet, not what you wanted. Mitigation: demo with unambiguous topics.
4. **First-run model download.** On a cold machine, first request downloads ~500MB of ML models. Mitigation: warm the server before the demo.
5. **Serper API key unset.** Web search silently disables if no key — your fallback chain collapses. Mitigation: verify env vars pre-demo.

---

## 17. The architectural drift between README claims and code

**The problem:** Your README v2 is well-written and sells the project. A rigorous interviewer might cross-check claims against code.

- README says "5 models instead of 4" — code confirms it.
- README says "confidence signal — the system now flags when it's uncertain" — this is partially implemented: the sub-scores are returned and the frontend has a `ConfidenceBadge` component, but I haven't verified what thresholds it uses to display "uncertain." If asked, check `frontend/src/components/ConfidenceBadge.jsx` before the interview — make sure you can explain exactly how confidence is derived.

---

## Pre-interview audit checklist

The day before any interview where you'll demo this project:

- [ ] `.env` is NOT committed (check `.gitignore`, run `git status`)
- [ ] `.env.example` has no real keys
- [ ] Live Demo URL works, returns expected results for 2-3 queries
- [ ] Open and skim `ConfidenceBadge.jsx` — know exactly how confidence is displayed
- [ ] Warm up the server (first query is slow due to model loading)
- [ ] Run one query 5 minutes before the demo to confirm rate limits are clear
- [ ] Have 3 "safe" demo queries ready (unambiguous, factual, won't hit Gemini filters):
  - "Who wrote the Harry Potter book series?"
  - "What is the capital of Australia?"
  - "When was the first iPhone released?"
- [ ] Have 1 "hard" query ready to show NLI advantage: something with a common misconception
- [ ] Open `overview.md` and `architecture.md` in a browser tab — so if you blank on something, you can glance

---

## The meta-lesson from this weak-spots list

Every weak spot here has the same shape: **"I made a deliberate tradeoff for scope, and I know what I'd change for production."** That is the thing interviewers are actually looking for — evidence that you understand the decisions you made, not evidence that your code is perfect. Perfect code at a student/thesis level is either a lie or the project is too small to be interesting. Imperfect code with articulate reasoning behind the imperfections is what earns offers.
