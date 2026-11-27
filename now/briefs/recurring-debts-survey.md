# Recurring + debts rework — code survey

Survey of the code as it stands before the build (2026-11-27). Branches: BE `feat/recurring-rules` (`C:/chubi-wt/recurring-be`, from `86a06cf` / v0.4.3), app `feat/recurring-home` (`C:/chubi-wt/recurring-home`, fast-forwarded to `a648485`), core `feat/calendar-range` (`C:/chubi-wt/core-calendar`, from `d0a0e0a` / v0.1.4). Read with `recurring-debts-build-brief.md` and the spec.

## BE

### Schema now (after migration 014)
- `recurrings` (item): name, description, note, icon_code, **type** (expense / income / transfer / saving / debt), **category_id, tag_ids, goal_id**, status (active / paused / archived / **done**), **counterparty_contact_id, counterparty_person_name, counterparty_institution_id, counterparty_account_id (card), debt_direction, debt_plan_id**; check `recurrings_debt_target`.
- `recurring_reminders` (rule; was `recurring_rules` before 010): already carries its own type, amount, amount_mode, account_id, to_account_id, category_id, tag_ids, goal_id, contact_id, person_name, debt_kind, debt_direction, paid_by_*, repays_reminder_id, the schedule (freq, interval_n, weekdays, monthly_mode, month_day, month_nth, month_weekday, dates, start/end, total_count, generated_until, gaps), status, pause fields, **auto_create**, auto_created_until, due_notified_until, ending_notified, notify_only, kind, trial_until, tracked_from, zero_rounds, name / description / note / icon_code. No `institution_id`, no `debt_plan_id`.
- `recurring_items` = rounds (`recurring_reminder_id`, slot, draft jsonb, links to tx / saving entry / debt entry, archived = skipped, cleared_at = paid w/o tx).
- `recurring_reminder_alerts`, `recurring_reminder_alert_sends` (012), `recurring_due_checks`.
- `personal_debts.recurring_id`, `personal_debts.debt_plan_id`; `debt_plans` + `debt_installments` (011).
- `pending_transactions.draft->recurring_reminder_id` (JSON key).

### How the engine works now
- The item is the source; `itemToLine` (`recurring/item.go:279`) **copies** name, icon, type, kind, category, tags, goal, counterparty, direction onto every reminder; the round engine reads the reminder only. New model = drop the copy, the rule owns those columns.
- `Rule.Kind` (subscription / installment / income / reminder / saving / debt) is derived (`lineKind`) and still steers the engine (`kinds.go`).
- `Rule.action()` (`item.go:97`): notify · paid_by · repay_paid_by · repay / collect · type.
- Card bill = item type debt + `counterparty_account_id` → rule becomes a transfer into the card (`isCardBill`).
- Plan item = `recurrings.debt_plan_id`; `planOfReminder` reads it from the item → must read the rule.
- `DueCheck` (`service.go:93`, runs from `/sync` daily + after writes): resume no-balance · notify-only close · repayment rounds (K5) · **overdue limit pauses a rule at a 4th due round** · `autoCreate` (`slot.go:226`, per `auto_create`) · `newlyDue` count → ONE grouped `recurring_due` notice per check (not per rule switch) · `recurring_auto_created` notice · `recurring_ending` notice.
- Alerts job: `StartAlertJob` wired in `cmd/api/main.go:683` (`reminders.go`).
- Card bill: `cardBill` (`card_summary.go:93`) already = cycle spending (minus plan purchases) + installments due in cycle; `cardBillPrefill` = total − paid since the statement.
- Plan rounds: `payPlanRoundTx` (`plan.go:1074`) already books principal as a repayment + interest as INTEREST_PAID / RECEIVED from the wallet. `EditInstallment` (`plan.go:809`) edits one installment only — **no recalculation of the rest** (new).
- Person net: `shared.DebtLedgerSQL` / `DebtSignedSQL` already sum signed rows per counterparty key (net). `owedFor` / `plannedDebtAmount` (`debt_kind.go`) use the net for ask prefill.
- Repeat model (`shared/recurrence/recurrence.go`): monthly = ONE day (`month_day`) or nth weekday; yearly = the start date's day + month only. Needs: month days set (+ last day), months set + days. Shared with `saving_goals` (handler, plan).

