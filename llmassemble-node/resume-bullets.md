# LLM Assemble (Node/TypeScript) — Resume Bullets

## What's wrong with the old bullets

**Original (from the old resume):**
> - Engineered an AI multi-model aggregation system that queries multiple LLMs in parallel and evaluates responses using NLI, cosine similarity, and sentiment analysis.
> - Implemented model chaining and dynamic routing for optimized LLM interactions.
> - Built a V1→V2 pipeline replacing cosine-based evidence checking with DeBERTa NLI cross-encoding.

**Problems:**
1. **"Model chaining" doesn't exist in the code.** There's no chaining — models are queried independently in parallel.
2. **"Dynamic routing" doesn't exist in the code.** All available models are queried every time. There's no routing logic.
3. **"Cosine similarity" is still in the code** — it's the fallback when NLI is disabled, and it's used for consensus scoring. The bullet makes it sound like cosine was removed entirely.
4. **Too vague** — no specific tech, no numbers, no architecture details.

## What makes THIS version different

- **Transformers.js / ONNX** — local ML inference in Node.js, zero-cost, no external ML API
- **Proper layered architecture** — config → middleware → controllers → services → repositories
- **SSE streaming** — real-time progress instead of a loading spinner
- **Semantic cache** — cosine-based query deduplication
- **NLI cross-encoding** — replaced broken cosine-based evidence checking with proper entailment detection

## Rewritten bullets

### Option A — 3 bullets, detailed (preferred for resumes with space)

**LLM Assemble v2.0** | [GitHub](link) — Feb 2025 – May 2025
*Indian Institute of Information Technology, Pune*

- Built a full-stack **TypeScript/Express** LLM aggregation backend with **Transformers.js ONNX** for local ML inference (DeBERTa NLI cross-encoder, MiniLM embeddings, DistilBERT sentiment) — running three ML models directly in Node.js for zero-cost inference with no external ML API dependency.
- Designed an evidence-based scoring pipeline that queries **5 LLMs in parallel** (Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout, Qwen3 32B via `Promise.allSettled` with per-model timeouts), extracts factual claims from each response, verifies them against Wikipedia + Serper.dev web search via **NLI cross-encoding** (entailment/contradiction/neutral), and ranks candidates by `evidence × 0.5 + consensus × 0.3 + clarity × 0.2`.
- Implemented production-grade infrastructure: Zod-validated environment config, typed DTOs and error classes, **AsyncLocalStorage correlation IDs** in structured Winston logs, **SSE streaming** for real-time pipeline progress, semantic cache (MiniLM cosine > 0.92 = cache hit), SQLite persistence via Prisma, rate limiting, and graceful SIGTERM/SIGINT shutdown.

### Option B — 3 bullets, tighter

**LLM Assemble v2.0** | [GitHub](link) — Feb 2025 – May 2025

- Built a **TypeScript/Express** LLM aggregation system using **Transformers.js ONNX** to run DeBERTa NLI, MiniLM embeddings, and DistilBERT sentiment directly in Node.js — three local ML models, zero inference cost.
- Queries **5 LLMs in parallel** (`Promise.allSettled`, 15s timeouts), extracts claims, verifies each against Wikipedia/web evidence using **NLI cross-encoding**, and scores responses with a weighted formula (evidence 50%, consensus 30%, clarity 20%).
- Implemented SSE streaming for real-time progress, semantic cache (cosine > 0.92), Zod validation, correlation ID tracing via AsyncLocalStorage, and graceful shutdown — all in strict TypeScript with Prisma + SQLite persistence.

### Option C — 2 bullets, compressed

- **LLM Assemble v2.0** (TypeScript/Express, Transformers.js ONNX) — Queries 5 LLMs in parallel, verifies claims against Wikipedia/web evidence via **DeBERTa NLI cross-encoding**, scores with `evidence × 0.5 + consensus × 0.3 + clarity × 0.2`, and streams real-time progress via SSE.
- Full production architecture: Zod validation, typed errors, correlation IDs (AsyncLocalStorage), semantic cache (cosine > 0.92), Winston structured logging, Prisma/SQLite persistence, rate limiting, and graceful shutdown.

---

## Why these are better than the old bullets

| Problem in original | Fix in new version |
|---|---|
| "Model chaining" claim (doesn't exist) | "5 LLMs in parallel via Promise.allSettled" — verifiable |
| "Dynamic routing" claim (doesn't exist) | Dropped — replaced with the real architecture (scoring pipeline) |
| No mention of ONNX/Transformers.js | "Transformers.js ONNX" is the key technical differentiator |
| No architecture details | Names specific patterns: AsyncLocalStorage, Zod, Prisma, SSE |
| No scoring formula | States the exact formula and weights |

## Words to keep / avoid

**Keep:**
- "Transformers.js ONNX" — specific, impressive, unusual for Node.js backends
- "DeBERTa NLI cross-encoder" — specific model name, shows you know what NLI is
- "Promise.allSettled" — specific JavaScript API, shows you understand error handling
- "AsyncLocalStorage" — Node.js-specific, shows deep runtime knowledge
- "cosine > 0.92" — specific threshold, shows it's not a buzzword
- "evidence × 0.5 + consensus × 0.3 + clarity × 0.2" — the actual formula
- "SSE streaming" — specific protocol choice over WebSocket
- "5 LLMs" — specific count, not "multiple"

**Avoid:**
- "Model chaining" — it's not what happens
- "Dynamic routing" — there's no routing logic
- "Novel" or "state-of-the-art" — it's an aggregation system, not a research breakthrough
- "Highly accurate" — you haven't measured accuracy against a ground truth
- "AI-powered" — everything here is ML-powered, the word is filler
- "Robust pipeline" — say what makes it robust (Zod, error classes, timeouts) or skip

## The 30-second pitch (practice this)

> "LLM Assemble queries 5 AI models in parallel, then verifies their answers against real evidence. It extracts factual claims from each response, looks them up on Wikipedia and web search, then uses a DeBERTa NLI cross-encoder to check if the evidence actually supports each claim — not just word overlap, but real semantic entailment. Each response gets a composite score — evidence, consensus, and clarity — and the best one is returned. The whole thing streams progress to the frontend via SSE so the user sees each step in real-time. All three ML models run locally in Node.js via Transformers.js ONNX, so there's zero inference cost."

## ATS / keyword coverage

- TypeScript, Express.js, Node.js
- NLP, NLI, Natural Language Inference, DeBERTa, cross-encoder
- Transformers.js, ONNX, machine learning inference
- Sentence embeddings, MiniLM, cosine similarity
- Sentiment analysis, DistilBERT
- REST API, Server-Sent Events, SSE, streaming
- Prisma, SQLite, database
- Zod, validation, schema
- Winston, structured logging, correlation IDs
- Rate limiting, authentication, Bearer token, security
- LLM, multi-model, aggregation, Gemini, Llama, GPT, Qwen
- Wikipedia API, Serper.dev, web search
- Promise.allSettled, AsyncLocalStorage, graceful shutdown
