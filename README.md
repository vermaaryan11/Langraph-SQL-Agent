# SQL Agent (LangGraph + Gradio)

A natural-language SQL agent for a small company SQLite database. Ask a
question in plain English, watch it turn into SQL, get validated, run, and
(if it fails) automatically repaired - then get a plain-English answer.

This project is an upgraded version of a simple 4-node LangGraph pipeline
(`get_schema -> generate_sql -> run_sql -> generate_answer`). The same core
idea is preserved; it adds SQL validation, automatic error repair,
conversation memory, and schema caching, while staying easy to read.

## What it does

```text
User:  Which department has the highest average salary?
Agent: Data Science has the highest average salary. It has 5 employees
       with an average salary of about $91,700.

User:  How many employees are in that department?
Agent: There are 5 employees in the Data Science department.
```

The agent only ever runs read-only `SELECT` / `WITH ... SELECT` queries. It
cannot INSERT, UPDATE, DELETE, DROP, ALTER, or otherwise modify the
database, no matter what the user asks.

## Architecture

```text
User
 |
 v
Gradio Chat  ---------------------------  New Chat / Clear Memory button
 |
 v
Thread / Session ID
 |
 v
Memory Layer (memory.py)  <- reads/writes bounded per-thread history
 |
 v
LangGraph (agent.py)
 |
 v
get_schema  --> Cache check (cache.py) --> HIT: cached schema
 |                                     \--> MISS: inspect DB, then cache it
 v
generate_sql (LLM)
 |
 v
validate_sql (plain Python - read-only check + SQLite EXPLAIN)
 |
 +-- invalid, retries left --> fix_sql (LLM) --> validate_sql (loop)
 |
 v (valid)
run_sql
 |
 +-- error, retries left --> fix_sql (LLM) --> validate_sql (loop)
 |
 v (success, or retries exhausted)
generate_answer (LLM)
 |
 v
update memory (memory.py)
 |
 v
User
```

## LangGraph flow

Nodes: `get_schema`, `generate_sql`, `validate_sql`, `fix_sql`, `run_sql`,
`generate_answer`.

Two conditional edges drive the retry loop:

- **After `validate_sql`**: if the query is valid, go to `run_sql`. If not,
  and retries remain, go to `fix_sql` (which always routes back into
  `validate_sql` to re-check the repaired query). If retries are exhausted,
  go straight to `generate_answer` with a graceful failure message.
- **After `run_sql`**: if execution succeeded, go to `generate_answer`. If
  it failed and retries remain, go to `fix_sql`. If retries are exhausted,
  go to `generate_answer`.

`MAX_RETRIES` (in `config.py`, default `3`) caps the repair loop so a
persistently broken query can never loop forever - the user gets a clear
explanation instead.

You can see this exact graph in code in `agent.py`:

```python
graph = StateGraph(State)

graph.add_node("get_schema", get_schema)
graph.add_node("generate_sql", generate_sql)
graph.add_node("validate_sql", validate_sql)
graph.add_node("fix_sql", fix_sql)
graph.add_node("run_sql", run_sql)
graph.add_node("generate_answer", generate_answer)

graph.add_edge(START, "get_schema")
graph.add_edge("get_schema", "generate_sql")
graph.add_edge("generate_sql", "validate_sql")

graph.add_conditional_edges("validate_sql", route_after_validation, {...})
graph.add_edge("fix_sql", "validate_sql")
graph.add_conditional_edges("run_sql", route_after_execution, {...})

graph.add_edge("generate_answer", END)

compiled_app = graph.compile(checkpointer=checkpointer)
```

## State vs Memory vs Cache

This is the most important conceptual distinction in the project:

| Concept | Lives in | Scope | Example |
|---|---|---|---|
| **State** | `agent.py` (`State` TypedDict) | One single graph run (one question) | `sql_query`, `sql_result`, `retry_count` |
| **Memory** | `memory.py` (`ConversationMemory`) | Across turns, within one chat thread | "the previous question was about Data Science" |
| **Cache** | `cache.py` (`SimpleCache`) | Across *all* threads and *all* users | The database schema text, computed once |

- **State** is thrown away after each question - it is just the working
  data for one pass through the graph.
- **Memory** is a small, bounded (last `MAX_MEMORY_TURNS` turns) record of
  what was asked and answered in *this* conversation, so follow-up
  questions like "that department" resolve correctly. It is keyed by a
  `thread_id` so separate chats never mix.
- **Cache** has nothing to do with conversations at all - it just avoids
  re-running `PRAGMA table_info` on every single question, since the
  schema rarely changes.

### Conversation memory details

- Each browser tab gets a random `thread_id` (a UUID) when the Gradio page
  loads (`gr.State` in `app.py`).
- Before the graph runs, `memory.conversation_memory.get_context(thread_id)`
  builds a short text block of the last few turns and passes it into the
  SQL-generation prompt as `conversation_context`.
- After the graph finishes, `memory.conversation_memory.add_turn(...)`
  stores the new question/SQL/answer, trimming old turns so the prompt
  never grows without bound.
