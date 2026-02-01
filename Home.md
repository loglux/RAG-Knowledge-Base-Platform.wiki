# Documentation

Welcome to the Knowledge Base Platform documentation!

## Quick Links

- 🔗 **[API Documentation](API_DOCUMENTATION.md)** - Complete API reference with examples
- ⚡ **[Endpoints Quick Reference](ENDPOINTS_QUICK_REFERENCE.md)** - Quick lookup table
- 🗺️ **[API Map](API_MAP.md)** - Visual structure and data flow diagrams

## Interactive Documentation

When the API is running, you can access:

- **Swagger UI:** http://localhost:8004/docs
- **ReDoc:** http://localhost:8004/redoc
- **OpenAPI JSON:** http://localhost:8004/openapi.json

## Documentation Files

### API_DOCUMENTATION.md

**Use this for:** Detailed API reference, complete examples, data models

**Contains:**
- Complete endpoint descriptions
- Request/response schemas
- Authentication details
- Error handling
- Data models (TypeScript interfaces)
- Comprehensive examples

**Best for:** Integration, understanding business logic, troubleshooting

---

### ENDPOINTS_QUICK_REFERENCE.md

**Use this for:** Quick lookup during development

**Contains:**
- Endpoint list by category
- Key parameters
- Common patterns
- HTTP status codes
- Code snippets

**Best for:** Daily development, quick reference, bash scripts

---

### API_MAP.md

**Use this for:** Understanding system architecture

**Contains:**
- Visual API tree structure
- Data flow diagrams
- Integration points
- Use case examples
- Performance tips

**Best for:** Onboarding, architecture review, optimization

---

## Getting Started

### 1. First-Time Setup

```bash
# Check API health
curl http://localhost:8004/api/v1/health

# Get API info
curl http://localhost:8004/api/v1/info

# View available embedding models
curl http://localhost:8004/api/v1/embeddings/models
```

### 2. Create Your First Knowledge Base

```bash
# Create knowledge base
curl -X POST http://localhost:8004/api/v1/knowledge-bases/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My First KB",
    "description": "Test knowledge base",
    "chunking_strategy": "semantic",
    "embedding_model": "text-embedding-3-small"
  }'
```

### 3. Upload a Document

```bash
# Upload document (replace KB_ID with your KB ID)
curl -X POST http://localhost:8004/api/v1/documents/ \
  -F "file=@/path/to/document.pdf" \
  -F "knowledge_base_id=KB_ID"
```

### 4. Monitor Processing

```bash
# Check document status (replace DOC_ID)
curl http://localhost:8004/api/v1/documents/DOC_ID/status
```

### 5. Query the Knowledge Base

```bash
# Ask a question (replace KB_ID)
curl -X POST http://localhost:8004/api/v1/chat/ \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is this document about?",
    "knowledge_base_id": "KB_ID",
    "top_k": 5
  }'
```

---

## Common Tasks

### Check System Status

```bash
# Health check
curl http://localhost:8004/api/v1/health

# Dependency check
curl http://localhost:8004/api/v1/ready

# Ollama status (if using local models)
curl http://localhost:8004/api/v1/ollama/status
```

### List Resources

```bash
# List knowledge bases
curl http://localhost:8004/api/v1/knowledge-bases/

# List documents for a KB
curl "http://localhost:8004/api/v1/documents/?knowledge_base_id=KB_ID"

# List conversations
curl http://localhost:8004/api/v1/chat/conversations
```

### Manage Settings

```bash
# Get current settings
curl http://localhost:8004/api/v1/settings/

# Update settings
curl -X PUT http://localhost:8004/api/v1/settings/ \
  -H "Content-Type: application/json" \
  -d '{
    "llm_model": "gpt-4o-mini",
    "temperature": 0.5,
    "top_k": 10
  }'

# Reset to defaults
curl -X POST http://localhost:8004/api/v1/settings/reset
```

---

## Response Formats

### Success Response

```json
{
  "id": "uuid",
  "status": "success",
  "data": { ... }
}
```

### Paginated Response

```json
{
  "items": [...],
  "total": 100,
  "page": 1,
  "page_size": 20,
  "pages": 5
}
```

### Error Response

```json
{
  "detail": "Error message",
  "path": "/api/v1/endpoint",
  "suggestion": "Helpful suggestion"
}
```

---

## Development Workflow

### Typical Development Flow

1. **Read** [API Map](API_MAP.md) to understand system architecture
2. **Reference** [Quick Reference](ENDPOINTS_QUICK_REFERENCE.md) for endpoint details
3. **Deep Dive** [API Documentation](API_DOCUMENTATION.md) for complete specifications
4. **Test** using Swagger UI at http://localhost:8004/docs

### Before Creating New Endpoints

1. ✅ Check if endpoint already exists in documentation
2. ✅ Review naming conventions in Quick Reference
3. ✅ Follow existing patterns from API Map
4. ✅ Update all three documentation files when adding new endpoints

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     FastAPI Application                 │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Document   │  │     Chat     │  │  Knowledge   │  │
│  │   API        │  │     API      │  │   Base API   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
           ↓                  ↓                  ↓
┌─────────────────────────────────────────────────────────┐
│                    Core Services Layer                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Document    │  │   Retrieval  │  │  Assistant   │  │
│  │  Processor   │  │   Engine     │  │  Manager     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
           ↓                                      ↓
┌──────────────────────┐            ┌──────────────────────┐
│   Qdrant Vector DB   │            │   PostgreSQL DB      │
│   - Embeddings       │            │   - Metadata         │
│   - Similarity       │            │   - Documents        │
└──────────────────────┘            └──────────────────────┘
           ↓
┌──────────────────────┐
│   OpenSearch         │
│   - BM25 Index       │
│   - Lexical Search   │
└──────────────────────┘
```

---

## Additional Resources

### Project Documentation

- [Main README](../README.md) - Project overview
- [CLAUDE.md](../CLAUDE.md) - Development guide
- [Architecture](ARCHITECTURE.md) - System architecture (if exists)
- [Deployment](DEPLOYMENT.md) - Deployment guide (if exists)

### External Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

---

## Support

### Getting Help

- **API Issues:** Check error response `detail` and `suggestion` fields
- **Integration:** See examples in [API Documentation](API_DOCUMENTATION.md)
- **Quick Answers:** Use [Quick Reference](ENDPOINTS_QUICK_REFERENCE.md)
- **Architecture:** Review [API Map](API_MAP.md)

### Reporting Issues

When reporting API issues, include:
- Endpoint URL
- Request method and body
- Response status code and body
- Expected vs actual behavior

---

## Version Information

- **API Version:** v1
- **Documentation Version:** 1.0
- **Last Updated:** 2026-02-01

---

**Happy Building! 🚀**
