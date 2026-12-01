# Sync-Genie — Interview Q&A

Three tiers of questions, each with the answer framed the way you should actually say it.

---

## TIER 1 — Surface questions (always asked)

### Q1. "Walk me through this project."

**A.** "Sync-Genie is a browser-based collaborative coding workspace. Teams sign in, share projects, chat in real-time, and can summon a Google Gemini AI assistant by typing `@ai` in the chat — the AI scaffolds a full project fileTree. The interesting bit is that users can actually run the Node.js project directly in the browser using WebContainer, which is a WASM-compiled Node runtime from StackBlitz. It pipes `npm install` output to a terminal and exposes the running dev server through an iframe.

Stack is MERN plus Socket.IO. Auth uses JWT with Redis-backed blacklisting so logout actually invalidates stateless tokens. Deployed on Vercel with the specific COEP/COOP headers WebContainer needs for SharedArrayBuffer."

### Q2. "What was your role?"

**A.** "Solo project, Jan to April 2025 at IIIT Pune. Backend (Express + Socket.IO + Redis + MongoDB + AI integration), frontend (React + Tailwind + WebContainer), auth, deployment — all me."

### Q3. "Why did you build it?"

**A.** "Two motivations. One, I wanted hands-on experience with real-time systems — Socket.IO rooms, handshake authentication, DB+broadcast patterns. Two, I wanted to try WebContainer because running Node.js in the browser felt like magic and I wanted to understand how it actually works. The AI-scaffolding layer came together because it made the 'try it instantly' story better — you can go from blank project to running Express server in two chat messages."

### Q4. "What's the tech stack?"

**A.** "Backend is Node.js with Express, MongoDB via Mongoose ODM, Socket.IO for real-time, ioredis for the JWT blacklist, the Google Generative AI SDK for Gemini 2.5 Flash, JWT + bcrypt for auth, express-validator for request validation.

Frontend is React 18 + Vite, TailwindCSS for styling, React Router 7, Axios with a request interceptor that auto-attaches the Bearer token, socket.io-client, highlight.js for syntax highlighting, markdown-to-jsx for AI response rendering, and `@webcontainer/api` for the in-browser runtime."

### Q5. "How does a message flow end-to-end?"

**A.** "User types in the chat input, hits Enter. Optimistic update appends to local state. Socket client emits `project-message`. Server's Socket.IO handler does three things: pushes the message to MongoDB under the project's `messages` array, broadcasts to other members in that project's Socket.IO room, and if `@ai` is in the message, kicks off a Gemini call. Gemini returns JSON — I persist the AI response to the project, update the fileTree if present, and emit to everyone in the room including the original sender. Clients receive the AI message, parse the JSON, update their local fileTree state, and mount the nested form into WebContainer so the generated code is immediately runnable."

### Q6. "What are you most proud of?"

**A.** "Two things. The JWT blacklisting with TTL matching the JWT expiry — it's the correct solution to 'logout doesn't invalidate stateless tokens' and it's a pattern I've now internalized. And the COEP/COOP deployment headers — I actually hit the `SharedArrayBuffer is not defined` error in production and had to track it back to cross-origin isolation. That's the kind of thing you only learn by shipping."

---

## TIER 2 — Technical deep-dive (where candidates are separated)

### Q7. "How does Socket.IO authentication work?"

**A.** "At handshake time via `io.use(...)` middleware. The middleware runs before any connection is accepted, so unauthenticated clients never get a socket at all — they're rejected during the upgrade.

The middleware reads the JWT from `socket.handshake.auth.token`, verifies it with `jwt.verify` and the shared secret, and attaches the decoded user claims to `socket.user` so every subsequent event handler has the authenticated user in scope. It also reads `projectId` from the handshake query, validates it's a MongoDB ObjectId, loads the project, and attaches it to `socket.project`. That way the connection handler can immediately do `socket.join(socket.project._id.toString())`."

### Q8. "Why JWT blacklisting? Isn't JWT supposed to be stateless?"

**A.** "That's the exact tension. JWT is stateless on purpose — the signature tells you the token is valid until expiry. But that means 'logout' is a client-side lie by default: you clear localStorage, the token still works if someone had a copy. For actual security, you need to revoke.