- The compiled graph is also wired up with LangGraph's own `MemorySaver`
  checkpointer (keyed by the same `thread_id`), which makes the graph
  itself resumable per conversation - this is kept as a clearly separate,
  optional layer (see the comment above `checkpointer = MemorySaver()` in
  `agent.py`) so you can study the explicit `memory.py` logic without also
  having to reason about checkpoint internals.
- Click **New Chat / Clear Memory** in the UI to get a fresh `thread_id`
  and wipe that conversation's memory. This never touches the database or
  the schema cache.

### Schema caching details

`get_schema` (in `agent.py`) checks `cache.get_cached_schema()` first. On a
cache miss, it calls `database.get_schema_text()` (which runs
`sqlite_master` + `PRAGMA table_info` / `PRAGMA foreign_key_list`), then
stores the result with `cache.set_cached_schema()`. Every question after
that reuses the cached text - no repeated SQLite metadata queries. Log
lines (`Schema cache hit` / `Schema cache miss`) make this visible when you
run the app.

`cache.py` deliberately does **not** cache query *results*, since the
underlying data can change between questions and a stale cached result
would be a real correctness bug. See the note at the bottom of `cache.py`
for how you'd add TTL-based result caching later, safely, if you need it.

## SQL safety

`database.validate_sql_query()` is a plain Python function (no LLM
involved) that runs before every execution:

1. Rejects empty queries.
2. Requires the query to start with `SELECT` or `WITH`.
3. Rejects multiple statements (e.g. `SELECT ...; DROP ...`).
4. Rejects a blocklist of modifying keywords anywhere in the query:
   `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `CREATE`, `REPLACE`,
   `TRUNCATE`, `ATTACH`, `DETACH`, `VACUUM`, `REINDEX`, `GRANT`, `REVOKE`.
   (`PRAGMA` is also blocked outright by rule #2, since it can't start with
   `SELECT`/`WITH`.)
5. Runs `EXPLAIN QUERY PLAN <query>` against SQLite. This parses and binds
   the query - catching syntax errors and invalid table/column references
   - **without executing it or touching any data**.

Only after all of that passes does `run_sql` actually execute the query.

## Automatic error repair

If `validate_sql` or `run_sql` fails, the graph routes to `fix_sql`, which
sends the LLM the original question, the schema, the exact failed SQL, and
the exact SQLite error message, and asks for a corrected query. The fixed
query always goes back through `validate_sql` before it's trusted. This
repeats up to `MAX_RETRIES` times; if it's still failing, the user gets a
clear message instead of an infinite loop (see `prompts.build_failure_message`).

## File structure

```text
SQL_AGENT/
├── app.py              Gradio UI - chat, SQL/result/debug panels, thread IDs
├── agent.py             State, LangGraph nodes, conditional edges, compiled graph
├── database.py          DB connection, schema inspection, validation, execution
├── memory.py             Per-thread conversation memory (bounded history)
├── cache.py              In-process schema/metadata cache
├── prompts.py            All LLM prompt text (generation, repair, final answer)
├── config.py              Model name, retry limit, DB path, logging setup
├── company1.db            SQLite database (auto-created with sample data if missing)
├── requirements.txt
├── .env / .env.example
├── .gitignore
└── README.md
```

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Environment setup

```bash
cp .env.example .env
```

Then edit `.env` and set your real key:

```text
OPENAI_API_KEY=your-openai-api-key
```

`company1.db` is generated automatically on first run if it does not already
exist (see `database.ensure_database_exists`). The generated database is local
demo data and is ignored by git.

## Running it

```bash
python3 app.py
```

Then open the local URL Gradio prints (usually `http://127.0.0.1:7860`).

## Example questions

- "Which department has the highest average salary?"
- "Who are the top 3 highest paid employees?"
- "How many employees work in Engineering?"
- "What is the average performance rating by department?"
- Follow-up: "How many employees are in that department?"
- Follow-up: "Who is the highest-paid employee there?"

## Current limitations

- SQLite only, single local database file.
- Read-only: no way to write/update data through the agent (by design).
- Conversation memory is in-process and per-Python-process - it resets if
  the app restarts, and doesn't sync across multiple server instances.
- Schema cache is also in-process/in-memory - restarting the app clears it
  (harmless, since it's just re-computed on the next request).
- No authentication - anyone with access to the running app can query the
  database.
- No query-result caching (intentionally - see "Schema caching details").

## Future improvements

The architecture is deliberately kept simple but does not block adding,
later and independently:

- PostgreSQL / MySQL / multiple databases (swap `database.py`'s connection
  logic; `agent.py` and `app.py` wouldn't need to change)
- Persistent memory backend (SQLite/Postgres/Redis) behind the same
  `ConversationMemory` interface in `memory.py`
- Persistent LangGraph checkpointing (swap `MemorySaver` for
  `SqliteSaver`/`PostgresSaver` in `agent.py`)
- Redis-backed or TTL-based caching (swap the internals of `SimpleCache` in
  `cache.py`)
- Authentication, role-based permissions, per-user databases
- Human approval step before any (future) write operation
- Logging to a file or observability backend, LangSmith tracing
- REST API wrapper, Slack/Teams integration, MCP tools
- Charts/visualizations of query results
- CSV/Excel upload and querying, vector search / RAG over documentation
