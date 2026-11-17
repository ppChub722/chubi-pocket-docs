# STATUS — read this first (rewritten, not appended)

_Last updated: 2026-11-17 (Lead). Test server = ppForge VPS (`ssh ppforge`, Admin@143.14.147.249); not "production" until 1.0, but the data is real._

## On the test server now
- **BE `9847081`** (deployed 2026-11-17 with `scripts/deploy.sh --skip-apk`; backup `chubi_pocket-20261117-1342.dump.gz`; no new migration, DB at **migration 8**). Includes `1bbc058` (reading a booked bill looped until timeout) and `GET /bills/{id}`.
- **APK build 268** (Firebase 2268, firsttester, app `e095448`). Gate unchanged: **MIN = LATEST = 229** (builds 262–268 went out without a gate change).
- Since 2026-11-13 the app runs on `pp-forge-core` (generic kit, `PpForge*` names) and signs with its own release key (Telegram login needs it; `ops/apk-testing.md`).

## Shipped 2026-11-17 (Lead session)
- **One bill page** `/bills/:id` (app `0b53c0a`, be `9847081`): a paper (split bill or event bill) opens ONE page from everywhere — event rows / ⤓, bill notices, a debt's "มาจาก". With my tx of it = that tx's page; none yet = the same page without my part, booked with "ลงรายการของฉันเลย" / "จดหนี้บิลนี้เลย" (shown while viewing too). The event is its own card in the event's colour ("เพิ่มในอีเวนต์" when none). A person's name in the bill opens their debts. A booked payback opens my repayment's page; debts / repayments from an event show a read-only event card. Unbooked paybacks still open the quick create sheet (moved to the 0.4.3 debts work).
- Centre button: spinner only while loading, swaps fade (app `e095448`, another session's work, shipped together).
- Rule: debts / repayments link to an event only from the event's side, never undone there (delete instead).

## Now: 0.4.3 — debts + recurring redesign (in progress)
- Plan **v4**: `now/briefs/debts-hub-plan.md` (model, tables, cases, pages, build steps). API contract: `now/briefs/debts-api-contract.md`. Mockups + flow map with the real screens: https://claude.ai/artifact/1QJGapaSz5amUwL3SkiKtd (canvas pages "หนี้", "Split · เส้นทาง").
- Model in short: debts belong to the counterparty (contact / name / institution); general debts vs debts tied to a recurring item; balance counts only what happened; no allocation / FIFO; ticks apart from money. New tables `institutions`, `recurrings` (one recurring item; `recurring_rules` become its lines, wallet OR person-paid), `debt_installments`; `personal_debts.recurring_id`; rename `rule_id` → `recurring_rule_id`.
- **Two sessions started 2026-11-17 by the owner, in parallel on `feat/debts-043`**: BE (migrations 9–12 + API) and FE (plan E first, then the pages). One release: BE + app + MIN_APP_BUILD together; the Lead rehearses the migration on a prod snapshot first.

## Not pushed (local only)
- be: `1bbc058`, `9847081` · app: `1d5a66e`, `0b53c0a`, `e095448` · docs: several (debts plan v3 → v4, contract, this file). Push waits for the owner.

## Housekeeping / known gaps
- Local test DB lacks migration 075+ → Go DB tests skip silently (BE session step 0).
- `POST /personal-debts/{id}/unlink-paper` goes in 0.4.3 (one-way event rule).
- No version bump / tag since `v0.4.2-4` (pubspec still `0.4.2-4+229`); the next tag is the 0.4.3 release.
- 0.4.2-4 chatbot leftovers (pending page for the new row kinds, `CHATBOT_SAVE=true`, auto submit …): `now/briefs/0.4.2-chatbot.md`; the previous STATUS (git `fe49c8f`) lists them in full.
- VPS migration plan: only when the owner asks.
