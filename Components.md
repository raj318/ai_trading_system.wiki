# Components

## `fundamentals/` — financial-document research

The fundamentals area explores retrieval-augmented generation (RAG): finding relevant passages in financial documents and using those passages as context for research.

The ingestion code uses a document CSV and tracks processing status. Its pipeline includes parsing, chunking, vector generation, and saving vectors and metadata. The retrieval code uses Qdrant and exposes a FastAPI interface.

Configuration in `fundamentals/src/config.py` includes document and database paths, a chunk size, embedding and reranking model names, vector dimensions, and a Qdrant collection name. Several paths are specific to one developer’s machine, so they need to be replaced for another environment.

**Questions to investigate:** What document formats does the parser support? How are citations or source passages returned? What happens when ingestion fails partway through?

## `technical/` — market data and indicators

The technical area includes code for loading and accessing market data, working with Parquet files, and calculating common indicators.

`technical/src/lib/indicators.py` maps indicator names to implementations for EMA, SMA, and RSI, and also defines MACD and ATR calculations. `technical/src/lib/duck_db.py` queries Parquet data with DuckDB and groups observations into requested time intervals.

The repository also includes Kite-related utilities. Their presence is not a guarantee that a complete or production-ready broker workflow is available.

**Questions to investigate:** What exact data format and columns do the technical modules expect? How are missing candles and market holidays handled?

## `backtesting/` — strategy experiments

`backtesting/backtesting.py` defines a `BackTesting` class. It inspects a strategy description for missing indicator, condition, and signal references, then attempts to calculate performance from generated signals.

Schemas under `backtesting/lib/` describe components such as conditions, indicators, execution nodes, and signals. For example, the condition schema lists crossover, greater-than, and less-than operations.

Treat these results as research output only. Before relying on any result, verify the input data, signal timing, trade pairing, transaction costs, slippage, and other assumptions.

**Questions to investigate:** Does the backtest avoid using future data? How are repeated buy or sell signals handled? Which costs are actually applied?

## `finance_agent/` — agent workflow experiments

The finance agent uses LangGraph and a local Ollama chat model. `finance_agent/src/lib/tool_functions.py` registers tools for fundamental search, date helpers, and backtesting-related work.

The agent’s fundamental search tool calls the local retrieval API. Therefore, the retrieval service must be reachable for that tool to work. Agent output should be treated as generated assistance—not as verified financial analysis.

## `global_lib/` and root configuration

`global_lib/` contains shared model and schema helpers. The root `config.py` contains settings and prompts, including local paths and model-related configuration. Review these settings before running code on another computer.