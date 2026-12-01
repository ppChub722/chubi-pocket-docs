# STATUS — read this first (rewritten, not appended)

_Last updated: 2026-12-01 (0.4.4-1 release). Test server = ppForge VPS (`ssh ppforge`, Admin@143.14.147.249); the owner's test (2026-11-21: no real data)._

## On the test server now
- **0.4.4-1 released 2026-12-01** (`team/releases/0.4.4-1.md`): app-only artboard pass for debts / recurring; APK build **283**, gate MIN 280 / LATEST 283; BE `ffd6ce6` redeployed (no code change), DB still migration 15; core `v0.1.8`. Tags `v0.4.4-1` in be / app / docs.
- **0.4.4 released 2026-11-27** (`team/releases/0.4.4.md`): BE `c84ab7b`, DB at **migration 15**, APK build **280** (Firebase 2280), gate **MIN = LATEST = 280**. Tags `v0.4.4` in be / app / docs, all pushed; core `v0.1.7` (package `ppforge_core`).
- Recurring = recurrings → rules → rounds; rules show on every page they touch (spec `now/briefs/recurring-debts-spec.md`, module docs §R in 11 / 12). Debts: person / institution (debt plans, recalc on ask) / card (bill confirm books the difference on ask).
- Since 2026-11-13 the app runs on the generic kit `ppforge-core` (package `ppforge_core` since 0.4.4; `PpForge*` names) and signs with its own release key (Telegram login needs it; `ops/apk-testing.md`).

## Shipped 2026-11-17 (Lead session)
- **One bill page** `/bills/:id` (app `0b53c0a`, be `9847081`): a paper (split bill or event bill) opens ONE page from everywhere — event rows / ⤓, bill notices, a debt's "มาจาก". With my tx of it = that tx's page; none yet = the same page without my part, booked with "ลงรายการของฉันเลย" / "จดหนี้บิลนี้เลย" (shown while viewing too). The event is its own card in the event's colour ("เพิ่มในอีเวนต์" when none). A person's name in the bill opens their debts. A booked payback opens my repayment's page; debts / repayments from an event show a read-only event card. Unbooked paybacks still open the quick create sheet (moved to the 0.4.3 debts work).
- Centre button: spinner only while loading, swaps fade (app `e095448`, another session's work, shipped together).
- Rule: debts / repayments link to an event only from the event's side, never undone there (delete instead).

## Now
- 0.4.4-1 is out; no known gaps from the rework (DebtsMain rule chips shipped; the Person board's ที่จะมา list is stale, the spec removed it). The local folder is still `pp-forge-core` (remote = `ppforge-core`).
- The owner's local dev DB is at migration 14: `migrate up` once (015).

## Housekeeping / known gaps
- Local test DB lacks migration 075+ → Go DB tests skip silently (BE session step 0).
- `POST /personal-debts/{id}/unlink-paper` goes in 0.4.3 (one-way event rule).
- 0.4.2-4 chatbot leftovers (pending page for the new row kinds, `CHATBOT_SAVE=true`, auto submit …): `now/briefs/0.4.2-chatbot.md`; the previous STATUS (git `fe49c8f`) lists them in full.
- VPS migration plan: only when the owner asks.
