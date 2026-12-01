# Sync-Genie — Code Walkthrough

File-by-file breakdown. For each file: purpose, the key lines, and what to say when an interviewer puts it on screen.

## Project structure

```
soen-main/
├── backend/
│   ├── app.js                              # Express app setup, middleware, route mounting
│   ├── server.js                           # HTTP server + Socket.IO, auth middleware, message handlers
│   ├── db/db.js                            # Mongoose connection
│   ├── models/
│   │   ├── user.model.js                   # User schema with bcrypt + JWT methods
│   │   └── project.model.js                # Project schema (users, fileTree, messages)
│   ├── controllers/
│   │   ├── user.controller.js              # register, login, logout, profile, all-users
│   │   ├── project.controller.js           # create, get-all, add-user, get, delete, update-file-tree
│   │   └── ai.controller.js                # GET /ai/get-result
│   ├── services/
│   │   ├── user.service.js                 # createUser, getAllUsers (excluding self)
│   │   ├── project.service.js              # CRUD + add-users + update-file-tree
│   │   ├── ai.service.js                   # Gemini config + generateResult
│   │   └── redis.service.js                # ioredis client
│   ├── middleware/auth.middleware.js       # authUser = JWT verify + Redis blacklist check
│   └── routes/
│       ├── user.routes.js                  # POST /register, /login; GET /profile, /logout, /all
│       ├── project.routes.js               # project CRUD
│       └── ai.routes.js                    # GET /get-result (unauthenticated — a bug)
│
└── frontend/
    ├── vercel.json                         # COEP/COOP headers for WebContainer
    ├── src/
    │   ├── App.jsx                         # Root component, routes
    │   ├── auth/UserAuth.jsx               # Auth guard for protected routes
    │   ├── context/user.context.jsx        # User state context provider
    │   ├── config/
    │   │   ├── axios.js                    # Axios instance with Bearer-token interceptor
    │   │   ├── socket.js                   # Socket.IO client init/send/receive/disconnect
    │   │   └── webContainer.js             # Singleton WebContainer boot
    │   ├── routes/AppRoutes.jsx            # React Router route table
    │   └── screens/
    │       ├── Splash.jsx
    │       ├── Login.jsx
    │       ├── Register.jsx
    │       ├── Home.jsx                    # Dashboard: list/create/delete projects
    │       └── Project.jsx                 # Main workspace: chat + editor + terminal + preview
```

---

## Backend

### `backend/app.js`

Express setup: CORS with `origin: FRONTEND_URL` and `credentials: true`, morgan logger, JSON body parsing, cookie parser. Routes mounted under `/users`, `/projects`, `/ai`. Root `/` returns health status.

**Note:** Cookie parser is used because the auth middleware reads `req.cookies.token || req.headers.authorization.split(' ')[1]` — but the frontend only ever sends the token in the header. Cookie support is there but unused. Harmless but dead code.

### `backend/server.js`

The most interesting file in the backend.

**HTTP server + Socket.IO setup** (`server.js:12-18`):
```javascript
const server = http.createServer(app);
const io = new Server(server, { cors: {...} });
```
Using `http.createServer(app)` (not `app.listen()`) so the Express app and Socket.IO share the same HTTP server. Same port, clean upgrade handshake for WebSockets.

**Socket.IO handshake auth** (`server.js:20-45`):
Runs before any connection is accepted. Does:
1. Extract `projectId` from handshake query. Validate it's a MongoDB ObjectId.
2. Load the project and attach to socket (even if null — a weak point).
3. Extract JWT from `auth.token` or `authorization` header.
4. Verify JWT. On success, attach decoded claims to `socket.user`.
5. On any failure, `next(error)` rejects the connection.

**Connection handler** (`server.js:47-117`):
- Join a room named after project `_id`.
- Listen for `project-message`:
  - Always persist to `projects.messages` and broadcast to *other* room members.
  - If message includes `@ai`: call `generateResult`, try to JSON.parse the response, if `fileTree` is present set it on the project, broadcast the AI reply to all members (including sender) with `io.to(roomId).emit`.
