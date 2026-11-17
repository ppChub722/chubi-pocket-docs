# Debts + recurring 0.4.3 — API contract (draft for BE + FE)

Status 2026-11-17: the contract both sessions build against. Model and decisions: `debts-hub-plan.md` (v4). The BE moves each part into `internal/apidoc/openapi.yaml` as it builds it (the spec ratchet fails on routes that do not exist yet); a change to this contract is agreed by both sessions and written here first.

Conventions: as today (UUID ids, `{data, pagination}` lists, `effects` on writes, `Idempotency-Key` on creates, Thai error texts per code). FK names follow the rule `<table singular>_id`. New error codes go in the error registry with their Thai text.

## 1. Institutions

```
GET    /institutions?status=active|archived        → {data: [Institution]}
POST   /institutions                               {name, kind, provider_id?, phone?, email?, icon_code?, description?, note?} → Institution
GET    /institutions/{id}                          → Institution + {accounts: [AccountRef], debt: CounterpartySummary}
PUT    /institutions/{id}                          same fields
POST   /institutions/{id}/archive | /restore
DELETE /institutions/{id}                          409 INSTITUTION_IN_USE while debts / items / wallets point at it
GET    /payment-providers                          + phone, website; kind adds finance | store
```
- `Institution`: `id, name, kind (bank | card | finance | store | other), provider_id, provider {name, icon_code}?, phone, email, icon_code, description, note, status, created_at, updated_at`.
- POST with `provider_id` and an existing row of that provider → 200 with that row (no duplicate).
- Accounts: `institution_id` (nullable) in `POST/PUT /accounts`; `institution {id, name, icon_code}` in account responses.
- Errors: `INSTITUTION_NOT_FOUND`, `INSTITUTION_IN_USE`.

## 2. Recurring items (`recurrings`) and lines (`recurring_rules`)

`/recurring/{id}` now means the ITEM. Migrated items keep their old rule id, so old links still work.

```
GET    /recurring?status=&type=&q=                 → {data: [RecurringSummary]}   (items, not lines)
POST   /recurring                                  RecurringInput → Recurring
GET    /recurring/{id}                             → Recurring
PUT    /recurring/{id}                             RecurringInput (lines with id = update, without = new, missing = deleted)
DELETE /recurring/{id}                             deletes the item and its lines; written txs stay, its debt rows become general
POST   /recurring/{id}/pause | /resume | /archive | /restore | /duplicate

POST   /recurring/{id}/lines                       LineInput → Recurring
PUT    /recurring/{id}/lines/{line_id}             LineInput → Recurring
DELETE /recurring/{id}/lines/{line_id}             → Recurring   (the last line: 409 RECURRING_LAST_LINE, unless the item has a plan with a card, which has none)
POST   /recurring/{id}/lines/{line_id}/pause | /resume | /archive | /restore | /extend
```

`RecurringInput`:
```
name, description?, note?, icon_code?, type (expense | subscription | bill | income | transfer | saving | debt),
category_id?, tag_ids?, goal_id? (type saving),
counterparty? {contact_id | person_name | institution_id}     (type debt; exactly one)
debt_direction? (paid | received)                             (type debt: I owe / they owe me)
plan? PlanInput                                               (type debt)
reminders? [{anchor: due | start | end, days_before, time}]
lines: [LineInput]                                            (≥ 1, except a card-installment plan: 0)
```
`LineInput`:
```
id? (update), amount,
source: {account_id} | {paid_by: {contact_id | person_name}}   (exactly one; paid_by only for types expense / bill / debt)
to_account_id? (transfer), debt_kind? (debt | repayment)        (type debt)
schedule: {freq, interval_n, weekdays[], monthly_mode, month_day, month_nth, month_weekday, dates[], start_date, end_kind, end_date, end_count}
auto_create, status (read-only in input)
```
`Recurring` (the page): every field of `RecurringInput`, plus
```
id, status, created_at, updated_at,
counterparty {key, name, avatar, kind: person | institution}?,  goal {id, name}?,
lines: [Line {id, …LineInput, status, next_date, next_amount, due_count}],
plan: Plan?,
stats {paid_total, left_total, last_date, …as today's rule page},
due_count, next {recurring_rule_id, date, amount}
```
`RecurringSummary` (the list): `id, name, type, icon_code, status, lines_count, month_total, next {date, amount}, due_count, counterparty?, goal?, plan {done, count}?`.

