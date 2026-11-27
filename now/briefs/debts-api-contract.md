# Debts + recurring 0.4.3 — API contract (draft for BE + FE)

## 0. Recurring + debts rework (2026-11-27, BE `feat/recurring-rules`, migration 015) — supersedes §2 and §6

Spec: `recurring-debts-spec.md`. JSON truth: `internal/apidoc/openapi.yaml` (RecurringInput, RecurringRuleInput, RecurringRule, RecurringItemPage, RecurringSummary, RecurringRuleGroupList).

- **Names.** reminder → rule everywhere: `/recurring/{id}/rules`, `/recurring/{id}/rules/{rule_id}/…` (pause, resume, archive, restore, extend, occurrences/{slot}/…), `recurring_rule_id`, `repays_rule_id`, `rules`, `rules_count`, `add_rule`.
- **The recurring** = name, description, note, icon_code, `tracking_type` (bill | subscription | installment | credit_card | person_debt | income | saving | other; a filter), status (active | paused | archived; `done` in views when every rule ended). No type / category / tags / goal / counterparty / plan on it.
- **A rule** owns `type`, `category_id`, `tag_ids`, `goal_id`, and for debt `debt_plan_id` or `counterparty` {contact_id | person_name | institution_id} + `debt_direction`, `debt_kind` (debt | repayment). A card bill = a `transfer` rule with `to_account_id` = the card. `notify` / `auto_accept` nullable (null = `users.recurring_*_default`); auto-accept never runs on an asked amount. Views add `seq` (Rule n), `category`, `tags`, `goal`, `counterparty`, `amount_mode` (fixed | ask | schedule | follow), `prefill_hint`, `end_text` (goal_reached | debt_cleared), `notify_on`, `auto_accept_on`.
- **Repeat.** `month_days` (1–31, -1 = last day) for monthly (day mode) and yearly; `months` for yearly. `monthly` keeps only mode + nth weekday. Alerts and notify-only are gone.
- **Create.** `POST /recurring` {name, …, tracking_type, rules: [1–20]} creates everything in one call (the create page's draft rules). `PUT /recurring/{id}` = own fields; `rules` when sent = the full set.
- **Rules everywhere.** `GET /recurring-rules?account_id=&to_account_id=&goal_id=&contact_id=&institution_id=&debt_plan_id=&debt_key=` → `{data: [{recurring {id, name, icon_code, tracking_type, status, rules_count}, rules: [RecurringRule], month_total}]}` (ANY column matches; a wallet page sends account_id and to_account_id). `POST /recurring-rules` {recurring_id | new_recurring {name, …}, rule} → RecurringItemPage.
- **List.** `GET /recurring?tracking_type=` (was `type`); rows add `related`, `touches` [{kind goal | person | institution | plan | card, id, key, name}]; `summary.month` {expense, expense_approx, expense_paid, income, saving, installment} for the hero. Day / range rounds: the month's items (`GET /recurring-items?month=`) filtered on the device.
- **Debts.** Person ask prefill: the net only when it is the person's only debt rule (else `prefill_hint`). `PUT /debt-plans/{id}/installments/{seq}` + `recalc_rest: true` rebuilds the open rounds after it from the real remaining principal (the app asks first). Closing a plan archives its rules. Deleting a plan deletes its rules; a recurring left with no rule goes too (DB trigger).
- **Card bill difference (2026-11-27).** `POST …/occurrences/{slot}/confirm` takes `bill_diff {amount > 0, category: other | interest}` on a transfer rule into a wallet: the difference is booked as an expense on the card (the starter อื่นๆ — none if deleted — or `INTEREST_PAID`), dated the round, in the same DB transaction (400 on any other rule). Only when the user picks it on the bill sheet.
- **Notifications.** One `recurring_due` notice when rounds come due on rules whose notify is on (auto-accepted rounds count too); `recurring_due_soon`, `recurring_auto_created`, `recurring_ending` are gone. `GET / PUT /notifications/settings` + `recurring_notify_default`, `recurring_auto_accept_default` (the รายการประจำ row; `recurring_due`'s `on` shows the notify default).

---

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
GET  /recurring/{id}/items?tab=produced|upcoming&page=&per_page= | &from=&months=
                                                    → today's ItemList {data, pagination, window {from, to, next_from}}; {id} = the item,
                                                      every line's rounds merged by date (agreed BE + FE 2026-11-17)
GET  /recurring/{id}/occurrences?from=&to=          → every line's rounds in one dated list; each carries recurring_rule_id
                                                      (no from/to = the quick-create picker over all lines + suggested_recurring_rule_id)
POST /recurring/{id}/occurrences/confirm-ready | mark-paid-ready | skip-ready     (all lines)
PUT  /recurring/{id}/lines/{line_id}/occurrences/{slot}
POST /recurring/{id}/lines/{line_id}/occurrences/{slot}/confirm | skip | restore | mark-paid | unmark-paid | link | unlink
POST /recurring/occurrences/bulk                    items carry recurring_rule_id
```
- A `paid_by` line's confirm writes, in one tx: my tx (category, no wallet, `paid_by` that person) + `personal_debts` debt with `recurring_id`. Same code path as quick create's จ่ายแทน.
- A `debt` line's confirm writes the debt / repayment row with `recurring_id` (+ its tx when the line has a wallet).
- Confirm on an item with a plan accepts `mark_installments: [seq]` (default: the oldest unmarked one, the form shows it).
- `/recurring-items` (one-off items): `rule_id` → `recurring_rule_id` in every payload; the `rule_id` query param becomes `recurring_id` (item) / `recurring_rule_id` (line).
- Every round row carries `recurring_rule_id` (the line) + `recurring {id = the item, name, icon_code}`; `rule_id` is gone from responses.
- JSON truth for ItemPage / Line / PlanView / Installment / RecurringSummary / Counterparty: BE `internal/modules/recurring/item_model.go` (Line.schedule = the rule fields inline + start_date + end; source {account_id | paid_by {contact_id, person_name}}). PlanInput also takes optional `opening_account_id` / `opening_date` (the opening debt row's wallet tx).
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

## BE as built (2026-11-17, branch feat/debts-043, not committed)

Every route below is in `chubi-pocket-be/internal/apidoc/openapi.yaml` and contract-tested; JSON truth = the spec (`RecurringItemPage`, `RecurringLine`, `RecurringSummary`, `RecurringPlan`, `RecurringInstallment`, `RecurringCounterparty`, `Institution*`). Details beyond the draft above:

- **Ids.** A migrated item keeps its rule's id; a NEW item's first line also gets the item's id (`/recurring/{id}/lines/{id}/…` works for one-line items). Later lines get their own ids.
- **Line source.** `both` → 400 `RECURRING_SOURCE_INVALID`; `paid_by` on income / transfer / saving → the same. **`neither` is allowed** (as a 0.4.2 setting without a wallet: confirm asks for one, auto-create leaves it out, a saving answers `SAVING_NEEDS_WALLET`, a debt line books ledger-only rows). `paid_by` is allowed on expense / subscription / bill / debt. A person-paid line is always `debt_kind` debt.
- **Debt direction.** `debt_direction` is the DEBT's (paid = they owe me, received = I owe them). A repayment line books its rows the other way (they pay me back = received).
- **Types.** expense / subscription / bill switch freely; income / transfer / saving / debt never change type. A debt item may carry `category_id` / `tag_ids`: its person-paid rounds are my expense in that category. "ผ่อนชำระ" = expense with a count end; "เตือนจ่าย" = bill; "ทดลองฟรีถึง" (`trial_until`) is gone.
- **PUT /recurring/{id}** replaces the item's own fields; `lines` sent = with id update / without new / missing deleted; `lines` absent = the lines stay (they take the new item fields); `plan` sent = set (null drops), absent = kept; `reminders` sent = the full set, absent = kept.
- **Status.** Item: active while a line is, paused while one is paused, archived when every line is (or archived by hand); `done` (ครบแล้ว) = every line done. Line: `done` = a line with an end whose rounds are all recorded / skipped. Item pause / resume / archive / restore apply to its lines; line actions need a non-archived item.
- **Rounds.** `GET /recurring/{id}/items` (as agreed with FE) and `/occurrences`: every line merged. Every round row: `recurring_rule_id` (line) + `recurring {id = item, recurring_rule_id, name, icon_code}`. `confirm-ready` / `mark-paid-ready` / `skip-ready` on the item: every line; `left_out[]` carries `recurring_rule_id`. Every round write's `setting` is now the `RecurringItemPage` (bulk: `settings: [RecurringItemPage]`). `RecurringRef` (on txs, budgets, goals, dashboard) = `{id: item, recurring_rule_id: line, …}`. `/recurring-items?recurring_id=` (item) / `?recurring_rule_id=` (line). Confirm takes `mark_installments` (absent = the oldest open one, only on a repayment line of a plan item).
- **Person-paid round** = one จ่ายแทน split-bill paper (the person paid it all, my share = all): my tx in the item's category with no wallet money + my debt to that person (`recurring_id` = the item). A linked contact gets the bill like any split bill.
- **Plan.** `PlanInput` + `opening_account_id` / `opening_date` (the opening row's wallet tx / date; default ledger-only, today). Opening row written once, when the item first gets a plan, not on a card. Interest: flat / reducing = annual %; fixed = the lender's `installment_amount`; manual = `installments[]`. Due dates monthly from `start_date` (31 = month end). `RecurringPlan` = the plan + done / left_count / paid_principal / left_principal / left_interest / left_total / last_date / next (next upcoming, else oldest due) / due[] / chain[]. Errors `PLAN_INVALID` (details `plan.*`), `INSTALLMENT_NOT_FOUND`. `DELETE /recurring/{id}/plan` on a card plan item (no line) → 409 `RECURRING_LAST_LINE`.
- **Card plan page (Lead fix 2026-11-20, migration 13).** `RecurringPlan` also has `paid_total` (principal + interest of the ticked installments; a card plan: billed so far) and `purchase` `{id, amount, date, description, category}` (a card plan made by quick create ผ่อน: its full-price expense, `recurrings.purchase_transaction_id`; null otherwise or when that row was deleted). A card plan takes no line: `actions.add_line` false, `POST /recurring/{id}/lines` → 409 `INVALID_TRANSITION`.
- **List.** `GET /recurring?status=current|archived|all&type=&q=&for_type=&category_id=&amount=` → `{data: [RecurringSummary], counts, summary, pagination}` (summary unchanged). `RecurringSummary` adds `pause_reason, category, amount / account / paid_by / chain / progress` (the single line's; null / [] with 2+ lines), `ending_soon, likely, debt_direction` (type debt: the debt's side, also on the person page's `recurrings[]`; FE request 2026-11-17), `current_occurrence` (the round a tx links to now: the oldest due one over the lines, else the nearest upcoming; its line in `recurring_rule_id`; Lead fix 2026-11-18, the tx page's picker reads it). Sync dataset `recurring` = this list.
- **Institutions.** `Institution.provider = {id, name, short_name, color, phone, website}` (providers have no icon). Detail: `accounts: [AccountRef]`, `debt: {key, net, side, entry_count, recurring_count}`. PUT is a full replace and renames the debt rows' display copy. Wallets: `institution_id` + `institution` (InstitutionRef). Providers seeded: BAY, TTB, GSB, KTC, First Choice, AEON, SPayLater, K-Leasing, Krungsri Auto, ttb drive, Tidlor, Muangthai (phones / websites only where known: the owner fills the rest).
- **Debt pages.** `DebtPerson` + `kind, institution, entries_preview (first 3 open debts: nearest due, then largest; [] on the person page), card_debts ([] unless an institution page)`; "ดูทั้ง N" = `entry_count`. People list `?section=person|institution`, `?sort=due`. Totals + `pay_this_month / receive_this_month` (this month's rounds of active debt lines still to book; person-paid rounds excluded). Person page `recurrings: [RecurringSummary + plan (RecurringPlan) + lines]` (replaces `recurring`). Every debt row / statement line + `recurring {id, name, icon_code, installment_seq, installment_count}`. POST entries + `recurring_id` (must be a debt item of the same counterparty, else 400 VALIDATION_ERROR); repayments + `recurring_id`, `mark_installments`. A row moved to another counterparty (PUT key) leaves its item. An `i:` page of mine with no rows answers 200 (empty); `card_debts[].account` is a full AccountRef. `POST /personal-debts/{id}/unlink-paper` removed.
- **Quick create ผ่อน.** `TransactionWriteResult.recurring_id` = the item made (null otherwise). Not an expense on a card → 400 VALIDATION_ERROR (`installment`); `first_due` default = the card's next statement day after the purchase (no statement day: a month later); item name = the description, else the category name.
- **Reminders.** `reminders: [{anchor, days_before (0–60), time "HH:MM", default 09:00}]`, max 5; unchanged ones keep their id (not re-sent). A job every 10 min sends `recurring_due_soon` (one per reminder per round): payload `{recurring_id, recurring_rule_id (null for start / end), name, date, amount, days_before, anchor}`, deep link `/recurring/{id}`; mutable in the notification settings (group recurring). The Thai text is the app's.
- **Removed / changed routes.** `/recurring/{id}/extend` → `/recurring/{id}/lines/{line_id}/extend`; `/recurring/{id}/occurrences/{slot}/…` → `/recurring/{id}/lines/{line_id}/occurrences/{slot}/…`; GET `/recurring/{id}` has no page / include params; DELETE has no `delete_linked_txs` (txs always stay); list `kind` → `type`.
- **Migrations 9–12** (`institutions`, `recurrings`, `debt_plans`, `recurring_reminders`): rehearsed on a prod snapshot copy (6 users, 22 rules → 22 items): up → down → up clean; every counterparty balance and every line's next round / due count / counts / progress identical, old code on the old schema vs new code on the new. Not deployed.
