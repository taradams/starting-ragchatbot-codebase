# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Dependencies are managed with `uv` (Python 3.13+). Requires `ANTHROPIC_API_KEY` in a root `.env` (see `.env.example`).

```bash
uv sync                                              # install dependencies
./run.sh                                             # start server on :8000
cd backend && uv run uvicorn app:app --reload --port 8000   # manual start
```

- Web UI: http://localhost:8000 — API docs: http://localhost:8000/docs
- There is no test suite, linter, or build step configured.
- The server **must be run from `backend/`**: `app.py` uses relative paths `../docs`, `../frontend`, and `./chroma_db` (from `config.py`).
- `main.py` at the repo root is an unused placeholder.

## Architecture

A FastAPI backend serving a vanilla JS frontend, answering questions about course transcripts using Claude with tool-based retrieval over ChromaDB.

**Request flow:** `frontend/script.js` → `POST /api/query` (`app.py`) → `RAGSystem.query()` (`rag_system.py`) → `AIGenerator.generate_response()` (`ai_generator.py`) → Claude.

**Retrieval is tool-driven, not automatic.** Claude receives the `search_course_content` tool definition and decides whether to call it (the system prompt in `AIGenerator.SYSTEM_PROMPT` limits it to one search per query). If Claude calls it, `_handle_tool_execution` runs the tool via `ToolManager`, appends the `tool_result`, and makes a **second API call without tools** for the final answer — so only a single round of tool use is possible.

**Sources plumbing:** `CourseSearchTool._format_results` stores `last_sources` on the tool instance as a side effect; `RAGSystem.query` reads them via `ToolManager.get_last_sources()` after generation and then calls `reset_sources()`. New tools that should surface sources in the UI need a `last_sources` attribute.

**Adding a tool:** subclass `Tool` in `search_tools.py` (implement `get_tool_definition()` returning an Anthropic tool schema, and `execute(**kwargs)`), then register it in `RAGSystem.__init__`.

**Vector store (`vector_store.py`)** uses two ChromaDB collections with the same sentence-transformers embedding (`all-MiniLM-L6-v2`):
- `course_catalog` — one document per course (the title); course title is the document ID. Lesson metadata is stored as a JSON string in `lessons_json` (Chroma metadata can't hold lists).
- `course_content` — text chunks with `course_title`, `lesson_number`, `chunk_index` metadata.

`VectorStore.search()` first resolves a fuzzy `course_name` to an exact title by semantic search over `course_catalog`, then queries `course_content` with a `where` filter on title and/or lesson number.

**Ingestion:** On startup, `app.py` calls `add_course_folder("../docs")`, which skips any course whose title already exists in Chroma. Editing an existing doc therefore won't re-index it — delete `backend/chroma_db/` (or call with `clear_existing=True`) to rebuild.

**Document format** expected by `DocumentProcessor.process_course_document` (`.txt` files in `docs/`):
```
Course Title: <title>
Course Link: <url>
Course Instructor: <name>

Lesson 0: <lesson title>
Lesson Link: <url>
<transcript...>
Lesson 1: ...
```
Lesson text is split into sentence-based chunks (`CHUNK_SIZE`=800 chars, `CHUNK_OVERLAP`=100). Note the context prefix added to chunks is inconsistent: for most lessons only the first chunk gets `"Lesson N content: "`, while every chunk of the *last* lesson gets `"Course <title> Lesson N content: "`.

**Sessions** (`session_manager.py`) are in-memory only (lost on restart), keep the last `MAX_HISTORY` (2) exchanges, and are injected into the **system prompt** as formatted text rather than as message history.

All tunables (model, chunking, result count, history length, Chroma path) live in `backend/config.py`.
