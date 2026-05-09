<html><head></head><body><h1>Current Database Design</h1><h2>Overview</h2><p>This system uses PostgreSQL with the <code inline="">pgvector</code> extension as the primary storage layer for Retrieval-Augmented Generation (RAG), authentication, source management, and the Charmaine Cat profile system.</p><p>The database design separates:</p><ul><li><p>raw text chunks</p></li><li><p>embedding vectors</p></li><li><p>embedding model profiles</p></li><li><p>source records</p></li><li><p>authentication/session data</p></li><li><p>public Charmaine Cat profile data</p></li></ul><p>The key design choice is that <strong>chunk text is stored once in the shared <code inline="">chunks</code> table</strong>, while <strong>embeddings are stored in model-specific embedding tables</strong>. This allows the system to support multiple embedding providers and models without changing the core chunk table.</p><hr><h2>Core RAG Tables</h2><h3><code inline="">documents</code></h3><pre><code class="language-sql">CREATE TABLE IF NOT EXISTS documents (
  id BIGSERIAL PRIMARY KEY,
  doc_id TEXT UNIQUE NOT NULL,
  title TEXT,
  source TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
</code></pre><p>The <code inline="">documents</code> table is intended to represent logical documents. In the current ingestion path, chunks are primarily written directly through <code inline="">doc_id</code>, while source-level management is handled through the <code inline="">sources</code> table and chunk metadata.</p>
Column | Type | Purpose
-- | -- | --
id | BIGSERIAL | Internal database ID
doc_id | TEXT UNIQUE | External logical document identifier
title | TEXT | Optional document title
source | TEXT | Optional source label
created_at | TIMESTAMPTZ | Creation timestamp

</body></html># Current Database Design

## Overview

This system uses PostgreSQL with the `pgvector` extension as the primary storage layer for Retrieval-Augmented Generation (RAG), authentication, source management, and the Charmaine Cat profile system.

The database design separates:

* raw text chunks
* embedding vectors
* embedding model profiles
* source records
* authentication/session data
* public Charmaine Cat profile data

The key design choice is that **chunk text is stored once in the shared `chunks` table**, while **embeddings are stored in model-specific embedding tables**. This allows the system to support multiple embedding providers and models without changing the core chunk table.

---

## Core RAG Tables

### `documents`

```sql
CREATE TABLE IF NOT EXISTS documents (
  id BIGSERIAL PRIMARY KEY,
  doc_id TEXT UNIQUE NOT NULL,
  title TEXT,
  source TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `documents` table is intended to represent logical documents. In the current ingestion path, chunks are primarily written directly through `doc_id`, while source-level management is handled through the `sources` table and chunk metadata.

| Column       | Type          | Purpose                              |
| ------------ | ------------- | ------------------------------------ |
| `id`         | `BIGSERIAL`   | Internal database ID                 |
| `doc_id`     | `TEXT UNIQUE` | External logical document identifier |
| `title`      | `TEXT`        | Optional document title              |
| `source`     | `TEXT`        | Optional source label                |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp                   |

---

### `chunks`

```sql
CREATE TABLE IF NOT EXISTS chunks (
  id BIGSERIAL PRIMARY KEY,
  chunk_id TEXT UNIQUE NOT NULL,
  doc_id TEXT NOT NULL,
  content TEXT NOT NULL,
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
  tsv tsvector,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `chunks` table stores the canonical text chunks used for retrieval. Each chunk has:

* a stable `chunk_id`
* a logical `doc_id`
* raw text content
* flexible JSONB metadata
* a generated `tsv` column for keyword search

The `tsv` column is maintained by a PostgreSQL trigger:

```sql
CREATE OR REPLACE FUNCTION chunks_tsv_trigger()
RETURNS trigger AS $$
begin
  new.tsv := to_tsvector('english', coalesce(new.content, ''));
  return new;
end
$$ LANGUAGE plpgsql;
```

A trigger runs before insert/update:

```sql
CREATE TRIGGER tsv_update
BEFORE INSERT OR UPDATE ON chunks
FOR EACH ROW
EXECUTE FUNCTION chunks_tsv_trigger();
```

Indexes:

```sql
CREATE INDEX IF NOT EXISTS idx_chunks_doc_id ON chunks(doc_id);
CREATE INDEX IF NOT EXISTS idx_chunks_metadata ON chunks USING GIN (metadata);
CREATE INDEX IF NOT EXISTS idx_chunks_tsv ON chunks USING GIN (tsv);
```

| Column       | Type          | Purpose                       |
| ------------ | ------------- | ----------------------------- |
| `id`         | `BIGSERIAL`   | Internal database ID          |
| `chunk_id`   | `TEXT UNIQUE` | Stable chunk identifier       |
| `doc_id`     | `TEXT`        | Logical document ID           |
| `content`    | `TEXT`        | Chunk text                    |
| `metadata`   | `JSONB`       | Source and retrieval metadata |
| `tsv`        | `tsvector`    | Full-text search vector       |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp            |

The base schema creates the `vector` extension, the `documents` table, the `chunks` table, JSONB/tsvector indexes, and the `tsv` update trigger. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/schema.go)][1])

