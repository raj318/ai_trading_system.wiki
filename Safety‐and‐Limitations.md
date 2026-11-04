# Safety and Limitations

## This is not a live-trading guide

The project is early-stage and experimental. The README states that end-to-end workflows, broker connectivity, paper trading, and production safeguards are not yet complete.

Do not connect real brokerage credentials or use this repository to place live trades.

## Backtest results need independent checking

A backtest is only as meaningful as its data and assumptions. Before interpreting results, investigate:

- Whether data is complete, correctly timestamped, and adjusted appropriately.
- Whether signals use only information available at the time.
- How orders are assumed to execute.
- Whether transaction costs, taxes, and slippage are included.
- How the code handles repeated signals, open positions, and missing data.
- Whether results can be reproduced with the same inputs and settings.

A historical result is not a promise or prediction of future performance.

## AI output can be wrong

An AI agent or language model may produce incomplete or incorrect explanations, strategies, or tool inputs. Verify generated outputs against source data and code. Do not treat generated responses as investment, legal, or financial advice.

## Protect credentials and data

- Never commit API keys, tokens, passwords, account identifiers, or `.env` files.
- Use least-privilege credentials and broker sandboxes where available.
- Do not publish private financial data in the repository, wiki, issues, or test fixtures.
- Do not paste secrets into prompts or logs.

## Configuration and maturity

Some repository paths are specific to a developer’s machine. The root dependency file is empty, and a complete installation process has not been verified. Individual modules may require configuration or fixes before they can run.