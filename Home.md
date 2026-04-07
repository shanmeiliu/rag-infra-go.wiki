# RAG Platform (Go + pgvector)

A modular, production-oriented Retrieval-Augmented Generation (RAG) system built in Go.

This project demonstrates a clean architecture for building scalable RAG pipelines with:

- pluggable embedding providers (OpenAI + custom/local endpoints)
- pgvector-based similarity search
- hybrid retrieval (vector + keyword search)
- dynamic embedding storage per model
- ingestion pipeline with re-embedding support
- resilient external API calls (retry, timeout, circuit breaker)
- optional reranking stage
- metadata-aware retrieval filters
- streaming LLM responses over SSE

---

## 🚀 Features

### Core RAG Pipeline
- Query rewriting layer
- Embedding generation
- Hybrid retrieval:
  - vector similarity search (pgvector)
  - PostgreSQL full-text search
- Context assembly
- Optional reranking stage
- Metadata-aware filtering
- LLM-based answer generation
- Streaming answer generation via SSE

---

## 🔌 Embedding Providers (Switchable)

Supports multiple embedding sources via config:

- OpenAI embeddings (`text-embedding-3-small`)
- Custom/local embedding endpoints (API compatible)

Switch providers via `.env`:

```env
EMBEDDING_PROVIDER=openai
# or
EMBEDDING_PROVIDER=local
```

---

## 🧠 Embedding Profile System

Each embedding configuration is treated as an **embedding profile**:

* provider
* model
* dimension
* storage key

Profiles are:

* auto-detected when possible (dimension probing)
* persisted in database
* mapped to dedicated vector tables

---

## 🗄️ Storage Architecture

### Shared Tables

* `documents`
* `chunks`

### Per-Model Vector Tables

Examples:

* `chunk_embeddings_openai_text_embedding_3_small`
* `chunk_embeddings_local_nomic_embed_text`

Benefits:

* no dimension conflicts
* no mixing of embedding spaces
* easy switching between models
* supports experimentation across providers

---

## 🔍 Hybrid Retrieval (Vector + Keyword)

This project supports hybrid retrieval by combining:

### 1. Vector retrieval

* query embedding generation
* pgvector similarity search
* semantic recall

### 2. Keyword retrieval

* PostgreSQL full-text search (`tsvector`)
* exact term matching
* better handling of identifiers / uncommon terms

### 3. Merge strategy

Initial results from both channels are merged and scored together.

This improves retrieval quality for:

* exact product names
* error codes
* identifiers
* semantically similar phrasing
* mixed natural language + technical queries

---

## 🏷️ Metadata Filtering

Retrieval supports filtering on top of hybrid search.

Currently supported filters:

* `doc_id`
* `metadata` exact match

This allows the system to restrict retrieval before final ranking.

### Supported filter structure

```json
{
  "filters": {
    "doc_id": "doc-pgvector",
    "metadata": {
      "topic": "rag",
      "source": "docs"
    }
  }
}
```

### What this does

* `doc_id` limits search to a single logical document
* `metadata` applies exact-match filtering against JSONB metadata fields

This is useful for:

* source scoping
* topic scoping
* category scoping
* multi-collection style filtering within a shared chunk table

### Notes

This first implementation supports:

* exact string-style metadata matching
* combining `doc_id` and metadata filters together

It does not yet support:

* range filters
* partial matching
* array contains
* complex boolean expressions

---

## 🏁 Optional Reranking

After hybrid retrieval, candidate chunks can optionally be reranked by an external reranker model.

Pipeline:

```text
query
→ embeddings
→ vector retrieval
→ keyword retrieval
→ apply filters
→ merge candidates
→ reranker (optional)
→ final top K
→ LLM generation
```

### Supported reranker modes

#### `none`

Disable reranking entirely.

```env
RERANKER_PROVIDER=none
```

#### `http`

Use a generic HTTP reranker endpoint.

```env
RERANKER_PROVIDER=http
```

This is the recommended configuration for any third-party or self-hosted reranker service, including services such as LangSearch, as long as they expose an HTTP API.

### Important note about provider naming

Use:

```env
RERANKER_PROVIDER=http
```

Do **not** use vendor-specific values such as:

```env
RERANKER_PROVIDER=LangSearch
```

The current implementation treats rerankers generically as HTTP services. The vendor is represented by the endpoint and model configuration, not by the provider name.

---

## 📥 Ingestion API

Re-embed and store documents dynamically:

```bash
POST /api/ingest
```

Example:

```json
{
  "replace": true,
  "chunks": [
    {
      "chunk_id": "chunk-1",
      "doc_id": "doc-1",
      "content": "RAG stands for Retrieval-Augmented Generation",
      "metadata": { "topic": "rag", "source": "docs" }
    }
  ]
}
```

