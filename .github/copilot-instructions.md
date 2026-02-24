# FastMCP Netflix Server — AI Agent Instructions

## Project Purpose & Important Notes

This is a purely educational project designed to demonstrate how to build a FastMCP server that interfaces with a PostgreSQL database. The code should be clear, well-structured, and most importantly, easy to understand for developers who are new to FastMCP and Python.

Since it's educational, the focus is on readability and best practices rather than performance optimizations or advanced features. The features implemented are intentionally basic to serve as a solid foundation for learning. 

- For the sake of simplicity, we are going to use only movies.
- All tools will return weekly viewing stats only (no semi-annual data).
- The database schema is fixed and should not be modified.
- Never remote comments and explanations - they are there to help learners understand the code.
- If there's OpenAI in the code, always use GPT-5-mini (unless user wants other model)


## How to find help

In order use:

- the #docs MCP, you can ask questions about the MCP specification, FastMCP library, or general MCP concepts.
- the #code MCP, you can see a working code example of a server and a client and a practical documentation of the FastMCP library.
- the #deepwiki MCP, you can ask questions about FastMCP if you don't find the answer in the #docs MCP


## Project Overview

This is a **FastMCP server** that exposes Netflix viewing data (movies, TV shows, weekly rankings) through the Model Context Protocol (MCP). The server uses SQLAlchemy ORM with PostgreSQL and follows FastMCP's decorator-based patterns.

**Key architecture**: `server/main.py` contains all tools (6 total). `client/main.py` is for manual testing. The database has 4 tables: `movie`, `tv_show`, `season`, `view_summary`.

## Critical Patterns (READ FIRST)

### 1. Tool Definition Pattern

Every tool in this codebase follows this exact structure:

```python
@mcp.tool(timeout=20.0)
def tool_name(
    required_param: str,
    optional_param: str = "default",
    db: Session = Depends(get_db_session),  # ALWAYS use dependency injection
) -> list:  # or -> dict
    """Docstring becomes tool description sent to LLM clients.
    
    Args section is critical - these become the tool's inputSchema.
    
    Args:
      required_param: Description here.
      optional_param: Description. Defaults to 'default'.
    """
    # Implementation here
```

**Never create sessions manually** (`db = SessionLocal()`). Always use `db: Session = Depends(get_db_session)` - this guarantees cleanup even on exceptions/timeouts and prevents connection pool exhaustion.

### 1a. Context Pattern (NEW)

Many tools now use the **Context** object to access MCP session features:

```python
from fastmcp.dependencies import CurrentContext
from fastmcp.server.context import Context

@mcp.tool(timeout=20.0)
async def tool_with_context(
    param: str,
    db: Session = Depends(get_db_session),
    ctx: Context = CurrentContext(),  # Context dependency
) -> list:
    """Tool with Context support.
    
    Args:
      param: Description here.
    """
    # Log activity
    await ctx.info(f"Processing {param}")
    
    # Query database (sync code in async function works fine)
    results = db.query(Movie).filter(...).all()
    
    # Debug logging
    await ctx.debug(f"Found {len(results)} results")
    
    return results
```

**Context Features Implemented:**
- **Logging**: `await ctx.info()`, `await ctx.debug()`, `await ctx.warning()`, `await ctx.error()`
- **Session State**: `await ctx.set_state()`, `await ctx.get_state()`, `await ctx.delete_state()`
- **Progress Reporting**: `await ctx.report_progress(current, total, message)`
- **Resource Access**: `await ctx.read_resource(uri)`

**Async vs Sync:**
- Use `async def` when using Context (Context methods are async)
- Sync database code (SQLAlchemy) works fine in async functions
- FastMCP runs sync code in a threadpool automatically
- You can mix sync and async tools in the same server

See `CONTEXT_FEATURES.md` for comprehensive documentation and `server/tools.py` for examples.

### 2. Data Model — WEEKLY Focus

**Important**: All viewing stats tools now return **WEEKLY data only**. The `duration` parameter was removed.

- `view_summary.duration = 'WEEKLY'` → 7-day snapshots with rankings (positions 1-10)
- `view_summary.duration = 'SEMI_ANNUALLY'` → exists but NOT used by any tools
- Weekly rows have: `view_rank`, `cumulative_weeks_in_top10`, `hours_viewed`, `views`
- WEEKLY and SEMI_ANNUALLY periods **do overlap in time** (weeks fall within 6-month periods) but have different start/end dates

