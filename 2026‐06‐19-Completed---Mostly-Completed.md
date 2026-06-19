## Completed / Mostly Completed

### 🔍 Hybrid Retrieval — **Completed**

You implemented a hybrid retrieval pipeline that combines semantic vector search with keyword search.

Technical explanation:

The retrieval layer uses two signals. First, it embeds the rewritten user query and performs pgvector search against the active embedding table. Second, it runs PostgreSQL full-text search using `tsvector` / `plainto_tsquery` over the raw chunk text. The results are merged by chunk ID, deduplicated, scored with a weighted hybrid score, and then optionally passed through a reranker before selecting the final top documents.

It also supports metadata filtering, such as:

```json
{
  "metadata": {
    "source_group": "interview_prep"
  }
}
```

This is how the system separates recruiter-facing knowledge from interview-prep knowledge.

Status:

```text
✅ Vector search
✅ Keyword search
✅ Metadata filtering
✅ Deduplication
✅ Reranking
✅ Source group isolation
```

---

### 🧠 Query Processing — **Partially Completed**

You have context-aware query rewriting.

Technical explanation:

Before retrieval, the chat service loads conversation history from memory and passes the current query plus history into a rewriter. The rewritten query is used for local retrieval so follow-up questions can be resolved with context.

Example:

```text
User: Tell me about her backend experience
Next: What about AI projects?
```

The rewriter can turn the second query into a fuller standalone retrieval query.

Status:

```text
✅ Query rewriting
✅ Multi-turn context support
❌ Question decomposition
```

Question decomposition is still future work. That would mean splitting complex questions into sub-questions and retrieving separately.

---

### 💬 Conversation Memory — **Partially Completed**

You have basic multi-turn memory.

Technical explanation:

The chat service stores user and assistant messages by `session_id` in an in-memory store. Each new request loads prior messages and uses them for query rewriting and prompt context.

Status:

```text
✅ Session-based conversation memory
✅ Multi-turn retrieval support
❌ Sliding window memory
❌ Summarization for long contexts
❌ Token-aware memory trimming
```

Right now it works well for local/dev sessions, but for production you would eventually want Redis/Postgres-backed memory, message limits, and summarization.

---

### ⚙️ Model Routing & Fallback — **Mostly Completed**

You added OpenAI-compatible model support plus fallback to local Ollama.

Technical explanation:

The main LLM client is OpenAI-compatible, so it can point to OpenAI, OpenRouter, or any compatible local endpoint. You added a fallback client that tries the primary model first and falls back to another OpenAI-compatible endpoint, such as local Ollama, on retryable failures like `429`, `500`, `502`, `503`, timeout, connection reset, or circuit-breaker errors.

Status:

```text
✅ OpenAI-compatible provider
✅ OpenRouter support
✅ Ollama fallback support
✅ Timeout/retry handling
✅ Basic circuit breaker in HTTP layer
⚠️ Priority-based routing is simple primary/fallback, not multi-provider ranking yet
```

Good interviewer wording:

> I designed the LLM layer behind an interface so the chat service does not depend on a specific provider. The current implementation supports a primary OpenAI-compatible provider and a fallback provider, which lets me use OpenRouter in normal cases and fall back to local Ollama if the upstream provider is unavailable.

---

### 📦 Document Ingestion Pipeline — **Completed**

You have a working ingestion pipeline for uploaded files and GitHub markdown.

Technical explanation:

The system supports admin-managed source ingestion. Uploaded files are saved, parsed into text, cleaned, chunked, embedded, and stored in Postgres/pgvector. Each chunk keeps metadata such as source ID, source type, source group, filename, parser, chunk index, and chunk count.

Supported sources include:

```text
.txt
.md
.docx
GitHub markdown files
```

Status:

```text
✅ File upload
✅ Text extraction
✅ Text cleaning
✅ Chunking
✅ Embedding
✅ Vector storage
✅ GitHub markdown ingestion
✅ Source sync/delete
✅ Source group metadata
```

Important design detail:

Your system can switch embedding models by using model-specific embedding tables. If the embedding model changes, chunks must be re-embedded, but the original text chunks do not necessarily need to be re-uploaded.

---

### 📡 Streaming Responses — **Completed**

You implemented Server-Sent Events streaming.

Technical explanation:

The backend exposes a streaming chat endpoint that returns an SSE stream. It first sends a `sources` event containing retrieved documents, rewritten query, mode, and web results, then streams token chunks from the LLM as `token` events, and finally sends a `done` event.

Status:

```text
✅ SSE endpoint
✅ Token streaming
✅ Source event before answer
✅ Streaming fallback when provider returns empty stream
```

---

### 🌐 Hybrid Web Search — **Completed MVP**

This was added after the original README plan, and it is a strong feature.

Technical explanation:

The backend supports `answer_mode=hybrid`. In local mode, it only uses internal RAG retrieval. In hybrid mode, it performs local RAG retrieval and also calls Tavily for live web search. Web results are added as a separate prompt section, not mixed into the vector database. The API also returns `web_results` separately for debugging and source visibility.

Example request:

```json
{
  "session_id": "screen2gpt-local",
  "query": "What are the latest Go features?",
  "source_group": "interview_prep",
  "mode": "InterviewPrep",
  "answer_mode": "hybrid"
}
```

Status:

```text
✅ Tavily integration
✅ Hybrid answer mode
✅ Local RAG + web context
✅ Web results returned in API
✅ Graceful fallback if Tavily fails
```

Important implementation detail:

You use the rewritten query for local retrieval, but the sanitized original query for Tavily. This avoids bad web-search queries caused by long conversation-history rewrites.

---

## Not Completed / Future Work

### Question Decomposition — **Not Yet**

Future version:

```text
Complex question
↓
Break into sub-questions
↓
Retrieve for each
↓
Merge evidence
↓
Answer
```

Useful for questions like:

```text
Compare Redis, Kafka, and RabbitMQ for distributed systems.
```

---

### Token-Aware Context Management — **Not Yet**

Currently, the prompt includes history and retrieved chunks, but there is no full token-budget manager.

Future version would:

```text
estimate token budget
prioritize top sources
trim old memory
summarize older conversation
prevent context overflow
```

---

### Observability — **Mostly Planned**

Current observability is mostly logs and returned metadata.

Not yet implemented:

```text
trace IDs
structured pipeline logs
per-step latency
retrieval score logs
LLM provider timing
Tavily timing
reranker timing
```

Good future design:

```text
request_id
rewrite_ms
embedding_ms
retrieval_ms
rerank_ms
web_search_ms
llm_ms
total_ms
```

---

## Strong Summary for Interview

You can describe it like this:

> I built a Go-based RAG backend with a modular retrieval and model architecture. The system supports document ingestion from uploads and GitHub markdown, chunks documents with metadata, embeds them into pgvector, and retrieves using a hybrid approach combining vector similarity and PostgreSQL full-text search. Results are deduplicated and optionally reranked before being passed to the LLM. I also added source-group isolation, so the same backend can serve separate knowledge bases like recruiter-facing profile data and private interview-prep content. On the model side, the LLM client is provider-agnostic and supports OpenAI-compatible providers with fallback to local Ollama. Recently I added Tavily-powered hybrid web search, where `answer_mode=hybrid` combines local RAG context with live web results while keeping the frontend and Screen2GPT clients simple.
