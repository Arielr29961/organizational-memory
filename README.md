# Organizational Memory (proof of concept)

[עברית](README.he.md)

A local proof-of-concept app that accumulates business knowledge over time from different sources (meetings, emails, documents, spreadsheets), organizes it by topic on a timeline, and uses Claude to surface facts, decisions, hypotheses, open questions and links between sources, including links across topics.

> Built with Claude Code. My own hands-on work is SQL and Python; the React front-end was generated with Claude Code.

## What it does
- Topics: create, edit, delete, search.
- Sources per topic: paste free text or upload PDF / Word / Excel / CSV / text. Text is extracted automatically.
- Chronological timeline per topic, with tags, a description, and expandable full content.
- Tagging: manual tags plus AI-suggested tags (shown separately; every suggestion can be removed).
- Tag view: click a tag to see every source carrying it, **including sources from other topics**.
- "Ask the AI": free-form questions about a topic, with nine one-click example questions. Answers separate facts, decisions, hypotheses, open questions, AI inferences and possible connections, and draw on relevant sources from other topics via shared tags.

## Architecture
| Layer | Choice |
|---|---|
| Backend | Python, FastAPI, SQLite. Handles data, text extraction from uploaded files, and all communication with Claude |
| Frontend | React (Vite), full Hebrew / RTL interface, plain CSS, no UI library |
| Storage | One local SQLite file (`backend/data/app.db`); uploads in `backend/uploads/` |
| AI | Anthropic Claude API, called only server-side; the API key comes from an environment variable and never reaches the browser |

## How the Claude calls work
All Claude logic lives in one module, `backend/app/services/claude_service.py`, so the model or provider can be swapped without touching the rest of the app. Every other part of the code calls only the functions defined there.
- Each call sends a system prompt that includes the topic's name and description, plus the source content or the user's question.
- Analysis calls ask for structured JSON. The module extracts the JSON from the reply and, if the response is cut off by the token limit, retries with a doubled limit.
- On adding a source, Claude proposes specific tags. When you ask a question, the answer is grounded in the topic's timeline and in sources from other topics that share tags.

## Run it locally
Requirements: Python 3.11+, Node.js 18+.

```bash
# backend
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      # then set ANTHROPIC_API_KEY in backend/.env
uvicorn app.main:app --reload --port 8000
```
API docs: http://localhost:8000/docs

```bash
# frontend (separate terminal)
cd frontend
npm install
npm run dev
```
Open http://localhost:5173.

## Limitations
- No true semantic similarity (no embeddings or vector store). Cross-topic links rely on shared tags plus Claude reading the full timeline at analysis time. Chroma or FAISS would be the natural next step.
- "What changed since the last meeting" is answered by Claude from the whole timeline on each call, not by a dedicated diff mechanism.
- No authentication, multi-user support or cloud deployment. It is a personal, local POC by design.
- No Teams / Outlook integration.
