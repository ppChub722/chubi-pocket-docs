# Recurring + debts — spec (single source of truth)

Owner decisions, 2026-11-25. This file replaces the running notes in `recurring-home-hero-calendar.md` (kept as history) and the reversed parts of `recurring-reminders-plan.md`.

Mock (the only one, owner 2026-11-27): https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21 (create / rule / detail / debts / list / repeat / everywhere pages). Its sticky notes that disagree with this file are stale; this file wins.

## 1. Model

```
recurring (รายการประจำ)
  └ rule (1..n)
      └ round (งวด)
```

**Recurring**
- icon, name, description, note, status (active / paused / archived).
- **Tracking type**, filter only, no effect on rules: บิล · Subscription · ผ่อน · บัตรเครดิต · หนี้คน · รายรับ · ออม · อื่นๆ.
- **No owner and no link column (owner 2026-11-27).** Where a rule shows is derived from the rule's own columns; nothing records where it was created.

**Rule** (what quick create can make, minus split and event)
- Type / action: expense, income, transfer, saving, debt (repay / collect / borrow / lend), paid_by, repay_paid_by.
- Category, tags, wallet or from → to, counterparty.
- Amount: fixed · ask each round · follow a schedule · follow another rule's latest round.
- Schedule: start, repeat, end, custom dates.
- `notify` and `auto_accept`: nullable bools; null = the user's default in app notification settings (`users.recurring_notify_default`, `users.recurring_auto_accept_default`). Auto-accept is always off when the amount is asked.
- No note, no split, no event on a rule.

**Round**
- Produced by a rule. States: upcoming · due (ต้องทำ) · done · skipped.
- Shown as a transaction row (`TxListRow`): it is a preview of the tx it will make.
- Confirmed in the quick create entry sheet (skip / link an existing tx / save). The tx date is the real pay date. Quick create's "รายการประจำ" row (`RecurringLinkRow`) also links a new tx to a round.

**Removed:** reminder (name), alerts (days before / time), notify-only, money type on the recurring, category / tags on the recurring, the word "บรรทัด", the ที่จะมา card.

**Notifications:** one noti when a round becomes due, if the rule's notify is on. Timing uses the existing noti logic. The defaults live in the **existing** notification settings table (group รายการประจำ, columns แจ้ง | อัตโนมัติ): one row `recurring_due` ("ถึงงวด · ค่าเริ่มต้นของ rule"): แจ้ง = `recurring_notify_default`, อัตโนมัติ = `recurring_auto_accept_default`. Removed rows: `recurring_due_soon` (the days-before alert), `recurring_auto_created` (an auto-confirmed round already notifies per the rule's switch), `recurring_ending` (the new model notifies only when a round is due).

## 2. Debts

The debts page has 3 sections. **Every debt can be paid by hand. A recurring is optional**, for rounds you want made for you.

### 2.1 Person (e.g. แฟน)
- All debts with that person in one list: split bills, borrow, lend, they paid for me, big loans.
- **Balance = all debts − all payments, net per person.** No allocation to single items.
  - Example: หารข้าว ต้องจ่ายแฟน ฿100 + ยืม ฿3,000 − จ่ายหนี้แฟน ฿2,000 = **ติดแฟน ฿1,100**.
- Pay by hand: a repayment tx (e.g. ฿500) lowers the balance.
- With a recurring, e.g. "จ่ายแฟน":
  - rule 1: ฿4,000 fixed, auto, every month end (paying back a ฿40,000 loan; interest only if agreed);
  - rule 2: amount asked every month end (meal splits).
  - An asked rule shows the current net balance as a hint. It prefills that balance only when it is the person's only rule; next to a fixed rule it does not prefill (that would pay the ฿4,000 twice). (Lead's reading; shown in the mock.)

