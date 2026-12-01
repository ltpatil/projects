# LLM Assemble — Interview Q&A

Three tiers of questions with answers framed the way you should actually say them.

**How to use this file:** the night before an interview, read Tier 1 once (these are the openers everyone asks). Read Tier 2 slowly (these separate candidates). Skim Tier 3 to know where the landmines are.

---

## TIER 1 — Surface questions (everyone asks these)

### Q1. "Walk me through this project."

**A.** "LLMs hallucinate, and users have no way to tell when they're wrong. I built LLM Assemble — a system that queries 5 LLMs in parallel, cross-verifies each response's claims against Wikipedia and a live web-search fallback using a Natural Language Inference model, and returns the most trustworthy answer along with transparent sub-scores so the user can see why it was picked.

It's built in Python/FastAPI on the backend with a React 19 frontend. The interesting part is that I actually built this twice — V1 had a scoring flaw I discovered after shipping it, and V2 fixes it by replacing cosine-similarity fact-checking with NLI-based entailment checking."

**Why this works:** problem → solution → stack → hook. You give the interviewer an opening to probe the V1/V2 story, which is your strongest narrative.

### Q2. "What was your role?"

**A.** "Solo project, built as part of my MTech thesis at IIIT Pune. I owned everything — backend, frontend, evaluation design, deployment. The research angle was the evaluation methodology itself."

### Q3. "What's the tech stack?"

**A.** "Backend: Python 3.10, FastAPI with Uvicorn, async-native throughout. React 19 with Vite and Chakra UI for the frontend. For ML: sentence-transformers (MiniLM-L6-v2) for embeddings, a DeBERTa v3 small cross-encoder for NLI, DistilBERT for sentiment. FAISS for the semantic cache — IndexFlatIP. SQLite via SQLModel for history. SlowAPI for rate limiting. Server-Sent Events for streaming progress. Models hosted on Groq and Google AI Studio free tiers."

### Q4. "Why did you build this?"

**A.** "Two reasons. One, I've watched people act on ChatGPT answers without checking them and get burned — there's a real product need for LLM output you can trust. Two, as a thesis project, it let me explore how to combine multiple models with external-evidence verification, which is an open research area. It's also a good excuse to work across the full stack — model calls, embeddings, NLI, HTTP streaming, state management — all in one project."

### Q5. "How does it work at a high level?"

**A.** "Four stages. (1) Cache lookup — I embed the user's prompt and do a FAISS cosine search for anything similar ≥ 0.92. If hit, return immediately. (2) If miss, fire off 5 parallel `asyncio.gather` calls to the LLM providers — each with a 15-second timeout. (3) For each response, I extract claims with NLTK, search Wikipedia for evidence per claim, fall back to Serper.dev web search if Wikipedia has nothing, then score each claim-evidence pair with a DeBERTa cross-encoder that classifies as entailment/contradiction/neutral. (4) I combine three signals — evidence score (50%), consensus score (30% — cosine similarity between model responses), and clarity score (20% — DistilBERT sentiment as a proxy) — and pick the argmax."

### Q6. "What's the tech you're most proud of?"

**A.** "Swapping cosine similarity for NLI in V2. V1's fact-checker would treat 'the sky is blue' and 'the sky is NOT blue' as highly similar because they share words — which meant it could confidently verify wrong answers. The cross-encoder actually outputs entailment vs. contradiction probabilities, so negations are handled correctly. It was a fundamental correctness issue, not a polish issue — catching it and fixing it was the most valuable thing I did on this project."

---

## TIER 2 — Technical deep-dive (where candidates are separated)

### Q7. "Why `asyncio.gather` instead of threads or processes?"

**A.** "LLM calls are I/O-bound — the CPU is idle while we wait for network responses. Async with `gather` is the right primitive: one event loop, no thread-creation overhead, no GIL contention, and cancellation propagates cleanly. Threads would work but add overhead; processes would be total overkill. I do use a thread pool for the Wikipedia calls, though — the `wikipedia` library is synchronous, so I wrap those in `loop.run_in_executor` to keep them off the event loop."

### Q8. "Walk me through your scoring formula."

**A.** "It's a weighted sum of three signals:

```
final = 0.5 * evidence + 0.3 * consensus + 0.2 * clarity
```

