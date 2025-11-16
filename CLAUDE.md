# CLAUDE.md

> **Last Updated:** 2024-11-16
> **Project:** FastMCP v2.0
> **Repository:** https://github.com/jlowin/fastmcp
> **Documentation:** https://gofastmcp.com

## Overview

FastMCP is the standard Python framework for building and consuming Model Context Protocol (MCP) servers and clients. It provides a high-level, Pythonic interface that eliminates boilerplate while offering production-ready features like authentication, server composition, OpenAPI integration, and comprehensive testing tools.

**Key Stats:**
- ~10,000 lines of Python code
- 79 test files with comprehensive coverage
- 327+ commits in November 2024 (highly active development)
- Apache 2.0 License
- Python 3.10+ required

## What is MCP?

The Model Context Protocol (MCP) is a standardized protocol for connecting LLMs to external resources and tools - often described as "the USB-C port for AI". MCP servers expose:

- **Tools** - Functions that LLMs can execute (like POST endpoints)
- **Resources** - Data that LLMs can access (like GET endpoints)
- **Prompts** - Reusable templates for LLM interactions
- **Sampling** - Server-initiated LLM requests via the client

## Quick Start

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo Server")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()  # Defaults to STDIO transport
```

Run it:
```bash
fastmcp run server.py
```

## Project Structure

```
fastmcp/
├── src/fastmcp/
│   ├── server/          # Server implementation, auth, networking
│   │   ├── server.py    # Main FastMCP class (~1,729 lines)
│   │   ├── context.py   # Context for tools/resources/prompts
│   │   ├── http.py      # HTTP transport (SSE, Streamable HTTP)
│   │   ├── proxy.py     # Proxy server implementation
│   │   ├── openapi.py   # OpenAPI/FastAPI integration
│   │   └── auth/        # Authentication providers
│   ├── client/          # Client SDK + transport implementations
│   │   ├── client.py    # Main Client class
│   │   ├── transports.py # STDIO, SSE, HTTP, WebSocket transports
│   │   └── auth/        # Client authentication (OAuth, Bearer)
│   ├── resources/       # Resource and resource template managers
│   ├── tools/           # Tool manager and implementations
│   ├── prompts/         # Prompt manager
│   ├── contrib/         # Community-contributed modules
│   │   ├── bulk_tool_caller/
│   │   └── mcp_mixin/
│   ├── utilities/       # Helpers (logging, types, caching, MCP config)
│   ├── cli/             # CLI commands (run, dev, etc.)
│   ├── settings.py      # Configuration via environment variables
│   └── exceptions.py    # Custom exceptions
├── tests/               # 79 test files (pytest + asyncio)
├── examples/            # Runnable examples (echo, proxy, mount, etc.)
├── docs/                # Mintlify documentation (published to gofastmcp.com)
└── AGENTS.md            # Guide for autonomous coding agents
```

## Core Concepts

### 1. The FastMCP Server

The central class representing your MCP application:

```python
from fastmcp import FastMCP, Context

mcp = FastMCP(
    name="MyServer",
    dependencies=["requests>=2.28.0"]  # Auto-installed dependencies
)
```

### 2. Tools

Functions that LLMs can execute. Supports sync/async, type hints, and multiple return types:

```python
@mcp.tool
async def search(query: str, limit: int = 10, ctx: Context) -> list[dict]:
    """Search for items matching the query"""
    await ctx.info(f"Searching for: {query}")
    results = await fetch_results(query, limit)
    return results
```

**Key Features:**
- Automatic JSON schema generation from type hints
- Support for images via `fastmcp.Image`
- Context injection for logging, sampling, HTTP requests
- Optional description from docstring

### 3. Resources & Templates

Resources expose read-only data. Use `{placeholders}` for dynamic templates:

```python
# Static resource
@mcp.resource("config://version")
def get_version():
    return "2.0.1"

# Dynamic resource template
@mcp.resource("users://{user_id}/profile")
def get_profile(user_id: int):
    return {"name": f"User {user_id}", "status": "active"}
```

### 4. Prompts

Reusable message templates:

```python
@mcp.prompt
def summarize_code(code: str, language: str) -> str:
    """Generate a prompt for code summarization"""
    return f"Please analyze this {language} code and provide a summary:\n\n{code}"
```

### 5. Context

Access MCP session capabilities via `ctx: Context` parameter:

```python
@mcp.tool
async def analyze_data(uri: str, ctx: Context):
    # Logging
    await ctx.info("Starting analysis...")

    # Read resources
    data = await ctx.read_resource(uri)

    # Sample from client's LLM
    summary = await ctx.sample(f"Summarize: {data.content[:500]}")

    # Report progress
    await ctx.report_progress(50, 100)

    return summary.text
```

### 6. Client

Connect to any MCP server programmatically:

```python
from fastmcp import Client

