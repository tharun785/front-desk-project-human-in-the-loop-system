# front-desk-project-human-in-the-loop-system

# Human-in-the-Loop (HITL) Supervisor - Demo

This is a locally runnable demo of a Human-in-the-Loop AI Supervisor system for Frontdesk's engineering test.

## What is included
- Node.js + Express backend (`server.js`)
- Lightweight JSON DB (`lowdb`) stored in `db.json`
- Minimal admin UI (`public/admin.html`) to view pending requests and resolve them
- Endpoints to simulate incoming calls, list/resolve help requests, and view learned answers

## Quick start (local)
1. Install Node.js (v16+)
2. Unzip the project and `cd` into the folder:
   ```bash
   cd hitl-supervisor
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   npm run dev
   ```
   The server runs at `http://localhost:3000`.

5. Open the admin UI:
   ```
   http://localhost:3000/admin.html
   ```

## API Endpoints (for Postman / curl)
- `POST /call`  
  Body: `{ "caller": "+1555123", "question": "..." }`  
  AI will answer if KB matches, otherwise escalates and creates a help request.

- `GET /help-requests?status=pending|resolved|unresolved|all`  
  Lists requests.

- `POST /help-requests/:id/resolve`  
  Body: `{ "supervisor": "Alice", "answer": "..." }`  
  Resolves and updates KB; AI follows up to caller (simulated via server console log).

- `GET /learned-answers`  
  Returns KB entries.

- `POST /settings/timeout`  
  Body: `{ "ms": 30000 }` to set supervisor timeout in milliseconds.

## Testing with Postman
1. Create a `POST /call` request with a question not in KB.
2. In admin UI, resolve the pending request with an answer.
3. Observe server console logs for simulated notifications/follow-ups.
4. Re-run the same `POST /call` and observe AI answering from learned KB.

## Design notes
See inline comments in `server.js`. The project uses naive string matching for the KB; replace with embeddings/vector store for production.

## License
MIT
