# Sync-Genie — Overview

## The one-sentence pitch

Sync-Genie is a browser-based collaborative coding workspace where multiple users share a project, chat in real-time via Socket.IO, summon a Google Gemini AI assistant with `@ai` that generates entire project file trees, edit those files with syntax highlighting, and actually execute the Node.js project in the browser via the WebContainer API — all with JWT auth backed by Redis for secure logout.

## The problem it actually solves

Three problems bundled into one app:

1. **"Install-nothing collaborative coding."** Google Docs for text exists; the equivalent for running Node.js projects doesn't (outside paid platforms like Replit). Sync-Genie gives a zero-install, browser-based space where teammates can write and run code together.
2. **"Zero-to-scaffold friction."** When you start a project, the first 30 minutes is boilerplate (setting up `package.json`, writing a basic Express app, etc.). The `@ai` integration lets a user type `@ai create an express server with a /users route` and the AI emits a full `fileTree` that gets mounted into the workspace instantly.
3. **"Where do we run it?"** Once you've written code, traditional editors need local Node.js installed to run it. Sync-Genie uses WebContainer (StackBlitz's browser-based Node.js runtime) to execute `npm install` and `node server.js` directly in the browser, expose the running server through an iframe, and stream terminal output back.

## What makes this project non-trivial

If you described it shallowly as "a chat app with AI," you'd sell it short. What's actually happening under the hood:

- **Socket.IO auth middleware** — every Socket.IO handshake is authenticated via JWT before the user can join a project room, and the `projectId` from the handshake query is validated as a MongoDB ObjectId.
- **Rooms model** — each project is its own Socket.IO room; messages broadcast only to members of that room, not all connected users.
- **Hybrid message persistence** — chat messages are saved to MongoDB (pushed into the project's `messages` array) AND broadcast live. So late-joining users see history.
- **Structured AI output** — the Gemini system prompt forces the model to emit `application/json` with a `fileTree` schema, which the frontend parses and mounts directly into WebContainer. This is function-calling-without-function-calling — the structure IS the contract.
- **Flatten ↔ Build tree** — the project's file tree is stored in MongoDB as a nested WebContainer-compatible structure, but the frontend flattens it (`"app.js" → {file}`, `"src/foo.js" → {file}`) for easy rendering in the explorer, and rebuilds the nested structure before saving back or mounting.
- **JWT token blacklisting via Redis** — a common security gap in JWT systems is that logout doesn't actually invalidate the token (since JWT is stateless). Sync-Genie fixes this by storing blacklisted tokens in Redis with 24-hour TTL; the auth middleware checks Redis on every request.
- **In-browser Node execution** — WebContainer boots a real Node.js runtime compiled to WebAssembly, runs `npm install` with real network access, spawns the server, pipes stdout/stderr to the React state, and exposes the dev server via a proxy URL that's loaded in an iframe with live-reload.

## End-to-end data flow (key scenarios)

### Scenario A: A user sends a normal chat message

```
User types in SearchBar → send() emits socket event 'project-message'
   ↓
Socket.IO server receives event
   ↓
projectModel.findByIdAndUpdate($push messages[...])  [MongoDB persist]
   ↓
socket.broadcast.to(roomId).emit('project-message', data)  [fan-out to others]
   ↓
Other clients' receiveMessage listeners append to their messages state
   ↓
Frontend auto-scrolls messageBoxRef to bottom
```

### Scenario B: A user types `@ai create an express server`

```
Message goes through the normal path above, THEN:
   ↓
Server detects message.includes('@ai')
   ↓
generateResult(prompt) → Gemini 2.5 Flash with JSON system prompt
   ↓
AI returns { text, fileTree, buildCommand, startCommand } as JSON
   ↓
Server pushes AI message to DB, ALSO updates fileTree field if present
   ↓
io.to(roomId).emit('project-message', aiMessage)  [sends to ALL in room, INCLUDING sender]
   ↓
Each client parses aiMessage, if fileTree exists:
  - flattens it → setFileTree(flat)
  - webContainer.mount(nested) → files appear in browser's Node.js runtime
   ↓
UI shows AI bubble with markdown text + "N files generated" pill
```

### Scenario C: User hits "Run"

```
runProject() handler fires
   ↓
webContainer.mount(buildTree(fileTree))   [sync current files to WebContainer FS]
   ↓
webContainer.spawn("npm", ["install"])    [runs in WASM Node]
   ↓
Pipe stdout to setTerminalOutput (React state, scrolling terminal)
   ↓
Wait for exit code 0
   ↓
Determine start command from package.json (scripts.start → npm start; else node main; else probe)
   ↓
webContainer.spawn(startCmd...)
   ↓
Listen for 'server-ready' event → get URL → setIframeUrl
   ↓
iframe loads the URL → user sees the live running app
```

### Scenario D: Logout

```
Frontend sends GET /users/logout with Authorization: Bearer <token>
   ↓
authMiddleware checks Redis (not blacklisted yet) → passes
   ↓
logoutController reads token from cookie/header
   ↓
redisClient.set(token, 'logout', 'EX', 60*60*24)  [blacklist with 24h TTL = matches JWT expiry]
   ↓
Client clears localStorage and navigates to /login
   ↓
NEXT request with this token: authMiddleware Redis check returns 'logout' → 401
```

## Tech stack (for quick recall)

### Backend
| Component | Tech | Why |
|---|---|---|
| Runtime | Node.js with ES modules | Modern JS, modular imports |
| Framework | Express 4 | Standard, fast, widely known |
| DB | MongoDB via Mongoose ODM | Projects have deeply nested `fileTree` objects that don't fit relational models well |
| Cache | Redis via ioredis | JWT blacklisting with TTL; ioredis is the modern client |
| Real-time | Socket.IO 4 | Rooms, handshake auth, fallback to polling — all built in |
| AI | `@google/generative-ai` SDK, Gemini 2.5 Flash | Cheap, fast, supports JSON mode |
| Auth | JWT + bcrypt | Stateless tokens, cryptographic password hashing |
| Validation | express-validator | Declarative body validation on routes |

### Frontend
| Component | Tech | Why |
|---|---|---|
| Framework | React 18 + Vite | Fast HMR, modern tooling |
| Styling | TailwindCSS | Utility-first, no CSS files to maintain |
| Routing | React Router v7 | Standard SPA routing, nested routes |
| Code highlight | highlight.js | Syntax highlighting for 190+ languages |
| Markdown | markdown-to-jsx | Render AI text responses with embedded code blocks |
| Icons | Remix Icon | Large, consistent icon library |
| In-browser runtime | `@webcontainer/api` | WASM-compiled Node.js in the browser |
| HTTP | Axios with interceptor | Automatic `Authorization` header injection |
| Real-time | socket.io-client | Pairs with backend Socket.IO |

## Your role and context

- **Solo project** built at IIIT Pune.
- **Duration**: Jan 2025 – Apr 2025.
- **Deployed**: yes — frontend on Vercel at `https://sync-genie.vercel.app` (per README).
- **Scope**: full-stack (backend REST + Socket.IO + AI; frontend UI + runtime). Small team size (1), so you wrote everything.

## What's impressive (talking points for interview)

1. **WebContainer integration**. This is the wow-factor. You embed a real Node.js runtime in the browser. Most people have never used `@webcontainer/api` and will be curious how it works — own that conversation.
2. **Socket.IO auth middleware.** You validate JWT *at handshake time*, not after the socket is connected. Attaches `socket.user` and `socket.project` so all downstream event handlers have context. This is the correct pattern; a lot of tutorials get it wrong.
3. **Server-side AI response fan-out.** When the AI replies, the server persists it AND emits to everyone in the room — so every collaborator sees the same AI output in sync, and the fileTree update on the project is atomic with the chat history.
4. **Structured JSON output from Gemini.** You force `responseMimeType: "application/json"` and write a system prompt with schema examples. Downstream code can `JSON.parse(result)` and dive straight into `parsed.fileTree` without regex or cleanup. This is production-grade prompt engineering.
5. **The flatten/buildTree transformation pair.** Your file explorer renders flat paths ("src/components/App.jsx"), but WebContainer and MongoDB store nested objects. You wrote two pure functions to round-trip between them. Clean separation of presentation vs. storage format.
6. **JWT blacklisting via Redis with matching TTL.** You set the blacklist TTL to 24 hours — the same as the JWT's `expiresIn`. So blacklist entries expire exactly when the tokens they refer to would have expired anyway. No long-term storage bloat.
7. **COEP/COOP headers in vercel.json.** WebContainer requires cross-origin isolation (`Cross-Origin-Embedder-Policy: require-corp`, `Cross-Origin-Opener-Policy: same-origin`). You knew to ship these in the Vercel config — without them, WebContainer won't boot. Most developers deploying the WebContainer API miss this on their first try.

## What's weak (anticipate and own these)

1. **No real collaborative code editing.** The chat is real-time, but the *code editor itself is not*. Each user edits independently and changes are only persisted to MongoDB on blur, at which point other users would need to refresh. It's "collaborative" in the chat-and-scaffold sense, not the Google-Docs-for-code sense. If asked, be honest — "the code editor is single-user live; code syncs through the shared filetree but not via operational transform. That would be the next big feature."
2. **Code editor uses `contentEditable` + `dangerouslySetInnerHTML`.** It's a hack to get syntax highlighting into an editable area. A real implementation would use Monaco or CodeMirror with proper tokenization. Works for a demo; not production-quality.
3. **Fragile AI parsing.** The server does `JSON.parse(result)` on Gemini's output. If Gemini's response isn't valid JSON (rare with `responseMimeType: "application/json"`, but possible on safety-block or error), the parse silently fails and `fileTree` never updates. There's a try/catch wrapper, but no user-visible error.
4. **Password minimum is 3 characters.** The express-validator rule is `isLength({ min: 3 })`. That's far too weak for any real deployment. Dev-only value.
5. **`body.token` is not length-validated.** Nothing prevents a 10MB JWT from being checked against Redis — though Redis would timeout quickly.
6. **No message pagination.** When a project is opened, ALL historical messages load from `project.messages` at once. A project with 10k messages would be slow.
7. **No rate limiting.** `@ai` can be spammed. The Gemini free tier will cut you off, but you'd eat costs first on paid tiers.
8. **Socket `disconnect` doesn't clean up anything project-specific.** Only `socket.leave(socket.roomId)`, which Socket.IO does automatically. No "user left" notification to remaining members.

## A clear mental model for an interview (one-liners to memorize)

- **Transport layers**: HTTP for REST (auth, project CRUD, file-tree updates) + Socket.IO for realtime (chat + AI messages).
- **Persistence**: MongoDB for long-lived state (users, projects, messages, fileTree). Redis for short-lived state (JWT blacklist, 24h TTL).
- **Authentication**: JWT in `Authorization: Bearer` header for REST, JWT in `auth.token` for Socket.IO handshake. Redis blacklist checked on every authenticated request.
- **AI**: Gemini 2.5 Flash with JSON mode. System prompt defines a schema (`text`, `fileTree`, `buildCommand`, `startCommand`). Server persists response to both `messages` and `fileTree` fields of the project.
- **In-browser execution**: WebContainer API boots a WASM Node.js runtime on-demand, mounts the file tree, runs npm install + start command, pipes output to the terminal UI, and exposes the dev server via an iframe.
- **Real-time collaboration model**: collaborative *chat* and *scaffolding*, not collaborative editing. Code changes sync asynchronously via the fileTree update endpoint.