# Connect via STDIO
async with Client("server.py") as client:
    result = await client.call_tool("add", {"a": 5, "b": 3})
    print(result.text)

# Connect via SSE
async with Client("http://localhost:8000/sse") as client:
    tools = await client.list_tools()

# In-memory testing (no process/network overhead)
async with Client(mcp) as client:
    result = await client.call_tool("test_function", {})
```

## Advanced Features

### Server Composition

Build modular applications by mounting multiple servers:

```python
weather_app = FastMCP("Weather")
news_app = FastMCP("News")
main_app = FastMCP("Main")

# Mount sub-applications
main_app.mount("weather", weather_app)  # Live link
main_app.mount("news", news_app)

# Tools become: weather_get_forecast, news_get_headlines
# Resources become: weather+weather://data, news+news://headlines
```

### Proxy Servers

Bridge transports or add logic to remote servers:

```python
from fastmcp import FastMCP

# Proxy a remote SSE server over local STDIO
proxy = FastMCP.as_proxy(
    "http://remote-server.com/sse",
    name="Remote API Proxy"
)
proxy.run(transport="stdio")
```

### OpenAPI Integration

Generate MCP servers from OpenAPI specs or FastAPI apps:

```python
import httpx
from fastmcp import FastMCP

# From OpenAPI spec
client = httpx.AsyncClient(base_url="https://api.example.com")
spec = httpx.get("https://api.example.com/openapi.json").json()

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=client,
    name="My API Server"
)

# From FastAPI app
from fastapi import FastAPI
app = FastAPI()

mcp = FastMCP.from_fastapi(app, name="FastAPI MCP")
```

### Authentication

Secure your servers and authenticate clients:

```python
# Server with bearer token auth
from fastmcp.server.auth.providers import BearerAuthProvider

auth = BearerAuthProvider(tokens={"secret-token-123"})
mcp = FastMCP("Secure Server", auth_provider=auth)

# Client with authentication
from fastmcp.client.auth import BearerAuth

auth = BearerAuth(token="secret-token-123")
async with Client("http://localhost:8000/sse", auth=auth) as client:
    # Authenticated requests
    pass
```

## Transport Protocols

FastMCP supports multiple transport mechanisms:

1. **STDIO** (default) - For local tools and CLI integration
   ```python
   mcp.run(transport="stdio")
   ```

2. **Streamable HTTP** - Recommended for web deployments
   ```python
   mcp.run(transport="streamable-http", host="0.0.0.0", port=8000, path="/mcp")
   ```

3. **SSE (Server-Sent Events)** - For compatibility with existing clients
   ```python
   mcp.run(transport="sse", host="0.0.0.0", port=8000)
   ```

4. **WebSockets** - Requires optional dependency
   ```bash
   uv pip install fastmcp[websockets]
   ```

## Testing

FastMCP provides excellent testing support via in-memory client connections:

```python
import pytest
from fastmcp import FastMCP, Client

@pytest.fixture
def mcp_server():
    server = FastMCP("TestServer")

    @server.tool
    def greet(name: str) -> str:
        return f"Hello, {name}!"

    return server

async def test_tool(mcp_server):
    async with Client(mcp_server) as client:
        result = await client.call_tool("greet", {"name": "World"})
        assert result[0].text == "Hello, World!"
```

## Configuration

All settings can be configured via environment variables with the `FASTMCP_` prefix:

```bash
# General settings
FASTMCP_LOG_LEVEL=DEBUG
FASTMCP_TEST_MODE=1
FASTMCP_ENABLE_RICH_TRACEBACKS=1

# Server settings
FASTMCP_SERVER_HOST=0.0.0.0
FASTMCP_SERVER_PORT=8000
FASTMCP_SERVER_ON_DUPLICATE_TOOLS=error
FASTMCP_SERVER_MASK_ERROR_DETAILS=true

# Client settings
FASTMCP_CLIENT_INIT_TIMEOUT=30
```

Or via code:

```python
from fastmcp.settings import settings, ServerSettings

settings.log_level = "DEBUG"
ServerSettings().on_duplicate_tools = "error"
```

## Development Workflow

### Setup

```bash
# Clone the repository
git clone https://github.com/jlowin/fastmcp.git
cd fastmcp

# Create and sync environment with uv
uv sync

# Install pre-commit hooks
uv run pre-commit install
```

### Running Tests

```bash
# Run all tests
uv run pytest

# With coverage report
uv run pytest --cov=src --cov=examples --cov-report=html

# Run specific test file
uv run pytest tests/test_servers/test_server.py
```

### Static Checks

```bash
# Run all pre-commit hooks
uv run pre-commit run --all-files

# Individual tools
ruff check src/
ruff format src/
pyright src/
```

### Running Examples

```bash
# Run with the CLI
fastmcp run examples/echo.py

