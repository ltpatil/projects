# LLM Assemble — Resume Bullets (Old vs. New)

## What was wrong with your original bullets

**Original:**
> - Designing a comprehensive framework to assemble and orchestrate multiple Large Language Models (LLMs) for complex tasks.
> - Implementing advanced model chaining and prompting strategies to enhance response accuracy and context retention.
> - Engineered a dynamic routing mechanism to select optimal models for specific sub-tasks, balancing performance with computational cost.

**Problems:**
1. **Vague verbs + vague objects.** "Assemble and orchestrate" for "complex tasks" — nothing concrete. An interviewer can't picture what you built.
2. **"Model chaining and prompting strategies"** — this *isn't actually what the project does.* You don't chain models (feed output of one into another). You query them in parallel and cross-verify. Describing it as chaining is wrong and would trip you up in an interview.
3. **"Dynamic routing mechanism"** — also not what you built. Your system queries ALL 5 models every time (unless they timeout), then scores and picks a winner. There's no router selecting models per-subtask. This bullet would get you destroyed if probed.
4. **No numbers, no stack, no outcome, no problem statement.**

## Rewritten bullets (honest, specific, defensible)

Pick the variant that fits your resume's space constraints.

---

### Option A — 3 bullets, ~detailed (fits current layout)

**LLM Assemble v2.0** | GitHub | Live Demo — Aug 2025 – Dec 2025
*Indian Institute of Information Technology, Pune — MTech Thesis*

- Built an **evidence-verified multi-LLM aggregation system** that queries 5 models (Gemini 2.5 Flash, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout, Qwen3 32B) in parallel via `asyncio.gather`, scores each response against Wikipedia + live web evidence, and returns the most trustworthy answer with transparent sub-scores.
- **Replaced V1's cosine-based fact-checking with a DeBERTa cross-encoder NLI classifier** after discovering cosine similarity failed on negation (e.g., "sky is blue" vs "sky is NOT blue" scored high); NLI correctly returns entailment / contradiction / neutral, fixing the core scoring bug.
- Engineered the full stack end-to-end in Python/FastAPI + React 19: **FAISS semantic cache** (cosine ≥ 0.92) for paraphrase-aware caching, **SSE streaming** for real-time progress updates during the 15-20s pipeline, **Serper.dev fallback** when Wikipedia lacks coverage, rate limiting (SlowAPI), bearer-token auth, and SQLite-backed query history.

---

### Option B — 3 bullets, tighter (if space is cramped)

**LLM Assemble v2.0** | GitHub | Live Demo — Aug 2025 – Dec 2025
*Indian Institute of Information Technology, Pune — MTech Thesis*

- Designed and built a multi-model LLM aggregation system in Python/FastAPI + React that queries **5 LLMs in parallel** (Gemini, Llama 3.3 70B, GPT-OSS 120B, Llama 4 Scout, Qwen3), cross-verifies each response against Wikipedia and live web search, and returns the highest-scoring answer with sub-score transparency.
- Diagnosed and fixed V1's scoring flaw on negated claims by **replacing cosine-similarity evidence checks with a DeBERTa cross-encoder NLI model** that classifies evidence as entailment / contradiction / neutral; redesigned the weighted scoring formula (evidence 0.5, consensus 0.3, clarity 0.2).
- Added a **FAISS semantic cache** (IndexFlatIP, 0.92 cosine threshold) for paraphrase-aware lookups, **Server-Sent Events streaming** for live pipeline progress, and a Wikipedia → Serper.dev fallback chain to handle claims with no encyclopedic coverage.

---

### Option C — Single compressed bullet (fallback if the resume is 1 page max)

- **LLM Assemble v2.0** — Built a FastAPI + React system that queries 5 LLMs (Gemini, 3×Llama, Qwen3) in parallel, scores each answer against Wikipedia/Serper evidence using a DeBERTa NLI cross-encoder, and returns the most trustworthy answer. Includes a FAISS semantic cache (0.92 threshold), SSE-streamed progress, and SQLite-backed query history. Rebuilt from V1 to fix a scoring flaw where cosine similarity treated "X is true" and "X is not true" as near-identical.

---

## Why these are better — point by point

| Problem in original | Fix in new version |
|---|---|
| "Assemble and orchestrate multiple LLMs" | Names the exact 5 models + says they run in parallel |
| "Complex tasks" (undefined) | States the actual purpose: aggregate, verify against evidence, return trustworthy answer |
| "Model chaining" (wrong) | Removed — replaced with "parallel querying + cross-verification" which is what you actually do |
| "Dynamic routing mechanism" (doesn't exist) | Removed — replaced with the real scoring/selection mechanism |
| No concrete tech | Names FastAPI, React 19, FAISS, DeBERTa cross-encoder, NLI, Serper, SSE, SlowAPI |
| No V1 → V2 story | Captures the engineering maturity narrative: you built V1, diagnosed its flaw, rebuilt V2 |
| No measurable anchor | Threshold numbers (0.92, 0.5 weights), model sizes, concrete pipeline timing |

## Words to keep / words to avoid

**Keep using (specific, defensible):**
- "DeBERTa cross-encoder NLI classifier"
- "FAISS IndexFlatIP"
- "Server-Sent Events"
- "asyncio.gather parallel querying"
- "Wikipedia → Serper.dev fallback chain"
- "evidence / consensus / clarity weighted scoring"

**Avoid (vague or not accurate to your code):**
- "Model chaining" — you don't chain
- "Dynamic routing" — you don't route
- "Intelligent selection" — it's a weighted-sum argmax, not magic
- "Advanced prompting strategies" — your system prompt is a fixed string
- "Orchestration framework" — overclaiming scope
- "Optimized for performance" — V2 is actually *slower* than V1; this would invite disaster

## ATS / keyword coverage check

If the job targets AI/ML or LLM infra, the new bullets hit:
- LLMs, Gemini, Llama, GPT-OSS, Qwen
- NLI, cross-encoder, DeBERTa, Wikipedia, web search
- FastAPI, Python, React, async
- FAISS, vector similarity, semantic cache, embeddings
- Server-Sent Events, streaming, rate limiting, auth
- MTech thesis, research, evaluation

## Delivery tips for the interview

1. **Lead with the problem, not the tech.** Interview opener: "LLMs hallucinate. I built a system that queries 5 of them in parallel, cross-checks their claims against Wikipedia and web search using NLI, and returns the most trustworthy answer."
2. **Volunteer the V1→V2 story early.** It's your strongest narrative. "The interesting part is that V1 had a scoring flaw I discovered post-ship, and I rebuilt the evaluation layer to fix it."
3. **Mention weaknesses before they ask.** "The tradeoff was latency — V2 is 15-20s where V1 was under a second, because I'm running NLI on every claim-evidence pair. Worth it for the correctness win in my opinion, but real-time would need a smaller NLI model or a classifier trained on my domain."
4. **End on what you'd do next.** "If I iterated again, my top priorities would be: replacing the DistilBERT-sentiment clarity signal with a real response-quality model, adding a fine-tuned claim extractor, and moving the cache to Redis for multi-worker sharing."
