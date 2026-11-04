# AI Trading System

An open-source toolkit in development for researching, building, and testing algorithmic trading ideas. It brings together experiments in financial-document research, market data, technical indicators, backtesting, and agent workflows.

> **Project status: early-stage and experimental.** This is not a production-ready trading platform. The repository does not yet provide a verified, end-to-end installation and trading workflow.

## Start here

- [Project Overview](Project-Overview) — goals, intended users, and current status
- [Architecture](Architecture) — how the main components fit together
- [Components](Components) — what each area of the code does
- [Getting Started](Getting-Started) — how to explore the project safely
- [Safety and Limitations](Safety-and-Limitations) — important risks and known gaps
- [Glossary](Glossary) — trading and software terms used in the project

## What the project explores

- **Fundamental research:** parsing financial documents and retrieving relevant passages.
- **Technical analysis:** storing historical market data and calculating indicators.
- **Backtesting:** testing strategy logic against historical data.
- **Agent workflows:** experimenting with an AI agent that can call research and backtesting tools.
- **Shared utilities:** configuration, model helpers, and data schemas.

These are areas of exploration, not a promise that every workflow is complete or ready to use.

## A good way to learn the project

Treat each feature like an experiment:

1. Ask a specific question.
2. Write down what you expect to happen.
3. Find the code and inputs involved.
4. Test with safe, non-live data.
5. Record what happened, what surprised you, and what remains uncertain.

For example: *“How does the backtester handle a sell signal when there was no earlier buy signal?”*

## Safety note

This repository is for research and development. Backtest results are not proof of future performance or investment advice. Do not commit API keys, tokens, account details, `.env` files, or private financial data. Do not use the project to place live trades.