# LLM Assemble (Node/TypeScript) — Weak Spots (Attack Surface)

Every weakness in the project. See them before interviewers do.

**Same principle as always:** acknowledge honestly, name the tradeoff, describe the fix.

---

## 1. Error classes use `implements` rather than `extends Error`

**The detail (`errors/app.error.ts`):**
```typescript
export interface AppError extends Error { statusCode: number; }
export class UnauthorizedError implements AppError {
    statusCode = 401;
    name = 'Unauthorized';
    message: string;
    constructor(message: string) { this.message = message; }
}
```

`AppError extends Error` at the interface level, and the classes `implement AppError`. TypeScript's `implements` enforces the shape at compile time but doesn't set up the runtime prototype chain. This means `instanceof Error` returns `false` and the `stack` property isn't captured. The centralized error handler uses `'statusCode' in err` (which works correctly) and logs `(err as Error).stack` (which would be `undefined`).

**How to respond:** "The error handler checks for the `statusCode` property, not `instanceof Error`, so everything works correctly for returning the right HTTP status and message. The tradeoff is missing stack traces in logs — if I needed those for production debugging, I'd change to `extends Error implements AppError` with `super(message)`. For this project's scale, the current approach is fine."

---

## 2. Sentiment-as-clarity is the weakest signal

**The problem:** DistilBERT was trained on movie review sentiment (SST-2 dataset). Using it as a proxy for "response clarity" is a stretch:
- "The capital of France is Berlin." → POSITIVE (high confidence) → HIGH clarity → wrong answer rewarded
- "I believe Paris is the capital, but I'm not 100% certain." → potentially NEGATIVE → LOW clarity → correct answer penalized

**How to respond:** "It's the weakest of the three signals, at 20% weight so it doesn't dominate. But it can push a wrong answer above a correct one at the margin. If I rebuilt this, I'd replace it with a response-specificity heuristic (word count, technical term density) or drop it entirely."

---

## 3. No tests — zero coverage

**The problem:** No unit tests, no integration tests, no end-to-end tests.

**How to respond:** "No tests. If I added them, I'd start with:
1. Claim extraction — edge cases with abbreviations, compound sentences, empty text
2. NLI scoring — known entailment/contradiction pairs
3. Cache — insert, lookup, TTL expiry, clear
4. Auth middleware — missing header, wrong format, wrong token
5. Full aggregate flow with mocked LLM responses
Probably 100-150 lines of Vitest. The architecture is actually very testable — each service is a pure function that takes inputs and returns outputs."

---

## 4. Semantic cache is in-memory — lost on restart

**The problem:** `const entries: CacheEntry[] = []` — a plain array in the Node.js process. Process restart = empty cache. Can't share across instances. Linear scan = O(n) per lookup.

**How to respond:** "Works fine for a single-user personal tool. For production: Redis with RediSearch VSS for vector similarity search. Survives restarts, shareable across instances, sub-millisecond lookups with approximate nearest neighbor."

---

## 5. Claims extraction is heuristic, not linguistic

**The problem:** `tokenizeSentences` splits on `.!?` with abbreviation handling. `extractClaims` filters by word count and question-word starters. No dependency parsing, no NLP — just rules.

**Failure mode:** "While X is false, Y is actually true." → treated as one claim → NLI might entail or contradict the whole sentence ambiguously.

**How to respond:** "Heuristic tokenizer. Works for simple declarative sentences, breaks on compound claims. A real system would use a dependency parser or a dedicated claim-detection model (e.g., ClaimBuster). For this project's scope, the heuristic catches 80%+ of factual sentences."

---

## 6. Evidence retrieval is sequential per claim

**The problem:** Inside `getEvidenceAndScore`, claims are processed via `Promise.allSettled(claims.map(processSingleClaim))` — so claims are parallel. But WITHIN each claim, Wikipedia → NLI is sequential. And the NLI loop over evidence snippets is sequential.