# Run with inspector (web UI)
fastmcp dev examples/echo.py  # Opens http://localhost:5173
```

## Architecture Insights

### Four Major MCP Object Types

The codebase is organized around four core concepts that all share similar patterns:

1. **Tools** (`src/tools/`) - Executable functions
2. **Resources** (`src/resources/`) - Static data endpoints
3. **Resource Templates** (`src/resources/`) - Dynamic data endpoints with parameters
4. **Prompts** (`src/prompts/`) - Message templates

**Important:** When making changes that affect one type (e.g., adding tags, importing, etc.), consider whether it should be applied to all four types. Each has:
- An object definition (e.g., `Tool`, `Resource`, `Prompt`)
- A manager class (e.g., `ToolManager`, `ResourceManager`, `PromptManager`)
- Tests in `tests/<type>/`

### Key Design Patterns

1. **Decorator Pattern** - Recently improved to return objects for better flexibility
   ```python
   # Old style (still works)
   @mcp.tool()
   def foo(): pass

   # New style (preferred - no empty parens)
   @mcp.tool
   def foo(): pass
   ```

2. **Dependency Injection** - Context is injected automatically when functions have `ctx: Context` parameter

3. **Manager Pattern** - Separate manager classes handle registration and lifecycle

4. **Transport Abstraction** - Clean separation between protocol and transport layers

## Recent Improvements (Nov 2024)

- ✅ Decorators return objects for better composability
- ✅ Removed requirement for empty parentheses on decorators
- ✅ Made websockets an optional dependency
- ✅ Fixed type inference issues with decorated functions
- ✅ Resolved concurrent proxy task issues
- ✅ Fixed unreachable mounted servers
- ✅ Improved error handling and flow completion
- ✅ Better validation for tools without descriptions

## Known Issues & Limitations

1. **Type Inference** - Some edge cases with decorator type hints (actively being addressed)
2. **Windows Support** - Requires special setup (see Windows_Notes.md)
3. **Concurrent Proxying** - Some edge cases with concurrent proxy operations
4. **Legacy JSON Parsing** - `tool_attempt_parse_json_args` can cause type coercion issues (disabled by default)
5. **Error Detail Masking** - `mask_error_details` setting doesn't cover all scenarios yet

## Future Directions

Based on recent development patterns:

1. **Enhanced Type Safety** - Continuing to improve Pyright coverage and inference
2. **Decorator Ergonomics** - Further refinements to the decorator API
3. **Performance** - Optimizing concurrent operations and caching
4. **Auth Expansion** - More authentication providers and patterns
5. **Contrib Growth** - Expanding community-contributed modules
6. **Stateless HTTP** - Production-grade stateless mode
7. **Integration Expansion** - More LLM platform integrations
8. **Error Handling** - Better error masking and production-friendly defaults

## Contributing

### Before You Start

1. Read `AGENTS.md` for repository structure and conventions
2. Check existing issues and PRs to avoid duplication
3. For significant changes, open an issue first to discuss

### Contribution Checklist

- [ ] Code follows existing patterns and conventions
- [ ] Tests added/updated for new functionality
- [ ] Type hints added for all new code
- [ ] Docstrings added for public APIs
- [ ] Pre-commit hooks pass (`uv run pre-commit run --all-files`)
- [ ] All tests pass (`uv run pytest`)
- [ ] Documentation updated if needed
- [ ] Changes applied to all four MCP object types if applicable

### Pull Request Process

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes with tests and documentation
4. Ensure all checks pass
5. Submit PR against `main` branch
6. Respond to review feedback

## Integrations

FastMCP integrates with major LLM platforms:

- **Claude Desktop** - Native integration via MCP config
- **Anthropic API** - Direct integration with Claude models
- **OpenAI** - Function calling compatibility
- **Google Gemini** - Tool use support
- **Custom integrations** - Via the Client SDK

See `docs/integrations/` for platform-specific guides.

## Resources

- **Documentation:** https://gofastmcp.com
- **LLM-friendly docs:** https://gofastmcp.com/llms.txt (sitemap) or https://gofastmcp.com/llms-full.txt (full content)
- **Repository:** https://github.com/jlowin/fastmcp
- **Issues:** https://github.com/jlowin/fastmcp/issues
- **PyPI:** https://pypi.org/project/fastmcp
- **MCP Specification:** https://modelcontextprotocol.io

## License

Apache License 2.0 - See LICENSE file for details.

---

**For LLM Agents:** This project has high code quality standards. Always run tests and pre-commit hooks before committing. When modifying one of the four core MCP object types (Tools, Resources, Resource Templates, Prompts), consider whether changes should be applied across all types. The decorator pattern was recently improved - prefer the no-parens style (`@mcp.tool` over `@mcp.tool()`).
