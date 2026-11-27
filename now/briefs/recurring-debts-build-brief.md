# Recurring + debts rework — build brief

Handoff from the Lead (design talk with the owner, 2026-11-25 … 27) to the session that builds it. Plan finished 2026-11-27 after a code + mock survey.

## Read first, in this order

1. **The spec (the truth):** `now/briefs/recurring-debts-spec.md`. If anything below or in older files disagrees, the spec wins.
2. **The mock (the only one):** https://claude.ai/artifact/Q9XHhXcUL7MVv1rjYJvD21. Every board has sticky notes with the exact widget / file:line to reuse; notes that disagree with the spec are stale (listed in the survey). Pages:
   | Canvas page | Boards |
   |---|---|
   | หน้าสร้าง + rule | Old (current form) · Main (create) · RuleSheet (rule page) · RuleSheetPaused · RuleVariants (every rule kind + what it books) |
   | หน้า detail | DetailOld · DetailNew |
   | หนี้ / บัตร | CardNoRule · CardNew · CarNoRule · PlanNew · BillSheet · AutoBox · DebtsMain · Person |
   | หน้ารายการประจำ (list) | ListPage · ListDay · ListRange · NotifSettings |
   | แผ่นทำซ้ำ (picker) | RepeatOld (reference only) · RepeatB1 / B2 / B4 / B5 (month / week / year / day) · RepeatB3 (pick dates) · RepeatRows (schedule card examples) |
   | rule อยู่ได้ทุกที่ | WalletKbank · GoalTrip · RuleFromGoal |
3. **The survey:** `now/briefs/recurring-debts-survey.md` — what the code does today, what to keep / rewrite / add, and the mock check.
4. Do **not** build from `recurring-reminders-plan.md` or `recurring-home-hero-calendar.md`; they are history with reversed decisions.

## Working rules

- Talk to the owner directly. **No commit, push, tag or deploy without his explicit go.**
- Tests: run the tests of what changed and fix own failures without asking (owner 2026-11-27); failures-only output as in `chubi-pocket-app/CLAUDE.md`. Go DB tests need `TEST_DATABASE_URL`.
- Migrations: 014 is the last committed one; schema changes go in **new** numbered files (015+), never edit old ones. VPS data is not real; no data-preserving conversion beyond what keeps the owner's test DB migrating.
- UI is not done until checked side by side with its artboard.
- Generic kit changes go to `pp-forge-core` (tag + bump in the app), not the app.
- English in code, comments, commits, docs; Thai only in `app_th.arb`.
- Worktrees (cut from main 2026-11-27; the main checkouts are shared):
  | Repo | Branch | Worktree |
  |---|---|---|
  | BE | `feat/recurring-rules` (from `86a06cf`) | `C:/chubi-wt/recurring-be` |
  | app | `feat/recurring-home` (ff to `a648485`) | `C:/chubi-wt/recurring-home` |
  | core | `feat/calendar-range` (from `d0a0e0a`) | `C:/chubi-wt/core-calendar` |
- The API change breaks old apps: the release ships BE + app together with `MIN_APP_BUILD` = the new build.

## Phases

### P1 — BE (`C:/chubi-wt/recurring-be`)

1. **Migration 015**
   - Rename `recurring_reminders` → `recurring_rules` (constraints, indexes); `recurring_items.recurring_reminder_id` → `recurring_rule_id`; `repays_reminder_id` → `repays_rule_id`; pending draft JSON key `recurring_reminder_id` → `recurring_rule_id`.
   - Rules own their money fields: they already carry type, category, tags, goal, contact / person, direction (copied today by `itemToLine`); add `institution_id`, `debt_plan_id` (+ indexes on `account_id`, `to_account_id`, `goal_id`, `contact_id`, `institution_id`, `debt_plan_id`). A card bill = a transfer rule with `to_account_id` = the card.
   - `recurrings`: drop `type`, `category_id`, `tag_ids`, `goal_id`, `counterparty_*`, `debt_direction`, `debt_plan_id`, `recurrings_debt_target`; status active / paused / archived; add `tracking_type` (bill / subscription / installment / credit_card / person_debt / income / saving / other).
   - Rules: `auto_create` → `auto_accept` nullable; add `notify` nullable; drop `notify_only`, `ending_notified`, name / description / note / icon (a rule shows "Rule n" and its category icon; round names come from the recurring).
   - Drop `recurring_reminder_alerts`, `recurring_reminder_alert_sends`; notification type check without `recurring_due_soon`, `recurring_auto_created`, `recurring_ending` (delete those rows).
   - `users.recurring_notify_default` (default true), `users.recurring_auto_accept_default` (default false).
   - Repeat model: monthly `month_days int[]` (with a last-day value) replacing the single `month_day`; yearly `months int[]` + days. Keep nth weekday in the model.
