# Sync-Genie — Architecture & Key Decisions

Whiteboard-ready architecture and the ten design decisions you should be able to explain cold.

## High-level architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    Browser (React 18 + Vite, deployed to Vercel)          │
│                                                                            │
│  localStorage: { token: JWT }                                              │
│                                                                            │
│  Screens: Login | Register | Home (dashboard) | Project (workspace)        │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │ Project Screen                                                    │    │
│  │                                                                   │    │
│  │  ┌─────────────┐  ┌──────────────────┐  ┌────────────────────┐  │    │
│  │  │ Chat panel  │  │ Code editor       │  │ WebContainer       │  │    │
│  │  │ (Socket.IO) │  │ (contentEditable  │  │ - Mount fileTree   │  │    │
│  │  │ + @ai       │  │  + highlight.js)  │  │ - spawn npm/node   │  │    │
│  │  └─────────────┘  └──────────────────┘  │ - server-ready evt │  │    │
│  │         │                                │ - iframe preview   │  │    │
│  │         ▼                                └────────────────────┘  │    │
│  │    Socket.IO client (JWT in auth.token)                           │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                                                            │
│   Axios interceptor: Authorization: Bearer <token> on every request        │
└────────────┬───────────────────────────────────┬─────────────────────────┘
             │ HTTPS (REST)                      │ WebSocket (Socket.IO)
             │                                    │
             ▼                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    Express API + Socket.IO Server                         │
│                                                                            │
│  Middleware chain (HTTP):                                                  │
│    CORS → morgan → json/urlencoded → cookieParser → authUser (JWT + Redis)│
│                                                                            │
│  Middleware chain (Socket.IO):                                             │
│    io.use(async (socket, next) => {                                        │
│      verify projectId ObjectId → load project                              │
│      verify JWT → attach socket.user, socket.project                       │
│      next() or next(error)                                                 │
│    })                                                                      │
│                                                                            │
│  ┌────────────────────┐   ┌────────────────────┐   ┌──────────────────┐ │
│  │ REST Controllers    │   │ Socket.IO handlers │   │ AI Service       │ │
│  │ - users (register,  │   │ - connection: join │   │ GoogleGenAI       │ │
│  │    login, logout)   │   │    room = project  │   │ gemini-2.5-flash  │ │
│  │ - projects (CRUD,   │   │ - project-message: │   │ JSON mode         │ │
│  │    add-user,        │   │    persist + emit  │   │ system prompt w/  │ │
│  │    fileTree update) │   │    + @ai trigger   │   │ schema examples   │ │
│  │ - ai (get-result)   │   │ - disconnect       │   └──────────────────┘ │
│  └────────────────────┘   └────────────────────┘                         │
└──────────┬─────────────────────────────────────┬─────────────────────────┘
           │                                      │
           ▼                                      ▼
