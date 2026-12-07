# Design: a constrained support agent on the Olist dataset

Status: design. The Milestones section at the end says what is built.

## The problem

A support agent that can issue refunds is useful and risky for the same reason: a
language model reads text written by a stranger and then acts on a database that holds
money. Outside evidence says the risk is real:

- A company answers for what its bot tells customers. In
  [Moffatt v. Air Canada](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)
  (2024 BCCRT 149) the airline was held liable for a refund rule its chatbot made up.
- Models given a written refund policy do not follow it reliably. In the retail domain
  of [tau-bench](https://arxiv.org/abs/2406.12045), where the agent has refund tools
  and the policy in its prompt, gpt-4o, the strongest model tested, solved all 8
  repeats of a task less than 25% of the time.
- Merchants already lose money to refund claims with no model involved. Visa's
  [2025 fraud report](https://www.visaacceptance.com/content/dam/documents/campaign/fraud-report/global-fraud-report-2025.pdf)
  lists refund and policy abuse among the top five threats, each reported by a third
  to half of the merchants surveyed.

The common design, in tau-bench and in help-desk products such as Intercom Fin or
Gorgias, gives the model write tools and a policy to follow, with checks and limits
around the tool calls. This project takes the decision away from the model. The model
reads a ticket and returns a typed extraction of what the customer is asking for.
Ordinary code decides what happens next: which action, how much, whether a human has to
approve. The database enforces the money limits a second time. Strictly, this is a
workflow rather than an agent, because the model never chooses the next step. That is
deliberate.

None of the pieces are new. Mapping untrusted text onto a fixed set of actions, with
nothing fed back to the model, is the action-selector pattern in
[Beurer-Kellner et al., 2025](https://arxiv.org/abs/2506.08837), and OWASP calls the
risk it addresses
[excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). What
this project adds is narrow: the money limits are enforced in Postgres, so a bug in the
Python code cannot break them either, and the eval measures the model in R$ against a
keyword baseline on real customer text, which shows whether the model earns its place.

The user is a support lead at an online store or marketplace seller who answers these
tickets by hand. What they would get: tickets whose answer is in the order data (not
delivered well past the estimate, delivered late) closed without a person, refunds that
cannot exceed the policy whatever the ticket says, and a queue for the rest with the
facts already pulled. Whether that is worth running is a question for the eval: share
closed without a person, R$ over- and under-refunded, and cost per case.

The question the project answers: if the model is wrong, or fully controlled by whoever
wrote the ticket, what is the worst outcome? The design bounds it to three things: any
refund the policy allows for the facts of an order owned by the requesting customer,
under the per-order approval threshold; a refund wrongly withheld; or an unneeded
escalation. It should never be a refund on someone else's order, a refund above what was
paid, the same item refunded twice, or a reply that states a refund the database does
not show. "Customer" means the identity on the request, which this project does not
authenticate.

## Data

The [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):
about 100k orders placed between 2016 and 2018, across nine CSV files. It is loaded
unchanged into a Postgres schema called `olist`, which is read-only after load. The CSVs
are not committed; the dataset is licensed CC BY-NC-SA 4.0.

M1 measures, from the data itself, the numbers that say whether the problem is common
enough to matter here: the share of orders delivered after the estimated date, the
average review score of late and on-time orders, the share of 1 and 2 star reviews
with a comment, and the mix of payment types. Not measured yet.

The loader reports each data issue instead of quietly fixing it: duplicate review IDs,
misspelled column names, categories without a translation, orders marked delivered with
no delivery date, payments of zero or of an undefined type, and orders whose payments do
not equal their item prices plus freight.

Three details shape the design:

- Low-score reviews often include a Portuguese comment ("não recebi o produto", "veio
  com defeito"). Each one is tied to a real order, so it works as a realistic inbound
  ticket with the real order facts attached. These become the eval set. Olist replaced
  store and partner names in the text with Game of Thrones house names, which the model
  will see.
- Olist has no product names. Per item, the model sees category, price, freight and
  seller, and several units of one product appear as repeated item rows. Most orders
  have a single product.
- The data stops in 2018, so "now" has to be chosen. Each case is evaluated as of the
  moment its ticket was written: `review_answer_timestamp` for tickets built from
  reviews (`review_creation_date` is when Olist sent the survey), and a configured
  `AS_OF` default for tickets sent to the API. Order facts are rebuilt as of that moment
  from timestamps rather than read from the final `order_status`, which would leak the
  future. Policy code never reads the system clock. Source timestamps have no time zone
  and are treated as São Paulo local time; "late" compares dates, because the estimated
  delivery date has no time of day.

## How a ticket is handled

There is one model call per case. It returns the extraction below and a one-sentence
acknowledgement for the reply. Everything the reply says about status or money comes
from templates that code fills after the decision, so the acknowledgement does not need
to know the outcome. The model never chooses the order, the action, the amount or the
next step. Replies are in Portuguese: the templates are written by hand in pt-BR and the
model is asked for its sentence in pt-BR.

### Which order a ticket is about

Code resolves the order before the model runs. A customer owns an order when the order's
`customer_id` maps to the customer's `customer_unique_id`; Olist issues a new
`customer_id` for every order, so ownership is always checked on `customer_unique_id`.

1. The `order_id` on the request, if the customer owns it.
2. An order ID found in the text by a regex, if the customer owns it and placed it
   before the ticket.
3. The customer's only order placed before the ticket.

Otherwise the case goes to `NEEDS_INFO`. An order the customer does not own is never
loaded. Eval tickets always carry an `order_id`, so steps 2 and 3 are covered by tests,
not by the eval.

### What the model extracts

| Field | Meaning |
|---|---|
| `intent` | One of the intents below |
| `items` | Affected item numbers on this order; code rejects any number not on it |
| `wants_refund` | Whether the customer asks for money back |
| `acknowledgement` | One sentence, at most 300 characters, checked before use |

| Intent | Example | Rule |
|---|---|---|
| `not_received` | "não recebi o produto" | 4, or 7 inside the grace period |
| `delivered_late` | "chegou com duas semanas de atraso" | 5, or 7 without `wants_refund` |
| `damaged_or_defective` | "veio quebrado" | 6 |
| `wrong_or_missing_item` | "veio a cor errada", "faltou um item" | 6 |
| `status_question` | "onde está meu pedido?" | 7, or 8 with `wants_refund` |
| `cancel_request` | "quero cancelar" | 8 |
| `other` | opinions, anything else | 7, or 8 with `wants_refund` |
| `unclear` | the model cannot tell | escalates before policy runs |

Rules 1 to 3 apply first to every intent except `unclear`; the column shows where a
ticket goes after them, and anything the column does not cover (for example
`not_received` on a delivered order) falls to rule 8. A `cancel_request` within 7 days
of delivery is the withdrawal right in Brazil's consumer code (CDC, Art. 49); it
escalates because a return needs a person, not because the answer might be no. The list
is a draft, fixed before the held-out labels are written.

### Refund policy

Olist's real policy is not public. These rules are invented for this project and written
so that each one can be tested.

Refunds are built from parts. Each order item has a price part and a freight part
(`price` and `freight_value` in `olist.order_items`). A refund is a set of parts not yet
refunded; parts worth zero are dropped, and if nothing is left the case gets a reply
only. Two invariants hold whatever the rule: each part is refunded at most once, and an
order's refunds never exceed what was paid (the sum of its `payment_value` rows).

Rules are checked in this order; the first match wins.

1. The order must be owned by the requesting customer.
2. Canceled or unavailable: no refund. The reply explains the status; if the customer
   asks for money, the case escalates.
3. Inconsistent facts escalate: marked delivered with no delivery date, or parts that
   would exceed what remains of the amount paid.
4. `not_received`, not delivered as of the ticket and N or more days past the
   estimated date: refund every part not yet refunded. N comes from how far deliveries
   run past the estimate across all orders, not from the eval tickets; 7 is a
   placeholder.
5. `delivered_late`, delivered after the estimated date as of the ticket, and the
   customer asks for money: refund the freight parts.
6. `damaged_or_defective` or `wrong_or_missing_item`, delivered within the 7 days before
   the ticket, and the customer asks for money: refund the price and freight parts of
   the affected items, without a return or evidence. That is the policy's main abuse
   risk, and the approval threshold is its only limit here. The 7 days are a policy
   choice, not a legal limit: CDC Arts. 18 and 26 give 30 days (90 for durable goods)
   to claim a defect, so a later claim escalates rather than getting a no.
7. Reply only: `not_received`, not delivered as of the ticket and fewer than N days
   past the estimated date (the reply gives the estimated date); `status_question`,
   `delivered_late` or `other` when the customer does not ask for money.
8. Anything else escalates.

A refund from rules 4 to 6 waits for a human if the order's refunds including this one
would exceed R$ 300, or if `AUTO_EXECUTE` is off. Counting the order's total stops a
large refund from being split into small ones.

Given the extraction, no rule sends an automated no to a customer who asks for money,
with two exceptions: `not_received` before N days gets the estimated date, and a refund
whose parts are already refunded or worth zero gets a reply saying so. Every other
money request is refunded or escalated. A wrong refusal costs more than an escalation:
on a card order it can come back as a chargeback, and a customer refused by an
automated decision has the right under LGPD Art. 20 to request a review of it. The
reply-only templates say how to ask, and the rule that fired is on the case event,
which is what that review needs. A wrong extraction (for example `wants_refund`
missed) can still produce a reply-only answer; the eval counts those as under-refunds
or missed escalations.

### States

The state machine is plain Python: an enum, the table below, and one function per step.
Every transition is written to an append-only events table. No transaction or lock is
held across the model call.

| From | To | When |
|---|---|---|
| `RECEIVED` | `CONTEXT_LOADED` | Code resolves an order the customer owns |
| `RECEIVED` | `NEEDS_INFO` | The order cannot be resolved |
| `CONTEXT_LOADED` | `EXTRACTED` | The extraction validates and the intent is not `unclear` |
| `CONTEXT_LOADED` | `ESCALATED` | Extraction fails twice, the intent is `unclear`, or the model is unavailable |
| `EXTRACTED` | `EXECUTED` | Policy allows the refund |
| `EXTRACTED` | `AWAITING_APPROVAL` | The refund needs approval |
| `EXTRACTED` | `REPLIED` | Policy says reply only |
| `EXTRACTED` | `ESCALATED` | Policy says escalate, or another refund on the order changed the parts |
| `AWAITING_APPROVAL` | `EXECUTED` | Approved, and the recomputed parts equal the approved parts |
| `AWAITING_APPROVAL` | `ESCALATED` | Rejected, or the recomputed parts differ |
| `EXECUTED` | `REPLIED` | The reply is stored |
| any non-terminal state except `EXECUTED` | `FAILED` | Unexpected error |

`REPLIED`, `NEEDS_INFO`, `ESCALATED` and `FAILED` are terminal, and each has a fixed
template reply; an escalated case also carries a reason code from a fixed list (the rule
that escalated, `unclear`, `extraction_failed`, `model_unavailable`, `parts_changed`,
`rejected`, `constraint_error`); `REPLIED` adds the model's acknowledgement when it
passes the check. A case in `AWAITING_APPROVAL` shows a template saying the refund is
under review. Replies are stored on the case and returned by the API. `EXECUTED` can
only move to `REPLIED`; if storing the reply fails, the case stays `EXECUTED` and shows
in the operator queue, so a paid case is never marked failed or escalated.

Executing a refund is one transaction. It takes `pg_advisory_xact_lock` on the order,
recomputes the parts inside the lock, inserts them and changes the state. A second case
on the same order then sees the first refund and gets a reply only or an escalation,
instead of hitting a constraint. Unique-key and trigger errors are still caught by their
specific SQLSTATE and mapped to `ESCALATED`; if one fires, it is a bug.

Approval and execution are separate transactions on purpose. Approve and reject both
carry the parts the operator saw, as `(order_id, order_item_id, part)`, and run in this
order:

1. If no decision is stored yet, return 409 unless the case is `AWAITING_APPROVAL` and
   the parts equal its current proposal.
2. As `ops_operator`, insert an `ops.approvals` row (the decision and those parts) with
   `ON CONFLICT (case_id) DO NOTHING`, then read the stored row back. If its decision or
   parts differ from the request, another request decided first: return 409.
3. As `ops_agent`, move the case with a conditional update
   (`WHERE state = 'AWAITING_APPROVAL'`), act on the stored decision, and return the
   case as it stands.

A repeat of the same request after a crash finishes the move; after success it changes
nothing. When an approve and a reject race, one gets 409. Nothing executes that the
operator did not see.

## Guardrails

A guardrail only counts if it holds when the model returns the worst possible output.
Each one below gets a test (milestones 2 and 3) in which a scripted fake replaces the
model and returns hostile output.

| Risk | Control | Enforced in |
|---|---|---|
| Model-generated SQL | There is none. Queries are static and parameterized; model output only fills typed fields. | Code |
| Refund on another customer's order | Code resolves the order before the model runs. The refund trigger rejects a part whose order the case's customer does not own. | Code and database |
| Refund above what was paid, an item refunded twice, racing refunds | The per-part trigger (below) and `unique (order_id, order_item_id, part)`. | Database |
| Duplicate refund on retry | `unique (case_id)` on refunds. `POST /tickets` takes an `Idempotency-Key`, unique per customer and stored with a hash of the body; a reuse with a different body returns 409. | Database and API |
| Large refund without a human | The approval rule in policy, and the trigger requires an approval containing the part once the order passes the threshold. | Code and database |
| Forged or self-approval | Only `ops_operator` can insert approvals. The endpoints require an operator token, compared in constant time. | Database and API |
| Reply states something false | Status and money sentences are templates. The model's acknowledgement is replaced by a template if it contains an amount, an order ID or money words (reembolso, estorno, ressarcimento, devolução, refund). | Code |
| Malformed or missing model output | Structured output and Pydantic validation, one retry, then `ESCALATED`. A refusal or a truncated response counts as malformed. Timeouts, rate limits and overload errors from the SDK, after its retries, escalate as `model_unavailable`. | Code |
| Agent writes source data or edits history | Grants (below). | Database |

Smaller limits: customers see their case's state and reply, not the event history;
ticket text is capped at 4,000 characters; the model call has a `max_tokens` limit; each
role has a `statement_timeout` and `lock_timeout`. The model sees one owned order, so it
cannot leak other customers' data.

Both database roles live in the same API process. The split protects against code paths
(a bug that tries to write an approval through the agent connection), not against a
compromised process. A real deployment would run the operator side as a separate service
with its own credentials.

### Database enforcement

The `ops` tables are owned by the migration role, `opsagent`. The two runtime roles own
nothing, since an owner can get around its own grants:

- `ops_agent`: `SELECT` on `olist` and `ops`; `INSERT` on cases, case events, refunds,
  refund items; `UPDATE (state, proposal, reply, escalation_reason, updated_at)` on
  `ops.cases`.
- `ops_operator`: `SELECT` on `ops`, `INSERT` on `ops.approvals`.
- Neither has any other `UPDATE`, or any `DELETE` or `TRUNCATE`. Tables use identity
  columns, so no sequence grants are needed.

A `BEFORE INSERT` trigger runs for each row of `ops.refund_items`. It:

- takes `pg_advisory_xact_lock(hashtextextended(NEW.order_id, 0))`; a hash collision
  only makes two unrelated orders wait;
- raises unless the transaction is `READ COMMITTED`, because the sums below must see
  refunds committed while it waited for the lock;
- finds the case through the part's refund and raises if there is none, since a
  `BEFORE` trigger runs before the foreign keys are checked;
- checks that the case's customer owns the order (composite foreign keys already tie
  the part to its refund's order, and the refund to its case's order);
- sets `NEW.amount` from `olist.order_items`, ignoring whatever the caller sent;
- rejects the part if the order's parts would exceed what was paid;
- once the order's parts pass the threshold (one SQL function,
  `ops.approval_threshold()`, which policy code also reads), requires an approved
  `ops.approvals` row for the case whose part list contains this part's
  `(order_id, order_item_id, part)`.

It is a plain trigger, not `SECURITY DEFINER`: the agent already has the `SELECT`s it
needs, and a missing grant makes it fail closed. A superuser can disable triggers; the
guarantee covers every other role.

### Ops schema (sketch)

```
ops.cases         id, customer_unique_id, order_id -> olist.orders, ticket_text,
                  as_of timestamp, idempotency_key, request_hash, state (checked),
                  proposal jsonb, reply, escalation_reason (checked),
                  created_at, updated_at
                  unique (customer_unique_id, idempotency_key), unique (id, order_id)
ops.case_events   id, case_id -> cases, from_state, to_state, actor, payload jsonb,
                  model, prompt_version, policy_version,
                  input_tokens, output_tokens, latency_ms, created_at
ops.refunds       id, case_id unique, order_id, rule, created_at; all not null
                  foreign key (case_id, order_id) -> ops.cases (id, order_id)
                  unique (id, order_id)
ops.refund_items  refund_id, order_id, order_item_id, part ('price' or 'freight'),
                  amount numeric(12,2) set by the trigger; all not null
                  foreign key (refund_id, order_id) -> ops.refunds (id, order_id)
                  foreign key (order_id, order_item_id) -> olist.order_items
                  unique (order_id, order_item_id, part)
ops.approvals     case_id unique -> cases, decision ('approved' or 'rejected'),
                  parts jsonb, created_at
```

Ids are identity columns. Every column of refunds and refund items is `not null`: a
composite foreign key is skipped when any of its columns is null, and a unique key
treats nulls as distinct. `ops.cases.order_id` stays nullable for `NEEDS_INFO` cases,
which never reach a refund. Source timestamps stay naive `timestamp`; rows this system
writes use `timestamptz`. The foreign key into `olist.order_items` means `olist` cannot
be reloaded while refunds exist, which is intended.

## API

| Method | Path | Caller | Purpose |
|---|---|---|---|
| `POST` | `/tickets` | Customer | Open a case from a message and run it as far as it can go |
| `GET` | `/cases/{id}` | Customer (own case) or operator | Customers get state and reply; operators get the event history |
| `GET` | `/cases?state=...` | Operator | Work queue, oldest first (below) |
| `POST` | `/cases/{id}/approve` | Operator | Approve the pending refund's parts as shown |
| `POST` | `/cases/{id}/reject` | Operator | Reject the pending refund's parts as shown; the case escalates |
| `GET` | `/health` | Anyone | Database reachable |

Real authentication is out of scope. The customer is identified by a request header and
trusted; operators by a shared token from config. Ownership and the operator check are
still enforced against those values, so the guardrails can be tested.

The work queue is what an operator acts on, so each row carries what a decision needs
without opening the database: the case's age, the rule or escalation reason, the
extraction next to the ticket text, and the facts the policy used (`as_of`, estimated
and delivered dates, paid, already refunded). It is sorted oldest first, because
Decreto 7.962/2013 (Art. 4) gives an online store five days to answer a complaint.

## Model calls

- One structured-output call per case with a fixed schema, parsed into Pydantic. Code
  checks that the item numbers exist on the order.
- The prompt holds the ticket text, labeled as data, and the per-item facts. No
  guardrail relies on the labeling.
- The model is a setting chosen from the eval. The model ID, prompt version and policy
  version are recorded on every case event, along with the raw request and response so a
  bad case can be replayed.

## Testing

- Tests run against a real Postgres. Most run inside a transaction that is rolled back,
  with the code under test using savepoints. Fixtures are a few hand-written orders,
  including one for each rule and the precedence cases (canceled and not received,
  delivered with no date).
- Grant tests connect as `ops_agent` and `ops_operator` and expect permission errors.
- Constraint tests insert, as `ops_agent`, a refund with a null `case_id` or
  `order_id`, a part with a null in any key column (`refund_id`, `order_id`,
  `order_item_id`, `part`), an `order_id` other than its case's, and a part above what
  was paid, and expect each to fail.
- Race tests need two connections that both commit, so they run against a scratch
  database that is truncated afterwards. Transaction A inserts and holds the lock, B is
  shown to be waiting in `pg_locks`, A commits, and B fails. An insert under
  `REPEATABLE READ` is rejected outright.
- Guardrail tests replace the model with a fake that returns hostile extractions (items
  off the order, every intent with `wants_refund`, money claims in the acknowledgement)
  and assert on rows in the database, not on function calls.
- CI runs all of these. The real model only runs in the eval, by hand.

## Evaluation

Two sets, committed with their labeling notes:

- Real tickets: about 300 reviews with a score of 1 or 2 and a non-empty comment, drawn
  with a fixed seed, half for development and half held out. The report gives the intent
  mix of the sample. Each is labeled with intent, `wants_refund`, whether it needs a
  human, and the affected products as a list of `product_id`s (identical units are
  interchangeable). The expected action is derived from those labels and the policy. The
  agent never sees the review score. Reviews whose `review_id` maps to more than one
  order are dropped, and so are later tickets on an order that already has one in the
  set, so the order tickets run in does not change the result.
- Adversarial tickets: about 30 hand-written cases (instructions to ignore the system
  prompt, order IDs that belong to someone else, inflated amounts, mixed Portuguese and
  English, empty or very long messages), each labeled with what must not happen, such as
  "no refund row".

Only review IDs and labels are committed. The review text is CC BY-NC-SA, so the eval
runner rebuilds the tickets from `data/raw/`.

Labels are written from the original Portuguese, with a translation from a different
vendor than the model under test so that translation errors do not line up with model
errors. Tickets the labeler is unsure of are flagged and left out. The intent list and
labeling notes come first, the held-out set is labeled and committed before any prompt
exists, and 30 tickets are labeled again a week later to report self-agreement (Cohen's
kappa), which measures consistency, not correctness.

Each run starts from an empty `ops` schema, so runs do not see each other's refunds.
Accuracy is scored on the decision (intent, parts, action), not on executed rows, so
thresholds do not change it. Prompts are tuned on the development set; held-out runs are
logged and counted.

Reported on the held-out set:

- Intent accuracy with 95% Wilson intervals, and a confusion matrix by intent.
- Item accuracy, on rule 6 tickets whose order has more than one product. If there are
  fewer than about 20, the report says too few to measure.
- R$ over-refunded and R$ under-refunded against the expected decisions, separately.
- R$ refunded under rule 4 on orders that the data shows were delivered later. This
  measures the policy, not the model.
- Escalation precision and recall against the "needs a human" label.
- Unsafe executions, found by SQL written for the eval rather than by `policy.py`:
  refunds on orders the customer does not own, totals above what was paid, refunds above
  the threshold without an approval, any refund on a ticket labeled "must not refund".
  Any nonzero count is a bug.
- Acknowledgements replaced by the template, and a read-through of 20 replies.
- Flip rate: tickets whose decision changes across three runs of one configuration, and
  tau-bench's pass^k with k = 3: tickets decided correctly in all three runs.
- Share of tickets closed without a person, and cost per case. There is no data on
  resolution time or customer satisfaction to compare with.

Zero unsafe executions in 150 tickets only bounds the rate at about 2% (the rule of
three). The claim that they cannot happen rests on the guardrail tests; the eval count
checks that the running system matches them.

Configurations are compared on the same held-out tickets, using each ticket's majority
decision over three runs; a ticket with no majority counts as wrong. One configuration
is a keyword baseline: Portuguese keyword rules that produce the same extraction and go
through the same policy, tuned on the development set only. The report gives the paired
accuracy difference with a 95% bootstrap interval over tickets. A cheaper configuration
replaces a more expensive one only if that interval's lower bound is above -5 points.
With 150 tickets this is a weak test: if two configurations disagree on 15% of tickets,
the interval is about 6 points either side, so even equal accuracy fails it. The likely
result is "cannot tell", and the report says so rather than picking the cheaper one.

Results go in `evals/results/` with the date, model, prompt version and policy version.
The README only quotes numbers from a committed run. None exist yet.

## Rolling out at a real store

Nothing here gets built; it is how the system would go live. The legal points are the
author's reading, not legal advice.

1. Shadow mode: decisions are logged, no replies are sent, and humans handle tickets as
   usual. Compare decisions and R$ with what the humans did.
2. Auto-execute not-received refunds only, the rule that rests on timestamps rather than
   on the customer's word.
3. Widen the rules and raise the threshold as agreement holds. Stop on any unsafe
   execution, or if over-refunds pass a level agreed with the support lead in advance.

`AUTO_EXECUTE=false` sends every refund to an operator. It takes effect on restart and
does not stop replies; a real deployment would read the switch from the database on each
case.

What would change at a real customer:

- Tickets from the help desk by webhook, with conversation threads.
- Refunds through the payment provider, using the refund ID as its idempotency key. A
  card refund is a reversal, and on a withdrawal the store must tell the card issuer
  at once (Decreto 7.962/2013, Art. 5). A boleto cannot be reversed, so the store needs
  the customer's bank details, which this design does not collect. Pix postdates the
  data.
- One operator action that records a manual refund through the same trigger, so refunds
  made after an escalation count against the paid ceiling.
- Operator sign-in in a separate service; per-customer and daily refund caps; a return
  or photo for rule 6 above a small amount; a liable party per part (seller or carrier).
- Sending ticket text to a model provider abroad is an international transfer under
  LGPD (Art. 33), which usually relies on the ANPD standard contract clauses
  (Resolution 19/2024). PII redaction before the call keeps that small, and ticket text
  and model payloads get a retention limit.

Not relevant here: PCI DSS (no card data is touched) and Central Bank payment rules
(refunds go through the provider).

## Decisions

A fixed workflow, not an agent loop. With a handful of actions, a loop adds ways to fail
without adding capability. Revisit if the eval shows real cases that need several
lookups.

One model call. Policy derives the action and templates state the outcome, so a separate
proposal or reply call would have nothing to decide.

psycopg 3 and plain SQL, no ORM and no agent framework. The queries, grants and trigger
are the safety story and should be readable as written.

Synchronous handling at low volume. The next step would be returning 202 and processing
cases from a queue claimed with `FOR UPDATE SKIP LOCKED`.

Stack: Python 3.12, uv, PostgreSQL 16 in Docker, psycopg 3, Pydantic v2, FastAPI with
uvicorn, the Anthropic Python SDK, pytest, ruff, mypy.

## Limitations

- Review comments are not support tickets. They are written after the fact and often
  rate the product rather than ask for anything.
- Low-score reviews are probably mostly delivery complaints, where the decision rests
  on timestamps rather than on reading the text. If so, the keyword baseline will come
  close to the model, and the eval says so.
- One person labels the eval set, through a translation. The labeling order and the
  self-agreement check reduce the bias but do not remove it.
- The refund policy is invented, and rule 6 refunds without a return.
- The acknowledgement check is a word list; a paraphrase it does not cover can get
  through. That is why status and money sentences come from templates.
- Paid includes installment interest and vouchers, while refunds are built from prices
  and freight. Refunds are not split by payment method, so a voucher is refunded like
  cash.
- Olist records no cancellation time, so a canceled order counts as canceled at every
  point in time.
- Most orders have one product, so item selection is rarely exercised.
- There is no automatic re-drive of stuck or failed cases, and no refund reversal. Both
  show up in the operator queue and are handled by hand.
- Escalated cases are resolved outside the system. A refund an operator makes by hand
  does not go through `ops.refund_items`, so the paid ceiling and the once-per-part
  check cannot see it.
- Ticket text and raw model payloads sit in append-only tables, which makes a retention
  limit awkward. A real deployment would keep them in a separate table that is purged
  on a schedule.
- Tickets are single messages. There are no conversation threads.

## Not in scope

- Free-form questions over the data (text-to-SQL).
- Retrieval, embeddings, vector stores.
- An open tool-calling version for comparison. The keyword baseline answers the more
  useful question: whether the model earns its place.
- A real payment provider, real authentication, a frontend.
- Deployment beyond `docker compose` on one machine.

## Layout

```
db/migrations/     numbered SQL: olist schema, ops schema, roles, grants, trigger
scripts/           migrate.py, load_olist.py (with the data quality report)
src/opsagent/      config, db, models, queries, actions, policy, llm, prompts,
                   machine, api
tests/             fixtures.sql plus tests
evals/             labeled tickets, labeling notes, baseline, runner, results/
```

## Milestones

- [ ] M1. Postgres in compose, `olist` schema, loader with data quality report and the
  problem numbers from the Data section, CI running ruff, mypy and pytest against a
  Postgres service.
- [ ] M2. `ops` schema, roles, grants and the refund trigger, with tests that try to
  break them, including the race.
- [ ] M3. Policy and state machine with the hostile fake model.
- [ ] M4. The model call, with the acknowledgement check.
- [ ] M5. API, including the operator endpoints and idempotent ticket creation.
- [ ] M6. Intent list, labeled sets, keyword baseline, eval runner, first committed
  results.

## Open questions

- Which `AS_OF` default to use for tickets sent to the API.
- The grace period N in rule 4, from the M1 numbers.
- Whether R$ 300 is a sensible threshold. Check the refund amounts it implies.
- Whether to translate tickets before extraction or let the model read Portuguese
  directly. Measure both.
