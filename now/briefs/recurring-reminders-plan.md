# Recurring → reminders + debts in 3 kinds — plan (draft)

Status: **approved 2026-11-23, build started.** Written 2026-11-22 by Lead from the owner's decisions of 2026-11-21/22.

- UI reference: the "Recurring redesign" artifact, https://claude.ai/artifact/6Z1tFzFPALCmU5R4rFyZ9c
  - Use the boards on the right ("Scenario จริง" rows + the "หนี้" row).
  - The left column ("แบบแรก (เก่า)") is outdated.
- Replaces parts of `debts-hub-plan.md` (v4) and `debts-api-contract.md`:
  - the recurring item type;
  - plans living on recurring items;
  - lines;
  - card plans owned by an institution.
- Everything else in v4 stands (split/paper, contacts, institutions directory, wallet ↔ institution link).
- Base for all code changes: BE `feat/debts-043` @ `7c0c394`, app `feat/debts-043` @ `cf0c9f1`. Both are clean and both are unreleased.
- The VPS is the owner's test environment. Its data is not real.

## 1. Decisions (owner)

1. **Recurring = reminder + tx generator.**
   - A recurring item has 1..n **reminders**. "Rule" / "line" is renamed to **reminder** everywhere: UI, API, DB.
   - On each round a reminder does exactly one thing:
     - record an expense;
     - record income;
     - record a transfer between own wallets;
     - record a saving;
     - **paid-by** — someone paid for us: our expense + a debt to them; no wallet moves;
     - **repay** — pay a debt (a card bill is a transfer into the card; other debts are a debt payment): money leaves the wallet, the debt goes down; not an expense;
     - **collect** — they pay us back;
     - **notify only**.
   - A reminder runs either auto (the tx is created on the day) or remind-and-confirm (it shows in ต้องทำ).
   - Its notifications (alerts) are set **per reminder**.
2. **Item type stays and drives the forms** (owner, 2026-11-22: "type เป็นตัวกำหนดแบบฟอร์มข้างใน").
   - The type decides which reminder actions and fields the item offers, and their defaults.
   - It is also the list filter / grouping.
   - Each reminder still stores its own `action`.
   - **The type is fixed once the item is created** (owner): no changing between types (e.g. saving → something else). To change it, delete the item and create a new one. The API rejects a type change; the edit page shows the type read-only.
   - **5 values** (owner, 2026-11-23): `expense / income / transfer / saving / debt`. subscription and bill merge into expense (migrate old rows to `expense`).
     - What they used to add moves onto the reminder / item: `amount_mode` (fixed | ask) on any reminder; an optional "trial until" date on the item.
     - A "subscriptions" view = filter by category, not by type.
   - Type → actions (owner, 2026-11-23; "notify only" is allowed in every type):

     | type | actions offered |
     |---|---|
     | expense | expense, paid_by, repay_paid_by (pay back a paid_by reminder of the same item; amount follows its latest round) |
     | income | income |
     | transfer | transfer between own wallets |
     | saving | saving |
     | debt | repay (pick the debt: card / PayLater wallet → a transfer into the card, amount prefilled from the card bill; institution / person / plan → a debt payment, interest part posted as an expense), collect (they owe us) |
3. **Money rules:**
   - An expense counts on the day it happens.
   - A repayment is a debt payment and never an expense.
   - With interest: the principal part reduces the debt, the interest part is an expense of that day.
   - Averages and installment load are dashboard views only. The data is never spread.
4. **Installment = a debt with a plan, owned by the debts page — not a recurring item.**
   - On the purchase day: the expense in full + the debt in full.
   - Paying rounds is done from the debts page, or from an optional reminder linked to the plan. With a reminder, the plan also shows in the recurring list.