- Listen for `disconnect`: leave the room (automatic, but explicit).

**Tricky detail:** note `socket.broadcast.to(...)` vs `io.to(...)`. The former excludes the sender; the latter includes everyone. User messages are broadcast to others (the sender already sees their own message in local state via optimistic update). AI messages are emitted to all (including sender) because the sender needs to see the AI reply.

**Error handling** in the AI branch: if Gemini fails, the server catches it and emits an error message to the room. That's defensive.

### `backend/services/ai.service.js`

**Model configuration** (`ai.service.js:1-9`):
```javascript
const model = genAI.getGenerativeModel({
    model: "gemini-2.5-flash",
    generationConfig: {
        responseMimeType: "application/json",
        temperature: 0.4,
    },
    systemInstruction: `...`
});
```
- `responseMimeType: "application/json"` forces Gemini to emit valid JSON. Without this, you'd need to post-process free-form text.
- `temperature: 0.4` — lower than default (around 1.0). Code generation benefits from determinism; creative writing needs more variation. 0.4 is a reasonable middle-ground that produces consistent but not robotic code.

**System instruction** (`ai.service.js:10-100`):
Multi-example few-shot prompt showing the schema. Two examples:
1. `"Create an express application"` → returns object with `text`, `fileTree`, `buildCommand`, `startCommand`.
2. `"Hello"` → returns only `{ "text": "..." }`.

This teaches the model that sometimes it's a chat, sometimes it's a scaffolder. The schema is self-documenting via the examples.

**Interview gotcha:** the example JSON strings contain unescaped newlines inside `"contents": "..."` strings. That's technically not valid JSON. It works because: (a) Gemini's training data has seen a lot of "approximate JSON," and (b) `responseMimeType: "application/json"` forces the model to produce clean JSON regardless. But if you put that example through a JSON validator, it would fail. Not a bug in your code, just a quirk of the prompt.

**`generateResult` function** (`ai.service.js:103-108`):
```javascript
export const generateResult = async (prompt) => {
    const result = await model.generateContent(prompt);
    return result.response.text()
}
```
Minimal. No retry, no error handling. If Gemini throws, the error propagates up to the server's try/catch in the socket handler.

### `backend/services/redis.service.js`

Four-line module: create an ioredis client from env vars, log on 'connect'. The client is a singleton (module-scoped). That's how you share a Redis connection across controllers and middleware.

### `backend/services/user.service.js`

Two exports: `createUser` and `getAllUsers`.

- `createUser`: validate presence, hash password via the static method on userModel, insert.
- `getAllUsers`: returns all users **except the calling user** via `_id: { $ne: userId }`. Used by the "add collaborators" modal.

### `backend/services/project.service.js`

Six CRUD operations. Notable patterns:

**Duplicate-name detection** (`project.service.js:20-24`):
```javascript
if (error.code === 11000) {
    throw new Error('Project name already exists');
}
```
MongoDB's unique index violation code is 11000. Translating that to a human-readable error.

**Authorization check on add-user** (`project.service.js:67-74`):
```javascript
const project = await projectModel.findOne({
    _id: projectId,
    users: userId      // caller must be a member
})
if (!project) throw new Error("User not belong to this project")
```
You can only add collaborators to projects you're already a member of. Scope-check as a query rather than a separate permission lookup. Clean.

**`$addToSet $each`** (`project.service.js:78-84`):
```javascript
$addToSet: { users: { $each: users } }
```
Adds multiple users without duplicates. `$addToSet` is idempotent — if the user is already in the array, it's a no-op.

**Authorization on delete** (`project.service.js:115-121`):
Same pattern — find by `_id AND users: userId` before deleting. Only members can delete.

### `backend/middleware/auth.middleware.js`

