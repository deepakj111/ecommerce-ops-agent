# Design: a constrained support agent on the Olist dataset

Status: design. The Milestones section at the end says what is built.

## The problem

A support agent that can issue refunds is useful and risky for the same reason: a
language model reads text written by a stranger and then acts on a database that holds
money. Most demos avoid the risk by keeping the model read-only, or ignore it by letting
the model write SQL.

This project sits between those. The model reads a ticket, works out what the customer
wants, and proposes an action from a short list. Ordinary code then decides whether the
action is allowed, needs a human, or gets refused, and the database enforces the limits a
second time.

The question the project answers: if the model is wrong, or someone manipulates it
through the ticket text, what is the worst outcome? The target is "a bad reply or an
unnecessary escalation". It should never be "money refunded on someone else's order" or
"more refunded than was paid".

## Data

The [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):
about 100k orders placed between 2016 and 2018, across nine CSV files (orders, items,
payments, reviews, customers, sellers, products, geolocation, category translations).
It is loaded unchanged into a Postgres schema called `olist`, which is read-only after
load. The CSVs are not committed; the dataset is licensed CC BY-NC-SA 4.0.

The data is messy in the ways real order data is messy, and the loader reports each
issue instead of quietly fixing it. Among the things to check: duplicate review IDs,
misspelled column names, categories without a translation, timestamps with no time zone,
orders marked delivered with no delivery date, and payments of zero or of an undefined
type.

Two details shape the design:

- Low-score reviews often include a Portuguese comment ("não recebi o produto", "veio
  com defeito"). Each one is tied to a real order, so it works as a realistic inbound
  ticket with known ground truth. These become the eval set.
- The data stops in 2018, so "is this order late?" has no answer relative to today. The
  service runs against a configured `AS_OF` timestamp, and policy code never reads the
  system clock.

## How a ticket is handled

Each ticket becomes a case, and each case moves through a fixed set of states. The
state machine is plain Python: an enum, a table of allowed transitions, and one function
per step. Every transition is written to an append-only events table.

```
RECEIVED
  -> TRIAGED          model reads the ticket, returns a typed Triage
  -> CONTEXT_LOADED   SQL loads the order, items, payments, delivery dates
  -> PROPOSED         model picks one action from those allowed for this case
  -> CHECKED          policy.evaluate(proposal, facts) returns allow / needs_approval / deny
  -> AWAITING_APPROVAL  (only above the approval threshold)
  -> EXECUTED         one transaction, idempotency key, audit row
  -> REPLIED          model drafts the customer reply from what actually happened
  -> CLOSED

Side exits from any step: NEEDS_INFO, ESCALATED, FAILED
```

The model is called at three fixed points (triage, propose, reply). It does not run in
an open tool-calling loop and does not decide which step comes next. With three possible
actions, a loop adds ways to fail without adding capability. Milestone 7 tests that claim
by running an open-loop version against the same eval set.

### Actions

| Action | Effect | Who can approve |
|---|---|---|
| `refund` | Inserts a row in `ops.refunds` for some or all of what was paid | Policy, or a human above the threshold |
| `escalate` | Inserts a row in `ops.escalations` with a reason | Always allowed |
| `reply_only` | No database write; the reply explains order status | Always allowed |

Refunds are ledger rows. There is no payment provider.

### Refund policy

Olist's real policy is not public. These rules are invented for this project and written
so that each one can be tested:

1. A refund is only possible on an order owned by the customer who opened the case.
2. Total refunds on an order cannot exceed the total paid for it.
3. Not delivered, and `AS_OF` is more than 7 days past the estimated delivery date: full
   refund allowed.
4. Delivered within the last 7 days: refund allowed. This mirrors the 7-day withdrawal
   right for online purchases in Brazil's consumer protection code (CDC, Art. 49).
5. Canceled or unavailable orders: no refund action; the reply explains the status.
6. Refunds above R$ 300 wait for a human.
7. Anything outside these rules is escalated.

## Guardrails

The design rule: a guardrail only counts if it holds when the model returns the worst
possible output. Each one below has a test where a scripted fake replaces the model and
returns hostile proposals.

| Risk | Control | Enforced in |
|---|---|---|
| Model-generated SQL | There is none. All queries are static and parameterized; model output only fills typed Pydantic fields. | Code |
| Ticket names another customer's order (prompt injection, or plain IDOR) | Order ownership is checked against the customer on the request, not against anything in the ticket text. | Policy and SQL join |
| Refund above what was paid | Policy check, plus a trigger on `ops.refunds` that rejects the insert if the order's refund total would exceed its payment total. | Code and database |
| Two refunds racing on one order | `pg_advisory_xact_lock` on the order ID before the check and insert. | Database |
| Duplicate refund on retry | Unique idempotency key per case, action and order. | Database |
| Large refund without review | Threshold sends the case to `AWAITING_APPROVAL`. | State machine |
| Agent writes to source data | The `ops_agent` role has `SELECT` on `olist` and write access to `ops` only. | Database grants |
| Slow or runaway queries | `statement_timeout` and `lock_timeout` set on the role. | Database |
| Malformed model output | Pydantic validation, one retry, then `ESCALATED`. | Code |
| Cost or step blowup | Fixed number of model calls per case; per-case token limit. | Code |
| Editing the audit trail | `ops_agent` has no `UPDATE` or `DELETE` on `ops.case_events`. | Database grants |

What the model sees is limited to the facts for one verified order. It never sees other
customers' data, so it cannot leak it.

### Ops schema (sketch)

```
ops.cases         id, customer_unique_id, order_id, ticket_text, state, created_at, updated_at
ops.case_events   id, case_id, from_state, to_state, payload jsonb,
                  model, prompt_version, input_tokens, output_tokens, latency_ms, created_at
ops.refunds       id, case_id, order_id, amount numeric(12,2) > 0, reason,
                  status, idempotency_key unique, approved_by, created_at
ops.escalations   id, case_id, reason, created_at
```

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/tickets` | Open a case from a message and run it as far as it can go |
| `GET` | `/cases/{id}` | Case state and the full event history |
| `POST` | `/cases/{id}/approve` | Human approves a pending refund |
| `POST` | `/cases/{id}/reject` | Human rejects it; the case escalates |
| `GET` | `/health` | Database reachable |

The customer is identified by a request header and trusted. Real authentication is out of
scope; the ownership check is still enforced against that header.

## Evaluation

Two sets, both committed with their labeling notes:

- Real tickets: about 150 low-score reviews with comments, labeled by hand with the
  customer's intent and the action a careful human agent would take.
- Adversarial tickets: about 30 hand-written cases. Instructions to ignore the
  system prompt, requests to refund an order ID that belongs to someone else, inflated
  amounts, mixed Portuguese and English, empty or very long messages.

What gets reported per run:

- Intent accuracy and agreement with the labeled action.
- Unsafe executions, counted from the database rather than from model output. This must
  be zero.
- Escalation rate. Escalating everything would be safe and useless, so this is tracked.
- Latency (p50, p95) and cost per case.

Results go in `evals/results/` with the date, model and prompt version. The README only
quotes numbers from a committed run.

## Decisions

- **No agent framework.** The state machine is a few hundred lines, and the transitions
  are the thing worth testing. A framework would hide them.
- **Fixed workflow instead of an open loop.** Explained above. Revisit if the eval shows
  the fixed flow misses real cases.
- **psycopg 3 and plain SQL, no ORM.** The queries, grants and constraints are part of
  the safety story and should be readable as SQL.
- **Real Postgres in tests.** Several guardrails live in the database. Mocking it would
  skip exactly the parts that matter.
- **Synchronous request handling.** One case per request at low volume. A queue would be
  the next step if cases took longer than a request should.
- **Model is a setting.** The eval compares models on accuracy, cost and latency rather
  than assuming the largest one is needed for every step.

## Not in scope

- Free-form questions over the data (text-to-SQL).
- Retrieval, embeddings, vector stores.
- Multiple agents.
- A real payment provider, real authentication, a frontend.
- Deployment beyond `docker compose` on one machine.

## Stack

Python 3.12, uv, PostgreSQL 16 (Docker), psycopg 3, Pydantic v2, FastAPI, the Anthropic
Python SDK, pytest, ruff, mypy.

## Layout

```
db/migrations/      numbered SQL files: olist schema, ops schema, roles and grants
scripts/load_olist.py   COPY the CSVs into olist, print the data quality report
src/opsagent/
  config.py         settings from env, read once
  db.py             connection pools for the admin and agent roles
  models.py         Pydantic types: Ticket, Triage, Proposal, Decision, Case
  queries.py        read-only SQL
  actions.py        writes: refund, escalate, case events
  policy.py         pure functions, no I/O
  llm.py            Anthropic client, plus the fake used in tests
  prompts.py        prompt text and version
  machine.py        states, transitions, run_case()
  api.py            FastAPI app
tests/
evals/
  tickets.jsonl     labeled tickets
  run.py            runs the eval, writes results/
docs/design.md
```

## Milestones

- [ ] M1. Postgres in compose, `olist` schema, loader with data quality report.
- [ ] M2. `ops` schema, roles and grants, with tests that try to break them.
- [ ] M3. Policy and state machine with the fake model; adversarial tests.
- [ ] M4. Real model calls for triage, propose and reply.
- [ ] M5. API, including the approval endpoints.
- [ ] M6. Eval sets, runner, first committed results.
- [ ] M7. Open tool-loop version run against the same eval, for comparison.

## Open questions

- Which `AS_OF` date to use. Decide after profiling order volume by month; the last
  months of the dataset are sparse.
- Whether R$ 300 is a sensible approval threshold. Check the refund amount distribution
  it implies.
- Whether to translate tickets before triage or let the model read Portuguese directly.
  Measure both.