---

## Embedding Profile Design

### `embedding_profiles`

```sql
CREATE TABLE IF NOT EXISTS embedding_profiles (
  id BIGSERIAL PRIMARY KEY,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  dimension INTEGER NOT NULL,
  storage_key TEXT UNIQUE NOT NULL,
  table_name TEXT UNIQUE NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `embedding_profiles` table records which embedding providers and models have been used.

Examples:

| Provider | Model                            | Storage Key                            | Table Name                                              |
| -------- | -------------------------------- | -------------------------------------- | ------------------------------------------------------- |
| `openai` | `text-embedding-3-small`         | `openai_text_embedding_3_small`        | `chunk_embeddings_openai_text_embedding_3_small`        |
| `local`  | `nomic-embed-text-v2-moe:latest` | `local_nomic_embed_text_v2_moe_latest` | `chunk_embeddings_local_nomic_embed_text_v2_moe_latest` |

The active embedding profile is marked through `is_active`. When a new profile is upserted as active, the code first sets all existing profiles to inactive, then inserts or updates the selected profile. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/provider_profiles.go)][2])

| Column        | Type          | Purpose                       |
| ------------- | ------------- | ----------------------------- |
| `id`          | `BIGSERIAL`   | Internal ID                   |
| `provider`    | `TEXT`        | Embedding provider name       |
| `model`       | `TEXT`        | Embedding model name          |
| `dimension`   | `INTEGER`     | Vector dimension              |
| `storage_key` | `TEXT UNIQUE` | Sanitized provider/model key  |
| `table_name`  | `TEXT UNIQUE` | Physical embedding table name |
| `is_active`   | `BOOLEAN`     | Active retrieval profile      |
| `created_at`  | `TIMESTAMPTZ` | Creation timestamp            |
| `updated_at`  | `TIMESTAMPTZ` | Last update timestamp         |

---

## Dynamic Embedding Tables

For every embedding profile, the system creates a dedicated embedding table:

```sql
CREATE TABLE IF NOT EXISTS chunk_embeddings_<storage_key> (
  chunk_id TEXT PRIMARY KEY REFERENCES chunks(chunk_id) ON DELETE CASCADE,
  embedding VECTOR(<dimension>) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

If HNSW is enabled:

```sql
CREATE INDEX IF NOT EXISTS chunk_embeddings_<storage_key>_hnsw_idx
ON chunk_embeddings_<storage_key>
USING hnsw (embedding vector_l2_ops);
```

This means embeddings are **not stored in the shared `chunks` table**. They are stored in separate model-specific tables.

This design allows different embedding models to coexist, because each embedding model can have a different vector dimension. PostgreSQL `vector(n)` requires a fixed dimension per column, so separate embedding tables avoid conflicts between models with different dimensions. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/embedding_tables.go)][3])

Example physical tables:

```text
chunks
chunk_embeddings_openai_text_embedding_3_small
chunk_embeddings_local_nomic_embed_text_v2_moe_latest
embedding_profiles
```

### Relationship

```text
chunks.chunk_id
  ↓
chunk_embeddings_<storage_key>.chunk_id
```

The embedding table references `chunks(chunk_id)` with `ON DELETE CASCADE`, so deleting a chunk automatically deletes its embedding row in that model-specific table. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/embedding_tables.go)][3])

---

## Embedding Profile Resolution

The active embedding profile is resolved at application startup.

The `EmbeddingProfile` contains:

```go
type EmbeddingProfile struct {
  Provider   string
  Model      string
  Dimension  int
  StorageKey string
}
```

The table name is generated as:

```go
func (p EmbeddingProfile) TableName() string {
  return "chunk_embeddings_" + p.StorageKey
}
```

The storage key is generated by combining provider and model, lowercasing it, and replacing unsupported characters with underscores. For example, `local + nomic-embed-text-v2-moe:latest` becomes a safe table suffix such as `local_nomic_embed_text_v2_moe_latest`. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/providers/profile.go)][4])

The dimension is resolved in this order:

1. use the embedding client’s known dimension if available
2. otherwise run a probe embedding using `"dimension probe"`
3. use the returned vector length as the dimension
4. fail if dimension probing is disabled and no dimension is known

This allows local or OpenAI-compatible embedding providers to report or infer their own dimensions. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/providers/profile.go)][4])

---

## Ingestion Flow

The ingestion service receives a list of input chunks:

```go
type InputChunk struct {
  ChunkID  string         `json:"chunk_id"`
  DocID    string         `json:"doc_id"`
  Content  string         `json:"content"`
  Metadata map[string]any `json:"metadata"`
}
```

For each chunk:

1. validate `chunk_id`, `doc_id`, and `content`
2. call the configured embedding provider
3. build a vectorstore chunk object
4. upsert text into `chunks`
5. upsert embedding into the active model-specific embedding table

The ingestion service embeds each chunk individually before passing it to the vector store. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/ingestion/service.go)][5])

---

## Upsert Behavior

When a chunk is inserted or updated, the system writes to two places.

### 1. Shared chunk table

```sql
INSERT INTO chunks (chunk_id, doc_id, content, metadata)
VALUES ($1, $2, $3, $4::jsonb)
ON CONFLICT (chunk_id)
DO UPDATE SET
  doc_id = EXCLUDED.doc_id,
  content = EXCLUDED.content,
  metadata = EXCLUDED.metadata;
```

### 2. Active embedding table

```sql
INSERT INTO chunk_embeddings_<storage_key> (chunk_id, embedding)
VALUES ($1, $2::vector)
ON CONFLICT (chunk_id)
DO UPDATE SET embedding = EXCLUDED.embedding;
```

This means re-ingesting the same `chunk_id` updates both the raw chunk content and its active embedding. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/vectorstore/pgvector.go)][6])

---

## Source Management Tables

### `sources`

