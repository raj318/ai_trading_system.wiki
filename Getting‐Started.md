# Getting Started

## Important setup limitation

There is currently **no verified, clean-clone installation procedure** for the full project. The root `requirements.txt` is empty, and some code uses machine-specific paths. Do not assume that installing from that file is enough to run the system.

Start by exploring the code without connecting broker credentials or using live trading.

## Safe first steps

1. Clone the repository and read `README.md`.
2. Inspect the component you want to understand, such as `fundamentals/` or `backtesting/`.
3. Review its configuration and identify required data files, models, databases, and Python packages.
4. Replace any developer-specific paths with paths appropriate for your own test environment.
5. Use non-sensitive sample data and record what you changed.

Example commands for inspection:

```bash
git clone https://github.com/raj318/ai_trading_system.git
cd ai_trading_system
python --version
```

These commands help you inspect the project; they are **not** a complete installation or run guide.

## Before trying the retrieval API

The code in `fundamentals/src/retreival/main.py` defines a FastAPI app with a health route and a query route. It also names `uvicorn` as its direct-run server. However, dependencies and data paths must be configured first.

The API's query route is spelled `/quary` in the current code. The finance-agent tool calls the local service at `http://127.0.0.1:8005`. Do not assume that endpoint will return useful results until the document ingestion and retrieval setup have been configured and tested.

## Before trying backtesting

Inspect the expected market-data files and strategy schemas first. The data-access code expects Parquet files in a configured directory. Verify the data, date range, time zone, and interval before interpreting any output.

## Record your experiment

For each attempt, write down:

- What you were trying to run.
- Your operating system and Python version.
- What configuration or paths you changed.
- What input data you used (without including private data).
- The exact error or output.
- What you learned and what is still unknown.

Do not put secrets, account details, or private financial data in the wiki or in an issue.