Redis blacklist is the pragmatic answer. On logout, I put the token in Redis with `EX 86400` — 24 hours, same as my JWT expiry. The auth middleware checks Redis on every protected request; if the token is in the blacklist, it's rejected. The 24-hour TTL means blacklist entries auto-expire at the same moment the token itself would naturally expire, so Redis doesn't bloat."

### Q9. "Why MongoDB over Postgres?"

**A.** "Mainly the fileTree. Each project stores a deeply nested object describing the file structure — which is natural in MongoDB (`type: Object`, no schema) and awkward in Postgres (either JSONB or a recursive relationship). The `messages` array as a subdocument is also a natural fit.

If I were doing analytics on messages or joining projects to users across tables, Postgres would pull ahead. For this use case — read/write nested objects, occasional lookups by user or project — MongoDB was the right call."

### Q10. "How does the AI integration produce structured output?"

**A.** "Two layers. On the SDK config, I set `responseMimeType: 'application/json'` — Gemini has a JSON mode that forces the output to be valid JSON. In the system instruction, I include two few-shot examples: one showing a full scaffolded project with `text`, `fileTree`, `buildCommand`, and `startCommand`; one showing a simple chat reply with just `text`. That teaches the model when to return a full scaffold vs. a conversational response.

Downstream, the server just does `JSON.parse(response.text())`. If fileTree is present, I set it on the project atomically with the message push. If parsing fails, I catch it and the fileTree isn't updated, but the AI response still reaches the chat."

### Q11. "Why WebContainer and not a cloud sandbox like Firecracker?"

**A.** "Scope and cost. WebContainer runs entirely in the user's browser — zero server-side compute for running code. Firecracker, Docker-based sandboxes, Lambda — all cost money per execution and need infrastructure. For a student project and a demo, WebContainer gives me the full Node.js experience with none of the server cost.

The tradeoff is that anything WebContainer doesn't support (native modules, system-level stuff) won't run. Fine for most Express and simple Node apps."

### Q12. "Explain the COEP/COOP headers you set in Vercel."

**A.** "WebContainer uses `SharedArrayBuffer` internally for its WASM Node runtime to do inter-thread communication. Post-Spectre, browsers only expose `SharedArrayBuffer` when a page is *cross-origin isolated*. That means two HTTP response headers: `Cross-Origin-Opener-Policy: same-origin` (which prevents window.opener-style cross-window attacks) and `Cross-Origin-Embedder-Policy: require-corp` (which forces all embedded subresources to opt in to being loaded).

Without both headers, `SharedArrayBuffer` is undefined and WebContainer's `boot()` fails. I learned this the hard way in production — worked fine locally, failed on Vercel until I added the headers to `vercel.json`."

### Q13. "How do you keep a chat message list in sync across multiple users?"

**A.** "Hybrid: persist + broadcast. On receiving `project-message`, the server does `projectModel.findByIdAndUpdate($push messages: ...)` to save, then `socket.broadcast.to(roomId).emit(...)` to fan out to other live clients. The sender sees their own message via an optimistic update in the client before the server even responds.

When a user opens a project, the frontend does `GET /projects/get-project/:id` which returns the full messages array from MongoDB, so late-joiners see history."

### Q14. "Why `socket.broadcast.to(...)` for user messages but `io.to(...)` for AI messages?"

**A.** "`socket.broadcast.to(room)` excludes the originating socket; `io.to(room)` includes everyone. For a user's own message, the sender already added it to their local state optimistically — so the server broadcasts only to *other* members. For the AI reply, the originating user *also* needs to see it, so we fan out to everyone in the room including the sender."

### Q15. "What's the flatten/buildTree transformation for?"

**A.** "WebContainer and MongoDB both use a nested object format for files — `{ src: { directory: { 'app.js': { file: { contents } } } } }`. But rendering that nested structure in a file explorer requires recursion and gets messy, and saving arbitrary-depth nested structures breaks cleanly in the explorer UI.

So in the frontend I flatten it to `{ 'src/app.js': { file: ... } }` — just paths as keys. Sort the keys, walk them in order, track which folders have been rendered, indent by depth. Very simple rendering code.

When I need to mount into WebContainer or save to MongoDB, I call `buildTree` to rebuild the nested form. It's a round-trip: flatten for UI, build for runtime and persistence. Two pure functions, clean separation."

