# Sync-Genie — Resume Bullets (Old vs. New)

## What was wrong with your original bullets

**Original:**
> - Built a real-time collaborative code editor where multiple users can chat, generate code via Google Gemini AI, and run projects directly in the browser.
> - Implemented Socket.IO for live messaging, WebContainer API for in-browser Node.js execution, and JWT auth with Redis token blacklisting.

**Problems:**
1. **"Real-time collaborative code editor"** — this overclaims. The chat is real-time. The code editor is *not* real-time collaborative; it's single-user per-tab with async fileTree sync. An interviewer who knows operational transforms or CRDTs will ask "oh, so what CRDT did you use?" and you'll be caught.
2. **Bullet 2 is a tech checklist.** "Socket.IO, WebContainer, JWT, Redis" — so what? Lists don't show decisions or tradeoffs.
3. **No hook, no scale, no impact** — no indication this is deployed, no user numbers, no "why this was hard."
4. **Missing what's actually impressive** — you skipped the JSON-schema-output prompting, the Socket.IO handshake auth, the COEP/COOP deployment knowledge, the flatten/buildTree transformation pair, and the server-side AI fan-out pattern. Those are the interesting bits.

## Rewritten bullets

### Option A — 3 bullets, detailed (preferred)

**Sync-Genie: Collaborative AI Code Workspace** | GitHub | [Live Demo](https://sync-genie.vercel.app) — Jan 2025 – Apr 2025
*Indian Institute of Information Technology, Pune*

- Built a **full-stack MERN + Socket.IO workspace** where teammates share projects, chat in real-time, invoke Google Gemini with `@ai` to scaffold entire fileTrees via JSON-mode prompting, and execute the resulting Node.js code **directly in the browser using WebContainer API** (WASM-based Node runtime) with live npm install, terminal output, and iframe preview.
- Engineered authentication end-to-end: **JWT-based REST auth** with an Axios interceptor, **JWT handshake auth on Socket.IO** (verified before connection, with `projectId` validated as a MongoDB ObjectId), and **Redis-backed token blacklisting** with 24h TTL matched to JWT expiry — so logout actually invalidates stateless tokens instead of just clearing localStorage.
- Designed the AI integration as structured JSON output (`responseMimeType: "application/json"` + few-shot schema examples in the system prompt) so Gemini emits `{ text, fileTree, buildCommand, startCommand }` that the server persists atomically with the chat message and fans out to all project collaborators; configured Vercel COEP/COOP headers to satisfy WebContainer's `SharedArrayBuffer` requirements in production.

### Option B — 3 bullets, tighter

**Sync-Genie** | GitHub | [Live Demo](https://sync-genie.vercel.app) — Jan 2025 – Apr 2025
*Indian Institute of Information Technology, Pune*

- Built a collaborative coding workspace in **MERN + Socket.IO + WebContainer API** where teams chat in real-time, generate full project fileTrees via Google Gemini (`@ai` command, JSON-mode prompting), and run the resulting Node.js apps directly in the browser with live terminal output and an iframe preview.
- Implemented **JWT auth across REST and Socket.IO** (handshake-level verification), with **Redis-backed token blacklisting** (24h TTL matching JWT expiry) so logout actually invalidates stateless tokens — closing a security gap common to naive JWT systems.
- Designed the AI fileTree flow end-to-end: Gemini emits structured JSON via `responseMimeType: "application/json"` and schema few-shots, server persists the AI response and fileTree atomically then fans out to all project members via Socket.IO rooms, frontend flattens the nested tree for the explorer UI and mounts the nested form into WebContainer for execution.

### Option C — Compressed (single line per bullet, 2 bullets)

- **Sync-Genie** (MERN + Socket.IO + WebContainer API) — Collaborative workspace where teams chat in real-time, scaffold full Node.js projects via Gemini AI in JSON mode, and execute them in-browser with live terminal output & iframe preview; deployed on Vercel with COEP/COOP headers required for WebContainer's SharedArrayBuffer.
- Engineered JWT auth across REST and Socket.IO handshake, with **Redis token blacklisting** (24h TTL matching JWT expiry) to make logout actually revoke stateless tokens, and an Axios interceptor that auto-attaches Bearer tokens.

---

## Why these are better

| Problem in original | Fix in new version |
|---|---|
| "Real-time collaborative code editor" overclaims | Now says "workspace where teammates share projects, chat in real-time" — chat is real-time; code editing is not, and the bullets don't claim otherwise |
| "Socket.IO, WebContainer, JWT, Redis" tech list | Each technology is tied to a *decision or capability*: handshake auth, WASM Node, token blacklisting |
| No hook | Leads with WebContainer API (the interesting + unusual choice) and JSON-mode Gemini prompting (real prompt-engineering signal) |
| No deployment signal | Mentions COEP/COOP for Vercel — shows you deployed and debugged real production issues |
| Missing the "why it's non-trivial" | Calls out *why* JWT blacklisting matters (stateless tokens don't invalidate on logout) |

## Words to keep / words to avoid

**Keep using:**
- "WebContainer API" (specific and impressive)
- "JWT handshake auth on Socket.IO"
- "Redis token blacklisting with TTL matching JWT expiry"
- "JSON-mode prompting" or "structured JSON output"
- "COEP/COOP headers" (signals deployment experience)
- "Axios interceptor for Bearer token injection"
- "Socket.IO rooms"

**Avoid:**
- "Real-time collaborative code editor" (the editor isn't collaborative-live)
- "Google Docs for code" (same overclaim)
- "AI pair programming" (vague and overused)
- "Scalable" / "robust" / "enterprise-grade" (filler words; claim is unsupported)

## ATS / keyword coverage

For full-stack / MERN roles:
- MERN, MongoDB, Mongoose, Express, React, Node.js
- Socket.IO, WebSocket, real-time communication
- JWT, bcrypt, authentication, authorization
- Redis, caching, session management
- Google Gemini, AI integration, prompt engineering
- WebContainer API, WebAssembly, browser runtime
- Vite, TailwindCSS, React Router, Axios
- Vercel, deployment, COEP/COOP, SharedArrayBuffer

## Delivery tips for the interview

1. **Lead with WebContainer.** It's the most unusual choice in the project. Opening line: "It's a browser-based collaborative coding workspace — teams share a project, chat, and use AI to scaffold code, but the interesting bit is they execute the Node.js code directly in the browser using WebContainer, StackBlitz's WASM-compiled Node.js runtime."

2. **Volunteer the security story.** When the interviewer asks about auth, say: "JWT with Redis blacklisting — the reason I added Redis is that without it, JWT logout is theater. Stateless tokens don't invalidate when a user logs out; they just expire on schedule. The Redis blacklist gives me real revocation." That's a technical maturity signal.

3. **Don't claim live code collaboration.** If asked "so the code edits in real-time across users?" — say honestly: "The chat is real-time, and the fileTree updates broadcast via Socket.IO when the AI scaffolds. Live character-level code editing between users would need a CRDT like Yjs — I haven't built that; it's the natural next feature."

4. **End on what you'd do next.** "Top three improvements: add Yjs for live code collaboration, add rate-limiting on `@ai` to prevent quota drain, add operational transform to prevent file-overwrite races when two users edit at the same time."
