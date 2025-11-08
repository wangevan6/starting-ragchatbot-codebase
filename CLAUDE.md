# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Start Commands

### Development
```bash
# Install dependencies
uv sync

# Run the application (port 8000)
./run.sh
# Or manually:
cd backend && uv run uvicorn app:app --reload --port 8000

# Access points:
# - Web UI: http://localhost:8000
# - API docs: http://localhost:8000/docs
```

### Environment Setup
```bash
# Required: Create .env file with your Anthropic API key
cp .env.example .env
# Then edit .env to add: ANTHROPIC_API_KEY=sk-ant-...
```

### Adding Course Documents
Place `.txt`, `.pdf`, or `.docx` files in the `/docs` directory. They are automatically loaded on application startup.

**Expected document format:**
```
Course Title: [title]
Course Link: [url]
Course Instructor: [name]

Lesson 0: [lesson title]
Lesson Link: [url]
[lesson content...]

Lesson 1: [next lesson title]
...
```

## Architecture Overview

### Tool-Based RAG Pattern
This is **not** a traditional RAG system with automatic retrieval. Instead, it uses **Claude's tool-calling** to decide when to search:

- Claude receives a `search_course_content` tool definition
- Claude decides IF search is needed (skips search for general knowledge)
- Only course-specific questions trigger semantic search
- System prompt enforces "one search per query maximum"

**Query Flow:**
```
User Query → FastAPI → RAGSystem → AIGenerator
    ↓
Claude API Call #1 (with tools)
    ↓
Claude decides: Direct answer OR use tool?
    ↓
If tool use → Execute CourseSearchTool → VectorStore.search()
    ↓
Claude API Call #2 (with search results)
    ↓
Final synthesized response
```

### Dual ChromaDB Collections

Two separate collections serve different purposes:

1. **`course_catalog`** (1 document per course)
   - Documents: Course titles
   - Metadata: instructor, course_link, lessons_json
   - Purpose: Course name resolution (fuzzy matching "MCP" → "Introduction to MCP")

2. **`course_content`** (many documents per course)
   - Documents: Lesson chunks with context prefixes
   - Metadata: course_title, lesson_number, chunk_index
   - Purpose: Semantic search for question answering

**Why two collections?**
- User says "search MCP" → fuzzy match in catalog → exact filter in content
- Separates naming/metadata search from semantic content search
- Prevents course name ambiguity in results

### Component Responsibilities

| Component | File | Purpose |
|-----------|------|---------|
| **RAGSystem** | `backend/rag_system.py` | Orchestrates all components, main business logic |
| **VectorStore** | `backend/vector_store.py` | ChromaDB wrapper, manages dual collections, semantic search |
| **AIGenerator** | `backend/ai_generator.py` | Claude API client, handles tool calling flow |
| **DocumentProcessor** | `backend/document_processor.py` | Parses course files, extracts lessons, chunks text |
| **CourseSearchTool** | `backend/search_tools.py` | Tool definition & execution, formats search results |
| **SessionManager** | `backend/session_manager.py` | In-memory conversation history (NOT persistent) |

### Text Chunking Strategy

**Sentence-based chunking with overlap** (`document_processor.py:25-91`):

```python
CHUNK_SIZE = 800        # characters per chunk (~200 tokens)
CHUNK_OVERLAP = 100     # character overlap between chunks
```

- Splits on sentence boundaries using smart regex (handles "Dr.", "U.S.A.", etc.)
- Never breaks mid-sentence
- Sliding window overlap ensures context continuity
- Each chunk gets metadata prefix: `"Course {title} Lesson {num} content: {text}"`

**Tuning:** Increase `CHUNK_SIZE` for more context per search result, decrease for faster searches. Increase `CHUNK_OVERLAP` if losing context at chunk boundaries.

### Session Management (In-Memory)

Sessions are stored in a Python dict and **lost on restart**:

```python
# session_manager.py
self.sessions: Dict[str, List[Message]] = {}
MAX_HISTORY = 2  # Keeps last 2 exchanges (4 messages)
```

Conversation history is passed to Claude as a formatted string in the system prompt. For production deployments with multiple servers, replace with Redis or a database.

### Configuration Tuning

All settings in `backend/config.py`:

