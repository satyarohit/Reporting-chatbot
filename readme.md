# GenAI Analytics Portal

A GenAI-powered analytics portal using FastAPI, Azure OpenAI, LangChain, and LangGraph.

## Features

- **Chat & RAG Endpoints**: Query documents with retrieval-augmented generation
- **Azure OpenAI Integration**: Secure, environment-based configuration
- **LangChain & LangGraph**: Advanced prompt templates and multi-step workflows
- **Embeddings & Vector Store**: Full RAG pipeline with embedding caching
- **Async-first**: Built with FastAPI for high performance

## Architecture

```
src/
├── main.py                 # FastAPI entry point (routing only)
├── api/                    # Route handlers
│   ├── health.py          # Health checks
│   └── genai_routes.py    # GenAI endpoints
├── services/              # External API integrations
│   └── base_service.py    # Async HTTP client base
├── genai/                 # GenAI features
│   ├── clients/           # Azure OpenAI wrapper
│   ├── rag/              # RAG pipeline (embeddings, retrieval)
│   ├── langchain/        # LLM chains and templates
│   ├── langgraph/        # Multi-step agent workflows
│   └── prompts/          # System prompts
└── common/               # Shared utilities
    ├── settings.py       # Configuration & env vars
    ├── models.py         # Pydantic schemas
    ├── exceptions.py     # Custom exceptions
    └── logging.py        # Logging with correlation IDs
```

## Quick Start

### 1. Clone & Install

```bash
git clone <repo>
cd analytics-portal
python -m venv .venv
source .venv/bin/activate  # or `.venv\Scripts\activate` on Windows
pip install -r requirements.txt
```

### 2. Configure Environment

Copy `.env` and update with your Azure OpenAI credentials:

```bash
cp .env.example .env
# Edit .env with your values
```

Required variables:
```
GENAI_AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
GENAI_AZURE_OPENAI_API_KEY=your-api-key
GENAI_AZURE_OPENAI_API_VERSION=2024-02-15-preview
GENAI_AZURE_OPENAI_DEPLOYMENT_NAME=your-chat-deployment
GENAI_AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME=your-embedding-deployment
```

### 3. Run the Server

```bash
python -m src.main
# Or with uvicorn directly:
uvicorn src.main:app --reload --reload-exclude "*.pyc" --reload-exclude "**/__pycache__/*"
```

Server starts at `http://localhost:8000`

### 4. API Endpoints

**Health Check**
```
GET /health
GET /health/ready
```

**Chat**
```
POST /genai/chat
{
    "message": "Your question here",
    "temperature": 0.2
}
```

**RAG Query**
```
POST /genai/rag
{
    "query": "Your question",
    "context": "Optional background"
}
```

**Fabric Semantic Model (XMLA) - Direct DAX Query**
```
POST /v1/fabric/semantic-model/query
Authorization: Bearer <token>
Content-Type: application/json

{
        "daxQuery": "EVALUATE ROW(\"jobs\", 10)"
}
```

Successful response:
```json
{
    "status": "success",
    "rowCount": 1,
    "rows": [
        {
            "jobs": 10
        }
    ],
    "error": null
}
```

## Development

### Run Tests

```bash
pytest
pytest --cov  # With coverage
```

### Code Quality

```bash
black src/          # Format
ruff check src/    # Lint
mypy src/          # Type check
```

## Key Patterns

### Adding a GenAI Endpoint

1. Create service in `src/services/` (call external APIs)
2. Use `AzureOpenAIClient` from `src/genai/clients/`
3. Call `Embedder` for RAG pipelines
4. Add route in `src/api/genai_routes.py`
5. Never call Azure SDK directly outside `azure_openai_client.py`

### Building RAG Pipelines

1. Normalize query with `Embedder.embed_text()`
2. Retrieve from vector store
3. Rank/filter results
4. Pass context to LLM via `LLMFactory.create_chat_llm()`
5. Return structured response

### Adding External APIs

1. Create service class in `src/services/`
2. Inherit from `BaseExternalService`
3. Implement async methods that return domain models
4. Use in GenAI flows (never expose raw JSON to LLM)

## Configuration

All configuration comes from **environment variables** (see `.env`).

### Fabric Semantic Model (XMLA) Variables

- `FABRIC_SEMANTIC_MODEL_ENABLED`: Enable XMLA semantic-model execution (`true`/`false`)
- `FABRIC_SEMANTIC_MODEL_ID`: Fabric semantic model (dataset) identifier
- `FABRIC_SEMANTIC_MODEL_TIMEOUT_SECONDS`: XMLA query timeout in seconds
- `FABRIC_XMLA_CONNECTION_STRING`: Optional full XMLA connection string (preferred when provided)
- `FABRIC_XMLA_ENDPOINT_URL`: XMLA endpoint URL (used when connection string is not provided)
- `FABRIC_SEMANTIC_MODEL_WORKSPACE_ID`: Workspace ID fallback to construct endpoint if URL is not set

Authentication for XMLA connection string construction (when `FABRIC_XMLA_CONNECTION_STRING` is not set):

- `FABRIC_CLIENT_ID`
- `FABRIC_CLIENT_SECRET`
- `FABRIC_TENANT_ID` (or `TENANT_ID`)

Example:

```env
FABRIC_SEMANTIC_MODEL_ENABLED=true
FABRIC_SEMANTIC_MODEL_ID=<semantic-model-id>
FABRIC_XMLA_ENDPOINT_URL=powerbi://api.powerbi.com/v1.0/myorg/<workspace-id>
FABRIC_SEMANTIC_MODEL_TIMEOUT_SECONDS=60
FABRIC_CLIENT_ID=<client-id>
FABRIC_CLIENT_SECRET=<client-secret>
FABRIC_TENANT_ID=<tenant-id>
```

### Security Variables

- `SECURITY_JWT_ISSUER`: Expected JWT issuer.
- `SECURITY_JWT_AUDIENCE`: Expected JWT audience.
- `SECURITY_VALIDATE_ROLES`: Toggle role validation (`true`/`false`).
- `SECURITY_REQUIRED_ROLES`: Comma-separated roles required when role validation is enabled.

Example:

```env
SECURITY_VALIDATE_ROLES=true
SECURITY_REQUIRED_ROLES=admin,report_reader
```

When `SECURITY_VALIDATE_ROLES=true`, requests with JWTs that do not include at least one role from `SECURITY_REQUIRED_ROLES` are rejected with `401 Unauthorized`.

### Pydantic Settings Model

```python
from src.common.settings import get_settings

settings = get_settings()
# Access: settings.genai.endpoint, settings.genai.api_key, etc.
```

### Logging with Correlation IDs

```python
from src.common.logging import get_logger

logger = get_logger(__name__)
logger.info("Message")  # Automatically includes correlation ID
```

## Deployment

### Docker

```bash
docker build -t dynamic-report-portal .
docker run -p 8000:8000 --env-file .env dynamic-report-portal
```

### Environment-based Configuration

- `DEBUG=false` for production
- Set `ENVIRONMENT=production`
- Use Azure Key Vault for secrets in production

## Troubleshooting

### Azure OpenAI Connection Issues

1. Verify `GENAI_AZURE_OPENAI_ENDPOINT` includes `/` at the end
2. Check API key is valid and not expired
3. Ensure API version matches your deployment
4. Look for token usage logs: `Token usage - prompt: X, completion: Y`

### Embedding Failures

- Check embedding deployment is different from chat deployment
- Verify embeddings API version supports your text length
- Review cached embeddings with `Embedder.clear_cache()`

## License

[Add your license]

## Contributing

[Add contribution guidelines]