The auth guard. Reads token from cookie or header, checks Redis blacklist, verifies JWT, attaches `req.user`.

```javascript
const token = req.cookies.token || req.headers.authorization.split(' ')[ 1 ];
```
**Weak point:** if the header doesn't exist, `.split(' ')[1]` would crash on accessing `.split` of undefined. The try/catch at the outer level catches it and returns 401, but the error message isn't informative. A cleaner version would check `req.headers.authorization` exists before splitting.

### `backend/models/user.model.js`

Mongoose schema with three methods attached:

- **Static method `hashPassword`**: `bcrypt.hash(password, 10)`. 10 salt rounds is the recommended default — enough to be slow, fast enough for user registration.
- **Instance method `isValidPassword`**: `bcrypt.compare(password, this.password)`. Constant-time comparison; correct.
- **Instance method `generateJWT`**: signs `{ email: this.email }` with `process.env.JWT_SECRET`, expires in 24h.

**`select: false` on password** (`user.model.js:18`): bcrypted password is hidden by default from queries. You have to explicitly `.select('+password')` when logging in. Prevents accidentally returning password hashes in API responses.

### `backend/models/project.model.js`

Schema has:
- `name` (unique, lowercased, trimmed) — enforced at index level.
- `users` — array of User ObjectId refs.
- `fileTree` — freeform `Object` (no schema). This is intentional because WebContainer's file tree is an arbitrary nested structure.
- `messages` — array of subdocs with `sender {_id, email}`, `message` string, `createdAt` auto-dated.

**Denormalized sender email:** each message has the sender's email embedded. Saves a populate but means emails become stale if a user changes theirs. For chat, this is normal and acceptable.

**No index on `users`:** queries like `projectModel.find({ users: userId })` do a full collection scan. For scale you'd add `projectSchema.index({ users: 1 })`.

### `backend/routes/*.routes.js`

Standard Express routers. Notable:

- All project routes are wrapped in `authMiddleWare.authUser`.
- **`ai.routes.js` is NOT authenticated.** The `GET /ai/get-result` endpoint is public. That's a bug (or at least a security gap). Anyone with the backend URL could spam your Gemini quota. Flag this if you clean up the project — add `authUser` middleware to the AI router.
- Body validation via `express-validator` on register, login, create project, add-user, update-file-tree. Uses `body('x').isXxx()` with `.withMessage('...')` for error messaging. Validation results are read in controllers via `validationResult(req)`.

### `backend/controllers/*.controller.js`

Thin wrappers around services. Pattern: (1) check `validationResult`, (2) call service, (3) return response, (4) catch errors → 400 with message.

**Notable in `user.controller.js` — `loginController`:**
```javascript
const user = await userModel.findOne({ email }).select('+password');
```
Because the schema has `select: false` on password, login *must* explicitly include it, otherwise bcrypt comparison has nothing to compare against.

**Notable in `user.controller.js` — `logoutController`:**
```javascript
redisClient.set(token, 'logout', 'EX', 60 * 60 * 24);
```
Set-and-forget. No `await`. If Redis is down, the set silently fails and the user isn't actually logged out (but the frontend still clears localStorage, so they *appear* logged out). Low-impact bug because the token still expires in 24h anyway. But worth knowing.

**Notable in `ai.controller.js`:**
```javascript
const { prompt } = req.query;
```
Prompt comes from query string. No length validation. Combined with the lack of auth on this route, this is a real abuse surface.

---

## Frontend

### `frontend/src/main.jsx` + `App.jsx` + `routes/AppRoutes.jsx`

Standard React 18 entry point. `UserProvider` wraps the app. `AppRoutes` has four routes: `/`, `/login`, `/register`, `/project/:id`. The first and last are wrapped in `UserAuth` guard.

### `frontend/src/auth/UserAuth.jsx`

On mount:
1. If no token in localStorage → redirect to `/login`.
2. Else if user already in context → done.
3. Else call `GET /users/profile` → populate context. On 401 (e.g., blacklisted token), clear localStorage and redirect to login.