Evidence is the NLI score averaged across all claims in the response. For each claim, I look at every claim-evidence snippet pair the NLI model classifies. If any entail, my evidence score per claim is `entailment_ratio * 0.6 + avg_entailment_confidence * 0.4 - contradiction_penalty`. I subtract 0.5 times the contradiction ratio as a penalty so explicit contradictions hurt the score.

Consensus is cosine similarity between this response's embedding and the other four, averaged.

Clarity is a DistilBERT sentiment output mapped to a number — positive goes through, negative gets inverted.

The weights — 50/30/20 — reflect my belief that external-evidence is most trustworthy, consensus is informative but can mislead if all models hallucinate the same way, and clarity is the weakest signal."

### Q9. "Why 0.5 / 0.3 / 0.2? Did you tune those?"

**A.** "Honest answer — I didn't run a rigorous sweep with labeled data. The weights were informed by the V1 experience: in V1, consensus was weighted 0.5 and evidence was 0.3, and I got confident-but-wrong answers when all models agreed on something Wikipedia didn't support. For V2, I flipped it — evidence leads, consensus becomes a secondary signal. If I had time to redo the project, I'd build an eval set of factual questions with known answers and tune the weights against that."

### Q10. "Why cross-encoder instead of bi-encoder for NLI?"

**A.** "Cross-encoders take the premise and hypothesis as a single input, so attention can model the interaction between them — which is exactly what NLI needs, because entailment is about the relationship, not the similarity. Bi-encoders embed each separately and compare, losing that interaction. Cross-encoders are slower because you pay forward-pass cost per pair, but I only have a handful of evidence snippets per claim so the cost is bounded. I used `cross-encoder/nli-deberta-v3-small` — the small DeBERTa variant keeps it CPU-feasible."

### Q11. "Why DeBERTa v3 small specifically?"

**A.** "Three reasons. One, it's trained on MNLI/SNLI so it knows how to do NLI out of the box. Two, DeBERTa's disentangled attention handles negation and quantifiers better than BERT variants, which matters for entailment. Three, the small variant runs fine on CPU — I didn't want to require a GPU for a thesis demo. The larger variants would score higher but I was optimizing for deployability on free hosting."

### Q12. "Explain the semantic cache."

**A.** "It's a FAISS `IndexFlatIP` — inner product index — with the prompt embeddings L2-normalized before insertion. That makes inner product equivalent to cosine similarity. On lookup, I embed the prompt, normalize, search top-1. If the similarity is ≥ 0.92 AND the entry is less than the TTL old, it's a hit.

Why 0.92? Empirically tuned. Too low and you get false positives — 'who is the CEO of OpenAI' matches 'who was the CEO of OpenAI last year'. Too high and paraphrases miss — 'who invented Python' doesn't match 'who created Python'.

Why `IndexFlatIP` not HNSW? Brute force is fine at this scale — hundreds of cached prompts, not millions. I'd switch to HNSW past ~10k entries for logarithmic search."

### Q13. "How do you handle model failures?"

**A.** "Three layers of resilience. Per-call: each LLM request is wrapped in `asyncio.wait_for(timeout=15)`. If a model is slow or hung, the call raises `TimeoutError`, I catch it, log it, and return `None` for that provider. Per-gather: `asyncio.gather(*tasks, return_exceptions=True)` — one failure doesn't cancel the others. Per-evaluation: I filter down to valid responses; if we end up with zero, I return a 503."

### Q14. "What happens if Wikipedia is down?"

**A.** "The Wikipedia call lives in a thread pool with its own try/except. On any error — `PageError`, `DisambiguationError`, network failure, the base `Exception` catch — it returns an empty list. The evidence retriever then checks if web search fallback is enabled and has an API key; if yes, it calls Serper.dev via `asyncio.run_coroutine_threadsafe` (because we're in a thread but web_search is async). If that also fails, we get back empty evidence and the claim scores 0. The response's overall evidence score just goes down, but the pipeline doesn't crash."

### Q15. "Why SSE instead of WebSockets?"

**A.** "SSE fits the use case better. I only need server → client communication — the client sends one POST to start the pipeline, and then it just receives progress events. SSE runs over plain HTTP, no upgrade handshake, works through every proxy. It's simpler. WebSockets would be over-engineering — they shine when you need bidirectional real-time communication.

