# Project Overview

## Purpose

AI Trading System is an early-stage Python project exploring tools for algorithmic trading research. Its intended users include developers, researchers, and traders who want to study data processing, document retrieval, technical indicators, strategy logic, and backtesting.

The goal is to provide modular research tools—not to recommend strategies or make trading decisions for users.

## Intended workflow

The long-term direction is:

1. Prepare data for the markets and instruments being studied.
2. Develop a strategy and document its assumptions.
3. Test it on historical data and inspect the results.
4. Try it in a paper or simulated workflow.
5. Consider broker connectivity only when integrations and safety controls are ready.
6. Monitor and manage any trading activity independently.

The later steps describe the project's direction; they should **not** be read as claims that paper trading or live trading is ready.

## Main areas of the repository

- `fundamentals/` — document ingestion and retrieval experiments.
- `technical/` — market-data handling, indicators, and signal-related code.
- `backtesting/` — strategy validation and experimental performance calculations.
- `finance_agent/` — an agent workflow and tools that connect research and backtesting code.
- `global_lib/` — shared model-related helpers and schemas.
- `config.py` — project configuration, including data paths and model settings.

## Current state

The README describes the project as early-stage. The root `requirements.txt` is empty, and a reliable end-to-end setup guide is not available. Some settings use developer-specific file paths, and some model code is configured for Apple’s `mps` device. As a result, a fresh clone may require setup and code changes before individual components can run.

The code contains research and infrastructure pieces, including a FastAPI retrieval service and a backtesting class. Their presence does not mean that the whole system has been validated as one complete workflow.

## Project principles

- Keep the user responsible for strategy choices and decisions.
- Make assumptions and limitations visible.
- Prefer reproducible experiments and safe sample data.
- Never treat historical results as a guarantee of future performance.
- Keep secrets and private financial data out of the repository and wiki.