---

## 🌊 Streaming Chat Responses (SSE)

The chat API supports real-time streaming responses through Server-Sent Events.

Streaming endpoint:

```bash
POST /api/chat/stream
```

Each SSE event returns a JSON payload such as:

```json
{ "type": "token", "content": "partial text" }
```

Final event:

```json
{ "type": "done" }
```

Benefits:

* lower perceived latency
* better chat UX
* easier frontend incremental rendering

---

## ⚙️ Resilient Provider Calls

Embedding provider requests include:

* timeout
* retry with backoff
* circuit breaker

Configurable via `.env`:

```env
HTTP_TIMEOUT_SECONDS=20
HTTP_MAX_RETRIES=2
HTTP_RETRY_BASE_DELAY_MS=500
HTTP_CIRCUIT_THRESHOLD=3
HTTP_CIRCUIT_COOLDOWN_SECONDS=30
```

---

## 🔄 Dynamic Embedding Table Creation

At startup:

1. resolve embedding provider + model
2. detect embedding dimension (via probe if needed)
3. build embedding profile
4. ensure corresponding pgvector table exists
5. optionally create HNSW index
6. upsert profile metadata into DB

No manual migration is required for a new embedding profile.

---

## ⚡ HNSW Index Support

Each embedding table can optionally create an HNSW index for faster ANN retrieval.

Enable or disable via `.env`:

```env
ENABLE_HNSW_INDEX=true
```

When enabled, the app creates an index like:

```sql
CREATE INDEX IF NOT EXISTS chunk_embeddings_xxx_hnsw_idx
ON chunk_embeddings_xxx
USING hnsw (embedding vector_l2_ops);
```

This matches the current retrieval operator:

```sql
embedding <-> $1::vector
```

---

## 🏗️ Architecture Overview

```mermaid
flowchart LR
    Client[Client / API User] --> API[HTTP API Layer]

    API --> ChatService[Chat Service]

    ChatService --> Rewriter[Query Rewriter]
    ChatService --> Retriever[Hybrid Retriever]
    ChatService --> LLM[LLM Provider]

    Retriever --> Embedder[Embedding Provider]
    Retriever --> VectorStore[Vector Search]
    Retriever --> KeywordSearch[Keyword Search]
    Retriever --> Reranker[Optional Reranker]

    VectorStore --> PG[(PostgreSQL + pgvector)]
    KeywordSearch --> PG

    LLM --> ExternalLLM[(OpenAI / Local LLM)]
    Embedder --> ExternalEmbed[(OpenAI / Local Embedding API)]
    Reranker --> ExternalReranker[(HTTP Reranker API)]
```

---

## 🔄 Request Flow

```mermaid
sequenceDiagram
    participant User
    participant API
    participant ChatService
    participant Embedder
    participant DB
    participant Reranker
    participant LLM

    User->>API: POST /api/chat
    API->>ChatService: Ask(query, filters)

    ChatService->>Embedder: Embed(query)
    Embedder-->>ChatService: query vector

    ChatService->>DB: vector search with filters
    DB-->>ChatService: vector candidates

    ChatService->>DB: keyword search with filters
    DB-->>ChatService: keyword candidates

    ChatService->>Reranker: rerank merged candidates
    Reranker-->>ChatService: reranked candidates

    ChatService->>LLM: prompt + context
    LLM-->>ChatService: answer

    ChatService-->>API: response
    API-->>User: JSON response
```

---

## 🌊 Streaming Request Flow

```mermaid
sequenceDiagram
    participant User
    participant API
    participant ChatService
    participant Embedder
    participant DB
    participant Reranker
    participant LLM

    User->>API: POST /api/chat/stream
    API->>ChatService: Stream(query, filters)

    ChatService->>Embedder: Embed(query)
    Embedder-->>ChatService: query vector

    ChatService->>DB: vector search with filters
    DB-->>ChatService: vector candidates

    ChatService->>DB: keyword search with filters
    DB-->>ChatService: keyword candidates

    ChatService->>Reranker: rerank merged candidates
    Reranker-->>ChatService: reranked candidates

    ChatService->>LLM: stream(prompt + context)
    LLM-->>ChatService: token chunks
    ChatService-->>API: SSE token events
    API-->>User: text/event-stream
```

---

## 🗄️ Storage Design

```mermaid
flowchart TD

    subgraph Shared Tables
        Chunks[chunks table]
        Documents[documents table]
    end

    subgraph Embedding Tables
        E1[chunk_embeddings_openai_text_embedding_3_small]
        E2[chunk_embeddings_local_nomic_embed_text]
    end

    Documents --> Chunks
    Chunks --> E1
    Chunks --> E2
```

---

## 🔌 Provider System

