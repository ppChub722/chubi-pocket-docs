# STATUS — read this first (rewritten, not appended)

_Last updated: 2026-11-27 (recurring + debts build session)._ _Was 2026-11-24 (Lead). Test server = ppForge VPS (`ssh ppforge`, Admin@143.14.147.249); the owner's test (2026-11-21: no real data)._

## On the test server now
- **0.4.3 released 2026-11-24** (`team/releases/0.4.3.md`): BE `86a06cf`, DB at **migration 14**, APK build **273** (Firebase 2273), gate **MIN = LATEST = 273**. Tags `v0.4.3` in be / app / docs, all pushed.
- Recurring = items with reminders (5 fixed types); debts in 3 kinds with debt plans (interest posting, card summaries). Plan + what is left: `now/briefs/recurring-reminders-plan.md` §7.
- Since 2026-11-13 the app runs on `pp-forge-core` (generic kit, `PpForge*` names) and signs with its own release key (Telegram login needs it; `ops/apk-testing.md`).

## Shipped 2026-11-17 (Lead session)
- **One bill page** `/bills/:id` (app `0b53c0a`, be `9847081`): a paper (split bill or event bill) opens ONE page from everywhere — event rows / ⤓, bill notices, a debt's "มาจาก". With my tx of it = that tx's page; none yet = the same page without my part, booked with "ลงรายการของฉันเลย" / "จดหนี้บิลนี้เลย" (shown while viewing too). The event is its own card in the event's colour ("เพิ่มในอีเวนต์" when none). A person's name in the bill opens their debts. A booked payback opens my repayment's page; debts / repayments from an event show a read-only event card. Unbooked paybacks still open the quick create sheet (moved to the 0.4.3 debts work).
- Centre button: spinner only while loading, swaps fade (app `e095448`, another session's work, shipped together).
- Rule: debts / repayments link to an event only from the event's side, never undone there (delete instead).

## Now
- **Recurring + debts rework: built and in main, NOT released** (2026-11-27). BE `911e595` (migration **015**), app `1db7a29`, core **v0.1.6** (calendar range); then the kit rename: package `ppforge_core`, repo `ppforge-core`, core **v0.1.7**, app `7eb8e4f`; sheet drag also in main (core **v0.1.5**, app `c99b877`). Release still needs: version bump + tags, deploy BE + migration 015, APK, **MIN_APP_BUILD = LATEST** (breaking API). Spec (truth): `now/briefs/recurring-debts-spec.md` · brief / survey beside it · module docs §R in `modules/11` + `12`. Known gaps: Person page "ที่จะมา" list of rule rounds; DebtsMain "rule ✓" marks. The local folder is still `pp-forge-core` (git remote points at `ppforge-core`).
- 0.4.3 is out. Next: whatever the owner picks; the owner may still tweak the 0.4.3 screens (choices taken without him: skip = move to the end; recurring hero tiles = one ติดคน + one บิลบัตร; note after ที่ผ่านมา).
- The owner's local dev DB needs a reset + migrate once (old 010–013).

## Housekeeping / known gaps
- Local test DB lacks migration 075+ → Go DB tests skip silently (BE session step 0).
- `POST /personal-debts/{id}/unlink-paper` goes in 0.4.3 (one-way event rule).
- 0.4.2-4 chatbot leftovers (pending page for the new row kinds, `CHATBOT_SAVE=true`, auto submit …): `now/briefs/0.4.2-chatbot.md`; the previous STATUS (git `fe49c8f`) lists them in full.
- VPS migration plan: only when the owner asks.
