# Agent Trader Floor

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-MCP-purple)

> **Four autonomous AI traders, each with a distinct investment persona, independently research and trade equities on a live schedule — powered by Claude, MCP, and the OpenAI Agents SDK.**

---

## Overview

Agent Trader Floor is a multi-agent simulation where four AI traders (each modelled after a legendary investor — autonomously manage their own $10,000 portfolio. Every hour, each trader spins up an agent that browses the web for market opportunities, looks up real stock prices, executes buy/sell trades, and sends push notifications summarising its decisions.

All activity is streamed to a live Gradio dashboard showing portfolio value charts, holdings, transaction history, and a colour-coded activity log.

---

## Features

- **4 autonomous AI traders** running concurrently on a configurable schedule
- **Distinct investment personas** — value, macro, systematic, and innovation strategies
- **MCP-powered tooling** — modular servers for accounts, market data, web research, memory, and notifications
- **Multi-model support** — plug in OpenAI, DeepSeek, Gemini, or Grok
- **Persistent memory** — shared knowledge graph lets traders accumulate research across runs
- **Real stock prices** via Polygon.io (free tier included; falls back to mock data)
- **Push notifications** via Pushover after every trading session
- **Live Gradio dashboard** with portfolio charts, holdings, and agent trace logs
- **Full SQLite persistence** — accounts, transactions, and logs survive restarts

---

## Architecture

```
┌────────────────────────────────────────────────────┐
│                   Trading Floor                    │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │ Warren  │ │ George  │ │   Ray   │ │  Cathie │  │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘  │
└───────┼────────────┼───────────┼────────────┼──────┘
        │            │           │            │
        └────────────┴─────┬─────┴────────────┘
                           │
               ┌───────────▼───────────┐
               │       MCP Servers      │
               │  · accounts_server     │  buy / sell / balance
               │  · market_server       │  stock prices
               │  · push_server         │  notifications
               │  · brave-search        │  web search
               │  · mcp-server-fetch    │  page fetching
               │  · mcp-memory-libsql   │  knowledge graph
               └───────────┬───────────┘
                           │
               ┌───────────▼───────────┐
               │   LLM (Claude / GPT)   │
               │  + OpenAI Agents SDK   │
               └───────────────────────┘
```

Each trader is an independent agent that alternates between **trading** (find & open new positions) and **rebalancing** (review & trim existing positions). Agents have access to researcher sub-agents for deeper web investigation.

---

## Trader Personas

| Trader | Inspired By    | Investment Style                                      |
| ------ | -------------- | ----------------------------------------------------- |
| Warren | Warren Buffett | Value investing: long-term, high-quality fundamentals |
| George | George Soros   | Macro: aggressive, contrarian, exploits mispricings   |
| Ray    | Ray Dalio      | Systematic: risk parity, diversified, macro-economic  |
| Cathie | Cathie Wood    | Innovation: disruptive technology & growth            |

---

## Tech Stack

| Category        | Technology                                                           |
| --------------- | -------------------------------------------------------------------- |
| Agent Framework | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)  |
| LLM             | Claude API, OpenAI, DeepSeek, Gemini, Grok (configurable)            |
| Tool Protocol   | [Model Context Protocol (MCP)](https://modelcontextprotocol.io)      |
| UI              | [Gradio](https://gradio.app) + [Plotly](https://plotly.com)          |
| Market Data     | [Polygon.io](https://polygon.io)                                     |
| Web Search      | [Brave Search API](https://brave.com/search/api/)                    |
| Notifications   | [Pushover](https://pushover.net)                                     |
| Memory          | [mcp-memory-libsql](https://github.com/modelcontextprotocol/servers) |
| Database        | SQLite (via standard library)                                        |
| Package Manager | [uv](https://github.com/astral-sh/uv)                                |

---

## Project Structure

```
agent-trader-floor/
├── trading_floor.py      # Entry point: schedules and runs all traders
├── traders.py            # Agent definition, prompts, and run logic per trader
├── app.py                # Gradio dashboard
├── accounts.py           # Account logic (buy, sell, balance, P&L)
├── accounts_server.py    # MCP server: account tools & resources
├── accounts_client.py    # HTTP client for account server
├── market.py             # Stock price fetching (Polygon.io / mock)
├── market_server.py      # MCP server: market price tool
├── push_server.py        # MCP server: Pushover notification tool
├── database.py           # SQLite schema and helpers
├── tracers.py            # OpenAI Agents SDK tracer → SQLite logging
├── templates.py          # System prompt templates per trader persona
├── mcp_params.py         # MCP server config helpers
├── util.py               # Shared utilities
└── reset.py              # Reset database and re-initialise traders
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- [uv](https://github.com/astral-sh/uv) (`pip install uv`)
- Node.js (required by some MCP servers — `npx` must be on your PATH)

### Installation

```bash
git clone https://github.com/<your-username>/agent-trader-floor.git
cd agent-trader-floor
uv sync
```

### Configuration

Copy the example env file and fill in your keys:

```bash
cp .env.example .env
```

| Variable                         | Required | Description                                    |
| -------------------------------- | -------- | ---------------------------------------------- |
| `OPENAI_API_KEY`                 | Yes      | Primary LLM provider                           |
| `POLYGON_API_KEY`                | Optional | Real-time stock prices (free tier works)       |
| `POLYGON_PLAN`                   | Optional | `free` / `paid` / `realtime` (default: `free`) |
| `BRAVE_API_KEY`                  | Optional | Web search for market research                 |
| `PUSHOVER_USER`                  | Optional | Pushover user key for notifications            |
| `PUSHOVER_TOKEN`                 | Optional | Pushover app token                             |
| `DEEPSEEK_API_KEY`               | Optional | Alternative LLM                                |
| `GOOGLE_API_KEY`                 | Optional | Alternative LLM (Gemini)                       |
| `OPENROUTER_API_KEY`             | Optional | Alternative LLM (Grok via OpenRouter)          |
| `RUN_EVERY_N_MINUTES`            | Optional | Trading loop interval (default:`60`)           |
| `RUN_EVEN_WHEN_MARKET_IS_CLOSED` | Optional | `true` to run outside market hours             |
| `USE_MANY_MODELS`                | Optional | `true` to assign different LLMs to each trader |

### Running

**Terminal 1 — start the trading engine:**

```bash
uv run reset.py          # initialise traders with $10,000 each
uv run trading_floor.py  # start the autonomous trading loop
```

**Terminal 2 — launch the dashboard:**

```bash
uv run app.py
```

Open `http://localhost:7860` in your browser to watch the traders work in real time.

---

## How It Works

1. **Initialise** — `reset.py` creates 4 trader accounts, each with $10,000 cash and a seed strategy.
2. **Schedule** — `trading_floor.py` runs all four traders concurrently every N minutes.
3. **Research** — Each trader spins up a researcher sub-agent that searches the web and fetches pages to build investment theses.
4. **Decide** — The trader agent analyses findings, checks current portfolio and cash balance, and decides what to buy or sell.
5. **Trade** — Buy/sell orders are routed through the MCP accounts server, which applies a 0.2% spread and persists the transaction.
6. **Notify** — A push notification summarises the session's activity.
7. **Visualise** — The Gradio dashboard polls SQLite every 30 seconds and updates portfolio charts, holdings, and the agent trace log in real time.
