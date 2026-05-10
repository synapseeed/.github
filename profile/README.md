# RAG Platform Suite

A modular Retrieval-Augmented Generation (RAG) ecosystem designed for large-scale codebase understanding, semantic retrieval, and intelligent context generation.

Built around three repositories:

- [rag-cli](https://github.com/synapseeed/rag-cli)
- [rag-config](https://github.com/synapseeed/rag-config)
- [rag-reranker](https://github.com/synapseeed/rag-reranker)

---

# Problem

Modern LLMs struggle with large private codebases because:

- Context windows are limited
- Raw vector search retrieves noisy results
- Code is treated as plain text
- Monorepos become difficult to index and query
- Retrieval pipelines are often tightly coupled and hard to customize

This platform solves those issues through:

- Code-aware ingestion
- Config-driven pipelines
- Semantic retrieval
- Intelligent reranking
- Modular architecture

---

# Architecture

```text
                ┌─────────────────┐
                │   rag-config    │
                │ Pipeline Config │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │    rag-cli      │
                │ Ingestion Layer │
                └────────┬────────┘
                         │
              Chunking / Embedding
                         │
                         ▼
                ┌─────────────────┐
                │ Vector Database │
                └────────┬────────┘
                         │
                  Top-K Retrieval
                         │
                         ▼
                ┌─────────────────┐
                │ rag-reranker    │
                │ Relevance Engine│
                └────────┬────────┘
                         │
                         ▼
                    Final Context
                         │
                         ▼
                        LLM
```

---

# Repositories

## [rag-cli](https://github.com/synapseeed/rag-cli)

Core ingestion and orchestration engine.

### Responsibilities

- Repository scanning
- AST-aware chunking
- Embedding generation
- Vector indexing
- Query execution
- CLI workflows

### Solves

- Large codebase ingestion
- Semantic chunking
- Multi-language parsing
- Local-first developer workflows

### Features

- Hybrid chunking strategies
- AST-based parsing
- Pluggable embedding providers
- Vector DB integration
- CLI automation
- Incremental ingestion support

---

## [rag-config](https://github.com/synapseeed/rag-config)

Centralized configuration layer for the RAG pipeline.

### Responsibilities

- Chunking rules
- Include/exclude patterns
- Retrieval tuning
- Embedding configs
- Environment abstraction
- Shared presets

### Solves

- Hardcoded pipelines
- Environment inconsistency
- Difficult customization
- Non-portable deployments

### Features

- JSON-driven configs
- Per-project customization
- Reusable presets
- Modular pipeline overrides
- Environment portability

---

## [rag-reranker](https://github.com/synapseeed/rag-reranker)

Retrieval refinement and relevance optimization layer.

### Responsibilities

- Semantic reranking
- Relevance rescoring
- Noise reduction
- Context prioritization

### Solves

Vector search alone often retrieves related but low-value chunks.

Reranking improves precision before context reaches the LLM.

### Features

- Cross-encoder reranking
- Top-K refinement
- Retrieval quality boosting
- Context compression
- Plug-and-play integration

---

# Scalability

Designed for production-scale workloads.

### Supports

- Monorepos
- Multi-repository indexing
- Distributed vector databases
- Parallel chunk processing
- Incremental indexing
- High-volume retrieval pipelines

### Compatible With

- Qdrant
- Pinecone
- Weaviate
- Ollama
- Local embedding models
- Cloud embedding providers

---

# Extensibility

Every layer is replaceable.

| Component | Replaceable |
|---|---|
| Chunker | Yes |
| Embedder | Yes |
| Vector DB | Yes |
| Reranker | Yes |
| LLM Provider | Yes |
| Retrieval Strategy | Yes |

Future expansion support includes:

- Hybrid search
- Knowledge graphs
- Agentic retrieval
- Multi-modal RAG
- Context caching
- Evaluation pipelines

---

# Why This Architecture

The system separates responsibilities cleanly:

| Repository | Responsibility |
|---|---|
| rag-cli | Ingestion + execution |
| rag-config | Configuration + orchestration |
| rag-reranker | Retrieval optimization |

Benefits:

- Easier maintenance
- Independent scaling
- Faster iteration
- Cleaner integrations
- Better retrieval quality

---

# Use Cases

- Codebase Q&A
- Internal developer copilots
- Documentation assistants
- Monorepo exploration
- Engineering onboarding
- Enterprise search
- Architecture understanding

---

# Core Principles

- Modular over monolithic
- Config-driven over hardcoded
- Retrieval quality over brute-force context
- Local-first compatibility
- Provider-agnostic architecture

---

# Summary

This suite provides a scalable and extensible RAG foundation focused on:

- Accurate retrieval
- Code-aware ingestion
- High-quality reranking
- Modular architecture
- Configurable pipelines
- Production-ready scalability

Instead of being just a chatbot over files, it acts as a structured retrieval platform for large engineering and knowledge systems.
