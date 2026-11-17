# Debts + recurring redesign (0.4.3) — plan v3

Status 2026-11-17: PLAN v3 for the owner. Nothing built. Replaces v2 (a brand-new debt model replacing `personal_debts`): the owner chose to **extend the current debts module** instead.
Mockups (owner's reference, not the spec): https://claude.ai/artifact/1QJGapaSz5amUwL3SkiKtd
Items marked **(proposed)** are the lead's defaults the owner has not confirmed yet.

## Decisions (owner, 2026-11-13 → 11-17)

1. Debts keep today's structure (list → counterparty page → entries) and gain **institutions** next to people.
2. A debt entry ("ก้อนหนี้") may have a **plan** (installments) or not. Small one-line entries ("ออกก่อน 300") are first-class too.
3. **Interest is free-form**: computed at creation (none / flat / reducing / fixed installment) and saved per installment, or typed per installment; every installment's principal / interest is editable later. Same for person and institution debts.
4. A debt with a plan has **recurring payments**: one recurring item that can have **several lines** (different wallets, amounts, days).
5. Recurring kinds become **7 types**: รายจ่าย · ค่าสมาชิก · บิล · รายรับ · โอน · ออม · หนี้. "ผ่อนชำระ" and "เตือนจ่าย" go. "ทดลองฟรีถึง" goes (use the start date). A **central reminder** setting (before due / before start / before end) for every recurring item.
6. Detail pages: **1** recurring detail (not a debt) · **2** debt detail (no plan) · **3** debt detail + recurring section. 2 and 3 are one page; 3 adds the section.
7. Debts list: one page, two sections **สถาบันการเงิน / บุคคล** (people in ONE section, colour = direction), a group per counterparty with its entries under it, collapse chevron in the row, first 3 entries then "ดูทั้ง N ก้อน", entries sorted nearest due then largest, search + filter keep the grouping, closed entries only with the "ปิดแล้ว" chip. No tabs.
8. Counterparty debt page ⇄ contact page, for people and institutions; the contacts page gets an institutions section.
9. Institutions: per-user table, optionally picked from the central `providers` list; linked to wallets and to debt entries.
10. The card's own (non-installment) balance shows as an entry "หนี้บัตรเครดิต" under the card's institution.

## A. Institutions

- New table `institutions`: `id, user_id, name, provider_id → providers (nullable), kind (bank | card | finance | store | other), phone, email, icon_code, description, note, status, created_at, updated_at`.
- `providers` (central, read-only): add `phone`, `website`; widen `kind` with `finance`, `store`; seed the missing ones (Krungsri First Choice, KTC, Shopee / SPayLater, main car finances).
- Picking a central provider creates (or reuses) the user's own `institutions` row with `provider_id`; the user can override phone / note.
- `accounts.institution_id → institutions` (optional, any wallet type).
- Contacts page: section บุคคล / สถาบัน; institution page = contact info + linked wallets + its debts (button to its debt page and back).
- Institutions never appear in person pickers (tx, events, split bills, invites): they live in their own table.

## B. Recurring: groups with lines, 7 types, reminders

- New table `recurring_groups` (what the user sees as ONE recurring item): `id, user_id, name, description, note, icon_code, type (expense | subscription | bill | income | transfer | saving | debt), category_id, tag ids, debt_id (nullable), goal_id (nullable), status (active | paused | archived | done), created_at, updated_at`.
- `recurring_rules` stays (no rename: `recurring_items.rule_id`, pending, chatbot and goals reference it) and becomes a **line**: `group_id → recurring_groups`, keeps wallet, amount, schedule (start, repeat, end / count), auto-create, occurrences.
- Migration: one group per existing rule (copy name / kind / category / goal / debt fields), set `group_id`, then NOT NULL. Old kinds map: subscription → ค่าสมาชิก, income → รายรับ, reminder → บิล (or โอน when it was a transfer), saving → ออม, debt → หนี้, installment → รายจ่าย with an end (the user may convert it to a debt).
- The group sets the type and **every line is forced to it** (owner 2026-11-17). **(proposed)** a line can be paused / archived alone; the group is active while one line is.
- **A line pays from a wallet OR a person ("คนจ่ายแทน")** (owner 2026-11-17): `recurring_rules` gains the payer person (`paid_by_contact_id` / `paid_by_name`), CHECK wallet XOR person. An occurrence of a person-paid line is ONE write through today's จ่ายแทน (`paid_by`) flow: my tx in its category (no wallet money moves) + a debt with that person. Example ค่าเช่า: แฟนจ่ายเต็มทุกวันที่ 1 → รายจ่ายค่าเช่า ฿6,000 of mine + หนี้กับแฟน ฿6,000; paying her back is a second line "จ่ายหนี้" of the same group, or "จ่ายคืน" by hand on her page.
- A หนี้ group names its **person** on the group (today a debt rule keeps it on the rule), so a group with no `debt_id` (ค่าเช่า: no plan, a new debt each month) still belongs to that person's page. `debt_id` stays for a plan's group.
- Reminders: table `recurring_reminders` (`group_id`, anchor `due | start | end`, `days_before`, `time`); a daily job sends due-soon notices (none exists today: notices are made lazily on request — see `recurring/service.go newlyDue`).
- Recurring list: groups, not lines; a group with 2+ lines shows "N รายการ" and the monthly total.
- ~~A recurring item with a parent opens the parent's page from everywhere~~ — **reversed by the owner 2026-11-17**: a debt (or a person, or a goal) can have SEVERAL recurring items and each is edited on its own page, so **every recurring item keeps its own detail page** (`/recurring/{id}`, as today from the recurring list). The links go both ways:
  - parent → item: a card in the debt / person / goal page's recurring section opens that item's page;
  - item → parent: the recurring detail shows what it is tied to and opens it. Today a หนี้ item's "กับใคร" card already opens the person's debt page (`recurring_detail_page.dart` `_debtCards`) and a saving item opens its goal; add the debt entry ("ผูกกับ ให้ยืมเงิน · แฟน" → debt detail 3) once groups carry `debt_id`.
  - So `recurring_home_page.dart:1006` stays as it is.

## C. Debts: institutions, plans, interest

- `personal_debts` gains `counterparty_institution_id → institutions` (CHECK: contact / typed person name XOR institution).
- Plan on a debt entry: `plan_count, plan_amount, interest_method (none | flat | reducing | fixed | manual), interest_rate, plan_start, card_account_id (nullable)`.
- New table `debt_installments`: `debt_id, seq, due_date, amount, principal, interest, status (upcoming | due | paid | partial | skipped)`; computed at creation, then editable row by row.
- Balances stay as today: a counterparty's balance = all its debts − all its repayments. **No allocation of a repayment to entries, no FIFO** (owner 2026-11-17).
- **Paying money and marking an installment paid are separate** (owner 2026-11-17). The plan (n/N, next installment, principal / interest left) follows the **marks**; the money paid is shown beside it, not used to move the plan.
  - Mark an installment: from the due box / the installment row ("จ่ายแล้ว"), with or without a payment.
  - Record a payment (repayment, or a recurring line's occurrence): the form offers "ทำเครื่องหมายว่าจ่ายงวดแล้ว" with the installment(s) to mark (default: the oldest unmarked one).
  - Same idea as recurring occurrences today: `done` (with a tx) vs `paid` (cleared without one).
- Interest of a payment is an expense (category ดอกเบี้ย).
- Paying more than the installment: lenders differ (principal vs interest vs next installment) — no automatic rule. The user marks what the lender counted and edits the remaining installments (amount / principal / interest) to match the lender's table.
- Card installment purchase: the full price is an expense on the card (the card's balance and credit line move at once, like the bank); the plan's entry carries `card_account_id`, so it is not counted a second time in debt totals; each billed installment's interest is an expense on the card; it is paid with the card statement ("ชำระบัตร"), no per-entry payment line.
- Card's own balance: a virtual entry "หนี้บัตรเครดิต" under the card's institution = card balance − unbilled installment principal of its plans.
- Plan off: an entry with a plan can drop it (back to type 2); paid installments stay as payment history.

## D. Debts list and detail pages (app)

- List as decision 7. Hero: net, owed to me, I owe, to pay this month, to receive this month. Chips: ต้องจ่าย · ต้องได้ · มีงวด · ค้างเกิน 30 วัน · ปิดแล้ว (with counts).
- Group row → counterparty page; entry row → detail 2 / 3.
- Detail 2: amount, counterparty, wallet, payments, note, "ตั้งแผนผ่อน".
- Detail 3 = 2 + section like the saving goal page: plan numbers (paid / left / last, principal left, interest left), installment chain, the next installment row in the hero, the due box, the recurring lines ("+ เพิ่มรายการประจำ"), chart remaining vs plan, past / ahead tabs with principal / interest per row.

### Two flows and the person page (owner 2026-11-17)

- Two flows from the one list: **บุคคล** (list → person page → debt detail) and **สถาบันการเงิน** (list → institution page → debt detail → installment). Map with the real screens: the canvas page "หนี้".
- **Person page = today's page** (`debt_person_page.dart`: hero, add contact, recurring card, toolbar, a dated list, cleared cycles behind "เคลียร์แล้ว … | ดูรอบก่อน") plus:
  1. **Section รายการประจำ, one card per group**: the group's plan if any (n/N steps, left, "ต้องได้ / ต้องจ่าย") and its lines (↻ when, wallet or คนจ่ายแทน, amount). Shown only when the person has a group. A person may have several (e.g. ให้ยืมเงิน with a plan, ผ่อนโทรศัพท์ that แฟน paid in full, ค่าเช่า paid by แฟน).
  2. **Add buttons on the hero**: "+ จดหนี้" and "+ รายการประจำ", replacing the full-width dashed "ตั้งเป็นรายการประจำ" row.
  3. **One dated list** as today (debts, repayments, occurrences); a row made by a recurring item carries a tag naming its group / installment ("ผ่อนโทรศัพท์ 3/12").
- Unchanged: ticks ("จ่ายแล้ว" circles) are marks set by hand, apart from money; a repayment takes nothing from a chosen entry, only the total.

### Events and paybacks (owner 2026-11-17, moved here from the bill-page round)

- **One-way link:** a debt, a repayment and a debt payment's tx never link to an event from the debt side. Only the event creates them (a bill, a payback, a lump) and the link is never undone there: delete instead (already so: `DELETE /personal-debts/{id}` removes my entry and its own tx, `personal_debt_bills` cascades, the bill stays and can be booked again).
- **Shipped 2026-11-17 (app `0b53c0a`, build 267):** a booked payback opens my repayment's page; a debt / repayment from an event shows a read-only event card (`EventSectionCard`, the event's colour, tap = the event).
- **To do with detail 2 / 3:**
  1. A payback not booked yet = the repayment page in a "not booked" mode, read from the paper: hero (amount, date, direction), event card, from → to, switch "ลงในสมุดของฉัน" + optional wallet → `claimPaper` (repayment entry + its tx), then the normal repayment page. Today it still opens the quick create sheet.
  2. A payback between two other people (I am not on it): the same page, read-only, no switch.
  3. Editing a payback (amount / date / from / to): only with the bill's edit right, on this page, sent as the bill's PUT so every person's repayment follows.
  4. Then drop the sheet's bill edit (`openPaperBill`, `EventBillPreset.edit`, `_saveEdit`, `_leaveBill`).
  5. BE: remove `POST /personal-debts/{id}/unlink-paper` (against the one-way rule; the app never calls it).

## E. Recurring detail fixes (existing page, ship first)

From the code (`recurring_detail_page.dart`):
- Stats, chain and wording are chosen by different conditions (`_stats` by kind, `_track` by end kind, `nextLabel` by kind): use ONE rule — has a count / dates end vs open-ended — for all three.
- Custom-date rules get the BE `chain` but `open = true`: dots without numbers plus a "1" bubble, "ตั้งแต่ …" subtitle. Fix with the rule above.
- "งวดถัดไป" vs "ครั้งถัดไป": one word ("งวด").
- Tiles: always three; custom dates show "รวม", not "ปีละ".
- Next occurrence: a slim row **inside the hero card** (tap = edit this occurrence).
- `_focusCard`: drop the single big "ต้องจัดการ" card and the next-occurrence card with buttons; always use `DueBoxes` (already used for 2+ due) for any due count.
- New status **ครบแล้ว** when every occurrence of an ended rule is recorded / skipped.

## F. Reminders

See B. App: a "การเตือน" section in the recurring and debt forms; notification text "X จะตัด ฿N พรุ่งนี้".

## G. Quick create "ผ่อน"

Expense on a credit_card / pay_later wallet shows a "ผ่อน" card: count, amount per installment, interest, first installment (default the card's next statement day). One BE call creates the expense + the debt entry with its plan (idempotent).

## Order

E (small, independent) → A → B → C → D → F → G. Every step with data on prod: rehearse the migration on a prod snapshot first; app + BE ship together with MIN_APP_BUILD when an API changes.

## Open

- Debt totals for card installments: the owner said "เอาตามรายงานปกติ" (2026-11-13) — read as "count like the normal reports"; confirm with the owner whether that means the card's plan principal is counted once (via the card) as written above.
- Decisions marked (proposed) in B and C.