**Weak point:** dependency array is `[]`. If the token changes mid-session (unlikely), this won't react. Typically fine for this app.

### `frontend/src/context/user.context.jsx`

Trivial Context-based user state: `{ user, setUser }`. No Redux/Zustand — single-user state doesn't need more.

### `frontend/src/config/axios.js`

Axios instance with a request interceptor that reads `localStorage.token` on every request and sets `Authorization: Bearer <token>`. Means components never need to think about auth — every `axios.get` is authenticated automatically.

**Subtle detail:** the interceptor reads localStorage on every request, not once at module load. So when the user logs in (which puts the token in localStorage), subsequent requests immediately pick up the new token without needing to re-import.

### `frontend/src/config/socket.js`

Module-scoped singleton `socketInstance`. `initializeSocket(projectId)` constructs the socket with auth token in `auth.token` and `projectId` in `query`. `receiveMessage/sendMessage/disconnectSocket` are thin wrappers.

**Why module-scoped singleton:** ensures one socket per project page mount. `disconnectSocket` nulls the instance so a re-mount creates a fresh socket.

### `frontend/src/config/webContainer.js`

Nine lines:
```javascript
let webContainerInstance = null;

export const getWebContainer = async () => {
    if (webContainerInstance === null) {
        webContainerInstance = await WebContainer.boot();
    }
    return webContainerInstance;
}
```
Same singleton pattern. `WebContainer.boot()` spins up a WASM Node.js runtime; that's expensive, so do it once per browser tab.

### `frontend/src/screens/Project.jsx`

Biggest file in the project. Core responsibilities:

**flattenTree / buildTree** (`Project.jsx:24-53`):
Pure functions for converting between WebContainer's nested object format and a flat `{ "path/file": node }` map. The explorer renders from the flat map; the runtime and DB persist nested.

**State bundle** (lines 60-85):
- UI: `isSidePanelOpen`, `isModalOpen`, `pageLoading`, `showTerminal`.
- Data: `project`, `users`, `messages`, `fileTree`, `selectedUserId`.
- Editor: `currentFile`, `openFiles`.
- Runtime: `webContainer`, `iframeUrl`, `runProcess`, `isRunning`, `terminalOutput`, `aiTyping`.
- Refs: `webContainerRef`, `messageBoxRef`, `terminalRef`.

**`webContainerRef` sync with state** (line 87):
```javascript
useEffect(() => { webContainerRef.current = webContainer }, [webContainer])
```
Classic stale-closure fix. The `receiveMessage` callback registered in the initial useEffect closes over the initial state's `webContainer` (null), so later mutations wouldn't be visible. The ref gives the callback a way to read the *current* value.

**Auto-scroll effects** (lines 90-101):
Two `useEffect`s listening on `messages, aiTyping` and `terminalOutput` to auto-scroll the respective scroll containers.

**`send` callback** (lines 123-132):
```javascript
const send = useCallback(() => {
    if (!message.trim()) return
    sendMessage('project-message', { message: message.trim(), sender: user })
    setMessages(prev => [...prev, { sender: user, message: message.trim() }])   // optimistic
    setMessage('')
}, [message, user])
```
Optimistic update — user sees their own message immediately, before the server acknowledges. This is why the server uses `socket.broadcast.to(...)` for user messages (not `io.to(...)`) — the sender already has it.

**Why `useCallback`:** stable reference keeps `handleKeyDown` (and other handlers that reference `send`) from getting re-created, which matters if they're passed as props.

**`parseAiMessage`** (lines 141-149):
Defensive — tries JSON.parse, falls back to `{ text: String(msg) }`. Handles three shapes: already-object, JSON string, plain string.

**`WriteAiMessage` component** (lines 151-181):
Renders AI messages. Uses `markdown-to-jsx` with a code override that triggers `highlight.js`. If the parsed response has `fileTree`, shows a chip-list of filenames as a quick visual confirmation.

