# LLM Assemble (Node/TypeScript) — Interview Q&A

Three tiers of questions with first-person answers.

---

## TIER 1 — Surface questions (everyone asks)

### Q1. "Walk me through this project."

**A.** "LLM Assemble is a multi-model aggregation system. It takes a user's question, queries 5 different AI models in parallel — Gemini, Llama, GPT-OSS, Llama 4 Scout, and Qwen3 — then verifies each response against external evidence. It extracts factual claims from each answer, looks them up on Wikipedia and web search, then uses a DeBERTa NLI cross-encoder to classify whether the evidence supports, contradicts, or is neutral to each claim. Each response gets a composite score — 50% evidence, 30% consensus with other models, 20% clarity — and the highest-scoring answer is returned to the user with a confidence signal. The whole thing streams progress to the React frontend in real-time via SSE."

### Q2. "Why TypeScript and Express?"

**A.** "TypeScript gives me compile-time type safety across the entire backend — typed DTOs, typed error classes, typed API contracts. Express is mature with a huge middleware ecosystem. Strict mode with `noUncheckedIndexedAccess` catches entire categories of runtime bugs before they hit production. Zod bridges the gap between compile-time types and runtime validation — one schema gives me both."

### Q3. "What's the tech stack?"

**A.** "Backend is TypeScript on Express 5 with Prisma for SQLite, Zod for validation, Winston for structured logging. ML inference runs locally via Transformers.js — three quantized ONNX models for NLI, embeddings, and sentiment. LLM providers are Google AI Studio for Gemini and Groq for Llama, GPT-OSS, Llama 4 Scout, and Qwen3 — all free tiers. Frontend is React 19 with Vite 7 and Chakra UI for the component library."

### Q4. "Why NLI instead of cosine similarity for evidence checking?"

**A.** "Cosine similarity between claim and evidence embeddings can't detect negation. 'The sky is blue' and 'the sky is not blue' have high cosine similarity because the words overlap — but they mean opposite things. NLI cross-encoding using DeBERTa processes both texts together through attention layers and classifies them as entailment, contradiction, or neutral. It actually understands semantic relationships, not just word overlap. I kept cosine similarity as a fallback mode that can be toggled via the config endpoint, but NLI is the default."

### Q5. "What are the 5 models you use?"

**A.** "Gemini 2.5 Flash via Google AI Studio, and four models via Groq's API: Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout 17B, and Qwen3 32B. All on free tiers. The scoring quality is limited by free-tier model quality — paid models like GPT-4o or Claude would produce significantly better results. But the architecture doesn't care which models plug in."

### Q6. "How does the scoring work?"

**A.** "Three signals, weighted:

**Evidence (50%):** Extract factual claims from each response, search Wikipedia for evidence, fall back to web search if Wikipedia has nothing. Then verify each claim against evidence using DeBERTa NLI — if it says 'entailment' above 0.5 confidence, the evidence supports the claim. The evidence score combines entailment ratio and confidence, minus a contradiction penalty.

**Consensus (30%):** Embed each response with MiniLM, compute cosine similarity against all other responses. If 4 out of 5 models agree, the agreeing ones get a high consensus score.

**Clarity (20%):** Run DistilBERT sentiment analysis. The assumption is that assertive, positive-toned responses are 'clearer.' I'll be honest — this is the weakest signal. An assertive wrong answer scores higher than a hedging correct one."

### Q7. "Why SSE instead of WebSocket?"

**A.** "SSE is the right tool for this use case. The communication is one-directional — server pushes updates, client only sends the initial POST. SSE works over regular HTTP, auto-reconnects, doesn't need a separate Socket.IO server, and is natively supported by the browser's EventSource API. Though I'm using fetch with ReadableStream instead of EventSource because I need POST with a body — EventSource only supports GET."

---

## TIER 2 — Technical deep-dive

### Q8. "How does Transformers.js work under the hood?"

**A.** "Transformers.js is a JavaScript port of Hugging Face's Transformers library. It uses ONNX Runtime as the inference engine — models trained in PyTorch are exported to ONNX format (a cross-platform model representation), quantized to INT8 for smaller size and faster CPU inference, then loaded by ONNX Runtime's Node.js bindings. The tokenizers are also ported — so the full pipeline (tokenize → encode → inference → decode) runs entirely in JavaScript."

### Q9. "Walk me through the NLI inference code."

**A.** "In `nli.service.ts`, `classifyPair(premise, hypothesis)` does four things:

1. Tokenize the [evidence, claim] pair using the DeBERTa tokenizer with padding and truncation, returning tensors in ONNX Runtime format.
2. Forward pass through the model — `model(inputs)` returns raw logits.
3. Extract the logits as a Float32Array and convert to a regular array.
4. Apply softmax manually — subtract max for numerical stability, exponentiate, divide by sum.

DeBERTa's output order is [contradiction, entailment, neutral] — index 0 is contradiction, index 1 is entailment. Getting this wrong would completely invert the scoring. I verified this against the model's config.json."

### Q10. "Why `Promise.allSettled` instead of `Promise.all`?"

**A.** "`Promise.all` short-circuits on the first rejection. If Gemini times out, you'd lose the results from Llama and GPT-OSS that already completed. `Promise.allSettled` waits for all promises to settle — each one succeeds or fails independently. I then filter to fulfilled results with non-null responses. So if 3 out of 5 models respond, I score those 3 instead of throwing everything away."

### Q11. "How does the semantic cache work?"

**A.** "When a query comes in, I embed it with MiniLM to get a 384-dim vector, normalize it, and scan the in-memory cache array for the entry with the highest cosine similarity. If the best score exceeds 0.92 AND the entry isn't expired (TTL = 1 hour), I return the cached result. Otherwise, I proceed with the full pipeline and store the result in the cache afterward.

The threshold of 0.92 is deliberately high — I only want near-paraphrases to hit cache. 'What is the capital of France' and 'France's capital city?' would match. 'What is the capital of France' and 'Who is the president of France' would not, despite sharing 'France.'"

### Q12. "Explain the correlation ID system."

**A.** "Every incoming request goes through Express middleware that generates a UUID — or reads one from the `X-Correlation-Id` header if the client sent it. This UUID is stored in Node.js's `AsyncLocalStorage`, which automatically propagates it through all async operations in that request's call chain. The Winston logger reads it in its format function, so every log line includes the correlation ID. When debugging, I can grep for one ID and get every log line from that request — across controllers, services, and database operations."

### Q13. "How does the Zod validation work?"

**A.** "Two layers. First, at startup, `config/index.ts` validates `process.env` against a Zod schema. If `AGGREGATOR_TOKEN` is missing, the server crashes immediately with a clear error — fail-fast instead of crashing later when someone hits the API.

Second, for request validation, I have a `requestValidator` factory function that takes a Zod schema and returns Express middleware. It calls `schema.parseAsync(req.body)` — if it fails, it returns 422 with the Zod error details. If it succeeds, `next()`. So every route is `router.post('/', verifyApiKey, requestValidator(askSchema), handler)` — auth first, validation second, handler third."

### Q14. "How does the claim extraction work?"

**A.** "It's a heuristic tokenizer, not an NLP parser. `tokenizeSentences()` splits on `.`, `!`, `?` while handling abbreviations (Mr., Dr., etc.) and decimal numbers (3.14). Then `extractClaims()` filters to sentences with more than 4 words, ending with a period, not starting with question words. If nothing passes the filter, it falls back to any sentence with more than 3 words.

It's the weakest part of the pipeline. Compound sentences like 'While X is true, Y is also the case' should extract both X and Y separately, but it doesn't. A real system would use dependency parsing."

### Q15. "What's the graceful shutdown doing?"

**A.** "On SIGTERM or SIGINT, the shutdown function first calls `httpServer.close()`, which stops accepting new connections but lets in-flight requests finish. Then it calls `prisma.$disconnect()` to cleanly close the SQLite connection. Then `process.exit(0)`. Without this, a restart could drop active requests and potentially corrupt the SQLite file if a write was in progress."

### Q16. "Why structured JSON logging?"

**A.** "Winston outputs each log line as a JSON object with `level`, `message`, `timestamp`, `correlationId`, and optional `data`. This serves two purposes: (1) in production, JSON logs are parseable by log aggregators like ELK, Datadog, or CloudWatch — you can query by correlation ID, filter by level, etc. (2) The daily rotation with gzip compression keeps disk usage bounded — 20MB per file, 14-day retention."

### Q17. "How do you handle a model that returns `<think>` tags?"

**A.** "Qwen3 emits chain-of-thought reasoning inside `<think>...</think>` XML tags by default. `stripThinkTags()` removes them with a regex: `/<think>[\s\S]*?<\/think>\s*/g`. This runs on every model's output — it's a no-op for models that don't emit think tags. The limitation: if a model outputs malformed or nested think tags, the lazy regex (`*?`) might capture too little or break. In practice, Qwen3's format is consistent."

### Q18. "What happens if all 5 models fail?"