5. **Debts come in 3 kinds:**
   1. **Card / PayLater.** The creditor is the wallet (`credit_card` / `pay_later`).
      - The debt is the wallet's negative balance.
      - A card installment = a full-price expense on the card + a plan that is only a schedule (no reminder needed, no separate debt).
      - The bill is paid by a transfer bank → card. An optional reminder can do this, with the amount asked each round.
      - Bill amount = card spending in the cycle + the plan rounds billed in that cycle. The full-price purchase is excluded.
   2. **Institution.** Car, home or bank loans. The debt is held as debt rows.
   3. **Person.** The debt is held as debt rows.
6. **Other UI decisions:**
   - ต้องทำ (due / overdue) and ที่จะมา (future) are separate boxes. Rows are not merged per person, and each row names its item.
   - Detail page order: hero → ต้องทำ → ที่จะมา (3 rows) → reminders → ที่ผ่านมา → note.
   - พัก / เก็บถาวร / ลบ / ปิดแผน live at the bottom of the edit page (✎).
7. **Not now:**
   - split tx in recurring;
   - the app halving a bill (the user types their own share);
   - dashboard averaging.

## 2. What the code does today (feat/debts-043)

| Area | Today | Gap |
|---|---|---|
| Rule = tx template | `recurring_rules` has type / amount / account / to_account / category / tags + schedule. Rounds hold a `draft` and produce a tx (`occ.go`, `writes.go`). | Fits. Rename it and add `action` / `amount_mode`. |
| Paid-by | `paid_by.go`: a round writes a จ่ายแทน paper (all mine): an expense with no wallet + a debt to the person. | Fits as is. |
| Repay | `debt_kind.go`: `type=debt, debt_kind=repayment`, amount = min(rule amount, owed). | Missing: an amount that follows another reminder's round (ค่าไฟ คืนแฟน). Missing: a repay against a plan (it is per counterparty today). |
| Debt payment not an expense | Debt-linked tx use the system "Debt Paid" category, which reports and budgets exclude (`transactions/store.go` `reportableRow`, `budgets/count.go`). | OK. |
| Plans | `plan_*` columns on `recurrings`, `debt_installments.recurring_id`, opening debt row on first plan (`plan.go`). | Move them to `debt_plans`. |
| Interest | Principal / interest are stored per installment, but they are **information only**. A paid round is a debt payment in full. | Post the interest as an expense. |
| Card plan | `card_installment.go`: the full price on the card (`purchase_transaction_id`), no line, counterparty = **the card's institution**. Debts: `cardDebts` lists cards under their institution. | Counterparty → the card wallet. Card debts become kind 1 of the debts page. |
| Item type | `recurrings.type` (7 values) is used in about 36 places across recurring, personal_debts, dashboard, institutions, chatbot and shared/debts. | Shrink to 5 values; move the money branches to reminder actions (the biggest BE sweep). |
| Alerts | `recurring_reminders` (anchor due/start/end, days_before, time) **per item** + a daily job + `recurring_reminder_sends`. | Make them per reminder. Rename them to alerts. |
| App | `features/recurring` 9.3k lines (detail page 2.5k), `personal_debts` 4.3k, `institutions` 1k. Type UI in about 5 places. | Rebuild the recurring pages and the debts pages per the artifact. |

## 3. Target schema

Migrations 010–013 are not on the VPS: it is at v8 (rehearsal DB `chubi_snap_old`). **Re-check this at release time.** So we **rewrite 010–013** into the target schema instead of stacking fixes. Data on the VPS is not real, so the conversion from the old `recurring_rules` (v8) only needs to be simple and lossless enough for the owner's test data.

### recurrings (item)