One detail — I'm actually using the `fetch` stream API on the frontend to consume the SSE stream, not the built-in `EventSource`. That's because `EventSource` doesn't support custom HTTP headers, and I need to send my `Authorization: Bearer` token. `fetch` lets me set headers and manually parse the `data:` frames."

### Q16. "How do you extract claims from a response?"

**A.** "Honestly, naive — I'm using NLTK's `sent_tokenize` plus three heuristics: longer than 4 words, ends with a period, doesn't start with an interrogative word like 'what' or 'why'. It misses complex cases — a compound sentence like 'Einstein, who won the Nobel in 1921, was born in 1879' has two claims but my extractor treats it as one. If I rebuilt this, I'd use either OpenIE or a fine-tuned LLM-based extractor like Claimify. The current approach is the cheapest-thing-that-works, which was the right call given the scope."

### Q17. "Why a cache TTL of 1 hour?"

**A.** "Balance between cache efficiency and staleness. LLMs can update — newer models have newer knowledge cutoffs. Factual answers change — news, prices, statuses. An hour felt right for a general-purpose demo. For a production system, I'd TTL per-claim-type: weather 5 minutes, biographical facts 24 hours, etc. Or even use LLM output metadata (model confidence) to decide TTL."

### Q18. "How would you scale this to 10,000 concurrent users?"

**A.** "Several changes. First, move the FAISS cache out of the process into Redis Stack or a managed vector DB — right now each worker has its own in-memory cache, which doesn't share. Switch `IndexFlatIP` to HNSW for sub-linear search at scale. Second, move the NLI and embedding models into a separate model-serving layer — TorchServe or a dedicated FastAPI microservice — so they don't compete with the API for CPU. Third, swap SQLite for Postgres; the code already normalizes `postgres://` to `postgresql://` for platforms like Render. Fourth, move SlowAPI's rate limiting to a Redis backend so multiple workers share quota. Fifth, add observability — Prometheus metrics on per-model latency, timeout rate, cache hit rate, and OpenTelemetry tracing to see where time goes per request."

### Q19. "Why didn't you use LangChain?"

**A.** "Three reasons. One, I wanted full control over the scoring pipeline — LangChain's abstractions would have added indirection without solving any of my actual problems. My core novelty is the NLI-based evidence scoring; LangChain doesn't give me that out of the box. Two, dependency weight — LangChain pulls in a lot I don't need. Three, as a thesis project, building the orchestration myself showed I understand the primitives. If the project goal were fast prototyping rather than rigorous evaluation research, LangChain or LlamaIndex would be reasonable choices."

### Q20. "What's the biggest weakness of this system?"

**A.** "Two tied for first. One is latency — V2 takes 15-20 seconds because NLI runs on every claim-evidence pair. That's fine for a thesis demo but it's a dealbreaker for any real user-facing product; you'd want either a smaller distilled NLI model, batched/cached NLI, or a cheaper pre-filter.

The other is that the 'clarity' signal — using DistilBERT sentiment as a proxy for answer quality — is genuinely weak. A confident wrong answer scores high, a nuanced 'this is disputed' answer scores low. It's the weakest part of the formula and I'd replace it with a proper response-quality model if I iterated again."

### Q21. "Explain the difference between `asyncio.gather` with `return_exceptions=True` vs `False`."

**A.** "With `False` (the default), if any awaitable raises, the exception propagates out of `gather` immediately. With `True`, exceptions are caught and returned in the results list as Exception instances rather than raised. I use `True` everywhere — I want partial success. If Gemini times out, I still want the other 4 responses."

### Q22. "How does your thread pool interact with asyncio?"

**A.** "The `ThreadPoolExecutor` is a module-level singleton with 4 workers. I use `loop.run_in_executor(executor, func, ...)` to offload synchronous Wikipedia calls to threads while the event loop continues serving other requests. Inside the threaded function, if I need to call something async — like the Serper web search — I use `asyncio.run_coroutine_threadsafe(coro, main_loop)` to schedule it back on the original event loop and block the thread on the future. This bridge between sync-thread and async-loop is a common source of bugs if you get it wrong — `run_in_executor` is for sync-in-thread; `run_coroutine_threadsafe` is for async-from-thread. They're not interchangeable."

