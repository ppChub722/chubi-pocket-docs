# Recurring home: one page, calendar in the hero, new summary tiles

> **Superseded (2026-11-25):** the current model is `recurring-debts-spec.md`. This file is the running history of the talk; several points below were reversed later.

Status: **in discussion** with the owner (2026-11-25). Agreed so far, not briefed, not built. More talk to come.

Page: `chubi-pocket-app/lib/features/recurring/presentation/pages/recurring_home_page.dart` (+ one card on `recurring_detail_page.dart`).

## 1. Remove ที่จะมา (agreed)

- **List page (overview):** drop the ที่จะมา section completely (header, ดูทั้งหมด link, card) and its `_upcoming(...)` method.
- **Detail page:** drop the ที่จะมา card under รอยืนยัน (`_aheadCard`). Reason: it duplicates the hero's next round and the ล่วงหน้า tab (ถัดไป + ปรับแต่งล่วงหน้า), which both stay.
- The debt plan page keeps its ที่จะมา (not touched).

Branch: `feat/recurring-home` from `main` (1d99e30), worktree `C:/chubi-wt/recurring-home`. Nothing built there yet. (The half-applied edits in the main tree on `feat/page-frame` were undone on 2026-11-25.)

## 2. One page instead of 2 tabs (agreed)

- Remove the ภาพรวม / ปฏิทิน tab switch.
- The month calendar always shows inside the hero, as on today's calendar tab. The hero's month stepper drives it.
- **No day selected:** below the hero, show the overview content (รอยืนยัน card, then รายการประจำทั้งหมด).
- **Day selected:** below the hero, show the calendar tab's content for that day, the same as today. รอยืนยัน and the all-items list are hidden.
- Tap the same day again → back to no day selected.

## 3. Hero numbers (agreed in principle, details may change)

```
พฤศจิกายน 2026                    ‹ ›
รายจ่ายเดือนนี้
~฿7,900
████████░░░░  จ่ายแล้ว ฿4,179 · เหลือ ฿3,7xx

รายรับ       ออม         ผ่อน
฿41,500     ฿28,765     ฿12,000
[ calendar ]
```

- **Big number = รายจ่ายเดือนนี้:** the real total of the selected month's expense rounds (option A, as today). A round with no amount yet uses its rule's average and the number gets a `~` prefix (as the calendar captions do). Keep the paid/left bar.
- **3 tiles replace the 6.** Removed: จ่ายแล้ว (duplicated by the bar), ติดคน, บิลบัตร, รายการ count.
  - **รายรับ:** income rounds this month.
  - **ออม:** total of saving-type recurring rounds this month (planned amount).
  - **ผ่อน:** every installment round this month: house, car, repaying a person (e.g. partner), and card installments.
- ผ่อน is not part of รายจ่าย. Per the recurring model (2026-11-21..23), an installment's expense is counted on the purchase day, and each round is a debt repayment. So the two numbers never overlap.
- ผ่อน needs BE: card installments live in `debt_plans` (no reminder, no tx), so the app cannot sum them from recurring items. BE should return the month's installment total: debt-type repay rounds + `debt_plans` rounds, without double counting the card bill payment (จ่ายบิลบัตร).

## 4. Rules, not reminders; no alerts (agreed 2026-11-25)

The owner never wanted "reminder" or "alert". This reverses the 2026-11-22 rename in `recurring-reminders-plan.md`.

- **Name:** `rule` everywhere: DB, API, app. Not reminder, not บรรทัด / line. `recurring_reminders` → `recurring_rules`, `/reminders` → `/rules`, `reminder_id` → `rule_id` (new migration; 014 is committed).
- **Remove alerts completely:** `recurring_reminder_alerts`, `recurring_reminder_alert_sends`, the days-before / time job, and the "การเตือน" section in the forms.
- **Remove notify-only** (`notify_only`, action `notify`, the "แจ้งเตือนอย่างเดียว" toggle). The owner never asked for it. A rule always books money.
- **Per rule, 2 settings:**
  - **notify:** when the rule's round becomes due (needs action), send one noti. Timing uses the existing noti logic; nothing new to design.
  - **auto_accept:** book the round by itself on the day. Not allowed when the amount must be entered (`amount_mode = ask`): always off there.
  - An auto-accepted round still sends a noti if notify is on (it follows the switch).