### Q16. "How do you handle the WebContainer singleton lifecycle?"

**A.** "Module-scoped singleton in `config/webContainer.js`. First call to `getWebContainer()` does `await WebContainer.boot()` and caches the instance. Subsequent calls return the cached instance immediately.

In React, I keep it in both state and a ref — state drives re-renders when it's ready, but the ref is what async callbacks read, because a callback registered in `useEffect(() => {...}, [])` closes over the initial null value of the state. The ref gives callbacks a path to the current value. I sync the ref with `useEffect(() => { webContainerRef.current = webContainer }, [webContainer])`."

### Q17. "What happens when the user hits Run?"

**A.** "Seven steps. First, `webContainer.mount(buildTree(fileTree))` pushes the current files into the WebContainer VFS. Second, spawn `npm install` and pipe its stdout to a terminal state array — the terminal renders from that array. Wait for exit code zero; bail if it fails.

Third, determine the start command by reading `package.json`: prefer `scripts.start` (run `npm start`), fall back to `pkg.main` (run `node <main>`), fall back to probing common entry filenames. That way AI output that's almost-right still runs.

Fourth, if a previous run process exists, kill it. Fifth, spawn the start command, pipe its output to the terminal. Sixth, register a `server-ready` event listener — when WebContainer's internal proxy says the server is up, I get a URL. Seventh, put that URL in an iframe and show the live preview."

### Q18. "Why is the code editor not real-time collaborative?"

**A.** "Honest answer: it's out of scope for the project. True collaborative editing needs a CRDT like Yjs or operational transform like ShareDB — every keystroke has to be resolvable across conflicting concurrent edits. That's a big piece of software.

What I built is collaborative *chat* and collaborative *scaffolding*. The chat is real-time. When the AI generates a fileTree, that broadcasts to everyone. But character-level editing of the same file by two users at the same time isn't supported — I'd have to integrate Yjs, which I'd do as a follow-up."

### Q19. "Why the `contentEditable` + `dangerouslySetInnerHTML` setup for the editor?"

**A.** "It's a shortcut. I wanted syntax-highlighted text that's editable, without pulling in Monaco or CodeMirror. The tradeoff is that it's limited — no proper undo/redo, no selection preservation when the highlight re-renders, no IME support. For a demo of 'the AI generates code and you can tweak it' it works. For a real editor, I'd use Monaco. It's in the 'things I'd replace for production' list."

### Q20. "How do you prevent users from accessing projects they're not part of?"

**A.** "At two levels. The REST layer — `getProjectById`, `addUsersToProject`, `deleteProject` — all scope queries with `users: userId`, so a non-member gets 'not found' rather than a forbidden error. Same principle as row-level security in SQL.

The Socket.IO layer — the handshake middleware validates `projectId` and loads the project, but it doesn't check that the user is a member. So a malicious client could join the room and eavesdrop on messages. That's a known weak spot I'd fix by adding a membership check in the `io.use` middleware: `if (!project.users.includes(decoded.userId)) return next(error)`."

### Q21. "How does the Axios interceptor work and why use one?"

**A.** "`axios.interceptors.request.use(config => { config.headers.Authorization = 'Bearer ' + localStorage.getItem('token'); return config; })`. Every request pulls the current token from localStorage and sets the header. Components never write auth code — they just call `axios.get('/profile')` and it works.

Why the interceptor vs. passing headers manually: (a) DRY — no header code repeated everywhere, (b) if I change auth mechanism later, one place to update, (c) the interceptor reads localStorage on each request, so right after login the very next request picks up the fresh token."

### Q22. "How do you debug a Socket.IO issue?"

**A.** "Three tools. First, the Socket.IO client supports a `DEBUG=socket.io-client:*` env var that dumps every event — useful for seeing which events are being emitted and received. Second, on the server I log in the connection and event handlers. Third, the browser's network tab shows the WebSocket frames and their contents.

The bugs I've hit: (1) tokens in the wrong field — `socket.handshake.auth.token` vs `socket.handshake.query.token`, (2) missing authMiddleware causing connections to succeed when they shouldn't, (3) `socket.broadcast.to` vs `io.to` mixing up who sees what."

### Q23. "What would scaling this to 10,000 concurrent users look like?"

