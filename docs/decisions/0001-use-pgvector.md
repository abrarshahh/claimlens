# 0001: Use Postgres + pgvector for Relational and Vector Storage

## What

Store transactional claim/tenant data and document chunk embeddings in a single PostgreSQL 16 instance with the `pgvector` extension (`pgvector/pgvector:pg16` locally).

## Why

- Keeps relational metadata, tenant isolation (row-level or tenant-scoped queries), full-text search (BM25/tsvector), and vector similarity search in one ACID database.
- Eliminates dual-write consistency bugs between a primary database and a separate vector store.
- Simplifies local development (`docker compose up`) and hybrid search queries (combining SQL filters + full-text + vector distance).

## Alternatives

- **Qdrant / Weaviate / Milvus**: Stronger dedicated vector indexing features at massive scale, but adds another stateful service to operate and requires syncing deletes/tenant metadata across two stores.
- **Pinecone**: Managed SaaS with zero ops, but adds network latency, vendor lock-in, and recurring cost for small-to-medium synthetic/demo workloads.
- **SQLite + sqlite-vec**: Zero-container local setup, but lacks concurrent multi-service writes and production parity with PostgreSQL.

## What Breaks If Swapped

- Retrieval queries in `services/agent/src/agent/retrieval/` that join `pgvector` embeddings with relational claim/policy tables in a single SQL query would need to be split into two calls (vector store query + SQL hydration) with eventual-consistency handling.
- `infra/docker/postgres/init.sql` and Alembic migrations containing `vector` column types or HNSW/IVFFlat indexes would need to be updated.

## Cost

- **Local**: \$0.00 (Docker container).
- **Cloud**: Included in the primary RDS/Aurora PostgreSQL cost without a separate vector database bill.

## AWS Equivalent

- **Amazon RDS for PostgreSQL** or **Amazon Aurora PostgreSQL** with the `pgvector` extension enabled (or **Amazon OpenSearch Service** / **Aurora PostgreSQL** if scaling vector workloads separately).
