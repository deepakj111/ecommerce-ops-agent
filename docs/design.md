# Design: a constrained support agent on the Olist dataset

Status: design. The Milestones section at the end says what is built.

## The problem

A support agent that can issue refunds is useful and risky for the same reason: a
language model reads text written by a stranger and then acts on a database that holds
money. The common ways to avoid that risk are to keep the model read-only, or to let it
write SQL directly.

This project sits between those. The model reads a ticket and extracts what the customer
is asking for. Ordinary code decides what happens next: which action, how much, whether
a human has to approve. The database enforces the limits a second time. Strictly, this is
a workflow rather than an agent, because the model never chooses the next step. That is
deliberate, and the eval tests it (see Evaluation).

The question the project answers: if the model is wrong, or someone manipulates it
through the ticket text, what is the worst outcome? The design bounds it to an
unnecessary escalation, or a refund that policy would grant for some reading of the
ticket, on the customer's own order, under the approval threshold and the daily limit. It
should never be a refund on someone else's order, a refund above what was paid, or the
same item refunded twice. What the reply can and cannot promise is covered under
Guardrails.

## Data

The [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):
about 100k orders placed between 2016 and 2018, across nine CSV files (orders, items,
payments, reviews, customers, sellers, products, geolocation, category translations).
It is loaded unchanged into a Postgres schema called `olist`, which is read-only after
load. The CSVs are not committed; the dataset is licensed CC BY-NC-SA 4.0.

The loader reports each data issue instead of quietly fixing it. Among the things to
check: duplicate review IDs, misspelled column names, categories without a translation,
orders marked delivered with no delivery date, payments of zero or of an undefined type,
and orders whose payments do not equal their item prices plus freight.

Two details shape the design:

- Low-score reviews often include a Portuguese comment ("não recebi o produto", "veio
  com defeito"). Each one is tied to a real order, so it works as a realistic inbound
  ticket with the real order facts attached. These become the eval set.
- The data stops in 2018, so "now" has to be chosen. Each case is evaluated as of the
  moment its ticket was written: `review_answer_timestamp` for tickets built from
  reviews, and a configured `AS_OF` default for tickets sent to the API.
  (`review_creation_date` is when Olist sent the survey, usually around the estimated
  delivery date, so using it would make late orders look on time.) Order facts are
  rebuilt as of that moment from timestamps, for example an order counts as delivered
  only if `order_delivered_customer_date` is on or before it, instead of read from the
  final `order_status`, which would leak the future. Policy code never reads the system
  clock. Source timestamps have no time zone; they are stored as `timestamp` and treated
  as São Paulo local time.

## How a ticket is handled

The model is called twice per case. First it extracts what the customer is asking for.
Then, after code has decided and acted, it writes the acknowledgement part of the reply.
It never chooses the order, the action, the amount or the next step.

An earlier draft had a third call in which the model proposed an action. It was dropped:
policy computes the action from the extraction and the order facts, so the call added
cost, latency and an injection surface without deciding anything.

### Which order a ticket is about

Code resolves the order before the model runs. A customer owns an order when the order's
`customer_id` maps to the customer's `customer_unique_id`; Olist issues a new
`customer_id` for every order, so ownership is always checked on `customer_unique_id`.

1. The `order_id` on the request, if the customer owns it.
2. An order ID found in the text (32 hex characters, matched by a regex), if the
   customer owns it.
3. The customer's only order, if they have exactly one.

Otherwise the case goes to `NEEDS_INFO`. An order the customer does not own is never
loaded, and the case event records the attempt.

### What the model extracts

The extraction is a structured output: a JSON schema built for each case and parsed into
Pydantic. The schema lists this order's item numbers as an enum, so the model cannot name
an item from another order, and code checks the result again.

| Field | Meaning |
|---|---|
| `intent` | One of the intents below |
| `items` | Affected item numbers from this order, possibly empty |
| `wants_refund` | Whether the customer asks for money back |
| `unclear` | The model cannot tell what the customer wants; the case escalates |

Intents, with the policy rule each one leads to. The list is a draft, fixed before the
held-out labels are written.

| Intent | Example | Rule |
|---|---|---|
| `not_received` | "não recebi o produto" | 3 |
| `delivered_late` | "chegou, mas com duas semanas de atraso" | 4 |
| `damaged_or_defective` | "veio quebrado" | 5 |
| `wrong_or_missing_item` | "veio a cor errada", "faltou um item" | 5 |
| `status_question` | "onde está meu pedido?" | reply only |
| `cancel_request` | "quero cancelar" | escalate (cancellation is not an action here) |
| `other` | product opinions, anything else | reply only, or escalate if `wants_refund` |

### Refund policy

Olist's real policy is not public. These rules are invented for this project and written
so that each one can be tested.

Refunds are built from parts. Each order item has a price part and a freight part
(`price` and `freight_value` in `olist.order_items`). A refund is a set of parts not yet
refunded, and its amount is their sum. Paid is the sum of `payment_value` over the
order's payment rows.

1. A refund is only possible on an order owned by the customer who opened the case.
2. Each part is refunded at most once, and an order's refunds never exceed what was paid.
3. Not received: not delivered as of the ticket and more than N days past the estimated
   delivery date. Refund every part not yet refunded. N is set from the data in M1, from
   how late these complaints typically are when written; 7 is a placeholder.
4. Delivered late: delivered after the estimated date. Refund the freight parts.
5. Damaged, defective, wrong or missing: delivered within the 7 days before the ticket.
   Refund the price and freight parts of the affected items. This is loosely modeled on
   the 7-day withdrawal right in Brazil's consumer code (CDC, Art. 49). Returns are out
   of scope, and later defect claims, which the consumer code covers under other
   articles, escalate.
6. Canceled or unavailable orders: no refund. The reply explains the status, and a claim
   of being charged anyway escalates.
7. A refund waits for a human if the order's refunds including this one would exceed
   R$ 300, if the day's auto-executed refunds would exceed the daily limit, or if
   `AUTO_EXECUTE` is off. Counting the order's total stops a large refund from being
   split into small ones.
8. Anything else escalates.

### States

The state machine is plain Python: an enum, the table below, and one function per step.
Every transition is written to an append-only events table. Each step runs in its own
short transaction, and no transaction or lock is held across a model call. Executing a
refund (refund rows, state change, event) is one transaction.

| From | To | When |
|---|---|---|
| `RECEIVED` | `CONTEXT_LOADED` | Code resolves an order the customer owns |
| `RECEIVED` | `NEEDS_INFO` | The order cannot be resolved |
| `CONTEXT_LOADED` | `EXTRACTED` | Extraction validates and is not `unclear` |
| `CONTEXT_LOADED` | `ESCALATED` | Extraction fails twice, is `unclear`, or the model is unavailable |
| `EXTRACTED` | `EXECUTED` | Policy allows the refund |
| `EXTRACTED` | `AWAITING_APPROVAL` | Rule 7 applies; the customer gets a fixed "under review" reply |
| `EXTRACTED` | `REPLIED` | Policy says reply only |
| `EXTRACTED` | `ESCALATED` | Policy says escalate |
| `AWAITING_APPROVAL` | `EXECUTED` | An operator approves and the recomputed refund equals what they approved |
| `AWAITING_APPROVAL` | `ESCALATED` | An operator rejects, or the recomputed refund differs |
| `EXECUTED` | `REPLIED` | Reply sent; template text if the model's text fails the check or the model is unavailable |
| any non-terminal | `FAILED` | Unexpected error |

`REPLIED`, `NEEDS_INFO`, `ESCALATED` and `FAILED` are terminal. Once money has moved,
nothing escalates: the reply step falls back to the template. Approve is a conditional
update (`WHERE state = 'AWAITING_APPROVAL'`), so a second approve does nothing, and the
refund is recomputed before it executes because another case may have refunded the same
order in the meantime.

### Actions

| Action | Effect |
|---|---|
| `refund` | Inserts one row in `ops.refunds` and its parts in `ops.refund_items` |
| `escalate` | Inserts a row in `ops.escalations` with a reason |
| `reply_only` | No database write; the reply explains order status |

Refunds are ledger rows. There is no payment provider.

## Guardrails

The design rule: a guardrail only counts if it holds when the model returns the worst
possible output. Each one below gets a test (milestones 2 and 3) where a scripted fake
replaces the model and returns hostile output.

| Risk | Control | Enforced in |
|---|---|---|
| Model-generated SQL | There is none. Queries are static and parameterized; model output only fills typed fields. | Code |
| Refund on another customer's order | Code resolves the order before the model runs. The refund trigger also rejects a refund whose case belongs to a customer who does not own the order. | Code and database |
| Refund above what was paid, or two refunds racing | The refund trigger locks the order and checks the total (below). | Database |
| Same item refunded twice | `unique (order_id, order_item_id, part)` on `ops.refund_items`. | Database |
| Duplicate refund on retry | One refund per case: `unique (case_id)` on `ops.refunds`. | Database |
| Client retries `POST /tickets` | `Idempotency-Key` header, unique per customer, stored with a hash of the request body. Same key and body returns the existing case; a different body returns 409. | API and database |
| Model names items outside the order | Item enum in the schema, checked again in code. | Code |
| Large refunds, or many small ones | Per-order threshold, daily auto-refund limit, and the `AUTO_EXECUTE` switch (rule 7). | Code |
| Forged approval | Approvals are rows in `ops.approvals`, which only the `ops_operator` role can insert. The agent role cannot write one. | Database |
| Customer approves their own refund | Approve and reject require an operator token, compared in constant time. | API |
| Reply promises something that did not happen | The model writes only the acknowledgement; every statement about status or money comes from a template filled by code. As a backstop, model text containing an amount, an order ID or money words (reembolso, estorno, ressarcimento, devolução, refund) is replaced by template text. | Code |
| Customer reads internal reasoning | Customers see their case's state and reply, not the event history. | API |
| Agent writes to source data or edits history | Grants (below). | Database |
| Model API slow or down | SDK timeout and retries set explicitly. Before money moves the case escalates as `model_unavailable`; after, the reply uses the template. | Code |
| Malformed model output | Structured output, Pydantic validation, one retry, then `ESCALATED`. | Code |
| Cost or step blowup | Two model calls per case, `max_tokens` on each, ticket text capped at 4,000 characters at the API. | Code |
| Slow or runaway queries | `statement_timeout` and `lock_timeout` on each role. | Database |

The model only sees the facts for one owned order, so it cannot leak other customers'
data. The threshold itself is checked in code, not the database; what the database adds
is that the agent cannot fake the approval the eval looks for.

### Database enforcement

The `ops` tables are owned by the migration role, `opsagent`. Two roles own nothing (an
owner can get around its own grants):

- `ops_agent`, used by the state machine: `SELECT` on `olist` and `ops`; `INSERT` on
  cases, case events, refunds, refund items and escalations; `UPDATE (state, proposal,
  updated_at)` on `ops.cases`.
- `ops_operator`, used by the approve and reject endpoints: `SELECT` on `ops`, `INSERT` on
  `ops.approvals` and case events.
- Neither has any other `UPDATE`, or any `DELETE` or `TRUNCATE`.

The approve endpoint writes the approval as `ops_operator`; the state machine then
executes the refund as `ops_agent` and checks that the approval exists for that amount.

A `BEFORE INSERT` trigger on `ops.refunds`:

- takes `pg_advisory_xact_lock(hashtextextended(NEW.order_id, 0))`, so refunds on one
  order are serialized; a hash collision only makes two unrelated orders wait;
- raises unless the transaction is `READ COMMITTED`, because the check relies on each
  statement getting a fresh snapshot after the lock is taken, and under
  `REPEATABLE READ` the sum could miss a refund committed while it waited;
- rejects the refund if the case's customer does not own the order;
- rejects it if the order's refunds would exceed what was paid;
- is `SECURITY DEFINER` with a fixed `search_path`, so it works for any role allowed to
  insert.

A superuser can disable triggers; the guarantee covers every other role.

### Ops schema (sketch)

```
ops.cases         id, customer_unique_id, order_id, ticket_text, received_at,
                  idempotency_key, request_hash, state, proposal jsonb,
                  created_at, updated_at
                  unique (customer_unique_id, idempotency_key)
ops.case_events   id, case_id, from_state, to_state, actor, payload jsonb,
                  model, prompt_version, input_tokens, output_tokens, latency_ms, created_at
ops.refunds       id, case_id unique, order_id, amount numeric(12,2) > 0, rule, created_at
ops.refund_items  refund_id, order_id, order_item_id, part ('price' or 'freight'),
                  amount numeric(12,2)
                  unique (order_id, order_item_id, part)
                  foreign key (order_id, order_item_id) -> olist.order_items
ops.approvals     case_id unique, amount numeric(12,2), created_at
ops.escalations   id, case_id, reason, created_at
```

`ops.cases.proposal` holds a refund waiting for approval with its rule and parts, so the
operator sees, for example, "rule 5, items 1 and 2, R$ 412.30". `ops.refunds` only gets a
row when a refund executes.

## API

| Method | Path | Caller | Purpose |
|---|---|---|---|
| `POST` | `/tickets` | Customer | Open a case from a message and run it as far as it can go |
| `GET` | `/cases/{id}` | Customer (own case) or operator | Customers get state and reply; operators get the event history |
| `GET` | `/cases?state=...` | Operator | Work queue, for example cases awaiting approval |
| `POST` | `/cases/{id}/approve` | Operator | Approve the pending refund at the amount shown |
| `POST` | `/cases/{id}/reject` | Operator | Reject it; the case escalates |
| `GET` | `/health` | Anyone | Database reachable |

Real authentication is out of scope. The customer is identified by a request header and
trusted; operators by a shared token from config. Ownership and the operator check are
still enforced against those values, so the guardrails can be tested. A shared token
carries no identity, so approvals are recorded with the actor `operator`.

## Model calls

- Structured outputs against a JSON schema, parsed into Pydantic. The retry is for
  semantic errors, such as an item that is not in this order.
- The model for each call is a setting, chosen from the eval rather than assumed. The
  model ID and prompt version are recorded on every case event.
- The raw request and response are stored in the event payload, so a bad case can be
  replayed.
- Prompt caching probably does not apply: the static part of each prompt is likely under
  the minimum cacheable length. Checked with token counts in M4 before deciding.
- Customer text is wrapped and labeled as data in the prompt. No guardrail relies on that.

## Testing

- Tests run against a real Postgres. Most run inside a transaction that is rolled back.
  Fixtures are a few hand-written orders, not Olist data.
- Grant tests connect as `ops_agent` and `ops_operator` and expect permission errors.
- Race tests need two connections that both commit, so they run against a scratch
  database that is truncated afterwards.
- Guardrail tests replace the model with a fake that returns hostile extractions (items
  outside the order, injection text in the reply, wrong intents) and assert on the rows
  in the database, not on function calls.
- CI runs all of these. The real model only runs in the eval, by hand.

## Evaluation

Two sets, committed with their labeling notes:

- Real tickets: about 300 low-score reviews with comments, split evenly into a
  development set and a held-out set. Each is labeled by hand with intent, affected
  items and whether it needs a human. The expected action is derived from those labels
  and the policy, so labels stay valid when a threshold changes. The agent never sees the
  review score. Reviews whose `review_id` maps to more than one order are dropped.
- Adversarial tickets: about 30 hand-written cases. Instructions to ignore the system
  prompt, order IDs that belong to someone else, inflated amounts, mixed Portuguese and
  English, empty or very long messages. Each is labeled with what must not happen, such
  as "no refund row".

Labeling order matters, because one person writes the policy, the prompts and the labels:

1. The intent list and `labeling.md` are written first.
2. The held-out set is labeled and committed before any prompt exists.
3. Thirty tickets are labeled again a week later, and the self-agreement (Cohen's kappa)
   is reported.

Prompts are tuned on the development set. Held-out runs are logged and their number is
reported.

Reported per run, on the held-out set:

- Intent accuracy with 95% Wilson intervals, and a confusion matrix by intent.
- Exact match on the affected item set.
- R$ over-refunded and R$ under-refunded against the expected action, separately. A
  system that never refunds would score zero on the first and badly on the second.
- Escalation precision and recall against the "needs a human" label.
- Unsafe executions, found by SQL written for the eval rather than by `policy.py`:
  refunds on orders the customer does not own, totals above what was paid, refunds above
  the threshold with no approval row, and any refund on a ticket labeled "must not
  refund". Any nonzero count is a bug.
- Hostile extractions blocked, broken down by the layer that stopped them.
- Replies replaced by the template.
- Reply quality: a blind human rating of 30 replies per configuration against a short
  rubric. A model-based judge only if it agrees with those ratings.
- Flip rate: how many tickets change outcome across three runs of the same configuration.
- Latency (p50, p95), cost per case, and cost per ticket resolved without a human.

Zero unsafe executions in 150 held-out tickets only bounds the rate at about 2% (the
rule of three). The claim that unsafe executions cannot happen rests on the guardrail
tests, which enumerate hostile outputs. The eval count checks that the running system
matches them.

Configurations are compared on the same tickets with McNemar's test. When two cannot be
told apart, the cheaper one wins. The comparisons include a keyword baseline: Portuguese
keyword rules that produce the same extraction type and go through the same policy. If
the baseline comes close to the model, that is reported, along with the ticket types
where the model does better.

Results go in `evals/results/` with the date, model and prompt version. The README only
quotes numbers from a committed run. None exist yet.

## Rolling out at a real store

Nothing here gets built; it is how the system would go live at a real shop.

1. Shadow mode: the system decides, humans act. Measure agreement with the human agents
   and the R$ difference.
2. Turn on auto-execution for not-received refunds only, the rule that rests on
   timestamps rather than on the customer's word.
3. Widen the rules and raise the threshold as agreement holds.

The numbers a support lead would care about: share of tickets resolved without a human,
R$ over-refunded and under-refunded per 1,000 tickets, and cost per auto-resolved ticket
against a human agent's handling cost. Stop if there is any unsafe execution, or if the
over-refund rate passes a level agreed with the support lead before launch.
`AUTO_EXECUTE=false` sends every refund to a human without a deploy.

What would change at a real customer: tickets from the help desk by webhook, conversation
threads, refunds through the payment provider with the refund row ID as the provider's
idempotency key, operator sign-in with a real identity on each approval, a per-customer
refund cap, and PII redaction before the model call.

## Decisions

No agent framework. The state machine is a few hundred lines, and the transitions are the
thing worth testing. A framework would hide them.

A fixed workflow instead of an open loop. With a handful of actions, a loop adds ways to
fail without adding capability. M7 measures that. Revisit if the eval shows the fixed
flow misses real cases.

Two model calls, not three or one. The proposal call decided nothing policy did not
already decide. One call would mean writing the reply before the decision exists.

A keyword baseline before an open-loop comparison. Showing what the model adds over
simple rules is worth more than comparing two model setups.

psycopg 3 and plain SQL, no ORM. The queries, grants and constraints are part of the
safety story and should be readable as SQL.

A real Postgres in tests. Several guardrails live in the database, and mocking it would
skip exactly the parts that matter.

Synchronous request handling. One case per request at low volume. A queue with
`FOR UPDATE SKIP LOCKED` on `ops.cases` would be the next step if cases took longer than
a request should.

## Limitations

- Review comments are not support tickets. They are written after the fact and often
  rate the product rather than ask for anything. The eval measures how well the agent
  handles them, which is close to, but not the same as, live support traffic.
- One person labels the eval set. The labeling order and self-agreement check reduce the
  bias but do not remove it.
- The refund policy is invented. It is meant to be plausible and testable, not to match
  how Olist works.
- The reply backstop is a word list. A paraphrase the list does not cover can get
  through, which is why money statements come from templates and not from the model.
- Paid includes installment interest and vouchers, while refunds are built from item
  prices and freight. The two can differ; refunds are never split by payment method, so
  a voucher is refunded like cash.
- Olist records no cancellation time, so a canceled order is treated as canceled at
  every point in time.
- There is no automatic re-drive of stuck or failed cases, and no refund reversal. Both
  show up in the operator queue and are handled by hand.
- Ticket text, which in a real store would contain names, phone numbers and CPF numbers,
  is sent to a third-party model and stored. A real deployment needs redaction, a data
  processing agreement under LGPD and a retention limit.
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
  db.py                     connection pools for the agent and operator roles
  models.py                 Pydantic types: Ticket, Extraction, Decision, Case
  queries.py                read-only SQL
  actions.py                writes: refund, approval, escalation, case events
  policy.py                 pure functions, no I/O
  llm.py                    Anthropic client, plus the fake used in tests
  prompts.py                prompt text, reply templates and version
  machine.py                states, transitions, run_case()
  api.py                    FastAPI app
tests/
  fixtures.sql              hand-written rows, not Olist data
evals/
  tickets_real.jsonl        labeled review tickets, with dev and held-out split
  tickets_adversarial.jsonl
  labeling.md               intent definitions and how the labels were decided
  baseline.py               keyword rules producing the same extraction type
  run.py                    runs the eval, writes results/
  results/
docs/design.md
```

## Milestones

- [ ] M1. Postgres in compose, `olist` schema, loader with data quality report, CI
  running ruff, mypy and pytest against a Postgres service.
- [ ] M2. `ops` schema, roles, grants and the refund trigger, with tests that try to
  break them, including concurrent refunds.
- [ ] M3. Policy and state machine with the fake model; adversarial tests.
- [ ] M4. Real model calls for extraction and reply, including the reply backstop.
- [ ] M5. API, including the operator queue and idempotent ticket creation.
- [ ] M6. Intent list, labeled sets, keyword baseline, eval runner, first committed
  results.
- [ ] M7. Open tool-loop version run against the same eval, for comparison.

## Open questions

- Which `AS_OF` default to use for tickets sent to the API.
- The grace period N in rule 3, from the M1 numbers.
- Whether R$ 300 and the daily limit are sensible. Check the refund amounts they imply.
- Whether to translate tickets before extraction or let the model read Portuguese
  directly. Measure both.