### Q23. "What Python version and why?"

**A.** "Python 3.10. Needed it for `asyncio` improvements, `match` statements in a few places, and better type hints. Nothing in the code uses 3.11+ features, so it's portable. I pinned specific versions in requirements.txt — `fastapi==0.110.0`, `transformers==4.40.1`, etc. — so production builds are reproducible."

### Q24. "How do you prevent prompt injection?"

**A.** "Honestly, I don't really — prompt injection against the downstream LLMs isn't the threat model I optimized for. My system prompt is prepended to every user prompt, but a crafted user input could override instructions. For a thesis demo this is acceptable; for production I'd add: (1) input length caps via Pydantic validators, (2) known-adversarial-pattern filtering, (3) separating system and user roles strictly with the chat-completions API structure, which I do, (4) output moderation before returning to users. The auth layer — bearer token + rate limiting — is the first defense against abuse."

### Q25. "What's the single biggest thing you learned?"

**A.** "That cosine similarity is NOT semantic understanding. This sounds obvious in hindsight, but I had to ship V1 and watch it confidently verify wrong answers before the lesson stuck. The MiniLM embeddings are great for retrieval and near-duplicate detection — they're not a truth oracle. Switching to NLI gave me an actual entailment signal and transformed the quality of the output. It's a lesson I'll carry into every ML system I build: know what your signal actually measures."

---

## TIER 3 — Trap questions (where things in your code can trip you up)

These are questions that exploit *specific* choices or weak spots in your actual code. Better to know them now than discover them in the interview.

### Q26. "Your auth uses `token != config.AGGREGATOR_TOKEN` — isn't that timing-unsafe?"

**A.** "You're right — it's not constant-time. In principle that's a timing attack. In practice for a dev/demo service behind rate limiting it's not exploitable at scale, but `secrets.compare_digest(token, config.AGGREGATOR_TOKEN)` would be the correct fix. One-line change."

### Q27. "Your `AskRequest` doesn't have `max_length` on the prompt — can't someone send a 10MB string?"

**A.** "True. Right now a giant prompt would hit my LLM providers and cost me real tokens. A `Field(max_length=2000)` on `AskRequest.prompt` would fail those requests at the Pydantic validator. Good catch — that would go in today."

### Q28. "Your cache's `_results` list grows forever — memory leak?"

**A.** "Yes — the current cache has TTL-check-at-lookup but no eviction. Expired entries stay in the FAISS index and the parallel Python list until restart. For short-lived dev use it doesn't matter. A production fix: periodic background task to compact the index by filtering out expired entries and rebuilding, or switch to Redis with native TTL support."

### Q29. "Your consensus calculation uses `np.array_equal` to skip 'self' — what if two models returned identical text?"

**A.** "Good catch. If two models happened to produce byte-identical responses, one would get skipped as 'self' in the other's consensus computation. Unlikely but possible. The safer approach is to track indices — compare by position, not by content. Honestly, I'd fix that if it came up in code review."

### Q30. "You have `HARM_CATEGORY_*: BLOCK_NONE` for Gemini — isn't that unsafe?"

**A.** "Fair question. In a production consumer product, I wouldn't do this. I set them to `BLOCK_NONE` because Gemini's pre-generation filtering is aggressive and blocks legitimate factual questions — the research I was doing needed consistent inputs getting through. For production I'd prefer post-generation moderation, which gives more control than Google's pre-filters."

### Q31. "You ship a `.env.example` file — but your repo has `.env` in it. Did you commit secrets?"

**A.** "In the repo, `.env` is in `.gitignore`. The `.env` file on my local disk has real keys. `.env.example` is the template for others. Let me double-check the committed repo doesn't have `.env` tracked — [check the .gitignore]." *(Pre-interview action: verify `.env` is actually gitignored and never committed.)*

### Q32. "Your claim extractor drops sentences starting with 'is', 'are', 'do', 'can' — why?"

**A.** "Those are usually questions or imperatives, not declarative claims. 'Is Einstein alive?' isn't a claim to verify. The filter is crude — it has false positives like 'Is the sky blue' (a rhetorical claim) would get dropped. Better heuristic would be to run it through a proper question-detection classifier."