2. **Repeat engine** (`shared/recurrence`): several days per month, several months × days per year, last day; saving goals keep working. Tests.
3. **Rule model + engine**: drop the item → line copy; the engine reads rule columns (plan from `rule.debt_plan_id`, institution from the rule). Amount modes: fixed · ask · schedule (plan) · follow (`repays_rule_id`). Auto-accept only with a known amount, never with ask. Ends shown, not stored: saving stops at the goal, repayment stops when nothing is owed (existing `goal_inactive` / `no_balance` pauses).
4. **Notifications**: `DueCheck` sends the `recurring_due` notice only for rules whose resolved `notify` is on (rule value, else the user default); auto-accepted rounds notify the same way; remove the alerts job (`cmd/api/main.go:683`), `endingOf`, the auto-created notice.
5. **Rounds**: card bill prefill = cycle spending + billed installments (`cardBillPrefill`, exists); person ask prefill = net balance only when it is that person's only rule, else a hint (`prefill_hint`); loan rounds = principal + interest (`payPlanRoundTx`, exists); `EditInstallment` gets `recalc_rest` (rebuild the remaining rounds from the real remaining principal; the app asks first); closing a plan pauses its rules; loan start per `origin` (spec §2.2).
6. **API**: `/recurring/{id}/rules…` replaces `/reminders…`; `GET /recurring-rules?account_id=&to_account_id=&goal_id=&contact_id=&institution_id=&debt_plan_id=` (rules with their recurring's name, grouped by recurring); create a rule into an existing recurring or with `new_recurring: {name, …}`; `POST /recurring` takes `rules[]`; recurring list: `tracking_type` filter, `related` flag + chips (goal / contact / institution / plan / transfer into a card), month totals (expense with `~`, income, saving, installments), day / range rounds; debt pages: person totals (debts, payments, net), card / plan rules box; user defaults in the settings API. Remove `/recurring-items` legacy routes if no client uses them.
7. **Outside the module**: budgets, dashboard, personal_debts (`checkRecurringTx`, counterparty page), notifications, chatbot, accounts delete, institutions, me — follow the rename and the rule-owned columns.
8. Update `internal/apidoc/openapi.yaml` and `now/briefs/debts-api-contract.md`. Go tests green.

### P2 — kit (`C:/chubi-wt/core-calendar`)
- `MonthCalendar`: range select (first tap = a day, second = a range, tap again / clear) and multi-select (pick dates, until-date). Tag, then bump in the app.

### P3 — app (`C:/chubi-wt/recurring-home`), each against its board
1. Data layer: models + repository for the new API (rules, tracking type, defaults); recurrence model with month days / months.
2. Repeat sheet (`AppRecurrenceSheet`, keep `simple` for budgets / goals): RepeatB1–B5, RepeatB3, RepeatRows.
3. Rule page (routes `/recurring/:id/rules/new`, `/recurring/:id/rules/:ruleId`, draft mode for an unsaved recurring): RuleSheet, RuleSheetPaused, RuleVariants, RuleFromGoal ("อยู่ในรายการประจำ" row).
4. Create page: Main. Detail page: DetailNew. Both replace `recurring_detail_page.dart`.
5. List page: ListPage, ListDay, ListRange (replaces `recurring_home_page.dart` tabs).
6. Rules box on wallet / goal / debt pages (one widget): WalletKbank, GoalTrip, AutoBox; debt pages: DebtsMain, Person, CardNoRule / CardNew, CarNoRule / PlanNew (recalc question after editing a round); card bill confirm sheet: BillSheet.
7. Notification settings row (NotifSettings); remove every reminder / alert / notify-only UI; quick create `RecurringLinkRow` on rules.

### P4 — wrap-up
- l10n, tests for what changed, hub pages that demo removed widgets, module docs (`modules/11-scheduled-transactions.md`, `modules/12-personal-debts.md`) rewritten to the new model.

## Out of scope
- Split / event in rules; "nth weekday" monthly on screen (kept in the model); days-before alerts; a pattern + extra dates in one rule (use two rules).

## Report
- When a phase is done: what changed, what was checked, what is left — to the owner. Nothing is committed until he says so.