**How to respond:** "The claim-level parallelism exists (Promise.allSettled). The snippet-level NLI is sequential — each `classifyPair` awaits before the next. Parallelizing NLI across snippets for one claim would help, but ONNX inference on a single model instance might not be thread-safe. Worker threads with a model pool would be the clean solution."

---

## 7. ~~`configOverrideSchema` defined but not used~~ — RESOLVED

**This was flagged as a bug but is actually already wired up.** `config.router.ts` does use `requestValidator(configOverrideSchema)` — the schema IS validated on the config override endpoint. No fix needed.

---

## 8. Embeddings computed sequentially, not batched

**The problem:** `getSentenceEmbeddings(texts)` loops through texts one at a time:
```typescript
for (const text of texts) {
    const emb = await getEmbedding(text);
    embeddings.push(emb);
}
```

Transformers.js supports batched inference (pass all texts at once).

**How to respond:** "Performance issue, not correctness. For 5 response texts it's ~100ms overhead. For 15-20 evidence snippets it'd be more. The fix is to pass the array to the pipeline directly — Transformers.js handles batching internally."

---

## 9. Scoring weights are hardcoded and untuned

**The problem:** `evidence × 0.5 + consensus × 0.3 + clarity × 0.2` — chosen by intuition, not empirical optimization.

**How to respond:** "Intuition-based. The right approach is to collect a ground-truth dataset (queries with known correct answers), run the pipeline, and optimize weights to maximize accuracy. I haven't done this — there's no evaluation benchmark for the system."

---

## 10. Free-tier model quality limits the ceiling

**The problem:** All models run on free tiers (Google AI Studio, Groq). Free-tier models are smaller, less capable, and more likely to hallucinate than paid models.

**How to respond:** "The architecture is model-agnostic — plugging in GPT-4o or Claude 3.5 Opus is a config change. But the quality I can demonstrate is bounded by free-tier output. For a thesis demo, free tiers are appropriate. For production, you'd pay for better models."

---

## 11. `stripThinkTags` is a fragile regex

**The problem:**
```typescript
function stripThinkTags(text: string): string {
    return text.replace(/<think>[\s\S]*?<\/think>\s*/g, '').trim();
}
```

Lazy `*?` quantifier. If Qwen3 emits malformed tags (`<think>` without closing, nested `<think>` tags), the regex either matches too little or captures unintended content.

**How to respond:** "Works for Qwen3's current output format, which is consistent. A robust solution would use a proper XML/tag parser. Since it's only one model that emits these tags, the regex is a pragmatic hack."

---

## 12. No retry logic for LLM queries

**The problem:** If a model times out or errors, `queryWithProgress` returns `null`. There's no retry — one failure = that model's response is gone.

**How to respond:** "No retries. A single retry with exponential backoff (e.g., 1s then 2s) would recover from transient network glitches without significantly increasing total latency — the retry would happen in parallel with other models that are still completing."

---

## 13. 15-20 second response time

**The problem:** The full pipeline takes 15-20 seconds because of 5 parallel model calls + sequential evidence retrieval + NLI scoring.

**How to respond:** "Expected tradeoff — the system does a lot of work (evidence verification, NLI, consensus). The SSE streaming mitigates the UX impact by showing progress in real-time. To reduce latency: (1) parallelize evidence retrieval across claims, (2) batch NLI inference, (3) use a persistent WebSocket connection instead of per-request HTTP. Could get to 5-8 seconds."

---

## 14. Bearer token exposed in frontend bundle

**The problem:** `VITE_API_TOKEN` is embedded in the built JavaScript bundle. Anyone inspecting the browser's network tab or source can extract it.

**How to respond:** "Not a security model — it's a shared secret to prevent casual unauthorized access. For a personal tool, sufficient. For a public deployment, the frontend would need a proper auth flow: login → server-issued JWT → token refresh. The API key would never be in the frontend."

---

## 15. No API versioning in URL

