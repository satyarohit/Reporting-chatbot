# SETUP GUIDE - GenAI Analytics Portal

This file documents the project structure that was created and how to get started.

# PROJECT STRUCTURE CREATED

The following structure has been created in your workspace:

```
dynamic_report_portal/
├── .github/
│   └── copilot-instructions.md      # AI coding guidelines
├── .env                              # Environment configuration (FILL IN YOUR CREDENTIALS)
├── .gitignore                        # Git ignore patterns
├── Dockerfile                        # Docker container definition
├── README.md                         # Full project documentation
├── requirements.txt                  # Python dependencies
├── pyproject.toml                    # Project metadata
│
└── src/                              # Application source code
    ├── __init__.py
    ├── main.py                       # FastAPI entry point (routing ONLY)
    │
    ├── api/                          # Route handlers
    │   ├── __init__.py
    │   ├── health.py                 # Health check endpoints
    │   └── genai_routes.py           # GenAI (chat, RAG) endpoints
    │
    ├── services/                     # External API integrations
    │   ├── __init__.py
    │   └── base_service.py           # Async HTTP base class
    │
    ├── genai/                        # GenAI feature layer
    │   ├── clients/
    │   │   ├── __init__.py
    │   │   └── azure_openai_client.py  # Azure OpenAI wrapper (MANDATORY)
    │   │
    │   ├── rag/                      # RAG pipeline
    │   │   ├── __init__.py
    │   │   └── embedder.py           # Embedding generation & caching
    │   │
    │   ├── langchain/                # LangChain integration
    │   │   ├── __init__.py
    │   │   ├── llm_factory.py        # LLM instance factory
    │   │   └── chains.py             # LLM chains
    │   │
    │   ├── langgraph/                # LangGraph workflows
    │   │   ├── __init__.py
    │   │   ├── state.py              # Workflow state definitions
    │   │   ├── nodes/                # Workflow nodes
    │   │   │   └── __init__.py
    │   │   └── graph.py              # Graph definition
    │   │
    │   └── prompts/
    │       └── system_prompts.py     # System prompt library
    │
    ├── common/                       # Shared utilities
    │   ├── __init__.py
    │   ├── settings.py               # Configuration (env vars)
    │   ├── models.py                 # Pydantic schemas
    │   ├── exceptions.py             # Custom exceptions
    │   └── logging.py                # Logging with correlation IDs
    │
    └── tests/                        # Test suite
        ├── __init__.py
        ├── conftest.py               # Pytest fixtures & mocks
        ├── test_models.py            # Tests for common models
        └── test_azure_client.py      # Tests for Azure client

```

# NEXT STEPS

## 1. Configure Environment Variables

Edit `.env` file with your Azure OpenAI credentials:

```bash
GENAI_AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
GENAI_AZURE_OPENAI_API_KEY=your-actual-api-key
GENAI_AZURE_OPENAI_API_VERSION=2024-02-15-preview
GENAI_AZURE_OPENAI_DEPLOYMENT_NAME=your-chat-deployment-name
GENAI_AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME=your-embedding-deployment-name
```

## 2. Install Dependencies

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 3. Run the Application

```bash
# Development mode (with auto-reload)
python -m src.main

# Or use uvicorn directly
uvicorn src.main:app --reload --reload-exclude "*.pyc" --reload-exclude "**/__pycache__/*"
```

Server starts at `http://localhost:8000`

## 4. Test Endpoints

```bash
# Health check
curl http://localhost:8000/health

# Chat endpoint (placeholder)
curl -X POST http://localhost:8000/genai/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello"}'

# RAG endpoint (placeholder)
curl -X POST http://localhost:8000/genai/rag \
  -H "Content-Type: application/json" \
  -d '{"query": "What is machine learning?"}'
```

## 5. Run Tests

```bash
pytest                    # Run all tests
pytest --cov             # With coverage report
pytest -v                # Verbose output
```