### API now
- Routes in `cmd/api/main.go:578-634`: `/recurring`, `/recurring/:id/reminders/:reminder_id/...` (pause, resume, archive, restore, extend, occurrences/:slot/{confirm, skip, restore, mark-paid, unmark-paid, link, unlink}), `/recurring/:id/occurrences/*-ready`, `/recurring/occurrences/bulk`, `/debt-plans/...`, legacy `/recurring-items/...`, card summaries.
- JSON: `reminders`, `reminders_count`, `recurring_reminder_id`, `repays_reminder_id`, `auto_create`, `alerts`, `notify_only`, `add_reminder`.

### Outside the recurring module (rename / model touch)
- `budgets/count.go:49`, `budgets/service.go:315`, `budgets/model.go:246` (`recurring_reminder_id` JSON).
- `dashboard/store.go:40,66`, `dashboard/model.go:106`.
- `notifications/model.go:14-17` (types), `notifications/recurring.go` (due / auto-created / due-soon payloads).
- `personal_debts/book.go:305-380` (`checkRecurringTx` reads the item's counterparty / plan), `personal_debts/counterparty.go` (counterparty page lists recurring items).
- `chatbot/*` (via `recurring.ChatRules`, `PickSlot`, `LinkNext`), `cmd/api/chatbot_try.go`.
- `accounts/delete.go`, `institutions/institutions.go`, `me/archived.go`, `me/me.go`, `saving_goals` (recurrence).
- Notification settings: `notification_settings` (muted_types + `auto_accept_*` columns); no recurring default columns yet.
- API doc: `internal/apidoc/openapi.yaml` (26 `reminders` hits). Tests touching recurring / debts: 45 Go test files.

## pp-forge-core
- `MonthCalendar` (`lib/src/organisms/month_calendar.dart`, 266 lines): one `selected` day + `onSelect`, dots / captions / edges per day, `showStepper`. No range, no multi-select. Used by the app's recurring home and hub only.

## App
- Recurring feature ≈ 9.5k lines: `features/recurring/` (domain `recurring.dart` 982, `recurring_page.dart`, `recurring_item.dart`; repo `recurring_repository.dart` calls `/recurring/$id/reminders...` and `recurring_reminder_id`), pages `recurring_home_page.dart` (1061, tabs overview / calendar) and `recurring_detail_page.dart` (2551: view + edit + create in one page; routes `/recurring/new`, `/recurring/:id`, `/recurring/:id/settings`), `recurring_reminders_form.dart`, `recurring_plan_form.dart`, `recurring_picker.dart`, `occurrence_actions.dart`, `due_boxes.dart`, `recurring_rows.dart`.
- Shared UI `ui/domain/recurring/` (≈2.6k): `recurrence_sheet.dart` (`AppRecurrenceSheet.show(initial, simple, showEnd, title)` — used by budgets `budget_detail_page.dart:295` (simple = period), goals `saving_goal_detail_page.dart:1277`, recurring detail `:627`), `recurrence_rule.dart` (app-side `RecurrenceRule` model: monthly = one day or nth weekday), `recurrence_choices.dart`, `recurrence_text.dart`, occurrence row / tile / sheet / chain, `recurring_item_card.dart`, `recurring_item_sections.dart`, `due_card.dart`.
- Debts feature ≈ 4.4k: `personal_debts_page.dart`, `debt_person_page.dart` (lists the counterparty's recurring items, "add recurring" → `/recurring/new?kind=debt`), `card_debt_page.dart` (one `recurringId` per card), `debt_plan_page.dart`, `new_debt_plan_page.dart`, `debt_ledger.dart`, `debt_counterparty.dart`.
- Other pages with recurring: goal page `_recurring` box (`saving_goal_detail_page.dart:1132`, filters the directory by goal, add → `/recurring/new?kind=saving&goal=`); wallet page shows a preview count only (`account_detail_page.dart:570`); budgets (period sheet + rule counts); home dashboard; notifications (tile, actions, settings page rows `recurring_due / _due_soon / _ending / _auto_created` at `notification_settings_page.dart:90-105`).
- Quick create: `RecurringLinkRow` (`ui/domain/transactions/split_event_section.dart:281`), `features/transactions/presentation/widgets/recurring_link.dart`, `draft_form.dart`, `quick_create_sheet.dart`, `link_section.dart`.
- Hub pages still demo recurring widgets (`hub/pages/domain_recurring_page.dart`, `domain_budgets_page.dart`, `hub_registry.dart`).
- Tests touching recurring / debts: 54 files under `test/`.

## Reuse vs rewrite
- Keep (adapt): round engine (occ / slot / store / link / bulk), plan maths + `payPlanRoundTx`, card bill maths, debt ledger net, `recurrence` package (extend), `AppRecurrenceSheet` entry point (body rewritten), occurrence widgets, `TxListRow`, `RecurringLinkRow`.
- Rewrite: item ⇄ reminder split (`item.go`, `item_service.go`, `item_model.go`: rule becomes the source), notifications part of `DueCheck`, alerts (`reminders.go`, job) removed, every recurring page in the app (home, create, rule, detail), debts pages' recurring blocks, goal / wallet rule boxes.
- New: month-days / months sets in the repeat model, loan recalculation after a corrected round, rules list filters + "related" flag, `new_recurring` on rule create, user defaults, `MonthCalendar` range + multi-select, card bill confirm sheet.

## Mock check (all 6 pages, 29 boards, read 2026-11-27)
Matches the spec except:
- Stale sticky notes: `refs` (create page) still names `recurring-home-hero-calendar.md` as the truth and branch base `1d99e30`; `lnote` (list page) keeps `recurring_auto_created` / `recurring_ending` as notify rows — the `NotifSettings` board and the spec remove them. `CarNoRule` / `PlanNew` say a corrected round recalculates the rest by itself — owner 2026-11-27: ask "คำนวณงวดที่เหลือใหม่ไหม" and warn it overwrites the rest.
- Repeat sheet: spec says 3 numbered sections; the final boards (`rbnote`) say section labels without numbers.
- Rule ends not in the spec: "ถึงเป้า" (saving to a goal) and "จนหมดหนี้" (debt repayment) in `RuleVariants` / `RuleFromGoal`. The engine already pauses on `goal_inactive` / `no_balance`.
- Amount: saving = fixed only; plan = "ตามตารางแผน"; repay_paid_by = "ตามงวดล่าสุดของ rule 1" (text, no fixed / ask switch); ask = expense, transfer (card bill) and a person repayment.
- Card bill rule day = the statement day (cycle end); its sheet's date = the real pay date. Closing a plan stops its rule too.
- Create page shows Rules before the recurring is saved → the rule page must work on an unsaved draft.
- Not read yet: the debts look canvas https://claude.ai/artifact/QD9c1xrP3yJsvF2zgRhuVU (hero style of the debt pages).
- Mock RepeatB1 / RepeatRows say "วันที่ 8, 16, 25 · 10 ครั้ง → ครั้งสุดท้าย 25 มี.ค. 2027"; counted by hand (Dec ×3, Jan ×3, Feb ×3, then 8 Mar) the 10th round is **8 มี.ค. 2027**. The engine is right (test `TestMultiDays`); the app shows what the engine says.

## P1 done (2026-11-27)
- BE `feat/recurring-rules`: migration 015 (+ trigger dropping a recurring left with no rule), repeat engine (month days / months), rules own their target, `/recurring/{id}/rules`, `/recurring-rules` (list by columns, create from a page), defaults + notify per rule, ask prefill rule, `recalc_rest`, plan close / delete, hero month figures, openapi + `debts-api-contract.md` §0.
- Checked: migration up → down → up on a copy of the local DB (23 recurrings / 23 rules / 64 rounds kept); full `go test ./...` on that copy: green except tests that also fail on `main` (auth TestPasswordlessAccount, connections ×3, telegram ×2, chatbot save ×2) and chatbot TestIconEmojiCoversAppIcons (reads the app repo by a relative path the worktree breaks).
- Query budgets raised with reason: recurring list 12 → 15 (hero month 2 + defaults 1), first sync 31 → 32.
