# Knowledge Base Platform - API Documentation

**Version:** v1
**Last Updated:** 2026-02-22
**Base URL:** `http://localhost:8004/api/v1`

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Response Format](#response-format)
4. [Error Handling](#error-handling)
5. [API Endpoints](#api-endpoints)
   - [Health & Status](#health--status)
   - [Knowledge Bases](#knowledge-bases)
   - [Documents](#documents)
   - [Chat & Conversations](#chat--conversations)
   - [Retrieve-only](#retrieve-only)
   - [KB Transfer (Export/Import)](#kb-transfer-exportimport)
   - [Prompts & Self-Check](#prompts--self-check)
   - [Embeddings](#embeddings)
   - [LLM Models](#llm-models)
   - [Ollama Integration](#ollama-integration)
   - [Settings](#settings)
6. [Data Models](#data-models)
7. [WebSocket Support](#websocket-support)
8. [Rate Limiting](#rate-limiting)

---

## Overview

The Knowledge Base Platform API provides a comprehensive set of endpoints for managing knowledge bases, documents, embeddings, and conversational AI interactions. The API follows RESTful principles and returns JSON responses.

### Key Features

- **Knowledge Base Management**: Create, update, and manage multiple knowledge bases
- **Document Processing**: Upload, process, and index documents with various chunking strategies
- **RAG (Retrieval-Augmented Generation)**: Query knowledge bases with context-aware responses
- **Multiple Embedding Providers**: Support for OpenAI, Voyage AI, and Ollama embeddings
- **Optional Reranking**: Voyage/Cohere rerank stage after retrieval (dense/hybrid)
- **Flexible Chunking**: Fixed-size, semantic, and paragraph-based chunking strategies
- **Hybrid Search**: Combine dense vector search with BM25 lexical search
- **Conversation Management**: Track and manage multi-turn conversations
- **Progress Tracking**: Real-time document processing progress with detailed stages

---

## Authentication

Protected API routes require bearer auth after setup is completed.

Public routes include:
- `/api/v1/health`
- `/api/v1/ready`
- `/api/v1/info`
- `/api/v1/setup/*` (write endpoints are guarded after setup completion)
- `/api/v1/auth/*`

For protected routes:
```http
Authorization: Bearer <access_token>
```

---

## Response Format

### Success Response

```json
{
  "id": "uuid",
  "status": "success",
  "data": { ... }
}
```

### Pagination

List endpoints support pagination:

```json
{
  "items": [...],
  "total": 100,
  "page": 1,
  "page_size": 10,
  "pages": 5
}
```

**Query Parameters:**
- `page`: Page number (default: 1)
- `page_size`: Items per page (default: 10, max: 100)

---

## Error Handling

### Error Response Format

```json
{
  "detail": "Error message",
  "path": "/api/v1/endpoint",
  "suggestion": "Helpful suggestion"
}
```

### HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request parameters |
| 404 | Not Found | Resource not found |
| 422 | Unprocessable Entity | Validation error |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Dependency unavailable |

---


### MCP Integration Notes

- Use `POST /api/v1/retrieve/` for MCP search tools (no chat side-effects).
- Avoid `POST /api/v1/chat/` from MCP unless you want persistent conversations.
- MCP endpoint: `/mcp`
- Auth:
  - Static MCP tokens (Admin UI → MCP)
  - OAuth (Gateway): `POST /oauth/token` with password + refresh flow

## API Endpoints

### Health & Status

#### `GET /health`

Check API health status.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2026-02-01T12:00:00Z"
}
```

---

#### `GET /ready`

Check if all dependencies are ready.

**Response:**
```json
{
  "ready": true,
  "checks": {
    "database": true,
    "vector_store": true,
    "lexical_store": true
  }
}
```

**Status Codes:**
- `200`: All services ready
- `503`: One or more services unavailable

---

#### `GET /info`

Get API information and configuration.

**Response:**
```json
{
  "version": "1.0.0",
  "environment": "production",
  "features": {
    "async_processing": true,
    "cache": false,
    "metrics": false
  },
  "integrations": {
    "opensearch_available": true
  },
  "limits": {
    "max_file_size_mb": 50,
    "max_chunk_size": 2000,
    "chunk_overlap": 200
  },
  "supported_formats": ["txt", "md", "fb2", "docx", "pdf"]
}
```

---

### Knowledge Bases

#### `POST /knowledge-bases/`

Create a new knowledge base.

**Request Body:**
```json
{
  "name": "Technical Documentation",
  "description": "Product documentation and guides",
  "embedding_model": "text-embedding-3-small",
  "chunk_size": 1000,
  "chunk_overlap": 200,
  "chunking_strategy": "semantic",
  "upsert_batch_size": 100,
  "bm25_match_mode": "best_fields",
  "bm25_min_should_match": 1,
  "bm25_use_phrase": false,
  "bm25_analyzer": "standard",
  "structure_llm_model": "gpt-4o-mini"
}
```

**Required Fields:**
- `name`: Knowledge base name (string)

**Optional Fields:**
- `description`: Description (string, nullable)
- `embedding_model`: Embedding model name (default: from settings)
- `chunk_size`: Chunk size in characters (default: 1000)
- `chunk_overlap`: Overlap between chunks (default: 200)
- `chunking_strategy`: One of `fixed_size`, `semantic`, `paragraph` (default: `fixed_size`)
- `upsert_batch_size`: Batch size for vector insertion (default: 100)
- `bm25_match_mode`: BM25 match mode (default: "best_fields")
- `bm25_min_should_match`: Minimum matches for BM25 (default: 1)
- `bm25_use_phrase`: Use phrase matching (default: false)
- `bm25_analyzer`: Text analyzer (default: "standard")
- `structure_llm_model`: Model for structure analysis (default: from settings)

**Response:** `201 Created`
```json
{
  "id": "uuid",
  "name": "Technical Documentation",
  "description": "Product documentation and guides",
  "collection_name": "kb_abc123",
  "embedding_model": "text-embedding-3-small",
  "embedding_provider": "openai",
  "embedding_dimension": 1536,
  "chunk_size": 1000,
  "chunk_overlap": 200,
  "chunking_strategy": "semantic",
  "upsert_batch_size": 100,
  "document_count": 0,
  "total_chunks": 0,
  "created_at": "2026-02-01T12:00:00Z",
  "updated_at": "2026-02-01T12:00:00Z"
}
```

---

#### `GET /knowledge-bases/`

List all knowledge bases with pagination.

**Query Parameters:**
- `page`: Page number (default: 1)
- `page_size`: Items per page (default: 10, max: 100)

**Response:** `200 OK`
```json
{
  "items": [
    {
      "id": "uuid",
      "name": "Technical Documentation",
      "description": "Product documentation",
      "document_count": 15,
      "total_chunks": 450,
      "embedding_model": "text-embedding-3-small",
      "chunking_strategy": "semantic",
      "created_at": "2026-02-01T12:00:00Z"
    }
  ],
  "total": 1,
  "page": 1,
  "page_size": 10,
  "pages": 1
}
```

---

#### `GET /knowledge-bases/{kb_id}`

Get knowledge base details.

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "name": "Technical Documentation",
  "description": "Product documentation and guides",
  "collection_name": "kb_abc123",
  "embedding_model": "text-embedding-3-small",
  "embedding_provider": "openai",
  "embedding_dimension": 1536,
  "chunk_size": 1000,
  "chunk_overlap": 200,
  "chunking_strategy": "semantic",
  "document_count": 15,
  "total_chunks": 450,
  "bm25_match_mode": "best_fields",
  "bm25_min_should_match": 1,
  "bm25_use_phrase": false,
  "bm25_analyzer": "standard",
  "structure_llm_model": "gpt-4o-mini",
  "created_at": "2026-02-01T12:00:00Z",
  "updated_at": "2026-02-01T12:00:00Z"
}
```

---

#### `PUT /knowledge-bases/{kb_id}`

Update knowledge base configuration.

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Request Body:**
```json
{
  "name": "Updated Name",
  "description": "Updated description",
  "chunk_size": 1200,
  "chunk_overlap": 250,
  "bm25_match_mode": "cross_fields"
}
```

**Note:** Cannot change `embedding_model` or `chunking_strategy` after creation.

**Response:** `200 OK` (same format as GET)

---

#### `DELETE /knowledge-bases/{kb_id}`

Delete a knowledge base (soft delete).

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Response:** `204 No Content`

---

#### `POST /knowledge-bases/{kb_id}/reprocess`

Reprocess all documents in a knowledge base.

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Response:** `200 OK`
```json
{
  "message": "Reprocessing started for 15 documents",
  "document_count": 15
}
```

---

#### `POST /knowledge-bases/{kb_id}/cleanup-orphaned-chunks`

Clean up orphaned vector chunks from deleted documents.

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Response:** `200 OK`
```json
{
  "message": "Cleaned up orphaned chunks",
  "deleted_documents": 5,
  "chunks_removed": 150
}
```

---


#### `GET /knowledge-bases/{kb_id}/retrieval-settings`

Get stored and effective retrieval settings for a knowledge base.

**Response:** `200 OK`
```json
{
  "stored": {
    "top_k": 8,
    "retrieval_mode": "hybrid"
  },
  "effective": {
    "top_k": 8,
    "retrieval_mode": "hybrid",
    "lexical_top_k": 20,
    "hybrid_dense_weight": 0.6,
    "hybrid_lexical_weight": 0.4,
    "score_threshold": 0.0,
    "use_structure": false,
    "use_mmr": false,
    "mmr_diversity": 0.5,
    "bm25_match_mode": "balanced"
  }
}
```

---

#### `PUT /knowledge-bases/{kb_id}/retrieval-settings`

Update retrieval settings for a knowledge base (stored as JSON overrides).

**Request Body (partial allowed):**
```json
{
  "top_k": 8,
  "retrieval_mode": "hybrid",
  "lexical_top_k": 30,
  "hybrid_dense_weight": 0.6,
  "hybrid_lexical_weight": 0.4,
  "bm25_match_mode": "balanced",
  "use_mmr": true,
  "mmr_diversity": 0.6
}
```

**Response:** `200 OK` (same envelope as GET)

---

#### `DELETE /knowledge-bases/{kb_id}/retrieval-settings`

Clear stored retrieval settings (revert to global defaults).

**Response:** `200 OK` (effective settings only)

---

### Documents

#### `POST /documents/`

Upload and process a document.

**Request:** `multipart/form-data`

**Form Fields:**
- `file`: File to upload (required)
- `knowledge_base_id`: Target knowledge base UUID (required)
- `filename`: Custom filename (optional, uses uploaded filename if not provided)

**Example with curl:**
```bash
curl -X POST http://localhost:8004/api/v1/documents/ \
  -F "file=@document.pdf" \
  -F "knowledge_base_id=uuid" \
  -F "filename=my-document.pdf"
```

**Response:** `201 Created`
```json
{
  "id": "uuid",
  "filename": "document.pdf",
  "file_size": 1024000,
  "file_type": "docx",
  "status": "pending",
  "embeddings_status": "pending",
  "bm25_status": "pending",
  "chunk_count": 0,
  "knowledge_base_id": "uuid",
  "processing_stage": null,
  "progress_percentage": 0,
  "error_message": null,
  "created_at": "2026-02-01T12:00:00Z",
  "processed_at": null
}
```

**File Size Limit:** 50 MB (configurable)

**Supported Formats:**
- Text (`.txt`)
- Markdown (`.md`)
- FB2 (`.fb2`)
- Word Documents (`.docx`)
- PDF (`.pdf`) — text-based PDFs; scanned documents are not supported

---

#### `GET /documents/`

List documents with filtering and pagination.

**Query Parameters:**
- `knowledge_base_id`: Filter by knowledge base (required)
- `status`: Filter by status (`pending`, `processing`, `completed`, `failed`)
- `page`: Page number (default: 1)
- `page_size`: Items per page (default: 10, max: 100)

**Response:** `200 OK`
```json
{
  "items": [
    {
      "id": "uuid",
      "filename": "document.pdf",
      "file_size": 1024000,
      "file_type": "pdf",
      "status": "completed",
      "embeddings_status": "completed",
      "bm25_status": "completed",
      "chunk_count": 45,
      "processing_stage": "Completed",
      "progress_percentage": 100,
      "created_at": "2026-02-01T12:00:00Z",
      "processed_at": "2026-02-01T12:05:00Z"
    }
  ],
  "total": 15,
  "page": 1,
  "page_size": 10,
  "pages": 1
}
```

---

#### `GET /documents/{doc_id}`

Get document details with content.

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "filename": "document.pdf",
  "file_size": 1024000,
  "file_type": "pdf",
  "status": "completed",
  "embeddings_status": "completed",
  "bm25_status": "completed",
  "chunk_count": 45,
  "knowledge_base_id": "uuid",
  "content": "Full document text content...",
  "content_hash": "sha256hash",
  "processing_stage": "Completed",
  "progress_percentage": 100,
  "error_message": null,
  "created_at": "2026-02-01T12:00:00Z",
  "updated_at": "2026-02-01T12:05:00Z",
  "processed_at": "2026-02-01T12:05:00Z"
}
```

---

#### `GET /documents/{doc_id}/status`

Get document processing status (optimized for polling).

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "filename": "document.pdf",
  "status": "processing",
  "embeddings_status": "processing",
  "bm25_status": "pending",
  "chunk_count": 0,
  "processing_stage": "Generating embeddings (100/301)",
  "progress_percentage": 48,
  "error_message": null
}
```

**Processing Stages:**
- `"Loading document..."` (5%)
- `"Preparing to chunk..."` (15%)
- `"Chunking completed (N chunks)"` (30%)
- `"Generating embeddings (X/N)"` (35-75%, updates per batch)
- `"Embeddings created (N)"` (75%)
- `"Indexing in Qdrant..."` (80%)
- `"Qdrant indexing completed"` (85%)
- `"Indexing BM25..."` (90%)
- `"BM25 indexing completed"` (95%)
- `"Completed"` (100%)

**Polling Recommendation:** Poll every 1-2 seconds while `status` is `processing` or `pending`.

---

#### `DELETE /documents/{doc_id}`

Delete a document and its vectors.

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `204 No Content`

**Note:** This performs a soft delete (sets `is_deleted=true`), removes all associated vectors from Qdrant and OpenSearch, and deletes the original uploaded file from disk (`./uploads/`).

---

#### `POST /documents/{doc_id}/reprocess`

Reprocess a document with current KB settings. Deletes old vectors and re-indexes from scratch.

For DOCX and PDF files, also re-extracts heading structure and page map from the original uploaded file before chunking. This means improvements to the parsing logic take effect without re-uploading the document.

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "filename": "document.pdf",
  "status": "pending",
  "message": "Document reprocessing started"
}
```

---

#### `POST /documents/{doc_id}/analyze`

Analyze document structure using LLM.

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `200 OK`
```json
{
  "document_id": "uuid",
  "filename": "document.pdf",
  "document_type": "technical_guide",
  "description": "Software installation and configuration guide",
  "total_sections": 12,
  "sections": [
    {
      "title": "Introduction",
      "level": 1,
      "order": 0,
      "chunk_indices": [0, 1, 2],
      "summary": "Overview of the system"
    }
  ]
}
```

---

#### `POST /documents/{doc_id}/structure/apply`

Apply analyzed structure to document.

**Path Parameters:**
- `doc_id`: Document UUID

**Request Body:**
```json
{
  "document_type": "technical_guide",
  "description": "Installation guide",
  "sections": [...]
}
```

**Response:** `200 OK`
```json
{
  "message": "Structure applied successfully",
  "document_id": "uuid"
}
```

---

#### `GET /documents/{doc_id}/structure`

Get document structure if available.

**Path Parameters:**
- `doc_id`: Document UUID

**Response:** `200 OK`
```json
{
  "has_structure": true,
  "document_id": "uuid",
  "document_type": "technical_guide",
  "description": "Installation guide",
  "sections": [...]
}
```

---

### Chat & Conversations

#### `POST /chat/`

Query a knowledge base with RAG.

**Request Body:**
```json
{
  "question": "How do I install the software?",
  "knowledge_base_id": "uuid",
  "conversation_id": "uuid",
  "conversation_history": [
    {
      "role": "user",
      "content": "Previous question"
    },
    {
      "role": "assistant",
      "content": "Previous answer"
    }
  ],
  "top_k": 5,
  "temperature": 0.7,
  "retrieval_mode": "hybrid",
  "lexical_top_k": 10,
  "hybrid_dense_weight": 0.7,
  "hybrid_lexical_weight": 0.3,
  "bm25_match_mode": "best_fields",
  "bm25_min_should_match": 1,
  "bm25_use_phrase": false,
  "bm25_analyzer": "standard",
  "max_context_chars": 4000,
  "score_threshold": 0.5,
  "llm_model": "gpt-4o",
  "llm_provider": "openai",
  "use_structure": true,
  "use_mmr": false,
  "mmr_diversity": 0.5,
  "context_expansion": ["window"],
  "context_window": 1
}
```

**Required Fields:**
- `question`: User question (string)
- `knowledge_base_id`: Target KB UUID

**Optional Fields:**
- `conversation_id`: Continue existing conversation (UUID)
- `conversation_history`: Previous messages (array)
- `top_k`: Number of chunks to retrieve (default: 5)
- `temperature`: LLM temperature (default: 0.7)
- `retrieval_mode`: `"dense"` or `"hybrid"` (default: "dense")
- `lexical_top_k`: BM25 top-k (default: 10)
- `hybrid_dense_weight`: Dense weight in hybrid (default: 0.7)
- `hybrid_lexical_weight`: Lexical weight in hybrid (default: 0.3)
- `bm25_match_mode`: BM25 match mode (default: from KB settings)
- `bm25_min_should_match`: Minimum matches (default: from KB settings)
- `bm25_use_phrase`: Use phrase matching (default: from KB settings)
- `bm25_analyzer`: Text analyzer (default: from KB settings)
- `max_context_chars`: Max context size (default: 4000)
- `score_threshold`: Minimum similarity score (default: 0.0)
- `llm_model`: LLM model name (default: from settings)
- `llm_provider`: LLM provider (default: from settings)
- `use_structure`: Use document structure (default: false)
- `use_mmr`: Use Maximal Marginal Relevance (default: false)
- `mmr_diversity`: MMR diversity factor 0-1 (default: 0.5)
- `context_expansion`: Context expansion modes (e.g., `["window"]`)
- `context_window`: Window size (chunks on each side) for windowed retrieval (default: 0)
- `use_self_check`: Enable two-stage answer validation (default: true)

**Response:** `200 OK`
```json
{
  "answer": "To install the software, follow these steps...",
  "sources": [
    {
      "text": "Installation instructions...",
      "score": 0.92,
      "document_id": "uuid",
      "filename": "install-guide.pdf",
      "chunk_index": 5,
      "metadata": {
        "section_heading": "Installation",
        "section_path": "Chapter 2 > Installation",
        "section_level": 2,
        "page_number": 42,
        "page_number_physical": 3,
        "source_type": "dense",
        "dense_score_raw": 0.87,
        "lexical_score_raw": 0.61,
        "combined_score": 0.78,
        "rerank_applied": true,
        "rerank_provider": "voyage",
        "rerank_model": "rerank-2",
        "rerank_score": 0.91,
        "pre_rerank_score": 0.78,
        "contextual_description": "Section describing step-by-step installation on Linux."
      }
    }
  ],
  "query": "How do I install the software?",
  "confidence_score": 0.85,
  "model": "gpt-4o",
  "knowledge_base_id": "uuid",
  "conversation_id": "uuid",
  "use_mmr": false,
  "mmr_diversity": 0.5
}
```

---

#### `GET /chat/knowledge-bases/{kb_id}/stats`

Get chat statistics for a knowledge base.

**Path Parameters:**
- `kb_id`: Knowledge base UUID

**Response:** `200 OK`
```json
{
  "total_conversations": 150,
  "total_messages": 450,
  "avg_messages_per_conversation": 3.0,
  "last_activity": "2026-02-01T12:00:00Z"
}
```

---

#### `GET /chat/conversations`

List all conversations.

**Query Parameters:**
- `knowledge_base_id`: Filter by KB (optional)
- `page`: Page number (default: 1)
- `page_size`: Items per page (default: 10, max: 100)

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "knowledge_base_id": "uuid",
    "title": "Software Installation Questions",
    "created_at": "2026-02-01T12:00:00Z",
    "updated_at": "2026-02-01T12:15:00Z"
  }
]
```

---

#### `GET /chat/conversations/{conversation_id}`

Get conversation details.

**Path Parameters:**
- `conversation_id`: Conversation UUID

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "knowledge_base_id": "uuid",
  "title": "Software Installation Questions",
  "settings": {
    "top_k": 5,
    "temperature": 0.7,
    "llm_model": "gpt-4o"
  },
  "created_at": "2026-02-01T12:00:00Z",
  "updated_at": "2026-02-01T12:15:00Z"
}
```

---

#### `PATCH /chat/conversations/{conversation_id}/settings`

Update conversation settings.

**Path Parameters:**
- `conversation_id`: Conversation UUID

**Request Body:**
```json
{
  "top_k": 10,
  "temperature": 0.5,
  "use_structure": true,
  "context_expansion": ["window"],
  "context_window": 1
}
```

**Response:** `200 OK` (same format as GET)

---

#### `GET /chat/conversations/{conversation_id}/messages`

Get conversation message history.

**Path Parameters:**
- `conversation_id`: Conversation UUID

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "role": "user",
    "content": "How do I install?",
    "timestamp": "2026-02-01T12:00:00Z",
    "message_index": 0
  },
  {
    "id": "uuid",
    "role": "assistant",
    "content": "To install...",
    "sources": [...],
    "timestamp": "2026-02-01T12:00:05Z",
    "message_index": 1
  }
]
```

---

#### `DELETE /chat/conversations/{conversation_id}`

Delete a conversation.

**Path Parameters:**
- `conversation_id`: Conversation UUID

**Response:** `204 No Content`

---


### Retrieve-only

#### `POST /retrieve/`

Retrieve chunks without generating an LLM answer. Useful for MCP `search` tools.

**Request Body:**

(Optional) Set `debug: true` to include extra metadata in the response.

```json
{
  "query": "What is this about?",
  "knowledge_base_id": "uuid",
  "top_k": 5,
  "retrieval_mode": "dense",
  "score_threshold": 0.2,
  "use_mmr": false,
  "debug": true
}
```

**Response:** `200 OK`
```json
{
  "query": "What is this about?",
  "knowledge_base_id": "uuid",
  "total_found": 5,
  "chunks": [
    {
      "text": "...",
      "score": 0.87,
      "document_id": "doc-uuid",
      "filename": "doc.txt",
      "chunk_index": 0,
      "metadata": {}
    }
  ],
  "context": "[Source 1: ...]
...",
  "settings": {
    "top_k": 5,
    "retrieval_mode": "dense",
    "lexical_top_k": 20,
    "hybrid_dense_weight": 0.6,
    "hybrid_lexical_weight": 0.4,
    "score_threshold": 0.0,
    "use_structure": false,
    "use_mmr": false,
    "mmr_diversity": 0.5
  },
  "debug": {
    "mode_requested": "dense",
    "mode_used": "dense",
    "filters": null,
    "elapsed_ms": 42
  }
}
```

---

### KB Transfer (Export/Import)

Use these endpoints to export KBs as portable archives and import them into another system.

#### `POST /kb/export`

Export one or more knowledge bases as a `.tar.gz` archive.

**Request Body:**
```json
{
  "kb_ids": ["uuid-1", "uuid-2"],
  "include": {
    "documents": true,
    "vectors": true,
    "bm25": true,
    "uploads": true,
    "chats": false
  }
}
```

**Response:** `application/gzip` file download

---

#### `POST /kb/import`

Import a KB archive (`multipart/form-data`).

**Form Fields:**
- `file`: exported archive
- `options` (JSON string):
```json
{
  "mode": "create",
  "remap_ids": true,
  "target_kb_id": null,
  "include": {
    "documents": true,
    "vectors": true,
    "bm25": true,
    "uploads": true,
    "chats": false
  }
}
```

**Notes:**
- `mode=merge` merges by ID or into `target_kb_id` (single-KB archive only).
- If vectors are included, the target KB must use the same embedding model/provider/dimension.
- If vectors/BM25 are disabled, import will only persist documents + metadata.

**Response:**
```json
{
  "status": "ok",
  "kb_imported": 1,
  "kb_created": 0,
  "kb_updated": 1,
  "warnings": []
}
```

---

### Chat Export (Markdown)

#### `POST /kb/export-chats-md`

Export chats as Markdown for offline reading (separate `.zip`, not for import).

**Request Body:**
```json
{
  "kb_ids": ["uuid-1", "uuid-2"]
}
```

**Response:** `application/zip` file download

---

### Prompts & Self-Check

Manage editable system prompts for chat and self-check validation.

#### `GET /prompts/`
List chat prompt versions (most recent first).

#### `GET /prompts/active`
Get the active chat prompt version.

#### `GET /prompts/{prompt_id}`
Get a specific chat prompt version.

#### `POST /prompts/`
Create a new chat prompt version.

**Request Body:**
```json
{
  "name": "My Chat Prompt",
  "system_content": "You are a helpful assistant...",
  "activate": true
}
```

#### `POST /prompts/{prompt_id}/activate`
Activate a chat prompt version.

#### `GET /prompts/self-check`
List self-check prompt versions.

#### `GET /prompts/self-check/active`
Get the active self-check prompt version.

#### `GET /prompts/self-check/{prompt_id}`
Get a specific self-check prompt version.

#### `POST /prompts/self-check`
Create a new self-check prompt version.

**Request Body:**
```json
{
  "name": "Self-Check Prompt",
  "system_content": "You are a critical reviewer...",
  "activate": true
}
```

#### `POST /prompts/self-check/{prompt_id}/activate`
Activate a self-check prompt version.

---

### Embeddings

#### `GET /embeddings/models`

List all available embedding models.

**Response:** `200 OK`
```json
[
  {
    "model": "text-embedding-3-small",
    "provider": "openai",
    "dimension": 1536,
    "description": "OpenAI small embedding model - fast and cost-effective",
    "cost_per_million_tokens": 0.02
  },
  {
    "model": "voyage-4",
    "provider": "voyage",
    "dimension": 1024,
    "description": "Voyage standard model - balanced performance",
    "cost_per_million_tokens": 0.06
  }
]
```

---

#### `GET /embeddings/models/{model_name}`

Get details for a specific embedding model.

**Path Parameters:**
- `model_name`: Model name (e.g., `text-embedding-3-small`)

**Response:** `200 OK`
```json
{
  "model": "text-embedding-3-small",
  "provider": "openai",
  "dimension": 1536,
  "description": "OpenAI small embedding model - fast and cost-effective",
  "cost_per_million_tokens": 0.02
}
```

---

#### `GET /embeddings/providers`

List all embedding providers.

**Response:** `200 OK`
```json
["openai", "voyage", "ollama"]
```

---

#### `GET /embeddings/providers/{provider}/models`

Get models for a specific provider.

**Path Parameters:**
- `provider`: Provider name (`openai`, `voyage`, `ollama`)

**Response:** `200 OK`
```json
[
  "text-embedding-3-small",
  "text-embedding-3-large"
]
```

---

### LLM Models

#### `GET /llm/models`

List all available LLM models.

**Response:** `200 OK`
```json
{
  "openai": [
    "gpt-4o",
    "gpt-4o-mini",
    "gpt-4-turbo",
    "gpt-3.5-turbo"
  ],
  "ollama": [
    "llama3.1:8b",
    "mistral:7b"
  ]
}
```

---

#### `GET /llm/providers`

List all LLM providers.

**Response:** `200 OK`
```json
["openai", "ollama"]
```

---

### Ollama Integration

#### `GET /ollama/status`

Check Ollama server status.

**Response:** `200 OK`
```json
{
  "available": true,
  "url": "http://localhost:11434",
  "version": "0.1.0"
}
```

**Response:** `503 Service Unavailable` (if Ollama is down)
```json
{
  "available": false,
  "error": "Connection refused"
}
```

---

#### `GET /ollama/models`

List all Ollama models.

**Response:** `200 OK`
```json
{
  "models": [
    {
      "name": "llama3.1:8b",
      "size": 4700000000,
      "modified_at": "2026-02-01T10:00:00Z"
    }
  ]
}
```

---

#### `GET /ollama/models/embeddings`

List Ollama embedding models.

**Response:** `200 OK`
```json
[
  "nomic-embed-text",
  "mxbai-embed-large",
  "all-minilm"
]
```

---

#### `GET /ollama/models/llm`

List Ollama LLM models.

**Response:** `200 OK`
```json
[
  "llama3.1:8b",
  "mistral:7b",
  "qwen2.5:7b"
]
```

---

### Settings

#### `GET /settings/`

Get current application settings.

**Response:** `200 OK`
```json
{
  "id": 1,
  "llm_model": "gpt-4o",
  "llm_provider": "openai",
  "temperature": 0.7,
  "top_k": 5,
  "max_context_chars": 4000,
  "score_threshold": 0.0,
  "use_structure": false,
  "retrieval_mode": "dense",
  "lexical_top_k": 10,
  "hybrid_dense_weight": 0.7,
  "hybrid_lexical_weight": 0.3,
  "bm25_match_mode": "best_fields",
  "bm25_min_should_match": 1,
  "bm25_use_phrase": false,
  "bm25_analyzer": "standard",
  "structure_requests_per_minute": 10,
  "kb_chunk_size": 1000,
  "kb_chunk_overlap": 200,
  "kb_upsert_batch_size": 100,
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-02-01T12:00:00Z"
}
```

---

#### `PUT /settings/`

Update application settings.

**Request Body:**
```json
{
  "llm_model": "gpt-4o-mini",
  "temperature": 0.5,
  "top_k": 10,
  "use_structure": true
}
```

**Response:** `200 OK` (same format as GET)

---

#### `POST /settings/reset`

Reset settings to defaults.

**Response:** `200 OK` (returns default settings)

---

#### `GET /settings/metadata`

Get settings metadata (available options).

**Response:** `200 OK`
```json
{
  "bm25_match_modes": [
    "strict",
    "balanced",
    "loose"
  ],
  "bm25_analyzers": [
    "auto",
    "mixed",
    "ru",
    "en"
  ],
  "rerank_providers": [
    {"id": "auto", "label": "Auto (recommended)"},
    {"id": "voyage", "label": "Voyage"},
    {"id": "cohere", "label": "Cohere"}
  ],
  "rerank_models_by_provider": {
    "voyage": [
      {"id": "rerank-2.5", "pricing_unit": "tokens"},
      {"id": "rerank-2.5-lite", "pricing_unit": "tokens"}
    ],
    "cohere": [
      {"id": "rerank-v3.5", "pricing_unit": "searches"},
      {"id": "rerank-multilingual-v3.0", "pricing_unit": "searches"}
    ]
  },
  "rerank_pricing_formula": "(query_tokens * num_documents) + sum(document_tokens)"
}
```

---

## Data Models

### Knowledge Base

```typescript
interface KnowledgeBase {
  id: string
  name: string
  description: string | null
  collection_name: string
  embedding_model: string
  embedding_provider: string
  embedding_dimension: number
  chunk_size: number
  chunk_overlap: number
  chunking_strategy: 'fixed_size' | 'semantic' | 'paragraph'
  upsert_batch_size: number
  document_count: number
  total_chunks: number
  bm25_match_mode: string | null
  bm25_min_should_match: number | null
  bm25_use_phrase: boolean | null
  bm25_analyzer: string | null
  structure_llm_model: string | null
  created_at: string
  updated_at: string
}
```

### Document

```typescript
interface Document {
  id: string
  filename: string
  file_size: number
  file_type: string
  status: 'pending' | 'processing' | 'completed' | 'failed'
  embeddings_status: 'pending' | 'processing' | 'completed' | 'failed'
  bm25_status: 'pending' | 'processing' | 'completed' | 'failed'
  chunk_count: number
  knowledge_base_id: string
  content?: string  // Only in detailed response
  content_hash: string
  processing_stage: string | null
  progress_percentage: number
  error_message: string | null
  created_at: string
  updated_at: string
  processed_at: string | null
}
```

### Chat Message

```typescript
interface ChatMessage {
  role: 'user' | 'assistant'
  content: string
  sources?: SourceChunk[]
  timestamp: string
}

interface SourceChunk {
  text: string
  score: number
  document_id: string
  filename: string
  chunk_index: number
  metadata?: Record<string, unknown>
}
```

---

## WebSocket Support

**Status:** Not implemented yet

**Planned:** Real-time progress updates for document processing

---

## Rate Limiting

**Current Status:** No rate limiting (MVP phase)

**Planned Implementation:**
- Per-user rate limits
- Per-endpoint rate limits
- Configurable limits via settings

---

## Examples

### Complete Workflow Example

```bash
# 1. Create a knowledge base
KB_ID=$(curl -X POST http://localhost:8004/api/v1/knowledge-bases/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Product Docs",
    "chunking_strategy": "semantic",
    "embedding_model": "text-embedding-3-small"
  }' | jq -r '.id')

# 2. Upload a document
DOC_ID=$(curl -X POST http://localhost:8004/api/v1/documents/ \
  -F "file=@manual.pdf" \
  -F "knowledge_base_id=$KB_ID" | jq -r '.id')

# 3. Poll document status
while true; do
  STATUS=$(curl -s http://localhost:8004/api/v1/documents/$DOC_ID/status | jq -r '.status')
  if [ "$STATUS" = "completed" ]; then break; fi
  sleep 2
done

# 4. Query the knowledge base
curl -X POST http://localhost:8004/api/v1/chat/ \
  -H "Content-Type: application/json" \
  -d '{
    "question": "How do I configure the system?",
    "knowledge_base_id": "'$KB_ID'",
    "top_k": 5,
    "retrieval_mode": "hybrid"
  }' | jq .
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | 2026-02-01 | Initial API documentation |

---

## Support

For API issues or questions:
- GitHub Issues: [Repository Link]
- Documentation: `/docs` (Swagger UI)
- ReDoc: `/redoc`

---

**Last Updated:** 2026-02-01