**A.** "Several things. One, Socket.IO needs a sticky-session-aware adapter when you have multiple server instances — Redis adapter for Socket.IO lets nodes forward events to each other. Two, MongoDB indexes — `projects.users` needs an index for the 'my projects' query to scale. Three, message pagination — currently I eager-load the whole messages array. Four, rate limiting on `@ai` so one user can't drain Gemini quota. Five, move WebContainer's booted instance-count guarding to the frontend — ensure I'm not running two WC instances per tab accidentally. Six, observability — Prometheus metrics on socket connections, message throughput, AI latency."

### Q24. "Why use `$addToSet` with `$each` for adding collaborators?"

**A.** "`$addToSet` is idempotent — if the user is already in the array, nothing happens. `$each` lets me add multiple users at once. So if someone tries to add user A (already a member) and user B (new), A is a no-op and B gets added. Clean and atomic in a single DB op."

### Q25. "What's the weakest part of this project?"

**A.** "Three things in rough order. One, the code editor isn't collaboratively live — it's a hack built on contentEditable + innerHTML. Two, the `/ai/get-result` HTTP endpoint is not authenticated; only the Socket.IO `@ai` flow is. Three, the password validator accepts three characters. All three are easily fixable but they're real gaps."

---

## TIER 3 — Trap questions (specific code-level exploits)

### Q26. "Your `/ai/get-result` route has no auth — is that intentional?"

**A.** "No, that's a bug. The Socket.IO `@ai` flow goes through the authenticated connection, but the direct HTTP `/ai/get-result?prompt=...` route doesn't check auth. Anyone hitting the API URL could drain my Gemini quota. Fix is one line — add `authMiddleware.authUser` to the router. Good catch."

### Q27. "Your Socket.IO middleware loads the project but doesn't verify the user is a member — security issue?"

**A.** "Yes. Right now any authenticated user who knows a valid `projectId` can join that project's Socket.IO room and receive messages. The fix is to add `if (!project.users.includes(decoded.userId)) return next(new Error('Not authorized'))` after loading the project. I'd bump that to priority one on a productionization pass."

### Q28. "Your password minimum is 3 characters — why?"

**A.** "No defensible reason. It was a dev-convenience value for quick testing. For production I'd enforce at least 8 characters, ideally with complexity requirements (mixed case, number, symbol), rate limiting on login attempts, and probably a haveibeenpwned check to reject known-breached passwords. Dev value leaked into the codebase."

### Q29. "Your auth middleware does `.split(' ')[1]` — what happens if there's no space?"

**A.** "It would crash on undefined access. The outer try/catch catches the error and returns a generic 401, but the error message is misleading. Safer code would be `const authHeader = req.headers.authorization; if (!authHeader?.startsWith('Bearer ')) return 401; const token = authHeader.slice(7);`. Small hardening task."

### Q30. "Your logoutController doesn't `await` the Redis set — is that intentional?"

**A.** "Nope, that's a bug. If Redis is slow or down, the response returns 'logged out' to the user but the blacklist write might not have completed. In extreme cases — Redis connection dies — the write silently fails and the token stays valid until its natural expiry. Fix: `await redisClient.set(token, 'logout', 'EX', 60*60*24)`. Small change, important for correctness."

### Q31. "Your `ai.service.js` does `result.response.text()` — what if that throws?"

**A.** "Then the error propagates out of `generateResult`, gets caught in the socket handler's try/catch (`server.js:98`), and the server emits a synthetic error message to the room. So the user sees `'AI error: <message>'` in chat instead of nothing. It's graceful but the user experience could be better — right now the 'AI is typing' indicator would stay on until the error message arrives."

### Q32. "You store the user's JWT in localStorage — isn't that XSS-risky?"

**A.** "Yes, localStorage is vulnerable to XSS — any injected script can read it. The more secure alternative is an httpOnly cookie, which JS can't access. For production I'd switch to that.

The counter-argument for localStorage: Socket.IO client libraries don't always make sending cookies easy, and my token is used in both REST and Socket.IO auth paths. httpOnly cookies would require CSRF protection too. It's a design tradeoff. For this project scope, localStorage is fine; for something with real user data, I'd move to cookies + CSRF tokens."

### Q33. "What if two users edit the same file and both blur at the same time?"