- **Defaults in the main notification settings** (app settings only): `users.recurring_notify_default`, `users.recurring_auto_accept_default`. On a rule both fields are nullable bools: null = follow the default (changes when the default changes); true / false = the rule's own value.
- **Rule UI:** the same plain switches as the settings page. No "ตามค่าเริ่มต้น" text. An unset rule's switch shows the current default. Once the user flips it, the rule keeps its own value. There is no "back to default" control (owner: the default lives in settings, that's all).

## 5. Create page: per-rule fields out of the item (agreed 2026-11-25)

One recurring has 1..n rules, e.g. Netflix ฿500/month = rule 1 ฿300 from wallet A on the 4th + rule 2 ฿200 from wallet B on the 5th. Mock (old vs new): https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21

- **Item hero:** icon, name, description, and a read-only total per month summed from its rules. No amount, wallet or category in the hero.
- **Under the hero:** type (`SettingDropdownRow`, fixed after create), then the Rules list (+ add rule), then the note.
- **Category and tags belong to the rule**, not the item. Today rules already hold copies of the item's category / tags (migration 010); make the rule the owner and drop `recurrings.category_id` / `tag_ids`. A new rule starts with the first rule's category and tags. Types with no category (debt, transfer) hide the field.
- **Rule sheet** (opens from a rule row): pay from (wallet), category, tags, amount (fixed / ask each round), start / repeat / custom dates, notify switch, auto-accept switch (always off with ask), delete rule.
- Existing kit to reuse: `PpForgeDetailRow.pick` + `CategoryPicker.one` (category row), `DetailStacked` + `PickFrame` + `TagPicker.many` (tags, as on the budget page).

## 6. Principle: a rule = an automatic quick create (owner, 2026-11-25)

"Recurring is the tool that produces transactions, debts and savings automatically, so it must do what quick create does."

- A rule's money part IS the quick create form: same shell (`QuickCreateSheetShell`), same hero (amount, category | wallet), same transfer from → to, debt person, saving goal, tags, card installment row. Whatever quick create can make, a rule can make.
- The rule adds only: schedule (start / repeat / custom dates) and the 2 switches (notify, auto-accept).
- A due round already opens in quick create (skip / paid / link to existing). Rule setup and round confirm therefore look the same.
- **UI decision (owner, later the same day):** the rule sheet is NOT the quick create shell. It keeps its own layout (type row, amount card with fixed / ask, schedule, due switches, delete / done); only the category | wallet + tags card looks like quick create. "Can do what quick create does" is about capability, not the sheet's look.
- **Scope cut (owner):** the rule's card is only category | wallet (two tiles, no icons) + tags. No split (แบ่ง), no event, no ผูกกับ tabs, no note on the rule (the note lives on the recurring). Someone-else-pays (paid_by) is picked from the wallet tile ("คนจ่ายแทน" → a person).
- Mock (to be reworked in quick create style): https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21
- **Type belongs to the rule, not the recurring** (owner confirmed). Each rule picks its mode like quick create (รายการ: expense / income / transfer · หนี้ · ออม). This reverses "type fixed on the item" (2026-11-22/23).
  - Drop `recurrings.type` and its checks; the rule's own type / action decides the form.
  - The debt target (debt plan / person / institution / card) also moves from the item to the rule (it sits on the item today, `recurrings_debt_target`).
  - The item keeps only: icon, name, description, note, status.
  - List type chips / filters: an item matches if any of its rules has that type (it can show under more than one).

## 7. Debts run on recurring (owner, 2026-11-25)

"ต้องให้หนี้ใช้ recurring": installment rounds of every debt are produced by recurring rules, not by a separate debt-plan engine. Lead's reading of what follows (owner answered "debts must use recurring" to "option B?"):