```sql
CREATE TABLE IF NOT EXISTS sources (
  id BIGSERIAL PRIMARY KEY,
  source_key TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  source_type TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'ready',
  origin TEXT,
  file_path TEXT,
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_by_user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `sources` table stores source-level records for uploaded files and GitHub repos.

Indexes:

```sql
CREATE INDEX IF NOT EXISTS idx_sources_source_type ON sources(source_type);
CREATE INDEX IF NOT EXISTS idx_sources_status ON sources(status);
CREATE INDEX IF NOT EXISTS idx_sources_created_at ON sources(created_at);
```

| Column               | Type          | Purpose                                                   |
| -------------------- | ------------- | --------------------------------------------------------- |
| `id`                 | `BIGSERIAL`   | Internal source ID                                        |
| `source_key`         | `TEXT UNIQUE` | Stable UUID-like source key                               |
| `name`               | `TEXT`        | Display name                                              |
| `source_type`        | `TEXT`        | Source category, such as `resume`, `github_repo`, `notes` |
| `status`             | `TEXT`        | Source status                                             |
| `origin`             | `TEXT`        | Upload/[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/source_schema.go) origin                                      |
| `file_path`          | `TEXT`        | Saved upload path for uploaded files                      |
| `metadata`           | `JSONB`       | Source metadata                                           |
| `created_by_user_id` | `BIGINT`      | Admin user who created the source                         |
| `created_at`         | `TIMESTAMPTZ` | Creation timestamp                                        |
| `updated_at`         | `TIMESTAMPTZ` | Last update timestamp                                     |

The source schema stores source metadata separately from chunk metadata, while chunk-level cleanup is still driven by `metadata.source_id` in the `chunks` table. ([GitHub][7])

---

## Source-to-Chunk Relationship

There is no direct SQL foreign key from `chunks` to `sources`.

Instead, the relationship is maintained through chunk metadata:

```json
{
  "source_id": "<source_key>",
  "source_group": "notes",
  "source_type": "document",
  "doc_name": "interview-QA.txt",
  "chunk_index": 1,
  "chunk_count": 7
}
```

For [GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/vectorstore/pgvector.go) sources, metadata can include:

```json
{
  "source_id": "<source_key>",
  "source_group": "repos",
  "source_type": "github_repo",
  "repo_url": "https://github.com/...",
  "repo_name": "owner/repo",
  "branch": "main",
  "kind": "github"
}
```

For uploads, metadata can include:

```json
{
  "source_id": "<source_key>",
  "source_group": "notes",
  "source_type": "document",
  "filename": "interview-QA.txt",
  "kind": "upload",
  "parser": "plain_text",
  "extracted_char_count": 12345
}
```

The vector store deletes a source by first finding chunk IDs where:

```sql
metadata->>'source_id' = $1
```

Then it deletes matching rows from the active embedding table and deletes matching rows from `chunks`. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/vectorstore/pgvector.go)][6])

---

## Source Group Mapping

The backend maps `source_type` to `source_group`:

```go
func sourceGroupForType(sourceType string) string {
  switch strings.TrimSpace(sourceType) {
  case "resume":
    return "resume"
  case "github_repo", "portfolio_project", "technical_project":
    return "repos"
  case "job_description", "job-desc":
    return "job-desc"
  case "notes", "document":
    return "notes"
  default:
    return "notes"
  }
}
```

This supports retrieval filters such as:

```json
{
  "metadata": {
    "source_groups": ["resume", "repos", "notes"]
  }
}
```

The vector search implementation supports both a single `source_group` and multiple `source_groups` by applying metadata predicates against `chunks.metadata`. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/sources/chunking.go)][6])

---

## Chunking Design

### Current Chunk Size

The current chunk size is fixed in the source ingestion service call:

```go
chunks := ChunkText(content, 1800)
```

So, in the current code, the effective chunk size is:

```text
1800 characters
```

The chunking function also defaults to `1800` characters when `maxChars <= 0`, but the ingestion service explicitly passes `1800`. ([GitHub][8])

### Chunk Overlap

There is currently **no overlap** between chunks.

The chunking function builds chunks by grouping paragraphs until the next paragraph would exceed the `maxChars` limit. When a paragraph is too long, it splits by words into smaller chunks. It does not carry trailing text from one chunk into the next chunk, so overlap size is effectively:

```text
0 characters
```

The current implementation is paragraph-aware but not overlap-aware. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/sources/chunking.go)][8])

### Chunking Algorithm

The current chunking behavior is:

1. trim the whole input
2. split by double newline `\n\n`
3. accumulate paragraphs into the current chunk
4. flush the current chunk when adding another paragraph would exceed `maxChars`
5. split very long paragraphs by words
6. return all non-empty chunks

Pseudo-code:

```text
ChunkText(text, 1800)
  trim text
  split text by blank lines
  for each paragraph:
    if current chunk + paragraph <= 1800:
      append paragraph
    else:
      flush current chunk
      if paragraph <= 1800:
        start new chunk
      else:
        split paragraph by words
  flush final chunk
