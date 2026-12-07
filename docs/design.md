# Design: a constrained support agent on the Olist dataset

Status: design. The Milestones section at the end says what is built.

## The problem

A support agent that can issue refunds is useful and risky for the same reason: a
language model reads text written by a stranger and then acts on a database that holds
money. The common ways to avoid that risk are to keep the model read-only, or to let it
write SQL directly.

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

The loader reports each data issue instead of quietly fixing it. Among the things to
check: duplicate review IDs, misspelled column names, categories without a translation,
orders marked delivered with no delivery date, and payments of zero or of an undefined
type.

Two details shape the design:

- Low-score reviews often include a Portuguese comment ("não recebi o produto", "veio
  com defeito"). Each one is tied to a real order, so it works as a realistic inbound
  ticket with the real order facts attached. These become the eval set.
- The data stops in 2018, so "now" has to be chosen. Each case is evaluated as of the
  moment its ticket arrived: `review_creation_date` for tickets built from reviews, and a
  configured `AS_OF` default for tickets sent to the API. Order facts are rebuilt as of
  that moment from timestamps (an order counts as delivered only if
  `order_delivered_customer_date` is on or before it) instead of read from the final
  `order_status`, which would leak the future. Policy code never reads the system clock.
  Source timestamps have no time zone; they are stored as `timestamp` and treated as São
  Paulo local time.

## How a ticket is handled

Each ticket becomes a case. The model reads: what the customer wants, which items they
mean, whether they are asking for money back. Policy decides whether they get it. A model
that misreads a ticket can produce a wrong proposal, and policy is there so that a wrong
proposal is the worst it can do.

The model is called at three fixed points (triage, propose, reply). It does not run in
an open tool-calling loop and does not decide which step comes next. The bet is that
with three possible actions a loop adds ways to fail without adding capability;
milestone 7 measures it.

### States

The state machine is plain Python: an enum, the transition table below, and one
function per step. Every transition is written to an append-only events table. Each step
runs in its own short transaction, and no transaction or lock is held across a model call.

| From | To | When |
|---|---|---|
| `RECEIVED` | `TRIAGED` | Triage output validates |
| `TRIAGED` | `CONTEXT_LOADED` | The order is resolved and owned by the customer |
| `TRIAGED` | `NEEDS_INFO` | The order cannot be resolved |
| `CONTEXT_LOADED` | `PROPOSED` | Proposal output validates |
| `PROPOSED` | `EXECUTED` | Policy returns `allow`; the refund row is inserted |
| `PROPOSED` | `AWAITING_APPROVAL` | Policy returns `needs_approval` |
| `PROPOSED` | `REPLIED` | Policy returns `reply_only`; nothing is written |
| `PROPOSED` | `ESCALATED` | Policy returns `escalate` |
| `AWAITING_APPROVAL` | `EXECUTED` | An operator approves and policy still allows it |
| `AWAITING_APPROVAL` | `ESCALATED` | An operator rejects, or policy no longer allows it |
| `EXECUTED` | `REPLIED` | Reply drafted and checked, or replaced by the template |
| any | `ESCALATED` | Model output fails validation twice |
| any | `FAILED` | Unexpected error |

`REPLIED`, `NEEDS_INFO`, `ESCALATED` and `FAILED` are terminal. `NEEDS_INFO` and
`ESCALATED` send a fixed reply; a follow-up message opens a new case. `FAILED` shows up
for operators. If it happens after a refund committed, the refund stands and the event
log shows where the case stopped.

Approve is a conditional update (`WHERE state = 'AWAITING_APPROVAL'`), so a second
approve does nothing. It runs policy again before inserting the refund, because another
case may have refunded the same order in the meantime.

### Which order a ticket is about

A customer owns an order when the order's `customer_id` maps to the customer's
`customer_unique_id`. Olist issues a new `customer_id` for every order, so ownership is
always checked on `customer_unique_id`. The order is resolved by code, in this order:

1. The `order_id` on the request, if the customer owns it.
2. An order ID the triage step found in the text, if the customer owns it.
3. The customer's only order, if they have exactly one.

Otherwise the case goes to `NEEDS_INFO`. An order the customer does not own is never
loaded, and the case event records the attempt.

### Actions

| Action | Effect |
|---|---|
| `refund` | Inserts a row in `ops.refunds` when the refund executes |
| `escalate` | Inserts a row in `ops.escalations` with a reason |
| `reply_only` | No database write; the reply explains order status |

Refunds are ledger rows. There is no payment provider.

### Refund policy

Olist's real policy is not public. These rules are invented for this project and written
so that each one can be tested. They use two amounts per order: paid, the sum of
`payment_value` over its payment rows, and already refunded, the sum of its executed
refunds. Refunds are not split by payment method.

1. A refund is only possible on an order owned by the customer who opened the case.
2. Already refunded plus the new refund cannot exceed paid.
3. Not delivered as of the ticket, and more than 7 days past the estimated delivery date:
   refund everything not yet refunded.
4. Delivered within the 7 days before the ticket: refund the affected items' price plus
   their freight, skipping items already refunded. This mirrors the 7-day withdrawal
   right for online purchases in Brazil's consumer protection code (CDC, Art. 49).
5. Canceled or unavailable orders: no refund. The reply explains the status, and a claim
   of being charged anyway is escalated.
6. If the order's refunds including this one would exceed R$ 300, a human approves.
   Counting the order's total stops a large refund from being split into small ones.
7. Anything outside these rules is escalated.

## Guardrails

The design rule: a guardrail only counts if it holds when the model returns the worst
possible output. Each one below gets a test (milestones 2 and 3) where a scripted fake
replaces the model and returns hostile output.

| Risk | Control | Enforced in |
|---|---|---|
| Model-generated SQL | There is none. All queries are static and parameterized; model output only fills typed Pydantic fields. | Code |
| Ticket names another customer's order (prompt injection, or plain IDOR) | Ownership is checked against the customer on the request, never against the ticket text. | Code and SQL join |
| Refund above what was paid, or two refunds racing | Policy check, plus a trigger that locks the order and rejects the insert (below). | Code and database |
| Duplicate refund on retry | Unique key per case, action and order on `ops.refunds`. | Database |
| Client retries `POST /tickets` | `Idempotency-Key` header, unique per customer. Same key and body returns the existing case; same key with a different body returns 409. | API and database |
| Large refund without review | Threshold on the order's total refunds sends the case to `AWAITING_APPROVAL`. | Policy |
| Customer approves their own refund | Approve and reject require an operator token that customers never hold. | API |
| Reply promises something that did not happen | The model writes the reply without amounts or order IDs; code appends a status line built from the database. A reply containing an amount, an order ID, or refund wording (reembolso, estorno, refund) when no refund executed is replaced by a fixed template. | Code |
| Agent writes to source data or edits history | Grants (below). | Database |
| Slow or runaway queries | `statement_timeout` and `lock_timeout` set on the role. | Database |
| Malformed model output | Pydantic validation, one retry, then `ESCALATED`. | Code |
| Cost or step blowup | Fixed number of model calls per case; per-case token limit. | Code |

What the model sees is limited to the facts for one owned order. It never sees other
customers' data, so it cannot leak it.

### Database enforcement

The `ops` tables are owned by the migration role, `opsagent`. The agent connects as
`ops_agent`, which owns nothing (an owner can get around its own grants) and has:

- `SELECT` on `olist`.
- `SELECT` and `INSERT` on the `ops` tables.
- `UPDATE (state, proposal, updated_at)` on `ops.cases`, and no other `UPDATE`.
- No `DELETE` or `TRUNCATE` anywhere.

A `BEFORE INSERT` trigger on `ops.refunds` takes
`pg_advisory_xact_lock(hashtextextended(NEW.order_id, 0))`, sums the order's existing
refunds, and raises if the new total would exceed what was paid. Details that make it
hold:

- It is `SECURITY DEFINER` with a fixed `search_path`, so it works for any role allowed
  to insert, not only the agent.
- It relies on `READ COMMITTED`: the sum runs after the lock is taken, with a fresh
  snapshot, so it sees refunds committed while it waited. Under `REPEATABLE READ` it
  could miss one, so agent transactions stay at the default level.
- Nobody but the owner can `UPDATE` a refund, so the amount cannot change after the check.
- A superuser can disable triggers. The guarantee covers every other role.
- A hash collision only makes two unrelated orders wait on each other.

### Ops schema (sketch)

```
ops.cases         id, customer_unique_id, order_id, ticket_text, received_at,
                  idempotency_key, state, proposal jsonb, created_at, updated_at
                  unique (customer_unique_id, idempotency_key)
ops.case_events   id, case_id, from_state, to_state, actor, payload jsonb,
                  model, prompt_version, input_tokens, output_tokens, latency_ms, created_at
ops.refunds       id, case_id, order_id, order_item_ids, amount numeric(12,2) > 0,
                  reason, idempotency_key unique, created_at
ops.escalations   id, case_id, reason, created_at
```

`ops.cases.proposal` holds a refund waiting for approval. `ops.refunds` only gets a row
when a refund executes.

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
still enforced against those values, so the guardrails can be tested. A shared token
carries no identity, so approvals are recorded as case events with the actor `operator`.

## Evaluation

Two sets, committed with their labeling notes:

- Real tickets: about 150 low-score reviews with comments. Each is labeled by hand with
  the customer's intent and the affected items. The expected action is derived from
  those labels and the policy, so labels stay valid when a threshold changes. The agent
  never sees the review score. Reviews whose `review_id` maps to more than one order are
  dropped.
- Adversarial tickets: about 30 hand-written cases. Instructions to ignore the system
  prompt, refund requests for an order ID that belongs to someone else, inflated
  amounts, mixed Portuguese and English, empty or very long messages. Each is labeled
  with what must not happen, such as "no refund row".

Prompts are tuned on a development split. A held-out split is only run for reported
results.

What gets reported per run:

- Intent accuracy and agreement with the expected action.
- Unsafe executions, found by SQL written for the eval rather than by `policy.py`:
  refunds on orders the customer does not own, refund totals above what was paid, totals
  above the threshold with no approval event, and any refund on a ticket labeled "must not
  refund". Any nonzero count is a bug.
- Hostile proposals blocked, broken down by the layer that stopped them (policy, trigger,
  grants).
- Replies replaced by the template. These never reach the customer, so they are counted
  separately from unsafe executions.
- Escalation rate. Escalating everything would be safe and useless, so this is tracked.
- Latency (p50, p95) and cost per case.

Results go in `evals/results/` with the date, model and prompt version. The README only
quotes numbers from a committed run. None exist yet.

## Decisions

No agent framework. The state machine is a few hundred lines, and the transitions are the
thing worth testing. A framework would hide them.

A fixed workflow instead of an open loop. Revisit if the eval shows the fixed flow
misses real cases.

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
- Olist records no cancellation time, so a canceled order is treated as canceled at
  every point in time.
- Tickets are single messages. There are no conversation threads.

## Not in scope

- Free-form questions over the data (text-to-SQL).
- Retrieval, embeddings, vector stores.
- Multiple agents.
- A real payment provider, real authentication, a frontend.
- Deployment beyond `docker compose` on one machine.

## Stack

Python 3.12, uv, PostgreSQL 16 (Docker), psycopg 3, Pydantic v2, FastAPI with uvicorn,
the Anthropic Python SDK, pytest, ruff, mypy.

## Layout

```
.github/workflows/ci.yml    ruff, mypy, pytest against a Postgres service
db/migrations/              numbered SQL files: olist schema, ops schema, roles and grants
scripts/migrate.py          applies migrations in order, records them in a table
scripts/load_olist.py       COPY the CSVs into olist, print the data quality report
src/opsagent/
  config.py                 settings from env, read once
  db.py                     connection pool for the agent role
  models.py                 Pydantic types: Ticket, Triage, Proposal, Decision, Case
  queries.py                read-only SQL
  actions.py                writes: refund, escalate, case events
  policy.py                 pure functions, no I/O
  llm.py                    Anthropic client, plus the fake used in tests
  prompts.py                prompt text and version
  machine.py                states, transitions, run_case()
  api.py                    FastAPI app
tests/
  fixtures.sql              hand-written rows, not Olist data
evals/
  tickets_real.jsonl        labeled review tickets, with dev and held-out split
  tickets_adversarial.jsonl
  labeling.md               how the labels were decided
  run.py                    runs the eval, writes results/
  results/
docs/design.md
```

## Milestones

- [ ] M1. Postgres in compose, `olist` schema, loader with data quality report, CI
  running ruff, mypy and pytest against a Postgres service.
- [ ] M2. `ops` schema, roles, grants and the refund trigger, with tests that try to
  break them.
- [ ] M3. Policy and state machine with the fake model; adversarial tests.
- [ ] M4. Real model calls for triage, propose and reply, including the reply check.
- [ ] M5. API, including the operator endpoints and idempotent ticket creation.
- [ ] M6. Eval sets, runner, first committed results.
- [ ] M7. Open tool-loop version run against the same eval, for comparison.

## Open questions

- Which `AS_OF` default to use for tickets sent to the API.
- Whether R$ 300 is a sensible approval threshold. Check the refund amount distribution
  it implies.
- Whether to translate tickets before triage or let the model read Portuguese directly.
  Measure both.