┌─────────────────────────┐             ┌────────────────────────┐
│ MongoDB (Atlas)          │             │ Redis (ioredis)         │
│                          │             │                         │
│ users collection         │             │ JWT blacklist           │
│ - email (unique)         │             │ SET <token> "logout"    │
│ - password (bcrypt,      │             │ EX 86400                │
│   select: false)         │             │ (24h TTL = JWT expiry)  │
│                          │             └────────────────────────┘
│ projects collection      │
│ - name (unique)          │
│ - users [ObjectId[]]     │
│ - fileTree (nested obj)  │
│ - messages [{ sender,    │
│              message,    │
│              createdAt}] │
└─────────────────────────┘
```

## Two transport layers, one auth system

A key thing to explain clearly in an interview: **HTTP and Socket.IO are two distinct transports, and BOTH are authenticated via the same JWT.**

- HTTP REST uses `Authorization: Bearer <jwt>` header (set automatically by the Axios interceptor). Middleware: `authUser` in `middleware/auth.middleware.js`.
- Socket.IO uses `socket.handshake.auth.token` (passed when the client constructs the socket). Middleware: `io.use(...)` in `server.js`.

Both middlewares check `redisClient.get(token)` to honor the blacklist — though actually only the HTTP middleware checks the blacklist. The Socket.IO middleware only verifies JWT signature, not blacklist status. That's a small inconsistency you should own if asked.

## The 10 key architectural decisions

### Decision 1: Separate REST + Socket.IO instead of pure WebSockets

**What:** REST is used for stateless operations (login, create project, get project, delete, add collaborator, update fileTree). Socket.IO is used only for real-time broadcasts (chat + AI messages).

**Why:** REST is simpler for request/response, cacheable, easier to test with cURL/Postman. WebSockets shine for push/broadcast. Using each where it fits avoids shoehorning one pattern.

### Decision 2: Project = Socket.IO Room

**What:** When a client connects to Socket.IO, the server reads `projectId` from the handshake query, validates it as a MongoDB ObjectId, loads the project, and does `socket.join(projectId.toString())` in the connection handler.

**Why:** Rooms are Socket.IO's broadcast scoping primitive. By joining a room named after the project, `socket.broadcast.to(roomId).emit(...)` reaches only that project's members, not all connected users. This is the clean way to do multi-tenant pub/sub in Socket.IO.

**Implementation detail:** `socket.roomId = socket.project._id.toString()` attaches the room name as a convenience so subsequent event handlers don't need to recompute it.

### Decision 3: JWT auth middleware at Socket.IO handshake

**What:** `io.use(async (socket, next) => { ... })` runs before any `connection` event. It reads the JWT from `socket.handshake.auth.token`, validates it, attaches `socket.user = decoded`. Also validates `projectId` and loads the project.

**Why:** Authenticating at handshake time means **unauthenticated clients never get a connection**. If you tried to auth on the first event after connection, you'd have a window where a malicious client is connected and could spam events. Handshake-level auth is the correct pattern.

**Pitfall you'd face:** if the project doesn't exist, `socket.project` is `null`, and the connection handler crashes on `socket.project._id.toString()`. The middleware should reject with `next(new Error('Project not found'))` when `project === null`. This is a known weak spot — mention it if asked.

### Decision 4: JWT blacklisting via Redis with matching TTL

**What:** On logout, `redisClient.set(token, 'logout', 'EX', 60*60*24)`. The auth middleware checks `redisClient.get(token)` on every request; if it returns anything, the token is rejected.

**Why JWT needs this:** JWT is stateless — signed tokens are valid until expiry. If a user logs out, the token still works until it expires. Without blacklisting, "logout" is meaningless from a security standpoint.

**Why 24 hours:** Matches `expiresIn: '24h'` on the JWT itself. After 24 hours, Redis auto-evicts the blacklist entry — but by then the token has expired anyway, so it wouldn't pass signature verification. No orphaned state.

**Tradeoff:** you pay one Redis read per authenticated request. Redis is fast (sub-millisecond), so this is negligible compared to MongoDB queries.

### Decision 5: Hybrid message persistence — DB write + broadcast

**What:** On `project-message`:
1. `projectModel.findByIdAndUpdate` pushes the message to the project's `messages` array in MongoDB.
2. `socket.broadcast.to(roomId).emit('project-message', data)` sends to other connected members.
3. If `@ai` is in the message, the server calls Gemini, pushes the AI response too, and emits to **all** in the room (`io.to` not `socket.broadcast.to`) — so the sender also gets the AI reply.

**Why both:** Persistence means late joiners see history. Broadcasting means live collaboration. Not doing one would break a core use case.

**Subtle correctness issue:** the DB write and the emit are not atomic. If the DB write succeeds but the emit fails, some clients see the message and others don't. For this project's scope it's fine; for a production system you'd want an outbox pattern or a message queue.

### Decision 6: Structured JSON output from Gemini

**What:** The AI service sets `responseMimeType: "application/json"` on the model config. The system prompt includes schema examples: `{ text, fileTree, buildCommand, startCommand }`. The downstream code does `JSON.parse(result)`.

**Why:** Free-text LLM output is unpredictable. For a programmatic integration (mounting the fileTree into WebContainer, showing file counts), you need a stable schema. Gemini's JSON mode + few-shot prompting in the system message gets you there without calling a function-calling API.

**Fallback:** if the response isn't valid JSON (rare but possible), `JSON.parse` throws, the server catches it in a try/catch (`server.js:89-94`), and the fileTree update is skipped. The AI message still appears in chat, but fileTree is unchanged.

### Decision 7: flattenTree / buildTree transformation pair

**What:** Two pure functions in `Project.jsx:24-53`:
- `flattenTree(nested)` → `{ "src/app.js": { file: { contents } }, ... }`
- `buildTree(flat)` → `{ "src": { directory: { "app.js": { file: { contents } } } } }`

**Why:** WebContainer's mount API and MongoDB's stored format want nested `directory` objects. The file explorer UI renders more simply from flat paths (sort them, render with depth-based indent). Having the two representations and converting at the boundaries keeps the UI code clean.

**Where conversion happens:**
- Receiving from DB: `setFileTree(flattenTree(p.fileTree))`.
- Sending to DB: `saveFileTree(ft)` calls `buildTree(ft)` before axios.put.
- Mounting into WebContainer: `webContainer.mount(buildTree(fileTree))` (WebContainer wants nested).
- When AI returns fileTree: `flattenTree(parsed.fileTree)` for UI, but also `webContainer.mount(parsed.fileTree)` (the AI returns nested already).

### Decision 8: WebContainer lifecycle — singleton, boot-once

**What:** `webContainer.js` exports `getWebContainer()`. First call boots a `WebContainer`; subsequent calls return the same instance.

**Why:** WebContainer boot is expensive (spinning up a WASM Node.js runtime). You don't want to boot per-component-mount. The singleton pattern ensures one runtime per browser tab, with files mounted in and out as the user navigates projects.

**Kept in component state AND a ref:** `const [webContainer, setWebContainer] = useState(null)` AND `const webContainerRef = useRef(null)` with a sync `useEffect(() => { webContainerRef.current = webContainer }, [webContainer])`. The ref exists because the `receiveMessage` callback captures its closure at mount time; without the ref, it would always see the initial `null` state. This is a classic stale-closure fix.

### Decision 9: Start-command detection from package.json

**What:** In `runProject()`, after `npm install` completes, the code reads `package.json` and decides how to start:
1. If `pkg.scripts.start` exists → `npm start`.
2. Else if `pkg.main` exists → `node <pkg.main>`.
3. Else probe `server.js`, `app.js`, `index.js`, `main.js` in that order.

**Why:** AI-generated package.json might or might not have a start script. You don't want "npm start" to fail silently because the AI forgot a `scripts.start` field. The fallback chain makes the system resilient.

**Interview point:** this shows product-thinking, not just tech-thinking. You considered "what if the AI's output is almost-right but not quite" and built a recovery path.

### Decision 10: COEP/COOP headers required for WebContainer

**What:** `vercel.json` sets `Cross-Origin-Embedder-Policy: require-corp` and `Cross-Origin-Opener-Policy: same-origin` on all routes.

**Why:** WebContainer uses `SharedArrayBuffer` for its WASM runtime. Post-Spectre, browsers require cross-origin isolation (both COEP and COOP set) before `SharedArrayBuffer` is available to a page.

**Interview point:** This is extremely gnarly deployment knowledge. Most devs hit a mysterious "SharedArrayBuffer is not defined" error in production, and the fix is these headers. You knew to set them, which shows you actually deployed this and debugged the real failure mode.

## Data flow deep-dives

### Socket.IO handshake and auth flow

```
Client constructs socket:
  socket(VITE_API_URL, { auth: { token: localStorage.getItem('token') }, query: { projectId } })

   ↓ upgrade handshake

