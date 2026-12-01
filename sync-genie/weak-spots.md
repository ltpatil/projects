# Sync-Genie — Weak Spots (Attack Surface)

Every weakness in the project. See them before interviewers do.

**Principle (same as LLM Assemble):** never defend a weak spot. Acknowledge honestly, name the tradeoff, describe the fix. Maturity beats perfection.

---

## 1. The code editor is NOT collaboratively real-time

**The problem:** Despite the "collaborative code editor" framing, the code editing itself is single-user-per-tab. Two users editing the same file will overwrite each other silently — last write wins on blur.

**Why it exists:** True collaborative editing needs a CRDT (Yjs, Automerge) or operational transform (ShareDB). That's a major piece of software I didn't build.

**How to respond:** "Fair — the editor isn't truly collaborative. The chat is real-time, the fileTree updates broadcast via Socket.IO when the AI scaffolds. But character-level edits between two users are a last-write-wins race. The fix is Yjs integrated over Socket.IO as the transport — each file becomes a CRDT document. It's the biggest missing feature."

---

## 2. `/ai/get-result` route has NO authentication

**The problem:** `ai.routes.js` does not wrap the route in `authMiddleware.authUser`. Anyone hitting `GET /ai/get-result?prompt=...` can drain your Gemini quota. No auth, no rate limit, query-string prompt.

**How to respond:** "Real oversight — the Socket.IO `@ai` flow goes through authenticated connections, but the REST fallback route doesn't. One-line fix: add `authMiddleWare.authUser` to the router."

---

## 3. Socket.IO handshake doesn't verify project membership

**The problem:** The handshake middleware validates the JWT and loads the project, but doesn't check `project.users.includes(decoded.userId)`. An authenticated user who knows a valid `projectId` can join any project's room and listen for messages.

**How to respond:** "Security gap. The middleware loads the project but doesn't verify membership. I should add `if (!project.users.map(String).includes(decoded.userId)) return next(new Error('Not authorized'))` after the JWT verify. Priority fix for any productionization."

---

## 4. Password minimum is 3 characters

**The problem:** `body('password').isLength({ min: 3 })` in both register and login routes. Completely inadequate.

**How to respond:** "Dev-convenience value that leaked into the codebase. Production rule would be min 8, complexity requirements, rate-limited login attempts, and ideally a haveibeenpwned.com check to reject known-breached passwords."

---

## 5. `logoutController` doesn't await the Redis set

**The problem:**
```javascript
redisClient.set(token, 'logout', 'EX', 60 * 60 * 24);
res.status(200).json({ message: 'Logged out successfully' });
```
No `await`. If Redis is slow or down, the response says "logged out" but the blacklist might not have been written. The token stays valid until natural expiry.

**How to respond:** "Bug — missing `await`. Low-impact because the token still expires in 24h, but correctness-wise, the logout promise hasn't been kept. Trivial fix: `await redisClient.set(...)`."

---

## 6. Auth middleware crashes on missing Authorization header

**The problem:**
```javascript
const token = req.cookies.token || req.headers.authorization.split(' ')[ 1 ];
```
If `req.headers.authorization` is undefined, `.split(' ')[1]` throws on accessing `.split` of undefined. The outer try/catch catches it and returns 401, but the error is opaque.

**How to respond:** "Fragile code. Safer: `const authHeader = req.headers.authorization; if (!authHeader?.startsWith('Bearer ')) return res.status(401).send(...); const token = authHeader.slice(7);`. Small hardening task."

---

## 7. Password validation on login uses email format check

