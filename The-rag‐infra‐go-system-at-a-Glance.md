# RAG Platform (Go + pgvector)

A modular, production-oriented Retrieval-Augmented Generation (RAG) system built in Go.

This project demonstrates a clean architecture for building scalable RAG pipelines with:

- pluggable embedding providers (OpenAI + custom/local endpoints)
- pgvector-based similarity search
- dynamic embedding storage per model
- ingestion pipeline with re-embedding support
- resilient external API calls (retry, timeout, circuit breaker)

---

## Architecture Overview
```mermaid
flowchart LR
    Client[Client / API User] --> API[HTTP API Layer]

    API --> ChatService[Chat Service]
    
    ChatService --> Rewriter[Query Rewriter]
    ChatService --> Retriever[Retriever]
    ChatService --> LLM[LLM Provider]

    Retriever --> Embedder[Embedding Provider]
    Retriever --> VectorStore[Vector Store]

    VectorStore --> PG[(PostgreSQL + pgvector)]

    LLM --> ExternalLLM[(OpenAI / Local LLM)]

    Embedder --> ExternalEmbed[(OpenAI / Local Embedding API)]
```

## Request Flow (RAG Pipeline)
### Request Flow
```mermaid
sequenceDiagram
    participant User
    participant API
    participant ChatService
    participant Embedder
    participant DB
    participant LLM

    User->>API: POST /api/chat
    API->>ChatService: Ask(query)

    ChatService->>Embedder: Embed(query)
    Embedder-->>ChatService: query vector

    ChatService->>DB: vector search (pgvector)
    DB-->>ChatService: top K chunks

    ChatService->>LLM: prompt + context
    LLM-->>ChatService: answer

    ChatService-->>API: response
    API-->>User: JSON response
```
### Core RAG Pipeline
- Query rewriting layer
- Embedding generation
- Vector similarity search (pgvector)
- Context assembly
- LLM-based answer generation

---

## Provider System

### Provider System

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
### 🔌 Embedding Providers (Switchable)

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
## Embedding Profile Lifecycle
### Embedding Profile Lifecycle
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
```
### 🧠 Embedding Profile System

Each embedding configuration is treated as a **profile**:

* provider
* model
* dimension
* storage key

Profiles are:

* auto-detected (dimension probing)
* persisted in database
* mapped to dedicated vector tables

---

## Storage Architecture
### Storage Design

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

    Chunks --> E1
    Chunks --> E2

    Documents --> Chunks
```
#### Shared Tables

* `documents`
* `chunks`

#### Per-Model Vector Tables

* `chunk_embeddings_openai_text_embedding_3_small`
* `chunk_embeddings_local_nomic_embed_text`

Benefits:

* no dimension conflicts
* no mixing of embedding spaces
* easy switching between models
* supports experimentation across providers

---
## Ingestion Flow
### Ingestion Pipeline

```mermaid
flowchart LR

    Input[POST /api/ingest] --> Service[Ingestion Service]

    Service --> Embedder[Embedding Provider]
    Embedder --> Vector

    Service --> DBChunks[(chunks table)]
    Service --> DBVectors[(embedding table)]

    DBChunks --> DBVectors
```

###  Ingestion API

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
      "metadata": { "topic": "rag" }
    }
  ]
}
```

---

### 🔍 Vector Search (pgvector)

* Uses `<->` operator for similarity
* Joins embedding table with chunk content
* Supports top-K retrieval

---

### ⚙️ Resilient Provider Calls

All embedding requests include:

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

### 🔄 Dynamic Embedding Table Creation

At startup:

1. resolve embedding provider + model
2. detect embedding dimension (via probe if needed)
3. create embedding profile
4. create corresponding pgvector table

No manual migration needed.

---

## 🧱 Project Structure

```
cmd/api/                 # application entrypoint

internal/
  chat/                  # orchestration layer
  db/                    # database connection + schema
  ingestion/             # ingestion pipeline
  memory/                # session memory
  providers/             # embedding + LLM providers
  retrieval/             # vector retrieval logic
  rewrite/               # query rewriting
  transport/             # HTTP handlers
  vectorstore/           # pgvector implementation

pkg/
  embedding/             # embedding interface
  vectorstore/           # vector store interface
  llm/                   # LLM interface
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

#### OpenAI

```env
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=your_key
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

#### Local / Custom API

```env
EMBEDDING_PROVIDER=local
LOCAL_EMBEDDING_URL=https://your-api/api/v1/embeddings
LOCAL_EMBEDDING_API_KEY=your_key
LOCAL_EMBEDDING_MODEL=nomic-embed-text-v2-moe:latest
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
GET /healthz
```

---

### Ingest data

```bash
POST /api/ingest
```

---

### Query

```bash
POST /api/chat
```

Example:

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"session_id":"demo","query":"What is pgvector?"}'
```

---

## ⚠️ Important Notes

### Re-ingestion required when switching models

Embedding spaces are not compatible across models.

When changing:

* provider
* model

You must re-ingest data:

```json
{ "replace": true }
```

---

### Dimension handling

* OpenAI → fixed dimension (1536)
* local/custom → auto-detected via probe
* optional override via `.env`

---

## 🧠 Future Improvements

* streaming LLM responses (SSE)
* hybrid retrieval (BM25 + vector)
* HNSW index creation
* batch/file ingestion pipeline
* observability (metrics + tracing)
* multi-tenant support

---

## 📌 Summary

This project demonstrates:

* clean architecture for RAG systems
* pluggable provider design
* scalable vector storage strategy
* production-ready API integration patterns

---

## 🧾 License

MIT