```

### Chunk Metadata

Each generated chunk receives:

```json
{
  "source_id": "<source_key>",
  "source_group": "<resume|repos|job-desc|notes>",
  "source_type": "<source_type>",
  "doc_name": "<document name>",
  "chunk_index": 1,
  "chunk_count": 10
}
```

This metadata supports:

* source-scoped deletion
* source filtering
* UI source display
* retrieval diagnostics

---

## Retrieval Design

Retrieval is hybrid:

1. vector search against the active model-specific embedding table
2. keyword search using `chunks.tsv`
3. optional reranking
4. metadata filters applied against `chunks.metadata`

### Vector Search

The vector search query joins the active embedding table to `chunks`:

```sql
SELECT
  c.chunk_id,
  c.doc_id,
  c.content,
  c.metadata,
  e.embedding <-> $1::vector AS score
FROM chunk_embeddings_<active_profile> e
JOIN chunks c ON c.chunk_id = e.chunk_id
ORDER BY e.embedding <-> $1::vector
LIMIT $N
```

The operator used is:

```sql
<-> 
```

which corresponds to L2 distance for pgvector. The optional HNSW index uses `vector_l2_ops`. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/embedding_tables.go)][3])

### Keyword Search

Keyword search is supported through the `chunks.tsv` column and the GIN index on `tsv`. The `tsv` value is updated automatically whenever `content` changes. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/schema.go)][1])

### Metadata Filtering

The vector store supports:

```json
{
  "doc_id": "source-abc"
}
```

and:

```json
{
  "metadata": {
    "source_group": "notes"
  }
}
```

and:

```json
{
  "metadata": {
    "source_groups": ["resume", "repos", "notes"]
  }
}
```

The metadata filters are applied using JSONB field extraction:

```sql
c.metadata->>'source_group' = $N
```

or:

```sql
c.metadata->>'source_group' IN (...)
```

This lets the frontend filter retrieval by source category without requiring extra join tables. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/vectorstore/pgvector.go)][6])

---

## Authentication Tables

### `users`

```sql
CREATE TABLE IF NOT EXISTS users (
  id BIGSERIAL PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  display_name TEXT,
  email TEXT,
  role TEXT NOT NULL,
  auth_provider TEXT NOT NULL,
  password_hash TEXT,
  google_sub TEXT UNIQUE,
  status TEXT NOT NULL DEFAULT 'active',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_login_at TIMESTAMPTZ,
  last_seen_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ,
  invited_by_user_id BIGINT,
  notes TEXT
);
```

Stores both admin and recruiter users.

Important fields:

| Column          | Purpose                       |
| --------------- | ----------------------------- |
| `role`          | Admin/recruiter authorization |
| `auth_provider` | Local or Google auth          |
| `password_hash` | Password auth                 |
| `google_sub`    | Google OAuth subject          |
| `expires_at`    | Account expiration            |
| `status`        | Account state                 |

---

### `user_sessions`

```sql
CREATE TABLE IF NOT EXISTS user_sessions (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  session_token_hash TEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_seen_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ NOT NULL,
  ip_address TEXT,
  user_agent TEXT,
  revoked_at TIMESTAMPTZ
);
```

Stores active login sessions.

---

### `oauth_accounts`

```sql
CREATE TABLE IF NOT EXISTS oauth_accounts (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL,
  provider_sub TEXT NOT NULL,
  email TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(provider, provider_sub)
);
```

Stores OAuth identities linked to users.

---

### `user_invites`

```sql
CREATE TABLE IF NOT EXISTS user_invites (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
  invite_type TEXT NOT NULL,
  token_hash TEXT,
  code_hash TEXT,
  username TEXT,
  expires_at TIMESTAMPTZ NOT NULL,
  used_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_by_user_id BIGINT NOT NULL REFERENCES users(id),
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

Stores login links, generated usernames, or invite-style onboarding flows.

---

### `audit_logs`

```sql
CREATE TABLE IF NOT EXISTS audit_logs (
  id BIGSERIAL PRIMARY KEY,
  actor_user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
  action TEXT NOT NULL,
  target_user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
  details JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Stores user/admin actions for auditability.

The auth schema creates users, sessions, OAuth accounts, invites, and audit logs, with indexes on roles, providers, status, session expiration, and invite expiration. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/auth_schema.go)][9])

---

## Charmaine Cat Profile Tables

### `cat_profile`

```sql
CREATE TABLE IF NOT EXISTS cat_profile (
  id SMALLINT PRIMARY KEY DEFAULT 1,
  display_name TEXT NOT NULL DEFAULT 'Charmaine Cat',
  tagline TEXT NOT NULL DEFAULT 'Charmaine''s personal assistant',
  bio TEXT NOT NULL DEFAULT '',
  avatar_photo_id BIGINT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT one_cat_profile CHECK (id = 1)
);
```

This is a singleton profile table. The check constraint ensures only one profile row exists.

| Column            | Purpose                         |
| ----------------- | ------------------------------- |
| `display_name`    | Public assistant name           |
| `tagline`         | Short role description          |
| `bio`             | Public profile bio              |
| `avatar_photo_id` | Optional selected gallery photo |
| `created_at`      | Creation timestamp              |
| `updated_at`      | Last update timestamp           |

---

### `cat_profile_stories`

```sql
CREATE TABLE IF NOT EXISTS cat_profile_stories (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  is_published BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Stores editable public stories for the Charmaine Cat profile page.

---

### `cat_profile_photos`

```sql
CREATE TABLE IF NOT EXISTS cat_profile_photos (
  id BIGSERIAL PRIMARY KEY,
  filename TEXT UNIQUE NOT NULL,
  original_filename TEXT NOT NULL,
  content_type TEXT NOT NULL,
  file_path TEXT NOT NULL,
  public_url TEXT NOT NULL,
  caption TEXT NOT NULL DEFAULT '',
  alt_text TEXT NOT NULL DEFAULT '',
  sort_order INT NOT NULL DEFAULT 0,
  is_published BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Stores uploaded gallery photos and metadata.

The profile has a foreign key from `cat_profile.avatar_photo_id` to `cat_profile_photos(id)` with `ON DELETE SET NULL`, so deleting the selected avatar photo clears the avatar reference. ([[GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/cat_profile_schema.go)][10])

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        bigint id PK
        text username UK
        text display_name
        text email
        text role
        text auth_provider
        text password_hash
        text google_sub UK
        text status
        timestamptz created_at
        timestamptz updated_at
        timestamptz last_login_at
        timestamptz last_seen_at
        timestamptz expires_at
        bigint invited_by_user_id
        text notes
    }

    USER_SESSIONS {
        bigint id PK
        bigint user_id FK
        text session_token_hash UK
        timestamptz created_at
        timestamptz last_seen_at
        timestamptz expires_at
        text ip_address
        text user_agent
        timestamptz revoked_at
    }

    OAUTH_ACCOUNTS {
        bigint id PK
        bigint user_id FK
        text provider
        text provider_sub
        text email
        timestamptz created_at
        timestamptz updated_at
    }

    USER_INVITES {
        bigint id PK
        bigint user_id FK
        text invite_type
        text token_hash
        text code_hash
        text username
        timestamptz expires_at
        timestamptz used_at
        timestamptz created_at
        bigint created_by_user_id FK
        jsonb metadata
    }

    AUDIT_LOGS {
        bigint id PK
        bigint actor_user_id FK
        text action
        bigint target_user_id FK
        jsonb details
        timestamptz created_at
    }

    SOURCES {
        bigint id PK
        text source_key UK
        text name
        text source_type
        text status
        text origin
        text file_path
        jsonb metadata
        bigint created_by_user_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    DOCUMENTS {
        bigint id PK
        text doc_id UK
        text title
        text source
        timestamptz created_at
    }

    CHUNKS {
        bigint id PK
        text chunk_id UK
        text doc_id
        text content
        jsonb metadata
        tsvector tsv
        timestamptz created_at
    }

    EMBEDDING_PROFILES {
        bigint id PK
        text provider
        text model
        int dimension
        text storage_key UK
        text table_name UK
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    CHUNK_EMBEDDINGS_ACTIVE_PROFILE {
        text chunk_id PK,FK
        vector embedding
        timestamptz created_at
    }

    CAT_PROFILE {
        smallint id PK
        text display_name
        text tagline
        text bio
        bigint avatar_photo_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    CAT_PROFILE_STORIES {
        bigint id PK
        text title
        text body
        int sort_order
        boolean is_published
        timestamptz created_at
        timestamptz updated_at
    }

    CAT_PROFILE_PHOTOS {
        bigint id PK
        text filename UK
        text original_filename
        text content_type
        text file_path
        text public_url
        text caption
        text alt_text
        int sort_order
        boolean is_published
        timestamptz created_at
        timestamptz updated_at
    }

    USERS ||--o{ USER_SESSIONS : has
    USERS ||--o{ OAUTH_ACCOUNTS : has
    USERS ||--o{ USER_INVITES : receives
    USERS ||--o{ USER_INVITES : creates
    USERS ||--o{ AUDIT_LOGS : acts
    USERS ||--o{ AUDIT_LOGS : target
    USERS ||--o{ SOURCES : creates

    CHUNKS ||--o| CHUNK_EMBEDDINGS_ACTIVE_PROFILE : embeds

    CAT_PROFILE_PHOTOS ||--o| CAT_PROFILE : avatar
```

---

## RAG Storage Relationship Diagram

```mermaid
flowchart TD
    A[Uploaded file / [GitHub](https://raw.githubusercontent.com/shanmeiliu/rag-infra-go/dev/internal/db/embedding_tables.go) source] --> B[sources table]
    A --> C[Extract text]
    C --> D[ChunkText content, 1800 chars]
    D --> E[chunks table]
    E --> F[tsv trigger builds keyword index]
    D --> G[Embedding provider]
    G --> H[chunk_embeddings_<storage_key> table]
    I[embedding_profiles table] --> H

    B -. source_key stored as metadata.source_id .-> E
    E -. chunk_id FK .-> H
```

---

## Multi-Embedding Model Design

```mermaid
flowchart LR
    C[chunks table<br/>shared text chunks]

    P1[embedding_profiles<br/>openai / text-embedding-3-small]
    P2[embedding_profiles<br/>local / nomic-embed-text-v2-moe]

    E1[chunk_embeddings_openai_text_embedding_3_small<br/>VECTOR dimension for OpenAI]
    E2[chunk_embeddings_local_nomic_embed_text_v2_moe_latest<br/>VECTOR dimension for local model]

    C --> E1
    C --> E2

    P1 --> E1
    P2 --> E2
```

The model-specific table design avoids dimension conflicts because each embedding table uses its own `VECTOR(<dimension>)` column. ([GitHub][3])

---

## Current Chunk Configuration Summary

| Setting                 |                  Current Value | Where Defined                                                                        |
| ----------------------- | -----------------------------: | ------------------------------------------------------------------------------------ |
| Chunk size              |              `1800` characters | `ingestChunkedContent(... ChunkText(content, 1800))`                                 |
| Chunk overlap           |                 `0` characters | No overlap logic implemented                                                         |
| Split strategy          | Paragraph-first, word fallback | `ChunkText`                                                                          |
| Token-aware splitting   |                             No | Character-based                                                                      |
| Configurable via `.env` |                             No | Hardcoded in service call                                                            |
| Chunk metadata          |                            Yes | `source_id`, `source_group`, `source_type`, `doc_name`, `chunk_index`, `chunk_count` |

---

## Current Table List

| Table                            | Purpose                                               |
| -------------------------------- | ----------------------------------------------------- |
| `documents`                      | Logical document metadata                             |
| `chunks`                         | Canonical chunk text, metadata, keyword search vector |
| `embedding_profiles`             | Embedding provider/model registry                     |
| `chunk_embeddings_<storage_key>` | Dynamic per-model vector storage                      |
| `sources`                        | Admin-managed uploaded/GitHub sources                 |
| `users`                          | Users, admins, recruiters                             |
| `user_sessions`                  | Login sessions                                        |
| `oauth_accounts`                 | OAuth identities                                      |
| `user_invites`                   | Invite/login code flows                               |
| `audit_logs`                     | Admin/user audit events                               |
| `cat_profile`                    | Singleton Charmaine Cat public profile                |
| `cat_profile_stories`            | Editable profile stories                              |
| `cat_profile_photos`             | Uploaded profile/gallery photos                       |

---

## Retrieval-Critical Metadata

The most important metadata fields in `chunks.metadata` are:

| Metadata Key           | Purpose                                                             |
| ---------------------- | ------------------------------------------------------------------- |
| `source_id`            | Links chunk back to `sources.source_key`                            |
| `source_group`         | High-level retrieval filter: `resume`, `repos`, `job-desc`, `notes` |
| `source_type`          | Original source category                                            |
| `doc_name`             | Human-readable document/file name                                   |
| `chunk_index`          | Position of chunk within document                                   |
| `chunk_count`          | Total chunks for that document/source                               |
| `filename`             | Uploaded file name                                                  |
| `repo_url`             | GitHub source URL                                                   |
| `repo_name`            | GitHub `owner/repo`                                                 |
| `branch`               | Git branch                                                          |
| `kind`                 | Source kind: `upload` or `github`                                   |
| `parser`               | Parser used, such as `plain_text`, `docx_xml`, or `github_markdown` |
| `extracted_char_count` | Number of extracted text characters                                 |

---

## Data Lifecycle

### Upload Source

```mermaid
sequenceDiagram
    participant Admin
    participant API
    participant Sources
    participant Chunks
    participant Embedder
    participant Embeddings

    Admin->>API: Upload file
    API->>Sources: Create source row
    API->>API: Extract text
    API->>API: ChunkText(content, 1800)
    API->>Embedder: Embed each chunk
    API->>Chunks: Upsert chunk text + metadata
    API->>Embeddings: Upsert vector in active embedding table
```

---

### Delete Source

```mermaid
sequenceDiagram
    participant Admin
    participant API
    participant Sources
    participant Chunks
    participant Embeddings

    Admin->>API: Delete source
    API->>Chunks: Find chunks by metadata.source_id
    API->>Embeddings: Delete matching active embedding rows
    API->>Chunks: Delete matching chunks
    API->>Sources: Delete source row
```

---

### Query

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Embedder
    participant VectorTable
    participant Chunks
    participant LLM

    User->>API: Ask question
    API->>Embedder: Embed rewritten query
    API->>VectorTable: Vector search active embedding table
    VectorTable->>Chunks: Join by chunk_id
    API->>Chunks: Keyword search with tsv
    API->>LLM: Prompt with retrieved chunks
    LLM->>User: Grounded answer with source evidence
```

---

## Design Characteristics

| Area                    | Current Design                                     |
| ----------------------- | -------------------------------------------------- |
| Vector DB               | PostgreSQL + pgvector                              |
| Text storage            | Shared `chunks` table                              |
| Embedding storage       | Per-provider/model dynamic table                   |
| Metadata                | JSONB on chunks and sources                        |
| Keyword search          | PostgreSQL `tsvector` + GIN index                  |
| Vector search           | pgvector L2 distance                               |
| Optional ANN index      | HNSW with `vector_l2_ops`                          |
| Source deletion         | Metadata-driven cleanup by `source_id`             |
| Model switching         | Active embedding profile + dynamic table           |
| Chunk size              | Fixed at 1800 characters                           |
| Chunk overlap           | None                                               |
| Auth                    | Local + Google OAuth-compatible schema             |
| Admin source management | `sources` table + source-scoped chunks             |
| Public profile          | Singleton Charmaine Cat profile + stories + photos |
