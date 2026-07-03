# GenAI Analytics Portal - Code Reference Guide

This folder contains a clean copy of the GenAI Analytics Portal codebase for reference and future development purposes.

## 📁 What's Included

### Source Code (`src/`)
- **`api/`** - FastAPI route handlers
  - `health.py` - Health check endpoints
  - `genai_routes.py` - GenAI (chat, RAG) endpoints
  - `genai_route_utils.py` - Route utilities

- **`genai/`** - Generative AI features
  - `clients/` - Azure OpenAI wrapper & LLM factory
  - `langchain/` - LangChain integration (chains, LLM templates)
  - `langgraph/` - LangGraph multi-step workflows & orchestration
  - `prompts/` - TOML-based prompt templates
  - `rag/` - RAG pipeline (embeddings, retrieval)

- **`services/`** - External API integrations & business logic
  - All external REST API calls go through service layer
  - Base service class for async HTTP clients
  - Cache management helpers

- **`common/`** - Shared utilities
  - `settings.py` - Environment-based configuration
  - `models.py` - Pydantic request/response schemas
  - `exceptions.py` - Custom exception types
  - `logging.py` - Structured logging with correlation IDs

- **`security/`** - JWT authentication & authorization

- **`openai_spec/`** - OpenAI function/tool definitions

- **`main.py`** - FastAPI application entry point

### Tests (`tests/`)
- Comprehensive test suite covering all modules
- Unit tests with mocked external dependencies
- Includes fixtures in `conftest.py`
- Test naming convention: `test_*.py`

### Documentation
- **`readme.md`** - Quick start guide & API overview
- **`SETUP.md`** - Detailed setup instructions & project structure
- **`PROJECT_TREE.md`** - Complete directory structure
- **`.github/copilot-instructions.md`** - Architectural guidelines & coding standards
- **`.github/workflows/`** - CI/CD pipeline definitions

### Configuration Files
- `requirements.txt` - Python dependencies
- `pyproject.toml` - Project metadata
- `pytest.ini` - Pytest configuration

---

## ⚠️ What's NOT Included (Intentionally Excluded)

### `src/data/` - EXCLUDED
This folder contains **sensitive organization-specific information**:
- Customer/company lookup codes
- Facility/location reference data
- Business logic configuration files
- Proprietary schemas

**Why excluded:** To prevent accidental sharing of confidential business data.

### `src/__pycache__/` - EXCLUDED
- Python bytecode cache (auto-generated)

---

## 🚀 Quick Start for Reference

To use this code as a reference for future projects:

### 1. Review Architecture
```bash
cat readme.md           # Overview
cat SETUP.md            # Detailed setup guide
cat PROJECT_TREE.md     # Complete structure
```

### 2. Key Files to Study

**Configuration Pattern:**
- `src/common/settings.py` - How to structure environment-based settings

**Azure OpenAI Integration:**
- `src/genai/clients/azure_openai_client.py` - SDK wrapper pattern
- `src/genai/clients/llm_factory.py` - LLM instance factory

**LangChain & LangGraph:**
- `src/genai/langchain/chains.py` - Prompt templates & chains
- `src/genai/langgraph/orchestrator/graph.py` - Multi-step workflow orchestration

**External APIs:**
- `src/services/base_service.py` - Async HTTP client base class
- Other `*_service.py` files - Service layer pattern

**Testing:**
- `tests/conftest.py` - Test fixtures & mocking strategy
- `tests/test_azure_openai_client.py` - Example mock patterns
- `tests/test_orchestrator_graph.py` - LangGraph testing patterns

### 3. Coding Guidelines
See `.github/copilot-instructions.md` for:
- Azure OpenAI configuration standards
- RAG implementation patterns
- LangChain best practices
- LangGraph state management
- External API integration rules
- Security requirements
- Testing standards
- Pre-commit hooks configuration

---

## 🔧 Environment Setup (if running locally)

While this is primarily for reference, if you want to test the code:

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # on Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file with your Azure credentials
# See SETUP.md for required variables

# Run tests
pytest

# Run server
python -m src.main
```

---

## 📚 Pattern Reference Guide

### Configuration Management
- Environment-based settings via `GenerativeAISettings` Pydantic model
- Never hardcode secrets, API keys, or deployment names
- All external service clients injected via dependency injection

### Azure OpenAI
- All SDK calls go through `AzureOpenAIClient` wrapper
- LangChain `AzureChatOpenAI` instances created via `LLMFactory`
- Model parameters (max_tokens, reasoning_effort) driven from settings

### LangGraph Workflows
- State as `TypedDict` (explicit, typed, JSON-serializable)
- Graph factory functions use `@lru_cache` for compilation
- Each node: single responsibility, returns partial state dict
- Wrapper: `_with_step_timing()` decorator for latency tracking

### External APIs
- All calls through `src/services/` layer
- Services inherit from `BaseExternalService`
- Consistent error normalization
- Return typed Pydantic models, not raw JSON

### Testing
- PyTest only
- Mock all external dependencies
- Arrange → Act → Assert pattern
- One test file per source module

### Caching
- Redis for session state and lookup data
- Cache-first pattern: Redis → Live API → Static JSON fallback
- TTL values environment-configurable

---

## 📝 Notes for Future Development

1. **Never include `src/data/` in version control** - it contains business-sensitive information
2. **Follow the pre-commit hooks** - `black`, `isort`, `flake8`, `bandit`
3. **Keep prompts in TOML files** - never hardcode prompt text in Python
4. **LangGraph graphs must be compiled once** - use `@lru_cache` on factory functions
5. **Always test external dependencies with mocks** - maintain fast, isolated unit tests

---

## 🔗 Related Files

- **Architectural Guidelines:** `.github/copilot-instructions.md`
- **Full Documentation:** `readme.md` and `SETUP.md`
- **Project Structure:** `PROJECT_TREE.md`

---

**Last Updated:** June 29, 2026  
**Included Modules:** All except `src/data/` (sensitive business data)  
**Test Coverage:** Comprehensive test suite included