**A.** "The `aggregateHandler` checks `if (llmResponses.length === 0)` after the parallel queries. If no models responded — all timed out or errored — it throws a `ServiceUnavailableError(503)`. The SSE version instead writes `{step: 'error', detail: 'No valid responses'}` and ends the stream. The frontend shows an error alert."

---

## TIER 3 — Trap questions

### Q19. "Your error classes don't extend Error — is that intentional?"

**A.** "Yes — sort of. `AppError extends Error` at the interface level, and the classes `implement AppError`, which satisfies TypeScript's type checker. The tradeoff is that `implements` doesn't set up the runtime prototype chain, so `instanceof Error` returns false and stack traces aren't captured. My error handler checks `'statusCode' in err` instead of instanceof, so it works correctly. If I needed stack traces for production debugging, I'd change to `extends Error implements AppError` with `super(message)`. For this project, the status code and message are what matter."

### Q20. "Your sentiment-as-clarity signal — isn't that fundamentally flawed?"

**A.** "Yes, it's the weakest signal. DistilBERT was trained for movie review sentiment, not response quality. An assertive wrong answer like 'The capital of France is Berlin.' would score high clarity (positive sentiment, high confidence) while a hedging correct answer like 'I'm not entirely sure, but it might be Paris...' would score low. It's 20% of the total score, so it doesn't dominate, but it can push a wrong answer above a correct one at the margin. If I were rebuilding this, I'd replace it with a length/specificity heuristic or a dedicated response-quality classifier."

### Q21. "Your cache is in-memory — what happens on restart?"

**A.** "Lost. Process restart = empty cache. For a personal tool that restarts rarely, this is fine. For production, I'd move to Redis with vector similarity search (RediSearch VSS) — cached entries survive restarts, and you can share the cache across multiple server instances."

### Q22. "Your embeddings are computed sequentially — why not batch?"

**A.** "You're right — `getSentenceEmbeddings(texts)` loops and calls `getEmbedding(text)` one at a time. Transformers.js does support batched inference if you pass an array of strings. Batching would reduce the overhead of repeated ONNX session invocations. For 5 response texts it's a ~100ms difference, but for evidence snippets (potentially 15-20) it'd be more significant. It's a performance bug, not a correctness bug."

### Q23. "You're using `any` in the Google Gemini safety settings — why?"

**A.** "The `@google/generative-ai` SDK's TypeScript types for safety settings are strict enums, but the values I need (`BLOCK_NONE`) aren't always in the exported enum types depending on the SDK version. Casting to `any` is a workaround to avoid a type error without pinning to a specific SDK version's enum exports. Not ideal — in a production codebase I'd import the correct enum or use a type assertion."

### Q24. "What's the actual latency breakdown for a typical query?"

**A.** "Roughly:
- LLM queries (parallel): 3-8 seconds (depends on the slowest model)
- Claim extraction: ~10ms
- Wikipedia search: 1-3 seconds per claim (3 claims typical)
- Web search fallback: 1-2 seconds when triggered
- NLI inference: ~200ms per [evidence, claim] pair (5-15 pairs)
- Consensus embeddings: ~50ms per response text
- Sentiment: ~20ms per response
- Total: 15-20 seconds

The bottleneck is the sequential evidence retrieval — each claim's Wikipedia search + NLI scoring happens one at a time. Parallelizing across claims would cut this to 5-8 seconds total."

### Q25. "Your claim extraction is heuristic — give me an example where it fails."

**A.** "'While many believe the Earth is flat, scientists have proven it's approximately spherical.' This contains TWO claims — one false (flat Earth) and one true (spherical). My tokenizer treats this as ONE sentence and feeds the whole thing to NLI. The NLI model would likely return 'entailment' because the overall sentence supports a true claim, but it's also carrying the false sub-claim."

### Q26. "Your scoring weights are 0.5/0.3/0.2 — how did you choose these?"

**A.** "Honestly, intuition. Evidence should dominate because it's the only signal grounded in external facts. Consensus should be secondary because it catches inter-model agreement but can reinforce shared hallucinations. Clarity should be the least — it's a weak proxy. I haven't done any empirical tuning or A/B testing. The right approach would be to collect a ground-truth dataset of correct/incorrect answers and optimize the weights to maximize accuracy."

### Q27. "The `toSnakeCase` function in the history controller — why not use a library?"

**A.** "It's a manual property-by-property mapping, not a generic camelCase-to-snake_case converter. I chose explicit mapping because (1) I want to control exactly which fields are exposed in the API, (2) it's type-safe — a generic converter would lose TypeScript types, and (3) there are only 10 fields. For a larger API surface, I'd use a library like `change-case` or generate serializers from a schema."