### Q33. "You log `logger.info` with raw user prompt — PII concern?"

**A.** "Yes, potentially. For a thesis project users consent to the research use. For production, I'd log hash-prefixed IDs instead of raw prompts and store the prompts only in the DB where retention is managed. You'd also want to scrub PII patterns — emails, phone numbers — before storing."

### Q34. "`pick any secret string` is your token instruction in README — security by obscurity?"

**A.** "It's a shared-secret bearer token, rotated by the deployer. The README says 'pick any secret string' because the dev is expected to generate their own. For production, I'd use short-lived JWT tokens, per-user API keys, or OAuth — not a single shared token."

### Q35. "Your rate limit is 10/min per IP — can't I just use 100 IPs?"

**A.** "Yes. IP-based rate limiting is defeated by botnets or rotating proxies. I chose it because it's infrastructure-free — no Redis, no user accounts. For production I'd rate-limit per-user (requires accounts), combine with per-IP caps, and add behavioral heuristics (request burst detection). SlowAPI with Redis backend is one upgrade path."

### Q36. "You pre-load three models at startup — if one download fails, the whole app is dead on arrival. What's your plan?"

**A.** "Honest answer: right now, startup fails loud, which I think is correct behavior — you don't want the app to silently serve broken responses. Improvements: retry-with-backoff on model downloads, fallback to smaller models if the preferred one fails, or pre-bake models into the Docker image so first-run network issues don't matter. The current setup works because I control the deployment environment."

### Q37. "Why do you call `_load_model` inside `classify_pair` and `verify_claim_against_evidence` both? Isn't one enough?"

**A.** "Defensive — both are public entry points. If someone calls `classify_pair` directly without the batch version, it still works. The `if cls._model is None` check is O(1) so calling it redundantly is cheap insurance against forgetting to initialize."

### Q38. "Show me the test suite."

**A.** "I don't have one — this is a thesis/research project optimized for iteration speed, not productization. I did manual testing with adversarial prompts: negation tests ('is the sky blue' / 'is the sky not blue'), paraphrase cache tests, deliberate timeouts. If I productionized it, I'd add unit tests on the scoring math with synthetic inputs, integration tests against mocked LLM providers, and an eval harness with a fixed factual-QA set to track accuracy over time as I tuned the formula."

### Q39. "If I'm a user and I disagree with the 'winner' the system picked, what can I do?"

**A.** "You can see the full list of all 5 candidates with their individual scores — evidence, consensus, clarity — in the result card. So you can compare the winner's reasoning to any other response. What I don't have is a 'vote this answer was better' feedback mechanism that would feed back into tuning — which would be the natural next step if I turned this into a product."

### Q40. "What's the demo-day failure mode — what breaks in front of an audience?"

**A.** "Three things have actually gone wrong. One — free-tier rate limits on Groq. If I've been hitting the API during prep, demo-time requests 429. Fix: warm up in advance, have a cached-hit question ready as backup. Two — Gemini safety filters. Even with `BLOCK_NONE`, some prompts still get filtered; I had to curate demo queries. Three — Wikipedia disambiguation. 'Mercury' pulls the planet; 'Java' pulls the programming language when you might want the island. I'd demo with unambiguous topics and keep a few safe queries pre-tested."

---

## Quick-fire cheat sheet (for 30 seconds before going in)

- **5 models** — Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout, Qwen3 32B
- **Scoring** — 0.5 evidence + 0.3 consensus + 0.2 clarity
- **NLI model** — cross-encoder/nli-deberta-v3-small, outputs [contradiction, entailment, neutral]
- **Embeddings** — all-MiniLM-L6-v2, 384-dim
- **Cache** — FAISS IndexFlatIP, normalized vecs, threshold 0.92, TTL 3600s
- **Evidence** — Wikipedia (3 titles × 5 sentences) → Serper.dev fallback
- **Parallelism** — `asyncio.gather` for LLMs + evidence; `ThreadPoolExecutor(4)` for Wiki
- **Timeouts** — 15s per LLM call, 10s per Serper call
- **Rate limit** — 10 req/min per IP (SlowAPI)
- **Transport** — Server-Sent Events (server→client only)
- **V1 bug → V2 fix** — cosine similarity couldn't detect negation → NLI cross-encoder can