# ARCHITECTURE HIGHLIGHTS

## Mandatory Patterns (from copilot-instructions.md)

✅ **Azure OpenAI Calls**
   - ALWAYS go through `src/genai/clients/azure_openai_client.py`
   - Routers/services must never call SDK directly
   - Configuration from environment variables only

✅ **RAG Pipeline**
   1. Normalize query → 2. Generate embeddings → 3. Retrieve documents
   4. Rank/filter → 5. Construct prompt → 6. Call LLM

✅ **External APIs**
   - Live in `src/services/`
   - Inherit from `BaseExternalService`
   - Return domain models, not raw JSON
   - Use async/await (httpx)

✅ **FastAPI Structure**
   - `main.py` = routing only
   - Business logic in services
   - Pydantic models for requests/responses

## Key Type Boundaries

```
Router (api/)
  ↓
Service (services/)
  ↓
GenAI Client (genai/clients/azure_openai_client.py)
  ↓
Azure OpenAI SDK
```

## Logging & Observability

All logs include correlation ID automatically:
```python
from src.common.logging import get_logger

logger = get_logger(__name__)
logger.info("Message")  # Includes correlation ID
```

# PLACEHOLDER ENDPOINTS

The following endpoints have skeleton code and need implementation:

- `POST /genai/chat` - Direct chat completion
- `POST /genai/rag` - RAG-powered question answering

Look for `# TODO:` comments in `src/api/genai_routes.py` for implementation guidance.

# CONFIGURATION

All settings come from `.env` (environment variables):

```python
from src.common.settings import get_settings

settings = get_settings()
# Access via: settings.genai.endpoint, settings.genai.api_key, etc.
```

# TESTING

Tests use:
- pytest (test framework)
- unittest.mock (mocking Azure client, settings)
- pytest-asyncio (async test support)

Mock fixtures available in `conftest.py`:
- `mock_azure_client` - Mock Azure OpenAI client
- `mock_settings` - Mock application settings

# DEPLOYMENT

## Docker

```bash
docker build -t dynamic-report-portal .
docker run -p 8000:8000 --env-file .env dynamic-report-portal
```

## Production Checklist

- [ ] Set `DEBUG=false` in .env
- [ ] Set `ENVIRONMENT=production`
- [ ] Use Azure Key Vault for secrets (not .env)
- [ ] Configure CORS with specific origins
- [ ] Enable authentication on GenAI endpoints
- [ ] Set up monitoring/logging aggregation
- [ ] Configure timeout and retry limits

# CODEGEN TIPS FOR AI AGENTS

When using GitHub Copilot in this codebase:

1. **New Endpoints**: Copy structure from `genai_routes.py`
2. **New Services**: Inherit from `BaseExternalService`
3. **GenAI Calls**: Use `AzureOpenAIClient` (never Azure SDK directly)
4. **RAG**: Use `Embedder` class, not direct SDK calls
5. **Prompts**: Put in `src/genai/prompts/` files, not hardcoded
6. **Config**: Use pydantic models in `src/common/settings.py`
7. **Testing**: Follow arrange-act-assert pattern with mocks
8. **Logging**: Use `get_logger()` which includes correlation IDs

# TROUBLESHOOTING

## Azure OpenAI Connection Issues

1. Endpoint must end with `/`: `https://...openai.azure.com/`
2. Check API key hasn't expired
3. Verify deployment names match your Azure resource
4. Look for token usage in logs

## Environment Variables Not Loading

1. Ensure `.env` is in project root
2. Check variable names match exactly (case-sensitive where noted)
3. Restart Python interpreter after changing .env

## Import Errors

1. Ensure `.env` is in project root (for relative imports)
2. Use absolute imports: `from src.module import function`
3. Run `pip install -e .` if using pyproject.toml

# QUESTIONS?

Refer to:
- `.github/copilot-instructions.md` - Mandatory patterns
- `README.md` - Comprehensive documentation
- `src/tests/` - Example code patterns