**The problem:** Routes are structured as `/api/v1/...` internally (via the router nesting), but the actual URL is `/api/aggregate` — no `/v1/` in the path. The frontend calls `/api/aggregate/stream`, not `/api/v1/aggregate/stream`.

**How to respond:** "The router structure supports versioning (`routes/v1/index.router.ts`), but the mount point flattens it. `v1Router.use('/aggregate', aggregateRouter)` is mounted at `apiRouter.use('/', v1Router)` — so `v1/` is invisible in the URL. To actually version the API, the mount point should be `apiRouter.use('/v1', v1Router)`."

---

## 16. Wikipedia search can add noise

**The problem:** For non-factual queries (math, code, abstract reasoning), Wikipedia returns tangentially related articles. These evidence snippets don't help and can produce misleading NLI scores.

**How to respond:** "Known limitation noted in the README. The system was designed for factual questions. For math or logic, evidence-based scoring hurts more than helps. A query classifier that detects 'factual' vs 'reasoning' vs 'creative' questions and adjusts weights accordingly would help."

---

## 17. Consensus can reinforce shared hallucinations

**The problem:** If all 5 models confidently state the same wrong answer (a shared hallucination), consensus score is high (they all agree) and might overwhelm a weak evidence contradiction. The scoring formula `consensus × 0.3` means inter-model agreement contributes significantly.

**How to respond:** "This is the fundamental limitation of consensus-based systems. Diversity of models helps — different architectures (Gemini vs Llama vs Qwen) hallucinate differently. But models trained on similar data (internet text) can share systematic biases. NLI evidence checking is specifically designed to catch this — if evidence contradicts a unanimous-but-wrong consensus, the contradiction penalty reduces the evidence score. But it's not a guarantee."

---

## 18. No request/response logging middleware

**The problem:** Individual services log their operations, but there's no middleware that logs every incoming request (method, path, query params, response time, status code). Standard production practice.

**How to respond:** "Missing. A simple `morgan`-style middleware or a custom one that logs `{method, path, statusCode, responseTime, correlationId}` would complete the observability picture."

---

## Pre-interview audit checklist

Before any interview discussing this project:

- [ ] **Know the scoring formula:** `evidence × 0.5 + consensus × 0.3 + clarity × 0.2`
- [ ] **Know the 5 models:** Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout 17B, Qwen3 32B
- [ ] **Know the 3 local ML models:** DeBERTa (NLI), MiniLM (embeddings, 384-dim), DistilBERT (sentiment)
- [ ] **Practice the 30s pitch:** "Queries 5 models in parallel, extracts claims, verifies against evidence via NLI cross-encoding, scores and ranks, streams progress via SSE. Three ML models run locally via Transformers.js ONNX."
- [ ] **Know why NLI over cosine:** "Cosine similarity can't detect negation. NLI cross-encoding actually understands entailment vs contradiction."
- [ ] **Know the cache threshold:** 0.92 cosine similarity, 1h TTL
- [ ] **Know the weakest signal:** sentiment-as-clarity (DistilBERT trained on movie reviews)
- [ ] **Be ready to explain Promise.allSettled vs Promise.all** — this comes up in every Node.js interview
- [ ] **Be ready to explain AsyncLocalStorage** — this shows deep Node.js knowledge
- [ ] **Have 3 honest weaknesses ready:** (1) no tests, (2) sentiment-as-clarity is flawed, (3) heuristic claim extraction
- [ ] **Have 3 "what I'd do next" ready:** (1) Redis cache, (2) parallelize evidence retrieval, (3) add tests

---

## The meta-lesson

This project's interview narrative centers on one core arc:

**"I identified why cosine-based fact-checking was fundamentally broken and replaced it with the right tool (NLI cross-encoding) — then built production-grade infrastructure around it."**

The talking points flow naturally: why NLI matters → how scoring works → how streaming makes 15s tolerable → how the architecture is layered and typed → what you'd improve for production. Lead with the technical insight (NLI), back it with the engineering (TypeScript architecture).