| Setting | Default | When to Change |
|---------|---------|----------------|
| `CHUNK_SIZE` | 800 | ↑ for more context per result, ↓ for speed |
| `CHUNK_OVERLAP` | 100 | ↑ if context breaks between chunks |
| `MAX_RESULTS` | 5 | ↑ for more thorough search, ↓ for faster responses |
| `MAX_HISTORY` | 2 | ↑ for longer conversation memory |
| `EMBEDDING_MODEL` | all-MiniLM-L6-v2 | Change for domain-specific embeddings |
| `ANTHROPIC_MODEL` | claude-sonnet-4-20250514 | Update to newer Claude models |

## Common Development Tasks

### Modifying Search Behavior

**Change what Claude searches:**
- Edit `backend/ai_generator.py` lines 8-30 (SYSTEM_PROMPT)
- Modify tool instructions: "Use the search tool only for..."

**Change search filters:**
- Edit `backend/vector_store.py:118-133` (_build_filter method)
- Add new filter parameters to CourseSearchTool schema

**Change search ranking:**
- Default uses cosine similarity on embeddings
- Modify `backend/vector_store.py:92-98` (query parameters)
- ChromaDB supports distance metrics: L2, cosine, IP

### Adding New Tools for Claude

Implement the `Tool` abstract class in `backend/search_tools.py`:

```python
class MyNewTool(Tool):
    def get_tool_definition(self) -> Dict[str, Any]:
        return {
            "name": "my_tool_name",
            "description": "What this tool does",
            "input_schema": {
                "type": "object",
                "properties": {...},
                "required": [...]
            }
        }

    def execute(self, **kwargs) -> str:
        # Tool logic here
        return "Result string"

# Register in rag_system.py __init__:
self.my_tool = MyNewTool()
self.tool_manager.register_tool(self.my_tool)
```

### Adding New API Endpoints

Edit `backend/app.py`:

```python
@app.post("/api/my-endpoint")
async def my_endpoint(request: MyRequest):
    try:
        result = rag_system.some_method(request.param)
        return MyResponse(data=result)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### Changing Document Format Parser

Edit `backend/document_processor.py:97-259` (process_course_document method):

- Modify regex patterns for lesson extraction (line 166)
- Change metadata parsing (lines 116-139)
- Adjust chunk context prefixes (lines 184-243)

### Modifying the Frontend

Frontend is vanilla HTML/JS in `/frontend`:

- `index.html` - Structure and layout
- `script.js` - API calls, message handling, event listeners
- `style.css` - Styling

**Key JavaScript functions:**
- `sendMessage()` - Handles POST /api/query
- `addMessage()` - Renders messages with markdown support
- `loadCourseStats()` - Fetches course metadata

## Important Implementation Details

### Vector Search Flow

When `CourseSearchTool.execute()` is called:

1. **Course name resolution** (if course_name parameter provided):
   ```python
   # Searches course_catalog collection semantically
   _resolve_course_name("MCP") → "Introduction to MCP"
   ```

2. **Build filters**:
   ```python
   # Exact match on resolved course title and/or lesson number
   {"$and": [
       {"course_title": "Introduction to MCP"},
       {"lesson_number": 1}
   ]}
   ```

3. **Search content**:
   ```python
   course_content.query(
       query_texts=["query"],
       n_results=5,
       where=filter_dict
   )
   ```

4. **Format results** with metadata headers and track sources

### Two-Stage Claude API Interaction

For queries requiring tool use:

**Call 1:** Send query with tool definitions
```python
response = client.messages.create(
    messages=[{"role": "user", "content": query}],
    tools=[search_tool_definition],
    tool_choice={"type": "auto"}
)
# Claude returns: stop_reason="tool_use"
```

**Call 2:** Send tool results back to Claude
```python
messages = [
    {"role": "user", "content": original_query},
    {"role": "assistant", "content": [tool_use_block]},
    {"role": "user", "content": [tool_result_block]}
]
response = client.messages.create(messages=messages)
# Claude synthesizes final answer
```

See `backend/ai_generator.py:89-135` for implementation.

### Source Tracking

Sources flow through the system for UI display:

1. `CourseSearchTool.execute()` stores `self.last_sources = ["Course - Lesson N", ...]`
2. `ToolManager.get_last_sources()` retrieves them
3. `RAGSystem.query()` includes them in response
4. FastAPI returns `QueryResponse(sources=[...])`
5. Frontend displays in collapsible `<details>` element

Sources are reset after each query via `tool_manager.reset_sources()`.

### Incremental Document Loading

On startup (`backend/app.py:88-98`):

```python
rag_system.add_course_folder(docs_path, clear_existing=False)
```

- Checks existing courses via `vector_store.get_existing_course_titles()`
- Skips courses already in ChromaDB (deduplication by title)
- Only processes new documents
- Set `clear_existing=True` to rebuild entire index

## Testing & Debugging

### No Formal Test Suite
This codebase has no automated tests. Manual testing approach:

1. Start server: `./run.sh`
2. Open http://localhost:8000
3. Try suggested questions
4. Check API docs: http://localhost:8000/docs for Swagger UI

### Debugging Tool Usage

Check if Claude is using tools correctly:

1. Add logging to `backend/search_tools.py:52` (execute method)
2. Print tool parameters: `print(f"Tool called with: {query}, {course_name}, {lesson_number}")`
3. Check search results: `print(f"Found {len(results.documents)} results")`

### Debugging Vector Search

Inspect ChromaDB directly:

```python
# In Python shell or notebook
from backend.vector_store import VectorStore
from backend.config import config