Columns:
- `id`, `user_id`, `name`, `description`, `note`, `icon_code`, `category_id`, `tag_ids`, `goal_id`, `status`
- `debt_plan_id` (null; set when the item is a plan's reminder set)
- timestamps

Keeps `type`: it drives the forms (§1.2). Its CHECK on counterparty / plan goes. The API validates each reminder's action against the item's type.

Drops (vs today's 010/011/013):
- `counterparty_*`, `debt_direction`
- `plan_*`, `card_account_id`, `purchase_transaction_id`, `plan_closed_at`

### recurring_reminders (renamed from recurring_rules)

Keeps:
- `recurring_id`
- `amount`, `account_id`, `to_account_id`, `category_id`?
- schedule (`freq` … `end_*`), `auto_create`, `status` / `paused_from` / `pause_reason`, `zero_rounds`

Adds:
- `action` — `expense | income | transfer | saving | paid_by | repay_paid_by | repay | collect | notify`. It replaces `type` + `debt_kind` + `kind`. The allowed set depends on the item type (§1.2).
- `amount_mode` — `fixed | ask`. With `ask`, a round has no amount until it is confirmed.
- `paid_by_contact_id` / `paid_by_person_name` — for `paid_by` (as today).
- repay target:
  - `debt_plan_id` (pay that plan's rounds), **or**
  - a counterparty (`contact_id` / `person_name` / `institution_id`) for repaying general debt;
  - plus `repays_reminder_id` (FK → a `paid_by` reminder; the amount follows that reminder's latest round).

Checks: one source per action; `notify` has no money fields.

Drops:
- `kind`, `type`, `debt_kind`, `debt_direction`
- the copied item fields (name, …)

### recurring_items (rounds)

FK `recurring_reminder_id` (was `recurring_rule_id`).

### recurring_reminder_alerts (renamed from recurring_reminders)

- `reminder_id` FK → `recurring_reminders` (was `recurring_id`)
- `anchor`, `days_before`, `time`
- `recurring_reminder_alert_sends` (renamed)

### debt_plans (new)

- `id`, `user_id`, `name`, `description`, `note`, `category_id`
- `direction` (`paid` | `received`)
- **creditor — exactly one of:**
  - `account_id` (card / PayLater wallet);
  - `institution_id`;
  - `contact_id` + `person_name`.
- `principal`, `count`, `start`, `interest_method`, `interest_rate`, `installment_amount`
- `purchase_transaction_id` (card plans)
- `closed_at`, `status`, timestamps

### Debt links

- `debt_installments.debt_plan_id` (was `recurring_id`); `personal_debt_id` stays.
- `personal_debts.debt_plan_id` (new, null). `personal_debts.recurring_id` stays: the item whose round made the row (paid-by / repay).

## 4. Behaviour to build / change

### BE

1. **Reminders engine.**
   - `action` switch in place of type / kind.
   - `amount_mode=ask` (a round is due with no amount, and confirm requires one).
   - `repays_reminder_id` amount.
   - `repay` against a plan ticks its installment (reuse `MarkInstallmentsTx`).
   - `notify` makes no tx.
2. **Alerts per reminder.** Move the daily job (`reminders.go`) from item to reminder. Notice text: "{item} · {reminder} {amount} {when}".
3. **Debt plans module.**
   - Move `plan.go` / `card_installment.go` logic out of `recurring` (into `personal_debts` or a new `debt_plans` package).
   - CRUD, preview, installments, edit one installment, pay, close, delete.
   - Card plan: creditor = account, no opening row.
   - Institution / person plan: opening debt row.
   - A purchase plan books the full expense on its day; a cash loan books a transfer into a wallet (owner to confirm, §6.4).
4. **Interest posting.** Paying a round with interest > 0 writes two tx: the repayment (principal, Debt Paid) + an interest expense tx in a new **system category "ดอกเบี้ย" (`INTEREST_PAID`, expense, counted in reports)**.
   - Today there is no interest category: system kinds are ADJUST, DEBT_PAID / RECEIVED, DEPOSIT / WITHDRAW, TRANSFER.
   - Add it like migration 004 did for DEPOSIT / WITHDRAW (backfill every user + seed on signup).
5. **Debts list by kind.**
   - Kind 1: card / PayLater wallets with a negative balance, with bill info.
   - Kind 2: institutions.
   - Kind 3: people.
   - Plans sit under their creditor. Hero totals: owed / owing / due this month / installments per month.
6. **Card summary.** For a card wallet: the bill of the last closed cycle = card spending in the cycle (excluding plan purchases) + plan rounds billed in the cycle; unbilled plan principal; the plans on the card. **In this round** (owner): when the bill reminder (transfer → card, `amount_mode=ask`) comes due, the amount is prefilled from this summary.
7. **Rework the logic on `recurrings.type`.** It stays and drives the forms + the allowed actions (§1.2).
   - The debt / plan money branches move to reminder actions and debt plans.
   - Places: recurring, personal_debts (book / store / service), dashboard, institutions, chatbot (cards_render / eval / parse / save), shared/debts.
8. **API + contract.** Rename lines → reminders, add `/debt-plans`, the debts list by kind, card summary. Update `debts-api-contract.md` (or start a new contract file) before the app work.
9. **Tests.**
   - Rework the recurring / debts tests for the new model.
   - The owner picks the test scope at the time (changed only / all / skip).
   - DB tests need the test DB (`chubi_test_debts`).

### App

1. Domain + repositories: reminder (action, amount_mode, alerts), debt plan, debts by kind, card summary. Item type = 5 values.
2. Recurring list: month hero, ต้องทำ, ที่จะมา, all items sorted by next date with an อัตโนมัติ/เตือน tag (board จริง 1).
3. Item page (board จริง 2): hero, ต้องทำ, ที่จะมา, reminders, ที่ผ่านมา, note; a plan-linked item shows the plan card linking to the debts page.
4. Reminder page + edit (boards จริง 3 + แก้ไข): action picker, source, amount mode, schedule, auto, alerts list + add-alert sheet, status actions at the bottom.
5. Item edit: name / description / category / note + type read-only + status actions (no alerts).
6. Debts pages (row "หนี้"):
   - main (3 kinds, search + filters);
   - card page;
   - plan page (principal / interest, next round, "ตั้ง reminder", schedule);
   - person page (plans, related reminders, timeline);
   - create debt (3 kinds, purchase vs cash loan, plan);
   - quick create ผ่อน text.
7. Type stays:
   - a picker on item create / edit decides the reminder form (actions + fields) per §1.2;
   - a filter / grouping on the list.
   - Remove the lines naming.
8. Detail page rewrite: `recurring_detail_page.dart` (2.5k lines) is the biggest piece. Split it into widgets as we go.

## 5. Order

1. Owner signs off §3 (names + debt_plans) and the open points in §6.
2. BE: rewrite migrations 010–013 → engine (§4 BE 1–2) → debt plans (3–4) → debts list + card summary (5–6) → type sweep (7) → contract (8).
3. App: domain → recurring pages → reminder edit / alerts → debts pages → cleanup.
4. Local run by the owner; then release as 0.4.3 (BE + app + `MIN_APP_BUILD`).

## 6. Decisions closed (2026-11-23)

1. Names: `recurring_rules` → `recurring_reminders`; the old `recurring_reminders` → `recurring_reminder_alerts`. **Yes.**
2. `debt_plans` table as in §3, with `recurrings.debt_plan_id`. **Yes.**
3. Saving is a recurring action. **Yes.**
4. Create-debt form offers purchase on credit (full expense) vs cash loan (money into a wallet, not an expense). **Yes.**
5. Interest → new system category "ดอกเบี้ย" (`INTEREST_PAID`). **Yes.**
6. Card bill prefill in this round. **Yes.**
7. Item type kept, 5 values, fixed after create (§1.2). **Yes.**
8. Type → actions mapping as in §1.2; the card bill lives under the debt type. **Yes.**

## 7. Progress (BE, `feat/debts-043`, uncommitted)

- [x] **Step 1 — names + types** (2026-11-23).
  - Migration 010 rewritten: `recurring_rules` → `recurring_reminders`, `recurring_items.recurring_reminder_id`, item type 5 values (subscription / bill → expense), `amount_mode` (fixed | ask; old reminder-kind rules with amount 0 → ask).
  - Go + openapi: `recurring_rule_id` → `recurring_reminder_id` everywhere (also `suggested_recurring_reminder_id`).
  - The type is fixed: a PUT with another type → 400 `RECURRING_TYPE_FIXED`.
  - `amount_mode` on reminder input / output. Ask = expense / transfer only; an amount sent with ask is the round's starting hint.
- [x] **Step 2 — alerts per reminder.**
  - Migration 012 → `recurring_reminder_alerts` (FK `reminder_id`) + `recurring_reminder_alert_sends` (`alert_id`).
  - API: `alerts` moved from the item to each reminder (input: absent = kept, [] = none; output on every reminder). Job reads per reminder.
- [x] **Steps 3–4 — debt plans + reminder actions.**
  - Migration 011 rewritten: `debt_plans` (creditor = one of account / institution / contact+name; direction; origin purchase | cash; plan fields; purchase_transaction_id; closed_at), `debt_installments.debt_plan_id`, `personal_debts.debt_plan_id`, `recurrings.debt_plan_id` (CASCADE) + `recurrings.counterparty_account_id` (card bill). Old 013 (card plan purchase) dropped.
  - **Deviation from §3:** the debt item keeps its target on the item (exactly one of debt_plan_id / counterparty_account_id / institution / contact+name; CHECK `recurrings_debt_target`), not on each reminder. A plan item's counterparty fields come from the plan (in memory).
  - Plans live in the recurring package (plan.go) with their own routes: `GET/POST /debt-plans`, `POST /debt-plans/preview`, `GET/PUT/DELETE /debt-plans/{id}`, `POST …/close`, `POST …/pay`, `GET …/installments`, `PUT …/installments/{seq}`, `POST …/installments/{seq}/mark`. The old `/recurring/{id}/installments|plan*` routes are gone.
  - Quick create ผ่อน makes a card plan (creditor = the card); POST /transactions answers `debt_plan_id` (was recurring_id). No institution needed on the card any more.
  - Reminder `action` is derived (output only): expense / income / transfer / saving / paid_by / repay_paid_by / repay / collect. Input: `repays_reminder_id` (expense items) for repay_paid_by. paid_by only on expense items. Debt items: rounds are repayments (repay when I owe, collect when they owe); `debt_kind: debt` is refused. Card bill item = transfer into the card, amount asked.
- [x] **Step 5 — interest.** Migration 013 = system categories INTEREST_PAID (expense) / INTEREST_RECEIVED (income), counted in reports (+ seed). Paying an installment (`POST /debt-plans/{id}/pay`, or a plan item's reminder round) books the principal as a repayment row and the interest as a ดอกเบี้ย transaction from the same wallet.
- [x] **Step 6 — card summary + prefill.** `GET /card-summaries`, `GET /card-summaries/{account_id}`: owed, bill of the last closed cycle (spending minus plan purchases + installments due in it, paid after the statement date, left), unbilled plan principal, open plans, the bill item. A card bill round with no amount starts with (and confirms with) the bill's left. The debts page = card summaries + /personal-debts/people (person / institution) + /debt-plans (no new list endpoint).
- [x] **Step 7 — API names.** `/recurring/{id}/lines…` → `/recurring/{id}/reminders/{reminder_id}…`; JSON `lines` → `reminders`, `lines_count` → `reminders_count`, `add_line` → `add_reminder`; codes RECURRING_REMINDER_NOT_FOUND / RECURRING_LAST_REMINDER; schemas RecurringReminder(Input). openapi.yaml is the contract.
- Tests: recurring, personal_debts, apidoc, dashboard, budgets, … pass on `chubi_test_debts` (2026-11-23). Removed: TestDebtKindBooksEntries / TestDebtKindMoneyEndToEnd (จดหนี้-every-round settings no longer exist). Still failing as on the base commit: auth, chatbot, connections, telegram (not this work).
- Not done in BE: notify-only reminders (no tx, alerts only) — left out for now.
- [x] **App phase A — wiring** (app `feat/debts-043`, uncommitted): paths `/reminders`, JSON `reminders` / `reminders_count` / `add_reminder` / `recurring_reminder_id`, alerts sent on every reminder (the form still edits one set), ค่าสมาชิก / บิล sent as `expense`, a line with no amount sends `amount_mode: ask`, plan writes go to `/debt-plans` (create plan then item with `debt_plan_id`; installments / close via the item's plan id), plan preview reads `data`. Card plans from the item form are gone (quick create / debts page). flutter analyze clean; test/features 352 pass.
- [x] **App phase B — UI (first pass, 2026-11-23).**
  - Types: the enum has 5 values; the edit page shows only the item's own type (fixed).
  - Reminder form: "คืนคนจ่ายแทน" row (expense items with a person-paid reminder) → `repays_reminder_id`; the old จดหนี้ / จ่ายหนี้ row is gone (debt items always pay back).
  - Debts page: section "บัตร / PayLater" from /card-summaries → card page (owed, last bill: spending / installments / paid / left + due date, installments not billed, plans, "ตั้ง reminder จ่ายบิล" = a debt item paying the card bill); plan page (left principal + interest, next, "จ่ายงวดนี้" from a wallet = principal + ดอกเบี้ย, installments, open its reminder, close, delete); person / institution page lists its plans no reminder pays; "จดหนี้ผ่อนใหม่" form (creditor card / institution / person, purchase vs cash + wallet, the plan form).
  - Routes: /personal-debts/cards/:id, /personal-debts/plans/new, /personal-debts/plans/:id.
  - Error texts: RECURRING_REMINDER_NOT_FOUND, RECURRING_LAST_REMINDER, RECURRING_TYPE_FIXED.
  - flutter analyze clean; full app suite 785 pass.
- [x] **Pass 2 (2026-11-23), checked against the artifact boards:**
  - ตั้ง reminder from a plan (D-Car): a debt item with debt_plan_id, monthly from the next installment for what is left.
  - Debts hero (S-Debts): card balances in เราติดเขา and the net, card bills due this month in ต้องจ่ายเดือนนี้, ผ่อนต่อเดือน · N แผน; each card a group (bill + due, its plans).
  - Plan page per D-Car (hero numbers, next installment with ต้น → ลดหนี้ · ดอก → รายจ่าย, reminder box, contract totals, ที่จะมา 3 / ที่ผ่านมา); card page per D-Card (limit used %, bill with each plan's round, unbilled, ชำระบัตร, ผ่อนในบัตร + ผ่อนใหม่, rows → wallet page); new plan form per D-Create (direction, description, category, hints).
  - Quick create ผ่อน (D-Quick): the summary line of what the save books.
  - แค่แจ้งเตือน: BE `notify_only` on a reminder (migration 014; action `notify`; due rounds close by themselves; confirm → 409); app toggle on the reminder form.
  - Recurring list (S-List): ที่จะมา (next 3), type chips, one list by next date, row = type · reminders · อัตโนมัติ/เตือน. Item page (S-Elec): ที่จะมา (next 3) after ต้องทำ.
- [ ] Still different from the artifact: D-Car "แก้งวดนี้ / ข้าม" buttons + the paid chart; D-Card "รายการในรอบบิลนี้" list (links to the wallet page instead); D-Quick "งวดแรกเข้าบิล" picker (BE default = next statement); S-List hero tiles (จ่ายแล้ว / ติด<คน> / บิล<บัตร>); S-Elec note is above the tabs (the page template has no footer).

Local DB: migrations 010–013 changed → the owner's local DB needs a fresh migrate (owner rebuilds).
