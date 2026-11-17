# Debts + recurring redesign (0.4.3) — plan v4

Status 2026-11-17: PLAN v4, agreed with the owner in chat; nothing built. v4 replaces v3's "a debt entry with a plan" by **debts tied to the counterparty, plans living on a recurring item**; no `debts` table, no `debt_id`.
Mockups and the flow map (owner's reference, not the spec): https://claude.ai/artifact/1QJGapaSz5amUwL3SkiKtd (canvas page "หนี้").
Items marked **(proposed)** are the lead's defaults the owner has not confirmed yet.

## The model in one page (owner 2026-11-17)

- A debt belongs to its **counterparty**: a contact (or a typed name) or an **institution**. There is no "pot" table.
- A counterparty's debts are of two kinds:
  - **General** (หนี้ทั่วไป): lend, borrow, paid for someone, split bills, event bills, event paybacks. They all fall on the counterparty; the user cannot open a separate pot for them. This is today's model unchanged.
  - **Tied to a recurring item** (หนี้ที่ผูกรายการประจำ): installments, a loan repaid monthly, "แฟนจ่ายโทรศัพท์เต็ม เราผ่อนกับแฟน", rent that แฟน pays and I owe her. One recurring item per matter; a counterparty may have several.
- **Balance counts only what happened**: a counterparty's balance = all its rows so far (debts − repayments). A recurring item's future rounds count only once they occur (the row is made on its day). The rest of a plan is shown as information, never added in.
- **No allocation, no FIFO**: a repayment lowers the total. Ticks ("จ่ายแล้ว" on a debt row, "จ่ายงวดแล้ว" on an installment) are marks set by hand, apart from money.
- **A recurring item** = one thing the user sees, with **any number of lines**, each with its own source (a wallet or a person paying for me), amount and schedule (ทุก 3 วัน, ทุกวันอาทิตย์, ทุกเสาร์ + จันทร์ with another amount, …). All lines share the item's type.
- **Every recurring item keeps its own page**; it links to its counterparty (and the counterparty's page lists its items) both ways.

## Tables

FK rule (`modules/design-decisions.md`): a FK column is `<target table, singular>_id`, role-prefixed when it is not the row's owner (`counterparty_contact_id`, `paid_by_contact_id`, `card_account_id`).

```
institutions (new)        the user's own; optional provider_id → providers
  └── accounts.institution_id (new, optional)

recurrings (new)          ONE recurring item as the user sees it
  id, user_id, name, description, note, icon_code, type (7), category_id, tag_ids,
  status (active | paused | archived | done), reminder settings,
  goal_id (type ออม),
  counterparty: counterparty_contact_id | counterparty_person_name | counterparty_institution_id   (type หนี้)
  plan (optional): plan_count, plan_amount, plan_start, interest_method, interest_rate, card_account_id
  ├── debt_installments (new): recurring_id, seq, due_date, amount, principal, interest, status
  └── recurring_rules (kept) = the LINES: + recurring_id → recurrings
        source: account_id | paid_by_contact_id / paid_by_person_name (CHECK one of them)
        amount, schedule (freq, interval_n, weekdays[], month_*, dates[]), start / end, auto_create, debt_kind (debt | repayment)
        └── recurring_items (kept) = the rounds: rule_id → RENAMED recurring_rule_id

personal_debts (kept)     ONE row = one debt or one repayment
  + counterparty_institution_id (new; CHECK contact / name XOR institution)
  + recurring_id (new, nullable): null = general; set = a row of that recurring item
                                   (its opening amount and every row its rounds make)
```

- Every `rule_id` column becomes `recurring_rule_id` (today only `recurring_items.rule_id`; pending, chatbot and goals code follow the rename).
- The API's `recurring_id` and the app route `/recurring/{id}` mean the **item** (`recurrings.id`) from now on; a line is `recurring_rule_id`.
- Weekly rounds on several weekdays and "every N days" already exist (`weekdays integer[]`, `interval_n`).

## Migration

- One `recurrings` row per existing rule, **with the same id as the rule**, so every old link (`/recurring/{id}`, a tx's `recurring_id`, notices) still opens the right item. Copy name / description / note / icon / category / tags / goal / status; type from the old kind (subscription → ค่าสมาชิก, income → รายรับ, reminder → บิล or โอน when a transfer, saving → ออม, debt → หนี้, installment → รายจ่าย with an end); a debt rule's `contact_id` / `person_name` → the item's counterparty. Then `recurring_rules.recurring_id` NOT NULL. Lines added later get their own ids.
- `personal_debts`: every existing row stays general (`recurring_id` null), except rows a debt rule already made (found through `recurring_items.debt_entry_id`): they get that rule's item as `recurring_id` (owner 2026-11-17: existing rules map 1-1 to items).
- Drop from `recurring_rules` what moved to the item (name, kind, category, tags, goal, counterparty, status, reminder fields) in a later migration, once the code reads the item.
- Rehearse on a prod snapshot first; app + BE ship together with MIN_APP_BUILD (the ids keep meaning the same thing, the payloads change).

## Cases (owner's examples)

| Case | Rows |
|---|---|
| ออกค่าข้าวให้แฟน 300 | tx 300 from a wallet · `personal_debts` debt received 300 (general) |
| แฟนจ่ายค่าตั๋วหนัง 500 | tx 500 "จ่ายโดย แฟน" · debt paid 500 (general, `paid_for_transaction_id`) |
| จ่ายคืนแฟน 6,500 | repayment paid 6,500 (general) + its tx · lowers the total, takes nothing from a chosen row |
| Split / event bill / lump / payback | as today (`personal_debt_bills`, `project_id`), all general |
| ให้ยืม 10,000 คืนเดือนละ 2,000 | item (หนี้, แฟน, plan 5) · debt received 10,000 `recurring_id` = it, counted at once · line ทุกวันที่ 30 รับคืน 2,000 → each round a repayment row + tx · installments ticked by hand |
| ผ่อนโทรศัพท์ แฟนจ่ายเต็ม 24,000 | tx 24,000 "จ่ายโดย แฟน" · item (หนี้, แฟน, plan 12) · debt paid 24,000 `recurring_id` = it · line ทุกวันที่ 5 จ่ายคืน 2,000 |
| ค่าเช่า แฟนจ่ายเต็มทุกวันที่ 1 | item (หนี้, แฟน, no plan) · line ① ทุกวันที่ 1 6,000 **paid by แฟน** → each round my tx ค่าเช่า (no wallet) + a debt paid 6,000 · optional line ② "จ่ายหนี้แฟน" from a wallet |
| ผ่อนรถ (finance, 48 งวด, interest) | institution · item (หนี้, institution, plan 48, interest) · opening debt row · line(s) from wallets → repayment (principal) + tx, interest = an expense tx |
| ผ่อนผ่านบัตร KTC 9,000 0% 3 เดือน | tx 9,000 on the card (full price at once) · item (หนี้, KTC, plan 3, `card_account_id`) with **no line** (paid with the statement) · no debt row, counted once through the card |
| หนี้บัตรเครดิต | no row: card balance − unbilled principal of its card plans, shown under the card's institution |

## A. Institutions

- `institutions`: `id, user_id, name, provider_id → providers (nullable), kind (bank | card | finance | store | other), phone, email, icon_code, description, note, status, created_at, updated_at`.
- `providers` (central, read-only): add `phone`, `website`; widen `kind` with `finance`, `store`; seed the missing ones (Krungsri First Choice, KTC, Shopee / SPayLater, main car finances).
- Picking a central provider creates (or reuses) the user's own row; the user can override phone / note.
- `accounts.institution_id` (optional, any wallet type).
- Contacts page: section บุคคล / สถาบัน; institution page = contact info + linked wallets + its debts ⇄ its debt page.
- Institutions never appear in person pickers (tx, events, split bills, invites).

## B. Recurring items

- 7 types: รายจ่าย · ค่าสมาชิก · บิล · รายรับ · โอน · ออม · หนี้. "ผ่อนชำระ", "เตือนจ่าย" and "ทดลองฟรีถึง" go. Every line is the item's type.
- A line pays from a **wallet or a person** ("คนจ่ายแทน"). A person-paid round is ONE write through today's จ่ายแทน (`paid_by`) flow: my tx in its category (no wallet money moves) + a debt with that person.
- Archive and delete work on **both** the item and a single line (owner 2026-11-17); the item is active while one line is. Deleting the item deletes all its lines (`recurring_rules.recurring_id` ON DELETE CASCADE, rounds with them). What the rounds already wrote stays (owner 2026-11-17: a recurring item is only a rule): its txs as they are, its debt rows become general debts of the counterparty on their own (`personal_debts.recurring_id` ON DELETE SET NULL); the balance does not change.
- Reminders: `recurring_reminders` (`recurring_id`, anchor `due | start | end`, `days_before`, `time`) and a daily job (none today: notices are made lazily, `recurring/service.go newlyDue`).
- Recurring list: items, not lines; an item with 2+ lines shows "N รายการ" and the monthly total.
- Item page: its lines, every round of every line in one dated list, its counterparty / goal card (opens it). Today's หนี้ "กับใคร" card already opens the person's debt page (`recurring_detail_page.dart` `_debtCards`).
- With a plan, the item page carries the plan: n/N chain, paid / left / last, principal and interest left, the next installment in the hero, the due box, past / ahead with principal / interest per row, "แก้งวดนี้" (amount / principal / interest), "ปิดแผนก่อนกำหนด" (paid installments stay as history).

## C. Debts

- Interest is free-form: computed at creation (none / flat / reducing / fixed installment) and saved per installment, or typed per installment; editable later. Interest paid is an expense (category ดอกเบี้ย).
- Paying more than the installment: no automatic rule; the user ticks what the lender counted and edits the remaining installments.
- Recording a payment offers "ทำเครื่องหมายว่าจ่ายงวดแล้ว" (default: the oldest unticked installment of that item).
- Card installments: full price on the card at once; the plan carries `card_account_id`; billed interest is an expense on the card; paid with "ชำระบัตร".

## D. Pages (app)

- **Debts list**: one page, sections **สถาบันการเงิน / บุคคล**, a group per counterparty, collapse chevron, first 3 then "ดูทั้ง N", nearest due then largest, search + filter keep the grouping, closed only with "ปิดแล้ว". Hero: net, owed to me, I owe, this month's pay / receive.
- **Two flows**: บุคคล (list → person page) and สถาบันการเงิน (list → institution page); both pages are the same page for their kind of counterparty.
- **Counterparty page = today's person page** (`debt_person_page.dart`: hero, add contact, toolbar, dated list, cleared cycles behind "เคลียร์แล้ว … | ดูรอบก่อน") plus:
  1. **Section รายการประจำ**: one card per item of this counterparty (its plan if any: n/N, left, ต้องได้ / ต้องจ่าย; its lines: ↻ when, wallet or คนจ่ายแทน, amount); tap = the item's page. Shown only when there is one.
  2. **"+ จดหนี้" and "+ รายการประจำ" on the hero**, replacing today's full-width dashed "ตั้งเป็นรายการประจำ".
  3. The dated list as today; a row made by an item carries a tag naming it / its installment ("ผ่อนโทรศัพท์ 3/12").
- Debt / repayment row page: today's page (`debt_entry_detail_page.dart`) + the read-only event card when it came from an event.

### Events and paybacks (owner 2026-11-17)

- **One-way link**: a debt, a repayment and a debt payment's tx never link to an event from the debt side; only the event makes them (a bill, a payback, a lump), and the link is never undone there: delete instead (`DELETE /personal-debts/{id}` already removes my row and its own tx; `personal_debt_bills` cascades; the bill stays and can be booked again).
- **Shipped 2026-11-17 (app `0b53c0a` / build 267, be `9847081`)**: the bill page `/bills/:id`; a booked payback opens my repayment's page; debts / repayments from an event show a read-only event card.
- To do with the row page: a payback not booked yet = the repayment page in a "not booked" mode (hero, event card, from → to, "ลงในสมุดของฉัน" + optional wallet → `claimPaper`); one between two other people = read-only; editing a payback only with the bill's edit right, sent as the bill's PUT; then drop the sheet's bill edit (`openPaperBill`, `EventBillPreset.edit`, `_saveEdit`, `_leaveBill`); BE: remove `POST /personal-debts/{id}/unlink-paper`.

## E. Recurring detail fixes (existing page, ship first)

From the code (`recurring_detail_page.dart`):
- Stats, chain and wording are chosen by different conditions (`_stats` by kind, `_track` by end kind, `nextLabel` by kind): use ONE rule — has a count / dates end vs open-ended — for all three.
- Custom-date rules get the BE `chain` but `open = true` (dots without numbers plus a "1" bubble, "ตั้งแต่ …"): fixed by the rule above.
- One word: "งวด".
- Tiles: always three; custom dates show "รวม", not "ปีละ".
- Next occurrence: a slim row inside the hero card (tap = edit this occurrence).
- `_focusCard`: always `DueBoxes` for any due count (drop the single big card and the next card with buttons).
- New status **ครบแล้ว** when every occurrence of an ended rule is recorded / skipped.

## F. Quick create "ผ่อน"

An expense on a credit_card / pay_later wallet shows a "ผ่อน" card: count, amount per installment, interest, first installment (default the card's next statement day). One BE call: the expense + the item (หนี้, the card's institution, plan, `card_account_id`), idempotent.

## Order

E → A → B (items + lines + migration + rename) → C (plans, installments, interest) → D (pages) → reminders → F. Each step with prod data: rehearse the migration on a prod snapshot first.

## Build (owner 2026-11-17: two sessions in parallel, BE and FE; ONE release 0.4.3)

API contract: **`debts-api-contract.md`** (next to this file). Both sessions build against it; a change is agreed by both and written there first. Nothing is deployed until the release; BE + app + MIN_APP_BUILD ship together.

### BE session (chubi-pocket-be)

0. Local test DB at the newest migration first (today it lacks 075: DB tests skip silently). Branch `feat/debts-043`.
1. Migration 9 · institutions: `institutions`; `providers` + phone / website / kinds + seed; `accounts.institution_id`; `personal_debts.counterparty_institution_id` (+ CHECK).
2. Migration 10 · recurrings: `recurrings` (1-1 from rules, same id, type mapping, counterparty from debt rules); `recurring_rules.recurring_id` NOT NULL (ON DELETE CASCADE); line source `paid_by_contact_id` / `paid_by_person_name` (CHECK one source); rename `recurring_items.rule_id` → `recurring_rule_id`; `personal_debts.recurring_id` (ON DELETE SET NULL), backfilled through `recurring_items.debt_entry_id`.
3. Migration 11 · plans: plan columns on `recurrings`; `debt_installments`.
4. Migration 12 · reminders: `recurring_reminders`.
5. API per the contract, in this order: institutions → recurring items + lines + rounds per line (incl. paid_by lines through the จ่ายแทน path) → plans / installments / preview → counterparty pages (sections, `i:` keys, recurrings on the page, entry tags, card debts) → quick create ผ่อน → reminder job → remove `unlink-paper` → follow the `rule_id` rename in pending / chatbot / goals.
6. Each part: spec into `openapi.yaml`, error codes + Thai texts, tests (`go test` with the test DB: 0 skipped).
7. Rehearsal on a prod snapshot: every counterparty's balance and every recurring item's next round / totals identical before and after the migrations.

### FE session (chubi-pocket-app)

1. Plan E (recurring detail fixes): no API change, can ship first.
2. Kit + hub demos first (`widget-gallery` rule): the item card with plan + lines, the institution card, the line editor rows, the installment table, the event card already exists.
3. Pages against the contract, stub data until the BE part lands, then the real API: recurring list (items) → recurring page (lines, plan, rounds per line, per-line actions) → recurring form (type, counterparty, plan with preview, lines with wallet / คนจ่ายแทน, reminders) → debts list (sections) → counterparty page (person / institution: recurrings section, hero add buttons, entry tags) → institutions (contacts section, institution page, wallet link) → quick create ผ่อน.
4. Follow the renames (`recurring_rule_id`, `/recurring/{id}` = the item) everywhere: tx links, pending, notices, hub `page_flows.dart`.
5. `flutter analyze` 0 and the tests of what changed; the full suite at the end.

### Release

Lead: rehearsal report → BE + app tags → deploy BE (migrations 9–12) + APK + MIN_APP_BUILD together.

## Settled 2026-11-17

1. Archive / delete on the item and on a line; deleting the item deletes its lines.
2. Card installments count once, through the card, like the bank: the credit line is cut at purchase.
3. Existing rules map 1-1 to items (same id); rows a debt rule made get its `recurring_id`.

4. Deleting an item or a line keeps what its rounds wrote: txs stay, debt rows become general.
