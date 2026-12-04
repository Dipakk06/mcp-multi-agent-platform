# MCP-Powered Multi-Agent AI Automation Platform

A multi-agent AI automation platform built with FastAPI, LangChain, LangGraph, Model Context Protocol (MCP), Gemini, PostgreSQL, and Redis.

## Technology Stack

- Python 3.12 (`uv`)
- FastAPI & Uvicorn
- LangChain, LangGraph & `langchain-mcp-adapters`
- Google Gemini (`langchain-google-genai`)
- MCP Servers (Tavily, Firecrawl, Playwright) & FastMCP
- PostgreSQL (SQLAlchemy Async + Alembic) & Redis
- Docker & Docker Compose

## Implemented Features

- FastAPI service with `/` and `/health` endpoints plus `/health/database` connectivity check
- Async SQLAlchemy models and initial Alembic migration (`conversations`, `messages`, `agent_executions`, `tool_executions`)
- Conversation CRUD & message history API (`/conversations/`, `/conversations/{id}/messages`)
- Research Agent API (`POST /research/`, `GET /research/executions`, `GET /research/executions/{id}`) wired to Tavily + filtered Firecrawl MCP tools with `AgentExecution`, `ToolExecution`, and `Message` persistence

## Planned Features

- Supervisor-based multi-agent orchestration (`app/graph/`)
- Custom MCP servers (`app/mcp/servers/`)
- Conversational memory and Redis integration (`app/memory/`)

## Local Development

```bash
uv sync
cp .env.example .env
uv run alembic upgrade head
uv run mcp-multi-agent-platform
```

## Lint & Tests

```bash
uv run ruff check .
uv run pytest
```
