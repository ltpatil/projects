# LLM Assemble (Node/TypeScript) — Overview

## The one-sentence pitch

LLM Assemble is a multi-model LLM aggregation system — a TypeScript/Express backend that queries up to 5 AI models in parallel (Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout 17B, Qwen3 32B), extracts factual claims from each response, verifies them against Wikipedia and web search evidence using a DeBERTa NLI cross-encoder running locally via ONNX, scores each candidate on evidence + consensus + sentiment clarity, and streams the ranked result to a React/Chakra UI frontend via Server-Sent Events.

## What it actually does — end-to-end

```
User types a question in the React UI
   ↓
Frontend sends POST /api/aggregate/stream with Bearer token
   ↓
Backend auth middleware validates the token
   ↓
Zod validates the request body ({ prompt: string })
   ↓
Semantic cache check: embed the prompt → cosine similarity against cached entries
   If > 0.92 → return cached result immediately via SSE
   ↓
Query up to 5 LLMs in parallel (Promise.allSettled with per-model timeouts):
   - Google Gemini 2.5 Flash (Google AI Studio)
   - Llama 3.3 70B (Groq)
   - GPT-OSS 120B (Groq)
   - Llama 4 Scout 17B (Groq)
   - Qwen3 32B (Groq)
   Each query streams SSE progress events to the frontend
   ↓
For each response that comes back:
   1. Extract factual claims (sentence tokenizer + heuristic filter)
   2. Search Wikipedia for each claim (3 pages, 5 sentences each)
   3. If Wikipedia returns nothing → fall back to Serper.dev web search
   4. Verify each claim against evidence snippets:
      - NLI mode: DeBERTa cross-encoder classifies [evidence, claim] → entailment/contradiction/neutral
      - Fallback: cosine similarity with all-MiniLM-L6-v2 embeddings
   5. Compute evidence score from entailment ratios and contradiction penalties
   6. Compute consensus score (cosine similarity of this response's embedding vs all others)
   7. Compute clarity score (DistilBERT sentiment → POSITIVE maps to high clarity)
   8. Final score = evidence × 0.5 + consensus × 0.3 + clarity × 0.2
   ↓
Sort candidates by final score, pick winner
   ↓
Store in semantic cache (in-memory, cosine-based lookup, 1h TTL)
   ↓
Persist to SQLite via Prisma (prompt, winner, scores, evidence, all candidates)
   ↓
Send final SSE event with full result to frontend
   ↓
Frontend renders: winner card with score ring, evidence snippets,
   all candidates with expandable details, confidence badge
```

## The problem it solves

**Problem:** You ask ChatGPT a factual question. It gives you an answer. How confident should you be? You don't know. The model doesn't tell you. And if it's wrong, it's confidently wrong.

**Solution:** Query multiple models. Cross-verify their claims against external evidence (Wikipedia, web search) using NLI — not just word overlap. Score each response. Show the user which answer is most likely correct AND how confident the system is.

**The V1→V2 insight:** V1 used cosine similarity for evidence checking — "sky is blue" vs "sky is not blue" would score HIGH because the words overlap. That's fundamentally broken. V2 replaced it with NLI cross-encoding (DeBERTa), which actually understands entailment vs contradiction.

## What makes this project non-trivial

1. **Local ML inference in Node.js.** Three ONNX models running via Transformers.js: NLI cross-encoder (DeBERTa), sentence embeddings (MiniLM), sentiment analysis (DistilBERT). No external ML API calls — zero inference cost.
3. **NLI-based fact verification.** A cross-encoder that receives `[evidence, claim]` pairs and classifies them as entailment/contradiction/neutral — semantically correct unlike cosine similarity.
4. **SSE streaming.** The backend streams progress events in real-time so the frontend shows each step (querying models, verifying evidence, scoring) instead of a dead spinner.
5. **Semantic cache.** Embed prompts with MiniLM, compare with cosine similarity. If a new question is semantically similar (>0.92) to a cached one, skip re-querying all 5 models.
6. **Clean TypeScript architecture.** Zod validation, typed DTOs, custom error classes with status codes, centralized error handler, correlation IDs via AsyncLocalStorage, structured logging with Winston + daily rotation, graceful shutdown.
7. **Multi-provider LLM integration.** Separate SDK clients for Google Generative AI, Groq, OpenAI, and Anthropic — all with timeouts and null-safety for missing API keys.
8. **Rate limiting.** `express-rate-limit` on all API routes — 10 requests per minute per client.

## Tech stack