**A.** "Last-write-wins. Whoever's `PUT /projects/update-file-tree` request arrives second overwrites the first. No operational transform, no conflict detection. Data loss. That's the worst data-integrity issue in the project. Fix would be either: (a) CRDT per file, (b) optimistic concurrency with version numbers, (c) pessimistic locking via Socket.IO 'user is editing' signals. Yjs would handle case (a) elegantly."

### Q34. "Your project name is uniqueness-indexed globally — isn't that bad?"

**A.** "Yes. Right now two different users can't both have a project called 'my-app'. The uniqueness should be scoped per-user: a compound unique index on `(name, createdByUser)`. The current schema is a quick choice; I'd fix it for multi-tenant usage."

### Q35. "What happens if Gemini returns JSON with an enormous fileTree — say 100MB?"

**A.** "Nothing good. I'd persist a 100MB blob to MongoDB (which would fail — 16MB doc size limit), WebContainer would try to mount 100MB of files (slow), the frontend would re-render with all of them. Defense would be response size limits on the Gemini call, size validation before persistence, and truncation with a user-facing warning. Currently none of that exists."

### Q36. "Your project model has `messages` as a subdocument array — won't it grow unbounded?"

**A.** "Yes. MongoDB docs have a 16MB size cap, so extremely chatty projects could hit that. The right production design is a separate `messages` collection with `projectId` as a foreign key, paginated by timestamp. I inlined messages as an optimization for simpler queries, which is fine for hundreds of messages per project but not thousands."

### Q37. "You're using Gemini 2.5 Flash — why not Pro?"

**A.** "Cost and latency. Flash is cheaper per token and faster to respond. For scaffolding code, Flash is good enough — the quality diff on a simple express-server prompt is marginal. For more complex AI reasoning, I'd upgrade to Pro. It's a 2-line config change."

### Q38. "You commented out authentication on the /ai route — I see no authUser middleware on `ai.routes.js`. Deliberate omission?"

**A.** "Not deliberate — oversight. I built the Socket.IO `@ai` path first and the REST route was added as a fallback. I forgot to add the middleware. Trivial fix."

### Q39. "If the AI generates malicious JavaScript and you run it in WebContainer, what happens?"

**A.** "The code executes in a browser-isolated sandbox. It can make network requests, read/write its own filesystem, but it can't access the user's real filesystem or other tabs. It could, however, DoS itself (infinite loop), exfiltrate data via network to an attacker's server, or crypto-mine in the user's tab. Sandboxing limits the damage but doesn't eliminate it.

Practical mitigation: show the fileTree before running it, let the user review AI-generated code. Could also do static analysis on the generated code for known-bad patterns — but that's an arms race. For a demo, the trust assumption is 'you wrote this prompt, you vet the output.'"

### Q40. "Show me the tests."

**A.** "There are none. This project was built for a course timeline, not productization. Honest answer. If I rebuilt: unit tests for the flattenTree/buildTree pair with edge cases (empty, single file, deep nesting), integration test for register→login→create-project→send-message, contract tests against mocked Gemini responses including malformed JSON."

---

## Quick-fire cheat sheet

- **Stack**: MERN + Socket.IO + WebContainer + Gemini 2.5 Flash
- **Auth**: JWT (24h) + bcrypt + Redis blacklist (24h TTL)
- **Two transports**: REST (Axios + Bearer) | Socket.IO (handshake auth)
- **Rooms**: one Socket.IO room per project (`roomId = project._id.toString()`)
- **AI**: `responseMimeType: 'application/json'` + schema few-shots → `{text, fileTree, buildCommand, startCommand}`
- **Message flow**: optimistic client update → socket emit → server persist → server broadcast
- **AI flow**: user emits `@ai` → server calls Gemini → JSON.parse → persist + broadcast to ALL (including sender)
- **Tree formats**: flat `{ path: { file: {} } }` for UI | nested `{ dir: { directory: {} } }` for WC + DB
- **WebContainer**: `.boot()` once, `.mount(tree)`, `.spawn(cmd, args)`, pipe output, listen `server-ready`
- **Deployment**: Vercel with COEP `require-corp` + COOP `same-origin` headers
- **What's NOT real-time**: the code editor. Chat is. FileTree updates are. Character edits are not.
