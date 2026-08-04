# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This project uses `uv` for Python dependency management (Python >=3.13, no separate `requirements.txt` — see `pyproject.toml` / `uv.lock`).

```bash
# Install dependencies
uv sync

# Run the app (from repo root) — installs nothing extra, just starts uvicorn
chmod +x run.sh && ./run.sh

# Equivalent manual start (from backend/)
cd backend && uv run uvicorn app:app --reload --port 8000
```

App runs at `http://localhost:8000` (frontend UI) and `http://localhost:8000/docs` (FastAPI's auto-generated API docs).

Requires a `.env` file in the repo root with `ANTHROPIC_API_KEY=...` (see `.env.example`). On Windows, run these through Git Bash, not PowerShell/cmd.

There is no test suite, linter, or formatter configured in this repo (no `pytest`, `ruff`, `black`, etc. in `pyproject.toml`).

## Architecture

This is a RAG chatbot that answers questions about course transcripts. The core design decision: **retrieval is a tool the LLM chooses to call, not a step that always runs**. Claude decides per-query whether to search or answer from its own knowledge.

### Request flow (`POST /api/query`)

`frontend/script.js` → `backend/app.py` (FastAPI route, creates a session if none was sent) → `rag_system.py` (`RAGSystem.query`, orchestrator) → `ai_generator.py` (wraps the Anthropic client) → Claude.

Claude is given one tool, `search_course_content` (defined in `search_tools.py`). If Claude's response has `stop_reason == "tool_use"`, `ai_generator.py` executes the tool via `ToolManager`, appends the tool result as a message, and makes a **second** Claude call with `tools` omitted — so at most one search happens per query, never a multi-step agentic loop. If Claude answers directly, the tool is never invoked.

Sources shown in the UI are not returned inline from generation — `CourseSearchTool.last_sources` is a side-channel set during `_format_results()`, which `RAGSystem.query()` reads via `tool_manager.get_last_sources()` and resets *after* generation completes. This is order-dependent: it assumes exactly one tool call happened before the read.

Conversation history is not native multi-turn message state. `SessionManager` stores it as a plain list of `Message(role, content)` per `session_id`, capped at `max_history * 2` entries, and `ai_generator.py` flattens it into a `"User: ...\nAssistant: ..."` text block appended to the system prompt on every call. Sessions are in-memory only and vanish on restart.

### Vector store: two ChromaDB collections

`vector_store.py` maintains two collections, both using the same `SentenceTransformerEmbeddingFunction` (`all-MiniLM-L6-v2`):

- `course_catalog` — one row per course (title as the document ID), used only to resolve a fuzzy course name (e.g. "MCP") to its exact stored title via a nearest-neighbor query (`n_results=1`, **no similarity threshold** — it always returns *something* if the catalog is non-empty).
- `course_content` — the actual chunked text, queried with an exact-match metadata filter (`course_title` / `lesson_number`) built from whatever `course_catalog` resolved.

A course-specific search is therefore always two ChromaDB queries: resolve the name against `course_catalog`, then filter-search `course_content`.

### Document ingestion

On FastAPI startup (`app.py`'s `startup_event`), every file in `../docs` is passed through `document_processor.py`'s `process_course_document()`, which expects this exact format:

```
Course Title: ...
Course Link: ...
Course Instructor: ...

Lesson 0: Introduction
Lesson Link: ...
<lesson body text>

Lesson 1: ...
```

Lesson bodies are sentence-split (with abbreviation-aware regex) and packed into ~`CHUNK_SIZE` (800 char) chunks with `CHUNK_OVERLAP` (100 char) of trailing-sentence overlap (`config.py`). The first chunk of each lesson is prefixed with `"Lesson N content: ..."` for embedding context — **except** the last lesson processed in a file, where every chunk (not just the first) gets prefixed with `"Course {title} Lesson N content: ..."`. This is an inconsistency between the mid-loop and final-lesson branches in `document_processor.py`, not an intentional design — be aware of it if touching chunking logic.

Ingestion is idempotent by course title: `RAGSystem.add_course_folder()` checks `vector_store.get_existing_course_titles()` before adding, so restarting the server does not duplicate data. To force a full re-ingest, `add_course_folder(..., clear_existing=True)` wipes and recreates both collections.

### Where things live

- `backend/app.py` — FastAPI routes (`/api/query`, `/api/courses`), startup ingestion hook, serves `frontend/` as static files (with a `DevStaticFiles` subclass forcing no-cache headers for dev).
- `backend/rag_system.py` — orchestrator wiring `DocumentProcessor`, `VectorStore`, `AIGenerator`, `SessionManager`, `ToolManager`/`CourseSearchTool` together.
- `backend/config.py` — the single source of truth for model names, chunk size/overlap, max search results, and max history; all as a plain dataclass loaded from `.env`.
- `backend/models.py` — Pydantic `Course` / `Lesson` / `CourseChunk`, used both as ChromaDB document sources and (implicitly) API shapes.
- Root `main.py` is an unused `uv init` template — not part of the running app.
