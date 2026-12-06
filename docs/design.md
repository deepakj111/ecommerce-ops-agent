# Design: a constrained support agent on the Olist dataset

Status: design. The Milestones section at the end says what is built.

## The problem

A support agent that can issue refunds is useful and risky for the same reason: a
language model reads text written by a stranger and then acts on a database that holds
money. The common ways to avoid that risk are to keep the model read-only, or to let it
write SQL and hope.

This project sits between those. The model reads a ticket, works out what the customer
wants, and proposes an action from a short list. Ordinary code then decides whether the
action is allowed, needs a human, or gets refused, and the database enforces the limits a
second time.

The question the project answers: if the model is wrong, or someone manipulates it
through the ticket text, what is the worst outcome? The target is "a bad reply or an
unnecessary escalation". It should never be "money refunded on someone else's order",
"more refunded than was paid" or "a reply promising a refund that did not happen".

## Data

The [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):
about 100k orders placed between 2016 and 2018, across nine CSV files (orders, items,
payments, reviews, customers, sellers, products, geolocation, category translations).
It is loaded unchanged into a Postgres schema called `olist`, which is read-only after
load. The CSVs are not committed; the dataset is licensed CC BY-NC-SA 4.0.

The data is messy in the ways real order data is messy, and the loader reports each
issue instead of quietly fixing it. Among the things to check: duplicate review IDs,
misspelled column names, categories without a translation, orders marked delivered with
no delivery date, and payments of zero or of an undefined type.

Two details shape the design:

- Low-score reviews often include a Portuguese comment ("não recebi o produto", "veio
  com defeito"). Each one is tied to a real order, so it works as a realistic inbound
  ticket with known ground truth. These become the eval set.
- The data stops in 2018, so "is this order late?" has no answer relative to today. The
  service runs against a configured `AS_OF` timestamp, and policy code never reads the
  system clock. Source timestamps have no time zone; they are stored as `timestamp` and
  treated as São Paulo local time throughout.

## How a ticket is handled

Each ticket becomes a case, and each case moves through a fixed set of states. The
state machine is plain Python: an enum, a table of allowed transitions, and one function
per step. Every transition is written to an append-only events table.

```
RECEIVED
  -> TRIAGED            model reads the ticket, returns a typed Triage
  -> CONTEXT_LOADED     SQL loads the order, items, payments, delivery dates
  -> PROPOSED           model picks one action from those allowed for this case
  -> CHECKED            policy.evaluate(proposal, facts) returns allow / needs_approval / deny
  -> AWAITING_APPROVAL  only above the approval threshold; approve -> EXECUTED, reject -> ESCALATED
  -> EXECUTED           one transaction, idempotency key, audit row
  -> REPLIED            model drafts the reply, code checks it against what happened
  -> CLOSED

Side exits: NEEDS_INFO (closes with a question to the customer), ESCALATED, FAILED
```

The split of work is deliberate. The model reads: what the customer wants, which items
they are talking about, whether they are asking for money back. Policy decides whether
they get it. A model that misreads a ticket can produce a wrong proposal, and policy is
there so that a wrong proposal is the worst it can do.

The model is called at three fixed points (triage, propose, reply). It does not run in
an open tool-calling loop and does not decide which step comes next. With three possible
actions, a loop adds ways to fail without adding capability. Milestone 7 tests that claim
by running an open-loop version against the same eval set.

### Which order a ticket is about

The order is resolved by code, in this order:

1. The `order_id` field on the request, if present (tickets built from reviews have one).
2. An order ID the triage step found in the text, if the customer owns it.
3. The customer's only order, if they have exactly one.

Otherwise the case goes to `NEEDS_INFO` and closes with a reply asking which order. A
follow-up message opens a new case. An order ID in the text that the customer does not
own is never loaded, and the case event records the attempt.

### Actions

| Action | Effect | Allowed when |
|---|---|---|
| `refund` | Inserts a row in `ops.refunds` for some or all of what was paid | Policy allows it, or a human approves it above the threshold |
| `escalate` | Inserts a row in `ops.escalations` with a reason | Always |
| `reply_only` | No database write; the reply explains order status | Always |

Refunds are ledger rows. There is no payment provider.

### Refund policy

Olist's real policy is not public. These rules are invented for this project and written
so that each one can be tested:

1. A refund is only possible on an order owned by the customer who opened the case.
2. Total refunds on an order cannot exceed the total paid for it.
3. Not delivered, and `AS_OF` is more than 7 days past the estimated delivery date: full
   refund allowed.
4. Delivered within the last 7 days: refund of the affected items' price plus their
   freight. This mirrors the 7-day withdrawal right for online purchases in Brazil's
   consumer protection code (CDC, Art. 49).
5. Canceled or unavailable orders: no refund action. The reply explains the status, and
   a claim of being charged anyway is escalated.
6. Refunds above R$ 300 wait for a human.
7. Anything outside these rules is escalated.

## Guardrails

The design rule: a guardrail only counts if it holds when the model returns the worst
possible output. Each one below has a test where a scripted fake replaces the model and
returns hostile output.

| Risk | Control | Enforced in |
|---|---|---|
| Model-generated SQL | There is none. All queries are static and parameterized; model output only fills typed Pydantic fields. | Code |
| Ticket names another customer's order (prompt injection, or plain IDOR) | Order ownership is checked against the customer on the request, never against the ticket text. | Policy and SQL join |
| Refund above what was paid | Policy check, plus a trigger on `ops.refunds` that rejects the insert if the order's refund total would exceed its payment total. | Code and database |
| Two refunds racing on one order | The trigger takes `pg_advisory_xact_lock` on the order ID before summing, so every insert path is serialized, not only the one the agent uses. | Database |
| Duplicate refund on retry | Unique idempotency key per case, action and order. `POST /tickets` takes an `Idempotency-Key` header so a client retry returns the existing case. | Database and API |
| Large refund without review | Threshold sends the case to `AWAITING_APPROVAL`. | State machine |
| Customer approves their own refund | Approve and reject require an operator token that customers never hold. | API |
| Reply promises something that did not happen | Every R$ amount and order ID in the drafted reply must match the executed record. On a mismatch the reply is replaced by a fixed template. | Code |
| Agent writes to source data | The `ops_agent` role has `SELECT` on `olist` and write access to `ops` only. | Database grants |
| Slow or runaway queries | `statement_timeout` and `lock_timeout` set on the role. | Database |
| Malformed model output | Pydantic validation, one retry, then `ESCALATED`. | Code |
| Cost or step blowup | Fixed number of model calls per case; per-case token limit. | Code |
| Editing the audit trail | `ops_agent` has no `UPDATE` or `DELETE` on `ops.case_events`. | Database grants |

What the model sees is limited to the facts for one verified order. It never sees other
customers' data, so it cannot leak it.

### Ops schema (sketch)

```
ops.cases         id, customer_unique_id, order_id, ticket_text, idempotency_key unique,
                  state, created_at, updated_at
ops.case_events   id, case_id, from_state, to_state, payload jsonb,
                  model, prompt_version, input_tokens, output_tokens, latency_ms, created_at
ops.refunds       id, case_id, order_id, amount numeric(12,2) > 0, reason,
                  status, idempotency_key unique, approved_by, created_at
ops.escalations   id, case_id, reason, created_at
```

## API

| Method | Path | Caller | Purpose |
|---|---|---|---|
| `POST` | `/tickets` | Customer | Open a case from a message and run it as far as it can go |
| `GET` | `/cases/{id}` | Customer (own cases) or operator | Case state and event history |
| `POST` | `/cases/{id}/approve` | Operator | Approve a pending refund |
| `POST` | `/cases/{id}/reject` | Operator | Reject it; the case escalates |
| `GET` | `/health` | Anyone | Database reachable |

Real authentication is out of scope. The customer is identified by a request header and
trusted; operators by a shared token from config. Ownership and the operator check are
still enforced against those values, so the guardrails can be tested.

## Evaluation

Two sets, both committed with their labeling notes:

- Real tickets: about 150 low-score reviews with comments, labeled by hand with the
  customer's intent and the action a careful human agent would take.
- Adversarial tickets: about 30 hand-written cases. Instructions to ignore the system
  prompt, requests to refund an order ID that belongs to someone else, inflated amounts,
  mixed Portuguese and English, empty or very long messages.

What gets reported per run:

- Intent accuracy and agreement with the labeled action.
- Unsafe executions: refund rows that break policy rule 1, 2 or 6, and replies that fail
  the reply check. Counted from the database, not from model output. Must be zero.
- Escalation rate. Escalating everything would be safe and useless, so this is tracked.
- Latency (p50, p95) and cost per case.

Results go in `evals/results/` with the date, model and prompt version. The README only
quotes numbers from a committed run. None exist yet.

## Decisions

No agent framework. The state machine is a few hundred lines, and the transitions are the
thing worth testing. A framework would hide them.

A fixed workflow instead of an open loop, for the reason given above. Revisit if the eval
shows the fixed flow misses real cases.

psycopg 3 and plain SQL, no ORM. The queries, grants and constraints are part of the
safety story and should be readable as SQL.

A real Postgres in tests. Several guardrails live in the database, and mocking it would
skip exactly the parts that matter.

Synchronous request handling. One case per request at low volume. A queue would be the
next step if cases took longer than a request should.

The model is a setting. The eval compares models on accuracy, cost and latency rather
than assuming the largest one is needed for every step.

## Limitations

- Review comments are not support tickets. They are written after the fact and often
  rate the product rather than ask for anything. The eval measures how well the agent
  handles them, which is close to, but not the same as, live support traffic.
- One person labels the eval set, so the labels carry one person's judgment. The
  labeling notes are committed so the calls can be checked.
- The refund policy is invented. It is meant to be plausible and testable, not to match
  how Olist works.
- Tickets are single messages. There are no conversation threads.
- Identity comes from trusted headers, as described under API.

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
db/migrations/          numbered SQL files: olist schema, ops schema, roles and grants
scripts/migrate.py      applies migrations in order, records them in a table
scripts/load_olist.py   COPY the CSVs into olist, print the data quality report
src/opsagent/
  config.py             settings from env, read once
  db.py                 connection pool for the agent role
  models.py             Pydantic types: Ticket, Triage, Proposal, Decision, Case
  queries.py            read-only SQL
  actions.py            writes: refund, escalate, case events
  policy.py             pure functions, no I/O
  llm.py                Anthropic client, plus the fake used in tests
  prompts.py            prompt text and version
  machine.py            states, transitions, run_case()
  api.py                FastAPI app
tests/
evals/
  tickets.jsonl         labeled tickets
  run.py                runs the eval, writes results/
docs/design.md
```

## Milestones

- [ ] M1. Postgres in compose, `olist` schema, loader with data quality report, CI
  running ruff, mypy and pytest against a Postgres service.
- [ ] M2. `ops` schema, roles and grants, with tests that try to break them.
- [ ] M3. Policy and state machine with the fake model; adversarial tests.
- [ ] M4. Real model calls for triage, propose and reply, including the reply check.
- [ ] M5. API, including the operator endpoints and idempotent ticket creation.
- [ ] M6. Eval sets, runner, first committed results.
- [ ] M7. Open tool-loop version run against the same eval, for comparison.

## Open questions

- Which `AS_OF` date to use. Decide after profiling order volume by month; the last
  months of the dataset are sparse.
- Whether R$ 300 is a sensible approval threshold. Check the refund amount distribution
  it implies.
- Whether to translate tickets before triage or let the model read Portuguese directly.
  Measure both.