store = VectorStore(config.CHROMA_PATH, config.EMBEDDING_MODEL)

# Check course count
print(store.get_course_count())

# Get all courses
print(store.get_existing_course_titles())

# Test search
results = store.search("MCP protocol", course_name=None, lesson_number=None)
print(results.documents)
```

### Common Issues

**"No course found matching X":**
- Course name doesn't exist in catalog
- Check loaded courses: GET /api/courses
- Verify document was processed on startup

**Empty search results:**
- Query too specific or embedding mismatch
- Try broader queries
- Check `MAX_RESULTS` setting (may need to increase)

**Session history not working:**
- Ensure `session_id` is being passed from frontend
- Check `currentSessionId` in browser console
- Sessions lost on server restart (in-memory only)

## Project Structure Notes

```
starting-ragchatbot-codebase/
├── backend/
│   ├── app.py                 # FastAPI entry point, routes
│   ├── rag_system.py          # Main orchestrator
│   ├── vector_store.py        # ChromaDB wrapper (dual collections)
│   ├── ai_generator.py        # Claude API client (tool calling)
│   ├── document_processor.py  # Document parsing & chunking
│   ├── search_tools.py        # Tool definitions (CourseSearchTool)
│   ├── session_manager.py     # In-memory conversation history
│   ├── models.py              # Pydantic data models
│   ├── config.py              # Centralized configuration
│   └── chroma_db/             # Vector database (created at runtime)
├── frontend/
│   ├── index.html             # Web UI
│   ├── script.js              # Client-side logic
│   └── style.css              # Styling
├── docs/                      # Course documents (auto-loaded)
├── .env                       # Environment variables (gitignored)
├── .env.example               # Template
├── pyproject.toml             # Python dependencies
├── run.sh                     # Startup script
└── README.md                  # Setup instructions
```

## Key Files to Understand

**Start here (in order):**
1. `backend/app.py` - API structure (simple, ~120 lines)
2. `backend/rag_system.py` - Orchestration logic
3. `backend/ai_generator.py` - Claude interaction pattern
4. `backend/vector_store.py` - Dual collection strategy
5. `backend/search_tools.py` - Tool implementation
6. `backend/document_processor.py` - Parsing complexity

**Critical configuration:**
- `backend/config.py` - All tunable parameters
- `backend/ai_generator.py:8-30` - System prompt that controls Claude's behavior

## Production Considerations

This codebase prioritizes simplicity over production readiness. For production deployment:

**Required changes:**
- Replace in-memory sessions with Redis/database
- Add logging (replace print statements with logging module)
- Add authentication/authorization
- Add rate limiting
- Implement proper error handling and retry logic
- Add health check endpoint
- Configure CORS properly (currently allows `*`)

**Recommended additions:**
- Unit tests (pytest)
- Integration tests for RAG flow
- Type checking (mypy/pyright)
- API versioning
- Monitoring and observability
- Document validation before indexing
- Batch processing for large document sets
- Caching layer for frequent queries