```mermaid
flowchart LR

    Config[.env Config] --> ProviderFactory

    ProviderFactory --> OpenAIEmbed[OpenAI Embedding Client]
    ProviderFactory --> LocalEmbed[Local Embedding Client]

    ProviderFactory --> OpenAILLM[OpenAI LLM Client]
    ProviderFactory --> LocalLLM[Future Local LLM]

    OpenAIEmbed --> Profile[Embedding Profile]
    LocalEmbed --> Profile

    Profile --> Table[Dynamic Embedding Table]
```

---

## 🧠 Embedding Profile Lifecycle

```mermaid
flowchart TD

    Start[App Startup] --> LoadConfig[Load Provider Config]

    LoadConfig --> CreateClient[Create Embedding Client]

    CreateClient --> CheckDim{Dimension known?}

    CheckDim -- Yes --> BuildProfile
    CheckDim -- No --> Probe[Call Embed API]
    Probe --> DetectDim[Infer dimension]
    DetectDim --> BuildProfile

    BuildProfile --> SaveProfile[Upsert in DB]
    SaveProfile --> CreateTable[Ensure embedding table]
    CreateTable --> CreateIndex{HNSW enabled?}
    CreateIndex -- Yes --> HNSW[Create HNSW index]
    CreateIndex -- No --> Done[Startup complete]
    HNSW --> Done
```

---

## 📥 Ingestion Pipeline

```mermaid
flowchart LR

    Input[POST /api/ingest] --> Service[Ingestion Service]

    Service --> Embedder[Embedding Provider]
    Embedder --> Vector

    Service --> DBChunks[(chunks table)]
    Service --> DBVectors[(embedding table)]

    DBChunks --> DBVectors
```

---

## 🧱 Project Structure

```text
cmd/api/                 # application entrypoint

internal/
  chat/                  # orchestration layer
  db/                    # database connection + schema
  ingestion/             # ingestion pipeline
  memory/                # session memory
  providers/             # embedding + LLM providers
  rerank/                # reranker config + client
  retrieval/             # hybrid retrieval logic
  rewrite/               # query rewriting
  transport/             # HTTP handlers + SSE
  vectorstore/           # pgvector implementation

pkg/
  embedding/             # embedding interface
  vectorstore/           # vector store interface
  llm/                   # LLM interface
  reranker/              # reranker interface
```

---

## 🛠️ Setup

### 1. Start PostgreSQL with pgvector

```bash
docker run -d \
  --name rag-pgvector \
  -e POSTGRES_USER=rag_user \
  -e POSTGRES_PASSWORD=rag_password \
  -e POSTGRES_DB=rag_platform \
  -p 5432:5432 \
  -v /your/local/path:/var/lib/postgresql \
  pgvector/pgvector:0.8.2-pg18-trixie
```

---

### 2. Configure `.env`

## OpenAI embeddings

```env
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=your_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_CHAT_MODEL=gpt-4o-mini
```

## Local / custom embedding API

```env
EMBEDDING_PROVIDER=local
LOCAL_EMBEDDING_URL=https://your-api/api/v1/embeddings
LOCAL_EMBEDDING_API_KEY=your_key
LOCAL_EMBEDDING_MODEL=nomic-embed-text-v2-moe:latest
LOCAL_EMBEDDING_DIM=0
DISABLE_EMBEDDING_PROBE=false
```

## HTTP resilience settings

```env
HTTP_TIMEOUT_SECONDS=20
HTTP_MAX_RETRIES=2
HTTP_RETRY_BASE_DELAY_MS=500
HTTP_CIRCUIT_THRESHOLD=3
HTTP_CIRCUIT_COOLDOWN_SECONDS=30
```

## HNSW index toggle

```env
ENABLE_HNSW_INDEX=true
```

---

## Reranker configuration

### Disable reranker

```env
RERANKER_PROVIDER=none
RERANKER_URL=
RERANKER_API_KEY=
RERANKER_MODEL=
RERANKER_TOP_K=5
```

### Enable reranker through HTTP

Use this for any HTTP-based reranker service.

```env
RERANKER_PROVIDER=http
RERANKER_URL=https://your-reranker-endpoint
RERANKER_API_KEY=your_api_key
RERANKER_MODEL=your-reranker-model
RERANKER_TOP_K=5
```

### Example: using LangSearch through the generic HTTP client

Even if the actual provider is LangSearch, the config should still look like this:

```env
RERANKER_PROVIDER=http
RERANKER_URL=https://your-langsearch-reranker-endpoint
RERANKER_API_KEY=your_langsearch_api_key
RERANKER_MODEL=your_langsearch_reranker_model
RERANKER_TOP_K=5
```

### Why `http` instead of `LangSearch`

The code currently routes rerankers by transport type, not by vendor name.

So:

* `http` means “use the generic HTTP reranker client”
* the actual vendor is determined by:

  * `RERANKER_URL`
  * `RERANKER_API_KEY`
  * `RERANKER_MODEL`

---

### Expected reranker request format

The HTTP reranker client sends requests like:

```json
{
  "model": "your-reranker-model",
  "query": "What is pgvector?",
  "documents": [
    "pgvector is a PostgreSQL extension for vector similarity search",
    "Redis is an in-memory key-value store",
    "pgvector supports IVF and HNSW indexing"
  ],
  "top_n": 5
}
```

### Expected reranker response format

The client expects a response like:

```json
{
  "results": [
    { "index": 0, "relevance_score": 0.98 },
    { "index": 2, "relevance_score": 0.91 }
  ]
}
```

Where:

* `index` refers to the position of the document in the original `documents` array
* `relevance_score` is the reranker score

---

### Test reranker with curl

```bash
curl https://your-reranker-endpoint \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-reranker-model",
    "query": "What is pgvector?",
    "documents": [
      "pgvector is a PostgreSQL extension for vector similarity search",
      "Redis is an in-memory key-value store",
      "pgvector supports IVF and HNSW indexing"
    ],
    "top_n": 3
  }'
```

---

### 3. Run the service

```bash
go run ./cmd/api
```

---

## 🧪 Usage

### Health check

```bash
curl http://localhost:8080/healthz
```

---

### Ingest data

```bash
curl -X POST http://localhost:8080/api/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "replace": true,
    "chunks": [
      {
        "chunk_id": "chunk-1",
        "doc_id": "doc-rag-basics",
        "content": "RAG stands for Retrieval-Augmented Generation.",
        "metadata": {"topic": "rag", "source": "docs"}
      },
      {
        "chunk_id": "chunk-2",
        "doc_id": "doc-pgvector",
        "content": "pgvector enables vector similarity search directly inside PostgreSQL.",
        "metadata": {"topic": "pgvector", "source": "docs"}
      }
    ]
  }'
```

---

### Query (standard response)

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "session_id":"demo",
    "query":"What is pgvector?"
  }'
```

---

### Query with `doc_id` filter

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "session_id":"demo",
    "query":"What is pgvector?",
    "filters": {
      "doc_id": "doc-pgvector"
    }
  }'
```

---

### Query with metadata filter

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "session_id":"demo",
    "query":"What is retrieval?",
    "filters": {
      "metadata": {
        "topic": "rag"
      }
    }
  }'
```

---

### Query with combined filters

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "session_id":"demo",
    "query":"What is hybrid retrieval?",
    "filters": {
      "doc_id": "doc-rag-basics",
      "metadata": {
        "topic": "rag",
        "source": "docs"
      }
    }
  }'
```

---

### Query (streaming SSE response)

```bash
curl -N -X POST http://localhost:8080/api/chat/stream \
  -H "Content-Type: application/json" \
  -d '{
    "session_id":"demo-stream",
    "query":"What is pgvector?",
    "filters": {
      "metadata": {
        "source": "docs"
      }
    }
  }'
```

---

## ⚠️ Important Notes

### Re-ingestion required when switching embedding models

Embedding spaces are not compatible across models.

When changing:

* provider
* embedding model

You must re-ingest data for that embedding profile.

---

### Dimension handling

* OpenAI → fixed dimension in code
* local/custom → auto-detected via probe when possible
* optional override supported for custom endpoints

---

### `.env` loading

The application supports local `.env` loading for development.

If needed, you can also set:

```bash
ENV_FILE=/absolute/path/to/.env
```

to force a specific env file.

---

### Reranker is optional

If reranking is disabled:

```env
RERANKER_PROVIDER=none
```

the system still works normally using merged hybrid retrieval results.

---

### Reranker failure behavior

The reranker is a post-processing enhancement. If the reranker is unavailable or returns an error, the system can fall back to the merged hybrid retrieval results.

This keeps retrieval functional even when the reranker is down.

---

### Filtering behavior

Filtering is applied during retrieval, before final ranking and generation.

That means:

* vector retrieval respects filters
* keyword retrieval respects filters
* reranking only sees filtered candidates

This is the expected behavior for source-scoped retrieval.

---

## 🧠 Future Improvements

* switchable LLM providers
* resilient LLM failover across multiple models
* richer metadata filtering operators
* array / tag filters
* date/range filters
* batch/file ingestion pipeline
* observability (metrics + tracing)
* multi-tenant support

---

## 📌 Summary

This project demonstrates:

* clean architecture for RAG systems
* pluggable provider design
* scalable vector storage strategy
* hybrid retrieval
* optional reranking
* metadata-aware retrieval
* resilient provider integration
* real-time SSE streaming responses

---

## 🧾 License

MIT



