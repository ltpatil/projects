# LLM Assemble v2.0 — Overview

## The one-sentence pitch

LLM Assemble is a system that takes a user's question, asks 5 different Large Language Models in parallel, cross-verifies each of their answers against external evidence (Wikipedia + live web search) using a Natural Language Inference model, and returns the most trustworthy answer along with a transparency score so the user knows how much to trust it.

## The problem it actually solves

Individual LLMs hallucinate. You ask ChatGPT a factual question, it confidently gives you a wrong answer, and you have no way to know it's wrong without going and checking yourself.

Two naive "fixes" that DON'T work:
1. **"Just ask multiple models and pick the majority answer."** — Fails because LLMs are trained on overlapping data. They often hallucinate the *same* wrong thing. Consensus ≠ correctness.
2. **"Just compare their answers to Wikipedia using cosine similarity."** — Fails because cosine similarity measures *word overlap*, not *truth*. "The sky is blue" and "The sky is NOT blue" have very high cosine similarity (same words) but are opposites.

LLM Assemble's novelty is solving both: it queries multiple models AND verifies their claims against external evidence using **Natural Language Inference** (a model that actually understands entailment vs. contradiction), not just cosine similarity.

## What V1 did vs. what V2 does

You built V1 first, shipped it, realized the scoring was broken, and rebuilt the evaluation layer. That story itself is a strong interview narrative — it shows you can ship, measure, criticize your own work, and iterate.

### V1 (the broken version)

- 4 LLMs queried in parallel
- Winner picked using this formula:
  ```
  score = cosine_similarity_with_other_responses * 0.5
        + cosine_similarity_with_wikipedia      * 0.3
        + sentiment_clarity                     * 0.2
  ```
- **The broken part**: Both consensus and evidence were cosine-based. So a model saying "Einstein was born in 1879" and Wikipedia saying "Einstein was NOT born in 1879" scored as highly similar → V1 would confidently confirm a wrong answer.

### V2 (current version — what's in the code you just showed me)

- **5 LLMs** now (added Qwen3 32B)
- **NLI-based evidence checking**: uses `cross-encoder/nli-deberta-v3-small` which outputs three probabilities — `entailment` / `contradiction` / `neutral`. So "sky is blue" vs "sky is not blue" correctly returns **contradiction**, not high similarity.
- **Web search fallback**: when Wikipedia has no relevant page for a claim, the system falls back to Serper.dev (Google Search API) to get real-time snippets.
- **FAISS semantic cache**: if a new question is ≥0.92 cosine similar to a past question's embedding, return the cached answer instead of re-running the whole pipeline (which takes 15-20 seconds).
- **SSE streaming**: frontend shows step-by-step progress ("Querying Gemini...", "NLI scoring...") instead of a loading spinner for 20 seconds.
- **Scoring formula (still weighted 50/30/20)**:
  ```
  score = NLI_evidence_score * 0.5
        + embedding_consensus  * 0.3
        + sentiment_clarity    * 0.2
  ```

## The 5 models in the pool

All run on free tiers (Google AI Studio + Groq):

1. **Gemini 2.5 Flash** (Google)
2. **Llama 3.3 70B Versatile** (Groq)
3. **GPT-OSS 120B** (Groq)
4. **Llama 4 Scout 17B** (Groq)
5. **Qwen3 32B** (Groq)

Interview note: a sharp interviewer will ask "why not use paid models like GPT-4 or Claude?" — the honest answer is cost, and you acknowledge in the README that free-tier quality caps your ceiling. Own it; don't pretend otherwise.

## End-to-end data flow (when a user asks a question)

```
User types question in React UI
        │
        ▼
POST /api/aggregate/stream  (Bearer token auth, 10 req/min rate limit)
        │
        ▼
1. Semantic cache lookup
   → embed the prompt → FAISS search → if ≥0.92 similarity & not expired, return cached answer
        │ (cache miss)
        ▼
2. Query 5 LLMs in parallel (asyncio.gather, 15s timeout each)
        │
        ▼
3. For each response (in parallel via asyncio.gather):
   ├── Extract claims (NLTK sentence tokenize + filters)
   ├── For each claim (in thread pool):
   │   ├── Search Wikipedia (3 titles, 5 sentences each)
   │   ├── If no Wikipedia results → Serper.dev web search fallback
   │   └── Score with NLI: cross-encoder predicts entailment/contradiction/neutral
   └── Aggregate claim scores → response evidence_score
        │
        ▼
4. Compute consensus score (average cosine similarity of this response's
   embedding vs. the other 4 response embeddings)
        │
        ▼
5. Compute clarity score (DistilBERT sentiment → positive = clear, negative = unclear)
        │
        ▼
6. Final score = evidence*0.5 + consensus*0.3 + clarity*0.2
        │
        ▼
7. Pick the response with highest final_score as winner
        │
        ▼
8. Store in semantic cache + SQLite history DB
        │
        ▼
9. Stream result back to frontend via Server-Sent Events
```