### 3. Query Patterns

**Movie viewing stats**:
```python
db.query(Movie.title, *_VIEW_COLS)
  .join(ViewSummary, ViewSummary.movie_id == Movie.id)
  .filter(Movie.title.ilike(f"%{search}%"))
  .filter(ViewSummary.duration == "WEEKLY")  # Always filter for WEEKLY
  .order_by(ViewSummary.start_date)
```

**Season viewing stats** (same pattern, different tables):
```python
db.query(Season.title, *_VIEW_COLS)
  .join(ViewSummary, ViewSummary.season_id == Season.id)
  # ... rest identical to movie pattern
```

**Key point**: Don't use `.label("content_title")` - use column names directly (`Movie.title`, `Season.title`).

### 4. Error Handling

```python
# ✅ Correct - FastMCP sets isError=true automatically
raise ToolError("metric must be 'hours_viewed' or 'views'")

# ❌ Wrong - client sees this as success
return {"error": "invalid metric"}
```

### 5. Shared Constants

`_VIEW_COLS` tuple (line ~410) defines columns selected from `view_summary` for both movie and season stats tools. If you add/remove columns, update this tuple once rather than in multiple places.

## Database Schema Quick Reference

```
movie (11,960 rows)
  ├─ id, title, release_date, runtime
  └─ view_summary.movie_id → many weekly snapshots

tv_show (4,719 rows)
  └─ season (8,596 rows)
      ├─ tv_show_id (FK), season_number, title
      └─ view_summary.season_id → many weekly snapshots

view_summary (37,385 rows)
  ├─ movie_id | season_id (mutually exclusive, never both)
  ├─ duration ('WEEKLY' | 'SEMI_ANNUALLY')
  ├─ start_date, end_date
  ├─ hours_viewed, views (views can be NULL)
  └─ view_rank, cumulative_weeks_in_top10 (WEEKLY only)
```

**Data quirks**:
- `movie.locale` is NULL for ~95% of rows - don't filter on it
- `views` can be NULL even in WEEKLY rows - use `hours_viewed` as primary metric
- `view_rank` is 1-10 (top 10 only) or NULL

## Development Workflow

**Run server** (from workspace root):
```bash
cd server
fastmcp run main.py --transport http --port 8000
# Or: python main.py
# Server runs on http://0.0.0.0:8000/mcp (HTTP/Streamable HTTP transport)
# Runs in STATEFUL mode (required for elicitation/sampling)
# 
# IMPORTANT: Do NOT use `--reload` flag - it forces stateless mode for reload.
# Without --reload, the server runs in stateful mode (respects FASTMCP_STATELESS_HTTP=false).
```

**Test with client**:
```bash
cd client
python main.py
# Edit test cases in main.py, uncomment blocks to test different tools
```

**Database connection**: Requires `.env` with `DATABASE_URL=postgresql://user:pass@host/netflix`

## Naming Conventions

- Tool names: `get_weekly_movie_viewing_stats`, `get_weekly_season_viewing_stats` (explicit about WEEKLY)
- Return types: `-> list` for multiple results, `-> dict` for single/comparison results
- Query parameters: use `ilike` for case-insensitive partial matching (not `like`)

## What NOT to Do

1. **Don't add `duration` parameter** to viewing stats tools - we removed it to focus on WEEKLY only
2. **Don't create manual sessions** - always use `Depends(get_db_session)`
3. **Don't return error dicts** - always `raise ToolError(...)`
4. **Don't use tight timeouts** - database queries need at least 10 seconds (network + query time)
5. **Don't assume `views` is populated** - many WEEKLY rows have NULL views
6. **Don't use `--reload` flag** - it forces stateless mode, breaking elicitation/sampling. Run without reload: `fastmcp run main.py --transport http --port 8000`

## References

- `CONTEXT_FEATURES.md` - comprehensive Context features guide with examples
- `FASTMCP_BESTPRACTICES.md` - comprehensive FastMCP patterns and conventions
- `SCHEMA_COURSE.md` - detailed database schema documentation
- `server/tools.py` - all tool implementations with Context examples
- `server/resources.py` - resource implementations (some with Context)
- `server/database.py` - dependency injection pattern with `@contextmanager`