### Q28. "You have `configOverrideSchema` defined in `aggregate.schema.ts` — is the config route validating with it?"

**A.** "Yes — `config.router.ts` imports both `requestValidator` and `configOverrideSchema`, and the route chain is `verifyApiKey → requestValidator(configOverrideSchema) → overrideConfigHandler`. So the config endpoint does validate the body against the Zod schema. Sending `{use_nli: 'banana'}` would get rejected with a 422."

### Q29. "You're loading all three models at startup — what if one fails?"

**A.** "The `bootstrap()` function awaits each model load sequentially. If any model fails (download error, ONNX Runtime incompatibility), the unhandled rejection hits the `.catch()` at the bottom of `bootstrap()`, which logs the error and calls `process.exit(1)`. The server never starts. This is fail-fast by design — I'd rather fail loudly at startup than serve requests with missing ML capabilities."

### Q30. "Why SQLite and not PostgreSQL?"

**A.** "SQLite is zero-config — no database server to install, no connection string to manage, just a file on disk. For a personal tool with one user, SQLite handles everything. The tradeoff: SQLite is single-writer. Under concurrent load (multiple users hitting `/api/aggregate` simultaneously), writes queue behind a WAL lock. If I deployed this for multiple users, I'd switch to PostgreSQL. The Prisma schema makes this a one-line change: `provider = 'postgresql'` and a connection string."

### Q31. "Your frontend uses both `fetch` and `axios` — why two HTTP clients?"

**A.** "SSE streaming requires `ReadableStream`, which is only available through the Fetch API. Axios doesn't support streaming responses. So the SSE endpoint uses `fetch`. For simple REST calls (history GET, history DELETE), Axios is more convenient — shorter syntax, automatic JSON parsing, better error handling. It's not ideal to have two HTTP clients, but it's the pragmatic choice."

### Q32. "What would happen if someone asked a non-factual question like 'write me a poem about cats'?"

**A.** "The pipeline would still run, but the evidence stage would produce weak results. The claim extractor would try to find factual sentences — a poem has none. The Wikipedia search would return noise. NLI would classify evidence as mostly neutral. So the evidence score would be near zero for all candidates, consensus would dominate (0.3 weight), and clarity (0.2 weight) would be the tiebreaker. The system would still pick a winner, but the confidence would be low — which is the correct signal: 'I can't verify this.'"

### Q33. "How do you prevent the frontend from being used without the backend?"

**A.** "I don't, really. The frontend reads `VITE_API_TOKEN` from the environment at build time and sends it as a Bearer token. If the backend is down, fetch throws and the frontend shows 'Connection Error.' If someone inspects the frontend bundle, they can extract the token — it's embedded in the JavaScript. For a personal tool, this is fine. For a public deployment, the token shouldn't be in the frontend — you'd need a proper auth flow with login."

### Q34. "Show me the tests."

**A.** "There are none. Zero tests. If I added them, I'd test:
1. **Claim extraction**: edge cases (empty text, all questions, compound sentences, abbreviations)
2. **NLI scoring**: known entailment/contradiction/neutral pairs with expected outputs
3. **Cache**: insert → lookup → TTL expiry → clear
4. **Math utils**: cosine similarity edge cases (zero vectors, identical vectors)
5. **Integration**: full aggregate flow with mocked LLM responses
6. **Auth**: missing header, wrong format, wrong token
Maybe 100-150 lines of Jest or Vitest."

---

## Quick-fire cheat sheet

- **Stack**: TypeScript, Express 5, Prisma (SQLite), Transformers.js (ONNX), React 19, Chakra UI, Vite 7
- **Models used**: Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout 17B, Qwen3 32B
- **ML models (local)**: DeBERTa NLI (`nli-deberta-v3-small`), MiniLM embeddings (`all-MiniLM-L6-v2`, 384-dim), DistilBERT sentiment
- **Scoring**: `evidence × 0.5 + consensus × 0.3 + clarity × 0.2`
- **Cache threshold**: cosine > 0.92, TTL 1h
- **NLI entailment threshold**: 0.5
- **LLM timeout**: 15s per model
- **Rate limit**: 10 req/min
- **Auth**: Bearer token (shared secret between frontend and backend)
- **Key improvement**: cosine similarity → NLI cross-encoding for evidence verification
- **Weakest signal**: sentiment-as-clarity (DistilBERT trained for movie reviews, not response quality)
- **Design note**: error classes use `implements AppError` (no runtime prototype chain, but error handler works via `'statusCode' in err`); embeddings now parallel via `Promise.all`