## What's impressive about this project (interview talking points)

1. **You evolved the system based on real failure analysis.** V1 failed on adversarial cases like negation; you diagnosed *why* (cosine ≠ semantic understanding) and swapped in NLI. That's engineering maturity.
2. **Parallel-everything architecture.** You parallelize: (a) the 5 model calls, (b) the 5 evidence-gathering pipelines, and (c) the per-claim Wikipedia searches. All via `asyncio.gather` + a thread pool for blocking Wikipedia I/O.
3. **You built a fallback chain**: Wikipedia → Serper.dev → give up gracefully. Not "if Wikipedia is down the whole thing crashes."
4. **Semantic caching (not string caching).** You cache by embedding similarity, so "who invented Python" and "who created the Python language" hit the same cache entry.
5. **SSE streaming UX**: 20-second pipeline is a terrible UX unless you show progress. You chose SSE specifically (one-way server → client) over WebSockets because the frontend doesn't need to talk back mid-request.
6. **Honest instrumentation**: you track per-signal scores (evidence/consensus/clarity) separately and display them to the user — so they can see *why* an answer was picked.

## What's weak about this project (so you're not ambushed)

1. **Speed**: V1 was ~0.3s, V2 is 15-20s. That's a big regression the README openly admits. You traded latency for correctness.
2. **Sentiment as "clarity" is a stretch.** DistilBERT sentiment classifies movie reviews as positive/negative. Calling it "clarity" is aspirational; interviewers who've used DistilBERT will call this out. Your honest answer: "It's the weakest signal in the pipeline. I kept it at 20% weight for now but I'd replace it with a real response-quality model if I iterated again."
3. **Consensus can still mislead**: if all 5 models hallucinate the same thing (they were trained on similar data), consensus is high and evidence might also look weak because Wikipedia/web might have no opposing snippet. NLI helps but doesn't fully solve this.
4. **Claim extractor is naive**: it's just NLTK sentence tokenization + a few heuristics (length > 4 words, ends with period, doesn't start with interrogative words). Real-world claim extraction is much harder (a single sentence can contain multiple claims).
5. **Free-tier model ceiling**: you're limited to what Groq and Google AI Studio give for free. Paid models would score noticeably higher.
6. **Cache is in-memory** (a FAISS `IndexFlatIP` + Python list of results). On restart, the cache is gone. Also grows unbounded — no eviction beyond TTL expiry at lookup time, which still keeps stale entries in memory.

## Your role and context

- **Solo project** built as part of your MTech thesis at IIIT Pune
- **Duration**: Aug 2025 - Dec 2025 (per your resume)
- **Two versions**: you shipped V1, found scoring flaws, rebuilt as V2
- **Deployment**: you have a "Live Demo" link on the resume — make sure it actually works the day before any interview

## Tech stack (for quick recall)

| Layer | Tech | Why you chose it |
|---|---|---|
| Backend framework | FastAPI + Uvicorn | async-native, automatic OpenAPI docs, cleaner than Flask for async workloads |
| LLM orchestration | `asyncio.gather` + `asyncio.wait_for` | true parallelism for I/O-bound LLM calls; per-call 15s timeout |
| Embeddings | `all-MiniLM-L6-v2` (384-dim, sentence-transformers) | small, fast, CPU-friendly, good enough for semantic similarity |
| NLI | `cross-encoder/nli-deberta-v3-small` | cross-encoders score pairs jointly (more accurate than bi-encoders for entailment) |
| Sentiment | DistilBERT SST-2 | standard, fast, CPU-friendly |
| Cache | FAISS `IndexFlatIP` (in-memory) + manual lock | exact cosine search; in-memory is fine for single-instance dev |
| Evidence | `wikipedia-api` + `wikipedia` libraries, Serper.dev for fallback | free, well-structured; Serper is cheap for web search |
| DB | SQLite via SQLModel | zero-config for dev; code is Postgres-ready |
| Rate limiting | SlowAPI (Redis-less, in-process) | 10 req/min per IP; simple, no extra infra |
| Streaming | Server-Sent Events via FastAPI `StreamingResponse` | one-way server→client fits the use case; simpler than WebSockets |
| Frontend | React 19 + Vite 7 + Chakra UI | modern, fast HMR, Chakra has semantic tokens for light/dark |