**Initialization useEffect** (lines 183-229):
1. `axios.get('/projects/get-project/:id')` → load project, flatten fileTree, init messages, setPageLoading(false).
2. `initializeSocket(projectId)` → open the socket.
3. `receiveMessage('project-message', ...)` → append to messages, if AI response with fileTree then update and mount.
4. `getWebContainer()` → boot if not booted, save to state.
5. `axios.get('/users/all')` → for the collaborator modal.
6. Cleanup: `disconnectSocket()` on unmount.

**Key correctness detail in the receiveMessage handler:**
```javascript
if (data.sender._id === 'ai') {
    setAiTyping(false)
    const parsed = parseAiMessage(data.message)
    if (parsed.fileTree) {
        const flat = flattenTree(parsed.fileTree)
        setFileTree(flat)
        if (webContainerRef.current) {
            webContainerRef.current.mount(parsed.fileTree)
        }
    }
    setMessages(prev => [...prev, data])
}
```
Updates local fileTree state AND mounts directly into WebContainer, so the AI's generated code is both visible in the explorer and runnable immediately.

**`saveFileTree`** (lines 238-244):
Called on editor blur. Sends `buildTree(ft)` to `/projects/update-file-tree`. Failure is silently swallowed — another weak point.

**`runProject`** (lines 255-324):
See architecture.md — this is the WebContainer execution flow with npm install + start command detection + server-ready listener.

**`closeFile`** (lines 246-253):
Close tab. If it was current, switch to the last remaining tab (or null if none).

**The code editor** (lines 597-631):
Uses `<code contentEditable suppressContentEditableWarning dangerouslySetInnerHTML={...}>` with `hljs.highlight(...)`. On blur, read innerText, rebuild the fileTree entry, and trigger save.

**This is a hack.** Real code editors (Monaco, CodeMirror) handle tokenization, selection preservation, cursor position, undo/redo, IME. This setup loses all of that. It works for demos; it's not production-quality. **Be honest about this in interviews.**

**File explorer** (lines 528-592):
Sorts flat paths, walks them, renders folder headers for each new parent path, then the file button at the correct indent. File type icons are picked by extension.

**Preview iframe** (lines 681-705):
Shows the WebContainer-hosted URL in an iframe with a fake "browser" address bar. The refresh button resets `iframe.src`. The address bar lets you edit the URL, which feels like a real browser.

### `frontend/src/screens/Login.jsx`, `Register.jsx`, `Home.jsx`, `Splash.jsx`

Standard React forms and lists. I haven't read them in full since they're routine and unlikely to come up in a technical interview. If asked:

- **Login/Register**: email + password form, axios POST, on success save token to localStorage and user to context, navigate to home.
- **Home**: dashboard listing user's projects (GET /projects/all), modal to create, delete action per project.

---

## Frontend deployment details (`vercel.json`)

```json
{
  "headers": [{
    "source": "/(.*)",
    "headers": [
      { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" },
      { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" }
    ]
  }],
  "rewrites": [
    { "source": "/((?!assets/).*)", "destination": "/index.html" }
  ]
}
```

Two things:
1. **COEP/COOP headers**: required for WebContainer's SharedArrayBuffer. Ship these or the in-browser Node.js won't boot.
2. **SPA catch-all rewrite**: any request that isn't `/assets/*` goes to `index.html`. Lets React Router handle client-side routing without Vercel returning 404 on deep links.

---

## Tests (and the lack of them)

No tests in the repo. Same advice as LLM Assemble: acknowledge honestly and pivot to "what I would test first if I productionized it":
- Auth middleware unit tests (token missing, invalid, blacklisted).
- Socket handshake tests (invalid projectId, invalid token, valid).
- AI fileTree-parsing edge cases (malformed JSON, missing fields, extra fields).
- Integration test: register → login → create project → send message → see message.