### Backend
| Component | Tech | Why |
|---|---|---|
| Runtime | Node.js 18+ | Single runtime for both API and ML inference |
| Language | TypeScript 5.7 (strict mode) | Type safety across the full codebase |
| Framework | Express 5 | Standard, mature, good middleware ecosystem |
| ML Inference | Transformers.js (`@xenova/transformers`) + ONNX | Run DeBERTa, MiniLM, DistilBERT directly in Node — local inference |
| NLI Model | `Xenova/nli-deberta-v3-small` | Cross-encoder for entailment/contradiction/neutral classification |
| Embeddings | `Xenova/all-MiniLM-L6-v2` | 384-dim sentence embeddings for consensus + cache |
| Sentiment | `Xenova/distilbert-base-uncased-finetuned-sst-2-english` | Clarity proxy via sentiment analysis |
| DB | SQLite via Prisma | Lightweight, zero-config, embedded. Prisma gives type-safe queries |
| Validation | Zod | Runtime schema validation with TypeScript inference |
| Logging | Winston + daily-rotate-file | Structured JSON logs with correlation IDs, compressed daily rotation |
| Security | Helmet + CORS + Bearer token auth + rate limiting | Production-grade hardening |
| Evidence | Wikipedia API + Serper.dev (web search fallback) | Two evidence sources with graceful degradation |
| LLM Providers | Google Generative AI, Groq SDK, OpenAI SDK, Anthropic SDK | 4 provider SDKs, 5+ models |

### Frontend
| Component | Tech | Why |
|---|---|---|
| Framework | React 19 + Vite 7 | Modern, fast HMR |
| UI | Chakra UI v2 | Component library with semantic tokens + light/dark mode |
| Animations | Framer Motion | Smooth transitions for progress steps and results |
| Icons | Chakra Icons + Lucide React | Consistent icon sets |
| HTTP | fetch (native) for SSE, Axios for REST | SSE needs ReadableStream; Axios for simple GET/DELETE |

## Your role and context

- **Solo project**, MTech thesis at IIIT Pune
- **Duration**: Feb 2025 – May 2025
- **Scope**: full-stack (TypeScript backend with local ML inference + React frontend)

## What's impressive (talking points)

1. **Transformers.js for local inference.** Most Node.js backends call remote ML APIs. You run three ONNX models locally — DeBERTa, MiniLM, DistilBERT — which means zero inference cost and no external ML dependency.
2. **NLI cross-encoding vs cosine similarity.** You understood why cosine-based evidence checking was fundamentally broken (can't detect negation) and replaced it with the correct tool (NLI).
3. **SSE streaming with real-time progress.** Not just a loading spinner — the frontend shows each model being queried, each evidence check, each scoring step. Professional UX.
4. **Layered TypeScript architecture.** Config → Validators → Middleware → Controllers → Services → Repositories → DB. Proper separation of concerns with typed boundaries at each layer.
5. **Correlation IDs via AsyncLocalStorage.** Every request gets a UUID, propagated through all async operations via Node.js AsyncLocalStorage. Logs are traceable end-to-end.
6. **Graceful shutdown.** SIGTERM/SIGINT handlers close the HTTP server and disconnect Prisma cleanly. Production-ready.

## What's weak (anticipate these)

1. **Semantic cache is in-memory.** Process restart = cache lost. For production, Redis with vector similarity or a vector DB.
2. **"Clarity" via sentiment is a stretch.** DistilBERT sentiment (positive/negative) as a proxy for response quality is the weakest signal. An assertive wrong answer scores higher than a hedging correct one.
3. **No tests.** Zero unit tests, zero integration tests.
4. **Claims extraction is heuristic-based.** Sentence tokenization + length filter + question-word filter. No NLP parsing, no dependency tree analysis. Will miss embedded claims and compound sentences.
5. **Evidence retrieval is sequential per claim.** Each claim's Wikipedia search + NLI verification runs sequentially inside the claim loop. Parallelizing would cut latency.
6. **15-20 second response time.** 5 parallel model calls + sequential evidence retrieval + NLI scoring = slow.
7. **`stripThinkTags` is a regex hack.** Removes `<think>...</think>` from model responses (Qwen3 emits these). Fragile — nested tags or malformed tags break it.
8. **Scoring weights are hardcoded.** 0.5/0.3/0.2 for evidence/consensus/clarity. No empirical tuning, no A/B testing.
9. **Free-tier models only.** The quality ceiling is limited by Groq's free tier. Paid models (GPT-4o, Claude 3.5) would produce significantly better results.
10. **Error classes use `implements` not `extends Error`.** `AppError extends Error` at the interface level, but the concrete classes only `implement` it — no runtime prototype chain. The error handler works correctly (checks `'statusCode' in err`), but `instanceof Error` is false and stack traces aren't captured. Acceptable tradeoff for this project's scale.