**The problem:** `body('password').isLength({ min: 3 })` is the only check. Fine for register (since we're creating). But on login, validating password length is pointless — if it's invalid, the bcrypt compare will fail anyway. More importantly, these validators reveal whether it was email OR password that failed, giving attackers information. Actually, let me re-check: the controller responds with `'Invalid credentials'` regardless. So the validator protects against malformed input reaching bcrypt, not against info leakage. Still, the `{ min: 3 }` is dev-convenience.

**How to respond:** "Validator checks are structural (format, length), bcrypt compare does the cryptographic check. The min:3 rule is just a dev value that stuck around."

---

## 8. The code editor is a contentEditable hack

**The problem:** `<code contentEditable dangerouslySetInnerHTML={...}>` with `hljs.highlight` on every render. No undo/redo, no proper cursor preservation on re-render, no IME support, no line numbers, no auto-indent, no find-replace. And `dangerouslySetInnerHTML` is a loaded gun for XSS (mitigated here because the contents go through `hljs.highlight` which escapes, but still architecturally weak).

**How to respond:** "It's a shortcut to get syntax-highlighted editing without pulling in Monaco or CodeMirror. Works for demos. For a real editor I'd use Monaco — it's VS Code's editor component, handles all the things contentEditable misses."

---

## 9. MongoDB message array grows unbounded

**The problem:** `project.messages` is a subdocument array. Every chat message is pushed onto it. MongoDB has a 16MB document size cap — a very chatty project will hit it.

**How to respond:** "Architectural limitation. For small projects (hundreds of messages) the inline subdoc is efficient. For heavy usage, break messages into a separate collection with `projectId` foreign key and timestamp-paginate in the frontend. Schema migration, not code logic."

---

## 10. No rate limiting anywhere

**The problem:** No `express-rate-limit`, no per-user quotas, no throttling on `@ai`. A malicious or buggy client can spam chat messages and drain Gemini quota.

**How to respond:** "Missing. Would add `express-rate-limit` per route, with particular emphasis on `@ai` paths. Backend quota protection should also be at the Socket.IO level — reject events that exceed a threshold per user per minute."

---

## 11. JWT in localStorage is XSS-vulnerable

**The problem:** `localStorage.setItem('token', ...)` — JavaScript can read the token. Any XSS injection steals the session.

**How to respond:** "Known tradeoff. httpOnly cookies would be more secure against XSS but require CSRF protection and complicate Socket.IO auth (which is easier with tokens). For production with real user data, I'd migrate to httpOnly cookies with CSRF tokens."

---

## 12. Project name global uniqueness

**The problem:** The Mongoose schema has `name: { unique: true }`. Two different users can't both have a project called 'my-app'. Should be scoped per user.

**How to respond:** "Schema choice that doesn't scale. Right move is a compound unique index on `(name, ownerUserId)`. For multi-user ergonomics, names should only be unique per owner."

---

## 13. No pagination on messages / projects / users

**The problem:** `GET /projects/all` returns everything. `GET /users/all` returns every user in the system. `GET /projects/get-project/:id` returns the full messages array.

**How to respond:** "No pagination. At small scale it's fine; at 10k users, `GET /users/all` for the add-collaborator modal becomes a 5MB response and a typeahead search is required instead."

---

## 14. No input length caps

**The problem:** Prompts, messages, project names — nothing caps length at the validator level. A 10MB project name would pass `body('name').isString()`.

**How to respond:** "Should add `Field.isLength({ max: ... })` everywhere. Quick fix."

---

## 15. `cookieParser` is mounted but never used

**The problem:** `app.use(cookieParser())` is in `app.js` and the auth middleware reads `req.cookies.token`, but the frontend never sends cookies — all auth goes via the `Authorization` header. Dead code path.

**How to respond:** "Legacy from an earlier iteration when I considered cookie-based auth. Harmless but dead. Could delete."

---

## 16. No graceful shutdown

**The problem:** The server doesn't handle SIGTERM/SIGINT. On a restart, active Socket.IO connections just drop. Persistent MongoDB/Redis connections aren't closed cleanly.

**How to respond:** "Missing. For production I'd wire up `process.on('SIGTERM', ...)` to stop accepting new connections, emit a 'server restarting' event to existing sockets, drain in-flight requests with a timeout, then close MongoDB and Redis clients."

---

## 17. No tests

**The problem:** Zero tests.

**How to respond:** "Project was built on a course timeline, productionization wasn't the goal. If I were rebuilding: unit tests on the flatten/buildTree pair with edge cases, integration test for the full register→login→create-project→send-message flow, contract tests against mocked Gemini responses for malformed JSON, end-to-end tests with Playwright for the runProject WebContainer flow."

---

## 18. No CSRF protection on cookies (if you migrate to them)

**The problem:** Prophetic — if you ever switch from localStorage JWT to httpOnly cookies, you need CSRF tokens because cookies auto-attach to cross-origin requests.

**How to respond:** "Not an issue today because auth is header-based. But would be required if I migrated to httpOnly cookies, which is the recommended move for XSS protection."

---

## 19. Socket.IO `disconnect` handler is empty

**The problem:** On disconnect, the server just `socket.leave(socket.roomId)`. No notification to remaining room members ("Alice left"), no cleanup of any user-specific server state, no analytics event.

**How to respond:** "Minimal handler. A richer implementation would broadcast a 'user-left' event to the room and potentially a 'typing status' cleanup. Not a bug, just a feature gap."

---

## 20. Error handling is inconsistent across controllers

**The problem:** Some controllers return 400 for all errors; some return 500; some return the raw error message; some return `{ error: ... }`. Not standardized.

**How to respond:** "Controllers were written at different times and I didn't refactor for consistency. For production I'd centralize with an Express error-handler middleware: `app.use((err, req, res, next) => { res.status(err.status || 500).json({ error: err.message }) })`, throw from controllers, single source of truth for response shape."

---

## 21. `runProject` can race if user double-clicks Run

**The problem:** The guard is `if (!webContainer || isRunning) return`. Between checking and setting, a double-click might race (React batches; unclear whether two handlers would both pass). Probably fine in practice because React 18 batches state updates, but the guard logic is checking state that's async.

**How to respond:** "Relies on React batching. A stricter implementation would track a `runningRef` via `useRef` and guard on that, which is synchronous. Haven't seen this race in practice but it's a theoretical concern."

---

## 22. No CORS restriction on AI response content

**The problem:** If a future Gemini response includes a URL that's blocked by the browser's CORS policy, WebContainer's fetch to that URL will fail silently. No surface feedback to the user.

**How to respond:** "WebContainer can only fetch CORS-enabled resources. A package.json with a private npm registry URL wouldn't install. In practice this means generated projects must use public npm — which the AI tends to do, but there's no validation."

---

## 23. Dead "update file tree only through blur" UX gap

**The problem:** Edits aren't saved until the user clicks away from the editor. Users who hit Ctrl+S (instinctive) trigger browser save-page instead — no feedback, no save.

**How to respond:** "UX gap. Should handle Ctrl+S with `e.preventDefault()` to trigger save, and ideally auto-save on a debounced interval. Currently, blur-only means users can lose work if they close the tab mid-edit."

---

## 24. No way to view raw AI responses

**The problem:** If Gemini returns malformed JSON, the server silently skips the fileTree update. The user sees the chat message (with whatever text Gemini included) but has no way to see the raw response or debug.

**How to respond:** "For debugging, I'd add a `rawResponse` field to the AI message and a dev-mode toggle in the UI to show it. Right now I rely on server logs."

---

## Pre-interview audit checklist

Before any interview where you'll talk about Sync-Genie:

- [ ] **Verify the live demo works**: register a new account, create a project, send `@ai hello`, confirm AI responds.
- [ ] **Run the `@ai create an express server` flow end-to-end**: confirm fileTree generates, Run works, iframe shows the running server.
- [ ] **Check `.env` files are NOT committed** (`git status` should not list `backend/.env` or `frontend/.env`).
- [ ] **Verify `.env.example` has no real keys.**
- [ ] **Test login/logout cycle**: log in, log out, confirm the old token is rejected on next request.
- [ ] **Have answers ready for the three biggest weaknesses**: (1) code editor not collaborative, (2) /ai route not auth'd, (3) Socket.IO handshake doesn't check membership.
- [ ] **Warm up Gemini**: free-tier quotas reset but first-call latency can spike. Do one call 10 minutes before the interview.

---

## The meta-lesson

For both LLM Assemble and Sync-Genie, the strongest interview posture is: "I built X. Here's what's good. Here's what's weak, and I know exactly why it's weak, and here's what I'd change for production." That combination — executed ambition plus articulate self-critique — is what separates mid-level and senior engineers at interview.
