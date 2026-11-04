# Architecture

## At a glance

The repository is organized as several related experiments rather than one verified, end-to-end application.

```text
Financial documents
    → fundamentals ingestion
    → parsing and chunking
    → embeddings and metadata
    → local Qdrant retrieval
    → FastAPI retrieval endpoint
    → optional finance-agent tool

Historical market data
    → technical data utilities and storage
    → indicator and signal logic
    → backtesting engine
    → experimental performance summary

Finance agent
    → LangGraph conversation loop
    → local Ollama chat model
    → registered tools
    → fundamental search or backtesting
```

This diagram describes relationships visible in the code; it does not guarantee that all steps run successfully together.

## Fundamental-document path

`fundamentals/src/ingestion/ingestion_pipeline.py` reads document metadata from a configured CSV. For each document, it checks a status database, parses the document, creates chunks, generates vectors, and saves vector data and metadata through a database helper.

The Qdrant implementation in `fundamentals/src/storage/qdrant.py` supports dense and sparse search and combines results with reciprocal-rank fusion. Retrieval is exposed by `fundamentals/src/retreival/main.py` as a FastAPI application. The code defines a health route at `/` and a query route at `/quary`.

The retrieval API is configured to run locally on `127.0.0.1:8005` when its module is launched directly. Configuration paths and dependencies need to be checked before attempting to run it.

## Technical-data and backtesting path

`technical/src/lib/duck_db.py` reads Parquet data through DuckDB and aggregates it into time buckets with open, high, low, close, and volume values.

`technical/src/lib/indicators.py` includes implementations for EMA, SMA, RSI, MACD, and ATR. `backtesting/backtesting.py` connects market-data access, indicators, signal/execution utilities, and a strategy description. It checks references between declared indicators, conditions, and signals before attempting execution.

The performance calculation in the backtesting code is experimental. Do not assume it models all real-world costs, execution behavior, or trading constraints.

## Agent path

`finance_agent/src/agent.py` builds a LangGraph loop around a LangChain Ollama chat model. The registered tools in `finance_agent/src/lib/tool_functions.py` include fundamental search, date helpers, schema-building helpers, and a backtesting entry point.

The fundamental-search tool sends requests to the local retrieval service. This means the agent and retrieval API are separate pieces that need to be configured and run compatibly.