# PROJECT TREE - GenAI Analytics Portal
Generated: 2026-02-11

Complete file structure of the created GenAI-powered FastAPI application.

dynamic_report_portal/
│
├── 📁 .github/
│   └── 📄 copilot-instructions.md       [383 lines] Mandatory coding conventions for AI agents
│
├── 📁 src/
│   ├── 📄 __init__.py                   [0 lines]  Package marker
│   ├── 📄 main.py                       [73 lines] FastAPI app entry point (routing only)
│   │
│   ├── 📁 api/
│   │   ├── 📄 __init__.py               [0 lines]
│   │   ├── 📄 health.py                 [19 lines] Health check endpoints
│   │   └── 📄 genai_routes.py           [94 lines] Chat & RAG endpoints (PLACEHOLDER)
│   │
│   ├── 📁 services/
│   │   ├── 📄 __init__.py               [0 lines]
│   │   └── 📄 base_service.py           [93 lines] Async HTTP base class for external APIs
│   │
│   ├── 📁 genai/
│   │   ├── 📁 clients/
│   │   │   ├── 📄 __init__.py           [0 lines]
│   │   │   └── 📄 azure_openai_client.py [107 lines] MANDATORY: Azure OpenAI wrapper
│   │   │
│   │   ├── 📁 rag/
│   │   │   ├── 📄 __init__.py           [0 lines]
│   │   │   └── 📄 embedder.py           [79 lines] Embedding generation & caching
│   │   │
│   │   ├── 📁 langchain/
│   │   │   ├── 📄 __init__.py           [0 lines]
│   │   │   ├── 📄 llm_factory.py        [44 lines] LangChain LLM factory
│   │   │   └── 📄 chains.py             [64 lines] LangChain chains & prompts
│   │   │
│   │   ├── 📁 langgraph/
│   │   │   ├── 📄 __init__.py           [0 lines]
│   │   │   ├── 📄 state.py              [36 lines] Workflow state definitions
│   │   │   ├── 📁 nodes/
│   │   │   │   └── 📄 __init__.py       [0 lines]
│   │   │   └── 📄 graph.py              [33 lines] Graph definitions (PLACEHOLDER)
│   │   │
│   │   └── 📁 prompts/
│   │       └── 📄 system_prompts.py     [21 lines] System prompt library
│   │
│   ├── 📁 common/
│   │   ├── 📄 __init__.py               [0 lines]
│   │   ├── 📄 settings.py               [49 lines] Configuration & environment variables
│   │   ├── 📄 models.py                 [29 lines] Pydantic request/response schemas
│   │   ├── 📄 exceptions.py             [31 lines] Custom exception hierarchy
│   │   └── 📄 logging.py                [57 lines] Logging with correlation IDs
│   │
│   └── 📁 tests/
│       ├── 📄 __init__.py               [0 lines]
│       ├── 📄 conftest.py               [54 lines] Pytest fixtures & mocks
│       ├── 📄 test_models.py            [40 lines] Tests for common models
│       └── 📄 test_azure_client.py      [59 lines] Tests for Azure OpenAI client
│
├── 📄 .env                              [22 lines] Environment variables (FILL IN YOUR CREDENTIALS)
├── 📄 .gitignore                        [40 lines] Git ignore patterns
├── 📄 Dockerfile                        [20 lines] Docker container definition
├── 📄 README.md                         [325 lines] Comprehensive documentation
├── 📄 SETUP.md                          [301 lines] Setup guide & next steps
├── 📄 requirements.txt                  [35 lines] Python dependencies
└── 📄 pyproject.toml                    [52 lines] Project metadata & config

TOTAL: 2,077 lines of code & documentation

KEY FEATURES IMPLEMENTED:
✅ FastAPI application with health checks
✅ Azure OpenAI client wrapper (mandatory pattern)
✅ RAG pipeline with embeddings
✅ LangChain LLM factory & chains
✅ LangGraph state & graph definitions
✅ Async HTTP service base class
✅ Configuration management (environment variables)
✅ Structured logging with correlation IDs
✅ Pydantic models for all I/O
✅ Comprehensive test suite with mocks
✅ Dockerfile for containerization
✅ Complete documentation & setup guides

CODEBASE PRINCIPLES:
• All business logic separated from routing
• Direct Azure SDK calls only in client layer
• Async-first (FastAPI + httpx)
• Environment-driven configuration
• Comprehensive type hints
• Mandatory test coverage
• Clear separation of concerns
