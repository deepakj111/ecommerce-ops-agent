# ecommerce-ops-agent

A support agent for an e-commerce store that reads tickets and can issue refunds. The
model extracts what the customer is asking for and writes one sentence of the reply;
plain Python decides the action and amount, and Postgres enforces the limits again. The
goal is that a wrong or manipulated model cannot refund someone else's order, refund
more than was paid, or refund the same item twice.

It runs on the [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
dataset (about 100k real Brazilian orders, 2016 to 2018) loaded into PostgreSQL 16.

Status: in development. The design, guardrails and milestones are in
[docs/design.md](docs/design.md).

## Running it

Needs Docker and [uv](https://docs.astral.sh/uv/). The scripts below arrive with
milestone 1; until then this is the planned sequence.

```bash
docker compose up -d db
uv sync
cp .env.example .env
uv run --env-file .env python scripts/migrate.py
uv run --env-file .env python scripts/load_olist.py data/raw
uv run --env-file .env pytest
```

## Data license

The Olist dataset is CC BY-NC-SA 4.0 and is not included in this repo. Download it from
Kaggle into `data/raw/`.
