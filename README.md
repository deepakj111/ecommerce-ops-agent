# ecommerce-ops-agent

A support agent for an e-commerce store that can read tickets and issue refunds, built
so that a wrong or manipulated model cannot refund the wrong order or more than was paid.
The model proposes; plain Python and Postgres decide what runs.

It runs on the [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
dataset (about 100k real Brazilian orders, 2016 to 2018) loaded into PostgreSQL 16.

**Status:** in development. The design, guardrails and milestones are in
[docs/design.md](docs/design.md).

## Running it

Setup instructions arrive with milestone 1. They will be roughly:

```bash
docker compose up -d db
uv sync
uv run python scripts/load_olist.py data/raw
uv run pytest
```

## Data license

The Olist dataset is CC BY-NC-SA 4.0 and is not included in this repo. Download it from
Kaggle into `data/raw/`.
