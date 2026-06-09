# RAG Pipeline — Study Plan

Follow the dependency graph bottom-up. Each layer only makes sense once you understand what's below it.

---

## Step 1 — Data models: what flows through the system
**File:** `rag_pipeline/core/models.py`

Start here before anything else. Every function in every file passes these types around. Understand:
- `Document` — raw input (has `doc_id`, a content hash — note *why* it's a hash)
- `Chunk` — what a Document becomes after splitting (has `chunk_id`, also a hash — same reason)
- `RetrievedChunk` — a Chunk that came back from search, with a `score`
- `IndexingResult` and `QueryResult` — what the pipelines return to callers
- `IndexStatus` enum — the lifecycle states a document can be in

**Key question:** *Why are `doc_id` and `chunk_id` both deterministic hashes rather than random UUIDs?*

---

## Step 2 — Configuration
**File:** `rag_pipeline/config/settings.py`

Read the env var list at the top. You'll reference this throughout — when you see `settings.score_threshold` or `settings.rerank_top_n` in later files, you'll know what they are and how to tune them.

**Key question:** *What's the minimum you'd need to set to run this locally?*

---

## Step 3 — Services (the external system wrappers)

These three files are independent of each other. Read them in this order:

### 3a. `rag_pipeline/services/embedding_service.py`

This is the most important service to understand deeply. Focus on:
- The `embed()` method flow: cache lookup → API call → cache write → return
- Why `_cache_key()` includes the model name (cache invalidation on model swap)
- The L2 normalisation in `_embed_with_retry()` — *why* normalise at embed time rather than at query time?
- The retry loop with exponential backoff

**Key question:** *What happens if Redis is unavailable? Does the service fail or degrade gracefully?*

### 3b. `rag_pipeline/services/vector_store.py`

Focus on:
- `ensure_collection()` — what HNSW parameters are set and what they control (`m`, `ef_construct`)
- `upsert_chunks()` — note the UUID-v5 conversion from `chunk_id`; *why not just use the string directly?*
- `search()` vs `search_with_mmr()` — understand the tradeoff (relevance vs diversity)
- `_build_filter()` — how a plain Python dict becomes a Qdrant filter

### 3c. `rag_pipeline/services/reranker.py`

Shortest file, but important conceptually. Focus on:
- *Why* a cross-encoder is more accurate than the bi-encoder used for retrieval (the docstring explains this well)
- Why `_rerank_sync()` runs in a `ThreadPoolExecutor` instead of directly in async code
- What `bi_encoder_score` in the returned metadata is useful for

---

## Step 4 — Pipelines (orchestration)

### 4a. `rag_pipeline/pipelines/indexing_pipeline.py`

Trace one document through the system manually. Follow:
```
index_documents() → _index_one() → _chunk() → embed.embed() → store.upsert_chunks()
```
Notice:
- The `asyncio.Semaphore(_MAX_CONCURRENT)` and *why* it's needed
- How `_build_splitter()` uses tiktoken for accurate token counting (with a character-count fallback)
- `index_stream()` for large corpora — how it keeps memory bounded

### 4b. `rag_pipeline/pipelines/query_pipeline.py`

This is the centrepiece of the whole system. Read it in two passes:

**First pass** — the happy path through `query()`: embed → retrieve → rerank → generate.
Understand each stage (the comments label them 1–5).

**Second pass** — the advanced features:
- `use_query_rewrite` — when would you enable this? (typos, abbreviations)
- `use_hyde` — what is HyDE and why does it help keyword-style queries?
- `use_mmr` — when does diversity matter more than pure relevance?
- `chat()` — how history condensation makes multi-turn work

**Key question:** *If you disabled the reranker, what would change in answer quality vs latency?*

---

## Step 5 — API layer
**File:** `rag_pipeline/api/app.py`

By now you understand everything the API delegates to. Read it quickly — it's thin on purpose. Focus on:
- The `lifespan` context manager — how pipelines start up and shut down with the server
- The SSE streaming endpoint (`/query/stream`) — how `token_generator()` wraps the async generator
- The `ready()` health check — what it actually pings and why it's separate from `health()`

---

## Step 6 — Tests
**File:** `tests/test_pipelines.py`

Read the tests last. By now you'll understand *what* they're testing. Notice:
- How `patch()` replaces services so tests need no live API keys or running infrastructure
- `TestEmbeddingService` — the two paths it covers (cache hit vs miss)
- The patch paths like `rag_pipeline.pipelines.indexing_pipeline.EmbeddingService` — *why patch at the import site, not at the source?*

Run them:
```bash
pytest tests/ -v --asyncio-mode=auto
```

---

## Mental model

```
Request → api/app.py
              ↓
         pipelines/   ← orchestrates the services
              ↓
         services/    ← each wraps one external system
              ↓
         core/models  ← plain data, no I/O
```

**The one non-obvious insight that ties it all together:**
Every ID in this system is a deterministic hash. That single decision is what makes the whole pipeline idempotent — re-indexing the same document twice is a no-op because the same chunks produce the same IDs, and Qdrant upserts are idempotent.