Rounds (today's occurrence API, now per line):
```
GET  /recurring/{id}/occurrences?from=&to=          → every line's rounds in one dated list; each carries recurring_rule_id
POST /recurring/{id}/occurrences/confirm-ready | mark-paid-ready | skip-ready     (all lines)
PUT  /recurring/{id}/lines/{line_id}/occurrences/{slot}
POST /recurring/{id}/lines/{line_id}/occurrences/{slot}/confirm | skip | restore | mark-paid | unmark-paid | link | unlink
POST /recurring/occurrences/bulk                    items carry recurring_rule_id
```
- A `paid_by` line's confirm writes, in one tx: my tx (category, no wallet, `paid_by` that person) + `personal_debts` debt with `recurring_id`. Same code path as quick create's จ่ายแทน.
- A `debt` line's confirm writes the debt / repayment row with `recurring_id` (+ its tx when the line has a wallet).
- Confirm on an item with a plan accepts `mark_installments: [seq]` (default: the oldest unmarked one, the form shows it).
- `/recurring-items` (one-off items): `rule_id` → `recurring_rule_id` in every payload.
- Renamed everywhere (`rule_id` → `recurring_rule_id`): pending rows, chatbot payloads, saving-goal payloads, tx `recurring_item` link (`recurring_id` = the item, `recurring_rule_id` = the line).
- Errors: `RECURRING_LINE_NOT_FOUND`, `RECURRING_LAST_LINE`, `RECURRING_SOURCE_INVALID` (both / neither / paid_by on a type that can't).

## 3. Plans and installments (on a debt item)

`PlanInput`: `principal, count, start_date (first due), interest_method (none | flat | reducing | fixed | manual), interest_rate?, installment_amount? (fixed), card_account_id?`.
`Plan`: `…PlanInput, done (marked), left_count, paid_principal, left_principal, left_interest, last_date, next {seq, due_date, amount, principal, interest}`.

```
POST /recurring/plan-preview                       PlanInput → {installments: [Installment]}   (nothing saved; the form's table)
GET  /recurring/{id}/installments                  → {data: [Installment]}
PUT  /recurring/{id}/installments/{seq}            {due_date?, amount?, principal?, interest?}   (แก้เฉพาะงวดนี้)
POST /recurring/{id}/installments/{seq}/mark       {paid: true | false, personal_debt_id?}       (ticks only; no money)
POST /recurring/{id}/plan/close                    (ปิดแผนก่อนกำหนด: unmarked installments → skipped; history stays)
DELETE /recurring/{id}/plan                        (drop the plan; the item stays)
```
`Installment`: `seq, due_date, amount, principal, interest, status (upcoming | due | paid | skipped), paid_at?, personal_debt_id?`.
- Creating a debt item with a plan also writes its opening debt row (`principal`, `recurring_id`) unless `card_account_id` is set (a card plan writes no debt row: the card holds it).
- Errors: `PLAN_INVALID` (field errors), `INSTALLMENT_NOT_FOUND`.

## 4. Debts (counterparty pages)

Counterparty key: `c:<contact_id>` | `n:<name>` (as today) | **`i:<institution_id>`** (new).

```
GET  /personal-debts/people?section=institution|person&…   rows gain kind (person | institution), institution?, entries_preview (first 3), entries_count
GET  /personal-debts/people/{key}                           + recurrings: [RecurringSummary + plan]   (this counterparty's items)
GET  /personal-debts/people/{key}/entries                   each entry + recurring {id, name, icon_code, installment_seq?}?
POST /personal-debts/people/{key}/entries                   + recurring_id?
POST /personal-debts/people/{key}/repayments                + recurring_id?, mark_installments?: [seq]
GET|PUT|DELETE /personal-debts/{id}                         + recurring {…}? ; DELETE as today
POST /personal-debts/{id}/unlink-paper                      REMOVED (one-way event link)
```
- Balances: unchanged formula (all rows so far: debts − repayments), now also for institutions. A card plan adds nothing (its tx is on the card).
- Virtual entry "หนี้บัตรเครดิต": in an institution's page, `card_debts: [{account {id, name}, amount}]` = the card's balance − unbilled principal of its card plans.
- List hero / chips as plan D: `totals {net, owed_to_me, i_owe, pay_this_month, receive_this_month}`, chip counts.

## 5. Quick create "ผ่อน"

```
POST /transactions   (expense on a credit_card / pay_later wallet)
  + installment {count, interest_method, interest_rate?, installment_amount?, first_due?}
→ the tx + a debt item (type debt, counterparty = the wallet's institution, plan with card_account_id, no lines), in one write, idempotent
```
- The wallet has no institution → 400 `INSTALLMENT_NEEDS_INSTITUTION` (the app asks to link one first).

## 6. Reminders

- `reminders` on the item (above). A daily job writes `recurring_due_soon` notices: "{name} จะตัด {amount} {when}" (Thai text in the BE texts). Notice payload: `recurring_id, recurring_rule_id, date, amount`; tap opens `/recurring/{id}`.

## What the FE can build before the BE is done

- Plan E (recurring detail fixes) — no API change.
- Screens against this contract with stub data in the hub (`/dev/widgets`, `lib/hub`), then switch to the real API.
- `lib/hub/api/page_flows.dart`: the new calls per page, once the BE has put them in the spec.