Server io.use middleware runs:
  1. Extract token from handshake.auth.token OR handshake.headers.authorization
  2. Extract projectId from handshake.query.projectId
  3. Validate projectId is a MongoDB ObjectId → next(Error) if not
  4. Load project via findById → attaches to socket.project (even if null — a weak point)
  5. Validate JWT via jwt.verify → next(Error) if invalid
  6. Attach decoded claims to socket.user
  7. Call next() to allow connection

   ↓

Server io.on('connection') runs:
  - socket.roomId = socket.project._id.toString()
  - socket.join(socket.roomId)
  - Register 'project-message' and 'disconnect' handlers
```

### AI generation flow (detailed)

```
Client emits 'project-message' with message "@ai create express server":
   ↓
Server socket handler:
  1. projectModel.findByIdAndUpdate($push messages: user's raw message)
  2. socket.broadcast.to(roomId).emit('project-message', data)  [peers see user message]
  3. Detects '@ai' → enters AI branch
  4. prompt = message.replace('@ai', '')
  5. generateResult(prompt) → awaits Gemini 2.5 Flash JSON response
  6. Construct aiMessage = { sender: {_id: 'ai', email: 'AI'}, message: result }
  7. Build updateOp = { $push: { messages: aiMessage } }
  8. Try JSON.parse(result) → if parsed.fileTree, updateOp.$set.fileTree = parsed.fileTree
  9. projectModel.findByIdAndUpdate(updateOp)
 10. io.to(roomId).emit('project-message', aiMessage)   [all in room, INCLUDING sender]

Each client:
 11. receiveMessage('project-message') handler fires
 12. If sender._id === 'ai': setAiTyping(false)
 13. parseAiMessage(data.message) → { text, fileTree?, ... }
 14. If fileTree: flattenTree → setFileTree(flat); webContainer.mount(parsed.fileTree)
 15. setMessages(prev => [...prev, data])
```

### Run-project flow

```
User hits Run button:
   ↓
runProject() handler:
  1. Guards: no webContainer or already running → bail
  2. setIsRunning(true), setShowTerminal(true), clear terminalOutput
  3. webContainer.mount(buildTree(fileTree))   [sync local state to WC filesystem]
  4. Push '$ npm install' to terminal
  5. installProcess = webContainer.spawn("npm", ["install"])
  6. installProcess.output.pipeTo(WritableStream) → each chunk pushes to terminal
  7. await installProcess.exit
  8. If exit != 0 → append '--- npm install failed ---' and bail
  9. Determine startCmd from package.json (scripts.start | pkg.main | probe)
 10. If old runProcess exists → kill it
 11. Push '$ <startCmd>' to terminal
 12. tempRunProcess = webContainer.spawn(startCmd[0], startCmd[1])
 13. Pipe tempRunProcess.output → terminal
 14. setRunProcess(tempRunProcess)
 15. webContainer.on('server-ready', (port, url) => {
        push '--- Server ready on port X ---'
        setIframeUrl(url)   [iframe starts loading the live preview]
        setIsRunning(false)
      })
```

## Scaling / "what would you change for production"

Prepared answer if asked:

1. **Operational Transform for code editing.** Currently the code editor is not collaboratively live. For real collaboration, integrate Yjs or Automerge — each file becomes a CRDT document, changes broadcast over Socket.IO, and everyone sees the same characters update in real time.
2. **Rate limit `@ai` calls.** Per-user, per-project, per-time. Use `express-rate-limit` + Redis for distributed counters.
3. **Message pagination.** Load last N messages; stream older on scroll via an infinite-scroll handler. Currently all messages load eagerly.
4. **File-level locks for concurrent edits.** If two users edit the same file and both `saveFileTree`, the later write wins. A field-level locking scheme or CRDT would prevent silent data loss.
5. **Strong password rules.** Bump `isLength({ min: 8 })`, enforce complexity, add rate-limiting on login.
6. **Observability.** Sentry or similar for error tracking. Logs to a structured aggregator. Metrics on Socket.IO connection counts, message throughput, AI latency.
7. **Mongoose indexes.** Add explicit indexes on `projects.users` (array-index for the "find projects where I'm a member" query) and `users.email` (already unique so implicitly indexed).
8. **Distinct rooms for file-tree sync vs chat.** Currently everything is on one `project-message` event. Separating concerns would let you throttle chat without throttling file updates.