- **A debt works with or without recurring (owner, 2026-11-25, after the "หน้าหนี้ (rule)" canvas https://claude.ai/artifact/QD9c1xrP3yJsvF2zgRhuVU):**
  - **Standalone (no rule):** the debt lives only on the debts page. The user pays by hand: car loan = next-installment card with [จ่ายงวดนี้] [แก้งวดนี้] [ข้าม]; card = [ชำระบัตร] (opens the same bill confirm sheet, not linked to a round). The page shows "Rules | 0 · ยังไม่มี rule" with [+ เพิ่ม rule จ่ายงวด] / [+ rule จ่ายบิล].
  - **With a rule (optional, added any time):** the debt owns the recurring; its rule produces the rounds, which show in "ต้องทำ" on the debt page and in the recurring list. Paying by hand is still allowed and is linked to the round.
  - Tapping a debt-owned recurring anywhere opens the debt page (หนี้สิน › …).
  - **Home rule (owner agreed):** anything with an installment plan lives on the debts page, whoever the creditor is (bank, card, person). So ผ่อนทีวี with แฟน is a plan page in debts (group 1), not a recurring page. A recurring with no plan (ค่าไฟ แฟนจ่ายแทน, Netflix) lives on the recurring page; its debt rows on the debts page link there.
  - **Person debt with a rule (owner example):** split meals with แฟน all month (each meal = a debt row), settle at month end. On แฟน's page (debts › บุคคล) add a rule: หนี้ · จ่ายคืน · กสิกร → แฟน · every month end · amount asked, prefilled with what is owed to แฟน at that moment (from the records; the user edits it, partial pay is fine). Owner of that recurring = the person, home = the person page.
  - **Engine (Lead default, owner did not pick):** (ก) one engine: every plan's installments are its recurring's rounds; "no rule" = rounds stay on the debts page only (no ต้องทำ / noti / wallet); adding a rule turns those on. `/debt-plans/{id}/pay` and `/skip` fold into the recurring round confirm / skip. To be checked with BE before building.
  - **Next:** redesign the debts pages to use the recurring pieces (owner: "ต้องมา redesign หน้าหนี้ให้ใช้ recurring"): base = the "หน้าหนี้ (rule)" canvas. Mock: https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21#page-debt (card / car, each without and with a rule).
- **Card installment = option A (owner corrected B, 2026-11-25):** buy a ฿40,000 computer on the card → the card shows ฿40,000 of credit used on the purchase day (full expense + full card debt that day). Money leaves the bank account only when the card bill is paid (end of the month, by the bill amount, which includes that month's installment round). So a card installment plan stays a schedule with no rule of its own; the only recurring is the card's bill payment (transfer bank → card, owned by the card). Option B (expense / card debt growing round by round) is rejected. Owner, exact words: the purchase is the full ฿40,000 on the card via quick create, NOT a recurring; it creates the full ฿40,000 debt; the recurring pays by the bill. Reports / budgets count the full ฿40,000 in the purchase month.
- **Worked example (owner, 2026-11-25), statement day 30, pay by the 15th:**
  1. Buy a computer ฿40,000 on KTC (quick create, ผ่อน 10 × ฿4,000 at 0%): expense ฿40,000, KTC debt +฿40,000. The plan bills ฿4,000 at each statement day.
  2. Electricity ฿1,000 on KTC on the 25th: expense ฿1,000, KTC debt +฿1,000 (dated the 25th, as the card app shows it).
  3. Statement on the 30th: bill = ฿4,000 (round 1) + ฿1,000 (this cycle's spending) = ฿5,000. KTC debt ฿41,000 = ฿5,000 billed + ฿36,000 not billed yet.
  4. Recurring "จ่ายบิล KTC" (owned by the card): rule = transfer bank → KTC, amount asked each round, prefilled from the closed bill (฿5,000), round date = statement day 30. On the 30th it shows in รอจัดการ with ฿5,000; the user checks it against the bank, then confirms → transfer ฿5,000, KTC debt ฿41,000 → ฿36,000.
  5. Not paying this round → skip it. Paid some other way → make the transfer in quick create and pick the round in its existing "รายการประจำ" row (`RecurringLinkRow` / `recurring_link.dart`: links the tx to the occurrence, asks "สลับ?" if the round already has one), or link an existing tx from the round's sheet ("ผูกกับรายการที่มีอยู่"). Either closes the round without a second transfer. A different amount (e.g. the minimum) is typed over the prefill; the rest stays as card debt.
- **Card bill round, confirm sheet (owner, 2026-11-25):**
  - Two amounts: **ยอดบิลจริง** (prefilled from what was recorded, e.g. ฿5,000; the user types the bank's figure) and **จ่ายรอบนี้** (defaults to the bill; may be less, e.g. the minimum).
  - Bill ≠ recorded (e.g. ฿5,350 vs ฿5,000): show "ต่างจากที่บันทึกไว้ ฿350" and **ask**, never auto-book: [ลงส่วนต่างเลย] with a category pick of อื่นๆ (default, fix later) or ดอกเบี้ย (system INTEREST_PAID), or [ไปเพิ่มรายการเอง], or [ไม่ต้อง]. "ลงส่วนต่าง" books an expense of ฿350 on the card dated the statement day (card debt +฿350), then the transfer pays the bill.
  - Card interest after a partial payment goes through the same question (pick ดอกเบี้ย). Nothing is booked automatically.
  - The transfer's date = the real day it is paid (defaults to the day of confirming, editable), not the statement day.
- Loans that are not on a card (car, house, partner): their rounds still come from the plan's recurring rule (money leaves the wallet each round).
- Recurring type list (tracking / filter only, no effect on rules): บิล · Subscription · ผ่อน · บัตรเครดิต (card bill payment) · หนี้คน · รายรับ · ออม · อื่นๆ (fixed system list; owner did not object).
- The hero "ผ่อน" tile: this month's rounds of the debt rules + this month's card installment rounds from `debt_plans` (no rule), so BE still sends a total for the card part.
- Conditions (Lead, owner did not object):
  1. (Void for cards under option A: the card balance already holds the full amount.)
  2. Rule amount gets a third mode **follow plan** (each round's principal / interest from the plan's schedule), besides fixed / ask.
  3. Closing a plan or paying it off early ends its recurring.
- Still open: loans with interest (car, house): how the purchase / loan start is booked under this model.

## 8. Recurring = a shared service; the recurring page = the hub (owner, 2026-11-25)

Many pages use recurring: wallet, debts, and in fact every page. It means "create entries automatically". The recurring page is the hub that holds all of them.

- Each page that needs automation creates a recurring **pre-filled for its context** (wallet page: card bill / auto transfer; debts page: a plan's rounds; saving goal: monthly saving; …). There is one engine and one rule form (quick create + schedule + 2 switches).
- Each such page shows **its own** recurrings / next rounds (filtered by the linked wallet / plan / goal / person) and links to the recurring page.
- The recurring page shows **everything**, from every source, with the type filters (§7).
- A due round is confirmed with the same quick create wherever it shows (recurring page, debts page, wallet page, ต้องจัดการ).
- **Standalone vs owned** (owner): a recurring made on the recurring page (Netflix) is standalone; tapping it opens the recurring detail. A recurring made for another record (a debt plan's rounds, a goal's saving, a card's bill) is **owned** by that record; tapping it anywhere, the recurring page included, opens **the owner's detail page** (cross-tab via openPage). Its rules are edited there, in the shared box.
  - Owner = an explicit link set at creation (`owner_type` + id, or the existing `debt_plan_id` / goal / wallet FK). Using a wallet in a rule does NOT make the wallet its owner (Netflix from wallet A stays standalone).
- Needs: an API filter by linked entity (wallet, debt plan, goal, contact), and one shared "auto entries" box widget for entity pages (list + "ตั้งอัตโนมัติ" button).

## Open / to discuss next

- Exact labels for the big number and the tiles.
- BE contract for the ผ่อน total (endpoint / field).
- Anything the owner adds in the next talk.