### 2.2 Institution (e.g. car loan with bank X)
- The debt = what was agreed with X (e.g. ฿500,000), with its terms (rate, method, number of rounds) so the app can build the schedule.
- **Every round records the real money: principal (lowers the debt) + interest (an expense, system category ดอกเบี้ย / INTEREST_PAID).** The numbers must end up matching what was really paid (owner: "฿6,000 was only an easy example").
- Recurring: amount follows the schedule; each round shows its principal / interest split, and the user can correct a round to the bank's real figures before confirming.
- **Correcting a round never recalculates by itself (owner 2026-11-27):** after the edit the app asks "คำนวณงวดที่เหลือใหม่ไหม" and says it overwrites the remaining rounds (hand-edited ones too); yes = the rest is rebuilt from the real remaining principal.
- Without a recurring, "จ่ายงวดนี้" by hand books the same principal + interest split.
- **Loan start (owner 2026-11-27, Lead's proposal):** follows `debt_plans.origin`: a purchase on credit (car) = the full price as an expense on the start day + the debt to the institution; a cash loan = the money into a wallet + the debt; a loan that existed before the app = the debt only, no money.
- Closing a plan stops the rules that pay it.

### 2.3 Credit card (e.g. KTC)
- The card is a **wallet**. Anything paid by card picks the card as its wallet and lands on the bill.
- Buy a PC: one expense **฿40,000, category ซื้อคอม, from wallet KTC** (card owes ฿40,000). Its installment schedule (10 × ฿4,000) only says what each bill includes.
- Card spending, with or without a recurring:
  - ค่าน้ำ: recurring ฿150 fixed, auto, paid by KTC;
  - ค่าไฟ: recurring with the amount asked (a reminder not to forget); when the bill comes, type ฿1,000 and confirm → tx on KTC.
- **Pay the bill:** a transfer **from KBANK into KTC, category จ่ายหนี้บัตรเครดิต**. By hand, or a recurring on the statement day with the amount asked, prefilled with this cycle's card spending + the installment rounds billed (e.g. ฿1,000 + ฿150 + ฿4,000 = ฿5,150).
- Bill confirm sheet: actual bill vs recorded; if they differ, **ask** whether to book the difference (อื่นๆ or ดอกเบี้ย). Never booked automatically. Paying less than the bill is fine.

## 3. Pages

- **Recurring list:** one page, no tabs; the month calendar sits in the hero. No day picked → ต้องทำ + all recurrings; a day picked → that day's rounds; a second day tapped → a range (first–second day) with its rounds and totals. In a day / range view the rounds that need action (ต้องจัดการ) sit on top in their own box; everything else (done or upcoming) is one list by date, not split (paid / received / installments-saving); tap again or ✕ clears. Range mode is new in `MonthCalendar` (pp-forge-core). Hero: this month's real expense (unknown amounts use the rule's average, shown "~"), paid bar, tiles รายรับ / ออม / ผ่อน. No ที่จะมา section.
- **Create:** hero (icon, name, description, read-only total per month) → tracking type → Rules (+ add, top right) → note. Rules added before the first save stay on the page as drafts (the rule page edits a draft and hands it back); บันทึก saves the recurring with its rules in one call.
- **Rule ends shown, not picked:** a saving rule into a goal stops when the goal is reached ("ถึงเป้า"); a debt repayment rule stops when nothing is owed ("จนหมดหนี้"). They are not choices in the repeat sheet; the end chip shows the word.
- **Rule page** (owner 2026-11-25: a page, not a sheet, so pickers never stack sheet on sheet; routes /recurring/:id/rules/new and /recurring/:id/rules/:ruleId; breadcrumb รายการประจำ › <item> › Rule n; bottom bar ยกเลิก / บันทึก; delete at the end of the form): header (category icon, Rule n, status chip; a paused rule shows "พักอยู่" + [ทำต่อ]) → money type → amount card (fixed / ask) → category | wallet + tags (quick create look) → schedule = rows เริ่ม / ทำซ้ำ (+ a summary line when there is an end: last round, count, total); ทำซ้ำ opens the repeat sheet (§3.1) → notify / auto-accept switches → delete / done. Tapping a rule row opens this page (editable, no view mode); the row's ⋯ = pause / resume / delete.
- **Repeat sheet (§3.1, owner 2026-11-25; the one shared sheet `AppRecurrenceSheet`, also used by budgets / goals):** top switch [ทำซ้ำเป็นรอบ | เลือกวันเอง] + a summary sentence with the next / last rounds. Then 3 sections, small grey labels without numbers (final boards): (1) ทุก — one line "ทุก [N] วัน สัปดาห์ เดือน ปี" with a narrow number box; (2) days by frequency, all multi-select — week: weekdays; month: days 1–31 + สิ้นเดือน; year: months on top, then days; day: none; (3) สิ้นสุด — segmented [ไม่สิ้นสุด | ถึงวันที่ | ครบ N ครั้ง]; N = a number box + last round + total; ถึงวันที่ = an inline calendar. No monthly presets ("4th Wednesday" stays in the model, not on screen). เลือกวันเอง = calendar multi-pick + the list of dates, no end. The two modes are either-or (Lead's recommendation, owner asked): a pattern plus extra dates = two rules on the same recurring (one repeating, one with picked dates); occasional moves / skips = "ดูและปรับงวดข้างหน้า". Mock: https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21#page-repeat
- **Recurring detail:** hero (N rules, timeline, per month / per year / done, status + tracking type, next round) → ต้องทำ → Rules → tabs [ที่จะมา] | ที่ผ่านมา (3 rounds + "ดูและปรับงวดข้างหน้า") → note.
- **Rules live everywhere (owner 2026-11-27, replaces the 2026-11-25 "owner page" rule):** the same rule shows on every page it touches, pulled by its columns; there is no copy and no owner.
  | Page | Shows rules where |
  |---|---|
  | wallet X (incl. a card wallet) | `account_id = X` or `to_account_id = X` |
  | debts › card | same as its wallet |
  | saving goal G | `goal_id = G` |
  | debts › person P | `contact_id = P` |
  | debts › institution / plan | `institution` / `debt_plan_id` match |
  | รายการประจำ | all |
  - A rule can be created from any of those pages; the page prefills its own field (e.g. from goal G: goal = G; one rule per source wallet).
  - A rule always sits under a recurring. Created from a wallet / goal / debt page → the app also creates its recurring, named for it (e.g. "ออมเป้าเที่ยว"); several source wallets = several rules under that one recurring; the name can be edited later. The rule page opened from another page has a top row **อยู่ในรายการประจำ [ ▾ ]**: first time = "<name> · สร้างใหม่" (named for the page it came from); later = that page's existing recurring; the user may pick any other recurring. Opened from the รายการประจำ page: no such row. Mock: https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21#page-everywhere
  - **1 recurring, many rules still holds; pages see different levels:** the รายการประจำ page lists recurrings (Netflix · 2 rules · ฿500). Other pages list only the rules that touch them, titled with their recurring's name (KBANK page: Netflix · ฿300 · rule 1; KTC page: Netflix · ฿200 · rule 2). Several matching rules of one recurring on the same page are grouped under its name (goal page: ออมเป้าเที่ยว · 2 rules → KBANK ฿2,000, SCB ฿1,000). Tap a rule row → the rule page; tap the group / recurring name → the recurring detail (all its rules).
  - Where a rule was created does not matter: a rule made on the รายการประจำ page that touches a goal / person / debt shows on that page too (so a goal page always shows every automatic flow into it). Example (owner): opening wallet KBANK shows everything set up that uses KBANK.
  - Tapping a rule row anywhere opens the same rule page; the breadcrumb follows where the user came from (not stored).
  - **รายการประจำ has 2 sections:** "เกี่ยวกับหน้าอื่น" = any rule with `goal_id` / `contact_id` / `institution` / `debt_plan_id` or a transfer into a card; "ตั้งเอง" = everything else. Using a wallet alone does not count. A recurring with several rules goes to "เกี่ยวกับหน้าอื่น" if any rule qualifies; its row shows chips of what it touches.
- **Debt pages** (person / institution / card): their own hero and blocks, manual pay buttons, ต้องทำ for rounds of the rules that touch this debt, a Rules box (+ add, prefilled), tabs where there is a schedule.

## 4. For BE to check

- Rules list API filters by `account_id` / `to_account_id` / `goal_id` / `contact_id` / `institution` / `debt_plan_id` (+ indexes); no owner column.

- Repeat rule model: add several days per month (monthly days set) and several months per year (months set + days); round generation must follow.

- Debt balance per person = sum of debts − sum of payments (net).
- `debt_plans` = schedules: card installments (what each bill includes) and institution loans (principal / interest per round, recalculated from the real remaining principal when a round is corrected). Paying a loan round (by hand or from its rule) books principal as a repayment + interest as an INTEREST_PAID expense from the same wallet. A card bill is a plain transfer bank → card.
- Rename reminder → rule (DB / API / app); drop alerts and notify-only; move type / category / tags to the rule; add the two nullable switches + user defaults; add the tracking type on the recurring (no link column, §1).
