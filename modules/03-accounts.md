# 03 — Accounts

Financial accounts — the places money lives. Cash wallets, bank accounts, e-wallets, credit cards, and pay-later services. Every transaction debits or credits an account; the account's balance is always the sum of its transactions (cached for fast reads).

This module owns the `accounts` table. Transactions (which update account balances) are specified in [`04-transactions.md`](04-transactions.md). The contract: **`accounts.balance` is a cache of `SUM(transactions)`, maintained atomically on every transaction write.** No other path mutates balance.

**Loans** and **savings** are not separate account types — see [§3.11](#311-loans-and-savings-are-not-account-types).

Global conventions (base URL, error envelope, data types, HTTP verbs) are in [`overview.md`](README.md).

---

> **2026-11-13 — settings + members at create** (owner). `POST /accounts` also takes `report_scope` (`none|own|all`, default `all`: the creator's own scope) and `invite_contact_ids` (linked contacts, max 50, unique). The invites run in the create's transaction, like `POST /accounts/:id/members` per contact (pending, or joined at once with the invitee's auto-accept), so one bad contact fails the whole create (404 `CONTACT_NOT_FOUND`, 409 `CONTACT_ARCHIVED`, 422 `CONTACT_NOT_LINKED`, 409 `USER_ALREADY_MEMBER` for a contact linked to the caller). Two contacts linked to the same user get one invite. App: the create page shows "ในรายงานของฉัน" (`own` only once someone is invited) and the members strip (me + invitees as รอตอบรับ, tap to remove). The user-level "รับคำชวนใช้กระเป๋าอัตโนมัติ" stays off the create page.

> **0.3.1-10 (migration 058) — a wallet without a balance** (owner 2026-10-12, "ติดตามยอดเงิน"). Every wallet type has `track_balance` (default true; create may send false = no opening balance asked, any `balance` sent is ignored). Off: the app shows no balance (list / pickers / hero); the wallet is left out of every total (`AccountList.totals`, counted in `untracked_count`), the dashboard net worth and the card-due reminders; `POST /accounts/:id/adjust-balance` → 409 `BALANCE_NOT_TRACKED`. Transfers still work and its transactions still count in income / expense reports; `balance` keeps the running sum. Turning it back on is one call: `PUT /accounts/:id {track_balance: true, current_balance}` (an adjustment row when it differs; `current_balance` without `track_balance: true` → 400 `VALIDATION_ERROR`). Owner only, like every wallet field.

> **0.3.1-10 — wallet savings (goals v2).** `Account.savings` = the caller's saving buckets in the wallet: `saved` (goals + spare), `spare`, `available` (= balance − saved; null when the balance isn't tracked), `saved_exceeds_balance` + `over_by` (red warning only), `buckets[]`. See spec 09 §0.

> **0.4.0-2 (updated 2026-10-20) — future-dated rows, card payments, wallet pages.** A transaction dated after today is a plain row (spec 04 §2.6), but it counts nowhere until its day: every wallet `balance` the API shows is the **effective balance** = `accounts.balance` − Σ the wallet's future-dated rows (§3.2a), and `month_in` / `month_out` and the account summary stop at today (§2.5b, §2.7). A credit-card / pay-later wallet's `month_in` counts the transfers IN to it (= card payments) (§2.5b). App: the wallets list hero and the wallet detail hero are redesigned (§2.9). Fields: [`api-document.md` §03](../ref/api-document.md#03--accounts).

## Phase summary

| Concern | Phase 0/1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Create accounts (5 types) | ✅ | ✅ | ✅ |
| List / view / update / archive | ✅ | ✅ | ✅ |
| Opening balance auto-creates a transaction | ✅ | ✅ | ✅ |
| Manual balance adjust via dedicated endpoint | ✅ | ✅ | ✅ |
| Per-account summary with date filter | ✅ | ✅ | ✅ |
| Per-account currency in schema | ✅ | ✅ | ✅ |
| Multi-currency fully active (display + convert) | single (THB) | ✅ | ✅ |
| Reorder accounts (`sort_order`) | — | ✅ | ✅ |
| Bulk operations (admin / power-user) | — | — | ✅ |
| Balance reconciliation job (admin) | — | — | ✅ |
| Institution column (for bank grouping) | — | — | deferred until real bank integration |

---

## 1. Schema

Tables owned by this module: `accounts`.

Full column definitions, constraints, and indexes: see [`../database/schema.md#03--accounts`](../ref/schema.md#03--accounts).

### 1.1 System categories used by this module

The transactions created by this module use two reserved categories seeded at database init:

| Category name | Used for |
|---|---|
| `Opening Balance` | The auto-created transaction when a non-zero opening balance is specified |
| `Adjustment` | The transaction created by `POST /v1/accounts/:id/adjust-balance` |

Both are scoped per-user and seeded on user registration. Users can rename them but cannot delete them. Spec detail in [`05-categories-tags.md`](05-categories-tags.md).

---

## 2. API

All endpoints require authentication. Paths rooted at `/api`.

### 2.1 `POST /v1/accounts`

Create a new account. If a non-zero opening balance is given, an "Opening Balance" transaction is auto-created alongside the account.

**Request body:**

```json
{
  "name": "KBank Savings",
  "type": "bank",
  "balance": 15000.00,
  "currency": "THB",
  "icon": "bank",
  "color": "#2196F3",
  "description": "Daily-spend account",
  "note": null
}
```

| Field | Type | Required | Rules |
|---|---|---|---|
| `name` | string | ✅ | 1–100 chars |
| `type` | string | ✅ | one of the 5 enum values |
| `balance` | number | — | Opening balance; default `0` — see §3.2 |
| `currency` | string | — | ISO 4217; defaults to user's `currency` |
| `icon` | string | — | |
| `color` | string | — | Hex color |
| `description` | string | — | Up to 280 chars; one-line guidance ("Daily-spend account"). `null` clears. |
| `note` | string | — | Up to 280 chars; free-form scratch notes ("Old emergency fund — don't touch"). `null` clears. |
| `credit_limit` | number | ✅ (if credit type) | ≥ 0 |
| `statement_date` | integer | — | 1–31; a day past the month's end means its last day, so `31` = "last day of the month" |
| `payment_due_date` | integer | — | 1–31; same clamp (`31` = last day; the dashboard's card-due item uses Apr 30, Feb 28/29) |
| `minimum_payment` | number | — | ≥ 0 |
| `identifiers` | array | — | 0.3.1 — `[{kind, value, bank_code?}]`, the numbers this wallet is known by on bank slips ([spec 15 §5](15-slip-import.md)). `kind`: `bank_account` · `promptpay` · `card` · `other`. `value`: digits, `x` for hidden ones, separators dropped (`123-4-52780-6` → `1234527806`, `xxx-x-x2780-x` → `xxxxx2780x`), ≥ 4 digits, ≤ 32 chars. `bank_code`: 3 digits. Identical entries collapse; ≤ 10. On update: present → replaces the list (`[]` clears), absent → unchanged. Owner only. Bad entry → `400 INVALID_IDENTIFIER`. |

**Backend flow:**

1. Begin DB transaction
2. Insert `accounts` row with `balance = 0`
3. If request `balance != 0`, insert a transaction:
   - `type`: `income` (if balance > 0) or `expense` (if balance < 0 — rare, e.g., opening credit card debt)
   - `amount`: `abs(balance)`
   - `category_id`: Opening Balance system category
   - `date`: today (in user's timezone)
   - `description` / `note`: empty — the app labels the row by its system category (owner 2026-10-10: no canned text on server-made rows)
4. Transaction service updates `accounts.balance` to match the inserted transaction
5. Commit

**Success — `201 Created`:** the created account with final `balance` reflecting the opening transaction.

**Errors:**

| HTTP | Code | Cause |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Invalid type, missing credit_limit for credit type, credit fields set for non-credit type |
| 401 | `UNAUTHORIZED` | |

### 2.2 `GET /v1/accounts`

List accounts owned by the user.

**Query parameters:**

| Name | Description |
|---|---|
| `status` | Filter by status (`active`, `archived`; `closed` was merged into `archived` in 0.3.3); default `active` |
| `type` | Filter by account type |

**Response — `200 OK`:**

```json
{
  "data": [
    {
      "id": "0190e4...",
      "name": "KBank Savings",
      "type": "bank",
      "balance": 15000.00,
      "currency": "THB",
      "icon": "bank",
      "color": "#2196F3",
      "description": "Daily-spend account",
      "note": null,
      "status": "active",
      "credit_limit": null,
      "statement_date": null,
      "payment_due_date": null,
      "minimum_payment": null,
      "sort_order": 0,
      "created_at": "2026-04-24T10:00:00Z",
      "updated_at": "2026-04-24T10:00:00Z"
    }
  ],
  "total": 1
}
```

Default sort: `sort_order ASC, created_at ASC` (Phase 2+). Phase 1: `created_at ASC`.

### 2.3 `GET /v1/accounts/:id`

Get a single account by ID.

**Errors:** `401`, `403 FORBIDDEN`, `404 NOT_FOUND`.

### 2.4 `PUT /v1/accounts/:id`

Update an account's metadata. Partial — only provided fields change.

**`balance` cannot be changed via this endpoint.** Use `POST /v1/accounts/:id/adjust-balance` (see §2.5) or create a transaction.

**Request body:**

```json
{
  "name": "KBank Savings (primary)",
  "type": "bank",
  "currency": "USD",
  "icon": "bank-alt",
  "color": "#1976D2",
  "description": "Updated description",
  "note": "Switched to USD on 2026-04-29",
  "status": "archived",
  "credit_limit": 50000.00,
  "statement_date": 28,
  "payment_due_date": 15,
  "minimum_payment": 1500.00,
  "sort_order": 1
}
```

All fields optional. `description` and `note` follow the same presence-tracking convention as `parent_id` on categories (§05/§3.4): the field absent means "leave alone"; explicit `null` clears the column.

**Special rules:**

- **Changing `type`** — allowed with these constraints:
  - To a credit type: must supply `credit_limit` in the same request
  - From a credit type: credit fields (`credit_limit`, `statement_date`, `payment_due_date`, `minimum_payment`) are auto-set to NULL
  - Warning in the UI: "this changes how the account is classified; statement and billing settings may be reset"
- **Changing `currency`** — allowed, but:
  - Existing transactions keep their original currency (transactions have their own `currency` column — see `04-transactions.md`)
  - Only affects new transactions going forward
  - `balance` is **not** auto-converted (it's a cache of stored transactions, which are in their own currencies)
  - Warning in the UI: "existing transactions keep their original currency; balance display may mix currencies until historical data is converted"

**Response — `200 OK`:** the updated account.

**Errors:** `400 VALIDATION_ERROR`, `401`, `403`, `404`.

### 2.5 `POST /v1/accounts/:id/adjust-balance`

Manually adjust the balance to a target value. Backend computes the delta and creates an "Adjustment" transaction so the balance cache stays consistent with the transaction history.

**Request body:**

```json
{
  "new_balance": 18000.00,
  "date": "2026-04-24",
  "note": "Reconciled with bank statement"
}
```

| Field | Type | Required | Rules |
|---|---|---|---|
| `new_balance` | number | ✅ | Target balance after adjustment |
| `date` | string | — | `YYYY-MM-DD`; default today in user's tz |
| `note` | string | — | Free text |

**Backend flow:**

1. Begin DB transaction
2. Read current `accounts.balance`
3. Compute `delta = new_balance - current_balance`
4. If `delta == 0`, return `400 NO_OP`
5. Insert a transaction:
   - `type`: `income` (delta > 0) or `expense` (delta < 0)
   - `amount`: `abs(delta)`
   - `category_id`: Adjustment system category
   - `date`: as given
   - `description` / `note`: as given — empty when not sent (no canned default; the app labels the row by its system category)
6. Transaction service updates `accounts.balance` to `new_balance`
7. Commit

**Success — `200 OK`:**

```json
{
  "account": { "id": "...", "balance": 18000.00, ... },
  "adjustment_transaction_id": "0190e5..."
}
```

**Errors:**

| HTTP | Code | Cause |
|---|---|---|
| 400 | `NO_OP` | `new_balance` already matches current |
| 400 | `VALIDATION_ERROR` | Invalid date or balance |
| 401 / 403 / 404 | | |

### 2.5a `POST /v1/accounts/:id/archive` and `/restore` (0.3.3)

Archive = hidden + ignored + read-only (owner only; 409 `ACCOUNT_HAS_MEMBERS` while other members are active; idempotent). An archived wallet is out of the default list (`?status=archived|all`), out of EVERY calculation (wallet totals, transaction summaries, budgets, dashboard: `shared.ReportScopePredicate` skips its rows; `GET /transactions` hides its rows unless `include_archived=true` or `account_id` is that wallet), and read-only: any write on it (new / edit / delete a row, transfer in or out, debt entry, recurring setting, saving entry) answers 409 `ACCOUNT_ARCHIVED` until `POST /restore`. Recurring settings on an archived wallet are auto-paused (recurring module). `DELETE /v1/accounts/:id` is the real delete (§2.6).

### 2.5b Page numbers (0.4.0)

`GET /v1/accounts` and every answer that returns a wallet carry, per wallet: `savings.{saved, available}` (already; available = balance − saved, null when untracked), `month_in` / `month_out` (this month's cash income / expense rows on the wallet, any author, up to today: a row dated after today counts from its day (0.4.0-2); opening / adjustment rows and (0.4.0-3) Debt Paid / Debt Received repayments are not money in / out; an expense someone else paid part of counts its cash part only, amount − paid_by.amount (0.4.0-3, spec 04 §2.8; the account summary counts the same); transfers are neither in nor out, except that on a `credit_card` / `pay_later` wallet the transfers IN (the card payments) count in `month_in` (0.4.0-2, so the card page's "เงินเข้า" is what was paid in); month in the user's timezone), and for credit cards / pay-later with a `payment_due_date`: `due_date_next` (next due date on or after today, day 31 = last day of the month) and `days_until_due`. The card fields keep the names `credit_limit`, `statement_date`, `payment_due_date` (the 0.4.0 brief's due_day / statement_day are these two). List `totals` adds `total` (= net), `cash_total` (= assets: non-credit wallets), `cash_split` (`[{type, pct}]`, share of cash_total by bank / cash / e_wallet, only types with wallets), `card_debt` (= liabilities), `card_used_pct` (credit used / limits), `card_remaining` (limits − card_debt, ≥ 0), `saved_total` (money set aside in the tracked, non-archived wallets; unallocated goal money not included), `available_total` (= cash_total − saved_total); `by_type[].count` gives the group header counts.

### 2.6 `DELETE /v1/accounts/:id` and `GET /v1/accounts/:id/delete-preview` (0.3.3)

**A real delete** (this replaces the old "DELETE = archive"; archive = `POST /:id/archive`, §2.5a). Owner only; 409 `ACCOUNT_HAS_MEMBERS` while other members are active. One DB transaction:

1. the wallet's opening-balance / adjustment rows are deleted (they only drive this wallet);
2. every other row of every author (an ex-member's too) gets `account_id = NULL`: it stays in the books as a wallet-less row. Both legs of a transfer count: the leg of the deleted wallet becomes wallet-less, the twin leg and its wallet are unchanged (spec 04 §4.16a);
3. recurring settings lose the wallet (`ON DELETE SET NULL`; they keep running, wallet-less);
4. saving entries lose the wallet (`saving_entries.account_id` nullable, `ON DELETE SET NULL`): goal money is KEPT, unallocated (spec 09);
5. `user_notification_settings.default_account_id` → NULL; budget wallet scopes and memberships cascade; pending drafts that name the wallet get a `last_error` on submit;
6. the wallet row is deleted.

The confirm reads `GET /:id?include=delete_preview` → `delete_preview: { transactions, transfers, system_rows_deleted, recurring, saving_entries: { count, amount } }` (null unless the caller is the owner with no other active member). The delete answers `{ id, deleted: <same shape> }`.

**Errors:** `401`, `403 NOT_OWNER`, `404`, `409 ACCOUNT_HAS_MEMBERS`.

### 2.7 `GET /v1/accounts/:id/summary`

Balance summary and income/expense totals for an account over a date range.

**Query parameters:**

| Name | Required | Description |
|---|---|---|
| `from` | — | Start date (YYYY-MM-DD); default: 30 days ago in user's tz |
| `to` | — | End date; default: today in user's tz |

**Response — `200 OK`:**

```json
{
  "account_id": "0190e4...",
  "balance": 15000.00,
  "currency": "THB",
  "from": "2026-03-25",
  "to": "2026-04-24",
  "total_income": 30000.00,
  "total_expense": 15000.00,
  "net": 15000.00,
  "transaction_count": 42
}
```

`balance` is current balance as of now. `total_income` / `total_expense` / `net` and `transaction_count` are aggregated over the date range using the **report-inclusion rule**: a transaction contributes when its category has `include_in_report = TRUE`, or when the row has no category (uncategorized). Out of the seeded set this excludes:

- Opening Balance (system) — bookkeeping at account creation, not real income / expense
- Adjustment (system) — manual balance correction
- Transfer In / Transfer Out (system) — money movement between user-owned wallets
- Lending / Pay for Others, Reimbursements / Payback (starter user rows shipped with `include_in_report = false`)
- Any user category the user has explicitly toggled off

The flag is the single rule the FE relies on; transfers no longer have special-case handling here. See [`05-categories-tags.md §4.14c`](05-categories-tags.md) for the seed defaults and rationale.

**0.4.0-2 (updated 2026-10-20):** the app reads these numbers as `GET /v1/accounts/:id?include=summary` (the wallet page's flow row for a period other than this month). `balance` is the effective balance (§3.2a). The sums stop at today: a row dated after today is in no total until its day, even when `to` is later. One exception to the inclusion rule: on a `credit_card` / `pay_later` wallet the transfers IN (card payments) count in `total_income`, the same rule as `month_in` (§2.5b), so the page agrees with the wallet list.

### 2.8 `POST /v1/accounts/:id/identifiers` (0.3.1)

Appends **one** identifier — the pending page's "จำเลขนี้ไว้กับกระเป๋านี้"
([spec 15 §8](15-slip-import.md)). Same rules as the `identifiers` field
(§2.1); an identical entry isn't added twice. Owner only.

```json
{ "kind": "other", "value": "xxx-x-x2780-x", "bank_code": "004" }
```

`200` → the whole account (with `identifiers`). `400 INVALID_IDENTIFIER` ·
`404 NOT_FOUND` (not the owner, or no such wallet).

Every account response carries `identifiers` (always an array). Slip
import matches a slip's masked numbers against them to pick the wallet
and the draft's direction — see [spec 15 §5](15-slip-import.md).

### 2.9 Wallet pages in the app (0.4.0-2, updated 2026-10-20)

Layout only; every look comes from the kit (`AppHeroCard`, `HeroColors`). The numbers come from §2.5b / §2.7; nothing is computed on the device except the bar shares.

**Wallets list hero** (owner 2026-10-19/20):
- Head: the wallet module tile (40, card color) beside "ยอดสุทธิของฉัน | N กระเป๋า" (plus " | กระเป๋าร่วม N" when some are shared) over the big net; 🔍 on the right shows / hides the search + sort row.
- A 3-color split bar: ใช้ได้จริง (available) | ออมไว้ (saved; a small amount still shows as a sliver) | หนี้บัตร (card debt). No bar when all three are 0.
- Facts under it work as the bar's legend: each label has an icon in its segment's color instead of a dot: ใช้ได้จริง = coin (`available_total`), ออมไว้ › = piggy bank (`saved_total`, opens the saving goals list), หนี้บัตร = card (`card_debt`, plus " | ใช้วงเงิน N%" when there is debt and a limit).
- Filter chips with icons and counts, only when the user has a card: ทั้งหมด | เงินสด/บัญชี | บัตรเครดิต. They filter the wallet grid.
- No faint caption, and no fold / compact mode on this page.

**Wallet detail hero** (view mode, top to bottom; replaces the 0.4.0-1 hero with the month tiles):
1. Icon + name + description, ✏️ for the owner only. The type chip and the masked identifier chip are no longer in the hero.
2. The balance on its own row: "ยอดในกระเป๋า" (credit / pay-later: "ยอดใช้ไป"). Only for wallets that track their balance.
3. A split bar (parts only, no legend) and facts under it with icons in the segment colors:
   - asset wallet with savings: ใช้ได้ (coin) | ออมไว้ › (piggy bank; › switches to the overview tab, whose "ออมไว้ใน" section lists each goal / ยังไม่จัดสรร with its amount and opens it). Saved more than the balance: the saved part and amount turn warning, plus the alert "ออมไว้เกินยอดในกระเป๋า ฿x". Nothing is blocked.
   - credit / pay-later with a limit: the used share of the limit; facts "ใช้ไป N%" (card) | "เหลือใช้ จากวงเงิน ฿limit" (coin).
   - neither (no savings, no limit): no bar.
4. The card due alert "ครบกำหนดชำระ {date} | อีก N วัน" when the card has a due date.
5. The flow row **[‹] [เงินเข้า ต.ค.] [เงินออก ต.ค.] [›]**: money in (+฿x) and out (−฿y) of the selected period. This month reads `month_in` / `month_out`; other periods read the account summary (§2.7), and show "—" while loading or after a failed call. ‹ › step the SAME period as the transactions tab (they stay in sync), and › may step into future periods like the list does (spec 04 §3.2). Tapping เงินเข้า / เงินออก filters the transactions tab to income / expense; a second tap clears it. The label follows the period kind (a month "ต.ค.", with the year added for another year; a year; a day). The row is always shown, also at ฿0 / ฿0. On a card, เงินเข้า = the payments into the card.
6. A bottom chip row: the wallet type (its icon + color) | the report scope ("รวมในรายงาน" / "เฉพาะฉัน" / "ไม่รวมในรายงาน"; display only, it is changed in the settings section) | a members chip (an avatar stack + "+N"; tap → the members sheet), only when the wallet is shared.

**No-balance wallets** (`track_balance` off): the hero is the name row, the flow row and the chips. No balance, no bar, no ปรับยอด, and no line saying the balance is not tracked (owner rule: rows show only what an item has).

The overview tab, top to bottom: info → ออมไว้ใน (hidden with no buckets) → สมาชิก → การตั้งค่า → โน้ต → meta.

---

## 3. Design decisions

### 3.1 Five account types — no loan or savings type

Flat enum: `cash`, `bank`, `e_wallet`, `credit_card`, `pay_later`. Loans and savings are modeled through other modules (see [§3.11](#311-loans-and-savings-are-not-account-types)).

Investment accounts are explicitly out of scope (would require holdings, cost basis, price data).

### 3.2 `balance` is a cache; transactions are the source of truth

**The contract:** `accounts.balance` is always equal to the sum of that account's transactions, with `type=income` adding and `type=expense` subtracting. Transfers count on both sides (debit source, credit destination).

Alternatives considered:

- **Compute on every read** — slow as history grows; personal finance reads balance constantly
- **Event-sourced** — overkill
- **Direct mutable `balance`** — prone to drift; fragile; doesn't explain the balance

Chose: **cached column** maintained atomically by the transaction service. Read speed is fine; writes are the only place balance updates, so drift is contained to one layer.

Phase 3 adds a scheduled reconciliation job that verifies `accounts.balance == SUM(transactions)` and alerts on mismatch, plus an admin `POST /v1/admin/accounts/:id/recalculate` for repair.

### 3.2a Effective balance: future-dated rows wait for their day (0.4.0-2, updated 2026-10-20)

A transaction may carry a date after today (spec 04 §2.6); it is a normal row from the moment it is saved. The cache above still applies every row's delta at write time, future ones included, so create / edit / delete keep one code path. What the API **shows** is the effective balance:

- effective `balance` = `accounts.balance` − Σ the signed amounts of the wallet's rows dated after today ("today" in the caller's timezone);
- one shared SQL helper builds it for every reader: `Account.balance` (list, detail), `account_balances` in write results, the form-options wallet balances and the saving `available` (spec 09);
- on the row's day the number moves into place by itself: no job, no second write;
- `POST /:id/adjust-balance` compares `new_balance` with the effective balance, so the target is the number the user sees;
- in a write result the shown balance uses the wallet owner's timezone; on reads it uses the caller's. They differ only around midnight for a wallet shared across timezones.

Month flow (`month_in` / `month_out`), the account summary, reports, the dashboard and budget `used` stop at today the same way.

### 3.3 Opening balance auto-creates a transaction

When `POST /v1/accounts` includes a non-zero `balance`, backend creates an "Opening Balance" transaction. The balance column starts at 0 and the transaction drives it to the requested value.

Benefits:

- Balance always has a transaction explaining it — no mystery numbers
- The invariant "`balance = SUM(transactions)`" holds from day one
- Consistent with how users think: the opening balance is money that existed before app use

Category: `Opening Balance` (seeded system category — §1.2).

### 3.4 Manual balance adjustment is a transaction, not a column update

`PUT /v1/accounts/:id` does **not** accept `balance`. Direct-write the column would break the invariant in §3.2. Instead, `POST /v1/accounts/:id/adjust-balance` creates an "Adjustment" transaction for the delta.

This means reconciling with a bank statement ("my bank says ฿18,000 but the app says ฿18,250") creates an Adjustment transaction of -฿250. The history shows why the number changed.

### 3.5 `status` enum over `is_active` boolean

For the same reason the users module uses `status` (users §3.3): states will proliferate (`archived`, `closed`, maybe `frozen` later). Starting with a string enum prevents a future migration from boolean.

- `active` — normal
- `archived` — soft-deleted; user-triggered; hidden from default list
- `closed` — removed in 0.3.3 (migration 061): merged into `archived`

### 3.6 Balance atomicity with transactions

Every transaction write runs inside a DB transaction that:

1. `SELECT ... FOR UPDATE` on the affected account(s) — row-locks them
2. Inserts / updates / deletes the transaction row
3. Updates `accounts.balance` accordingly
4. Commits

For transfers (two accounts), both rows are locked in a consistent order (lowest `id` first) to avoid deadlocks. Detailed rules in [`04-transactions.md §3`](04-transactions.md).

### 3.7 `type` is mutable with rules

Users sometimes re-categorize accounts. Allow `PUT /v1/accounts/:id` to change `type` with these rules:

- To a credit type: `credit_limit` required in same request
- From a credit type: credit fields auto-cleared to NULL
- UI warns about the change

An alternative (new account + transfer + archive old) preserves history more cleanly but costs more user time. Most users change type rarely; when they do, they want the simpler path.

### 3.8 `currency` is mutable with rules

Allow currency change. Historical transactions keep their original currency (they have their own `currency` column from day one — see `04-transactions.md`). Only new transactions default to the new currency. UI warns that balance display may be mixed-currency until historical data is converted (Phase 2 dashboard handles conversion-at-display).

Alternative (lock currency immutably) is cleaner schema-wise but annoys users who legitimately change — e.g., moved from Thailand to another country.

### 3.9 Credit-field validation at API layer, not DB

Type-conditional rule (credit_limit required only for credit types) is enforced in Go, not via DB CHECK. Easier to evolve — if we add a new account type with different rules later, no migration needed.

### 3.10 Archive is soft; delete is real (0.3.3)

Archive (hide + ignore + read-only, restorable) and delete (rows survive wallet-less) are two separate actions since 0.3.3; see §2.5a and §2.6. The opening-balance row is the only one deleted with the wallet.

### 3.11 Loans and savings are not account types

- **Loans** are modeled as `scheduled_transactions.entry_type = 'installment'` with optional `interest_rate` (Phase 1c; see [`11-scheduled-transactions.md`](11-scheduled-transactions.md)). A car loan at ฿10,000/month for 60 months at 5% APR is exactly an installment plan with interest: total amount, monthly payment, remaining count, interest rate, auto-generated monthly transactions. Adding a `loan` account type would duplicate this shape.
- **Savings** are modeled as `saving_goals` (Phase 1c; see [`09-saving-goals.md`](09-saving-goals.md)) linked to a `bank` account. The goal is "reach ฿100,000 in my KBank Savings"; progress tracks the linked account's balance. Adding a `savings` account type would blur the distinction between where money lives (account) and what you're saving toward (goal).

Both fit in Phase 1c without new account types. Keeps this module's schema focused on "places money lives."

### 3.12 Negative balance allowed for any type

Credit accounts go negative by design. Cash/bank can too (overdraft). App doesn't block — surfaces overdrafts as UI cues in Phase 2.

### 3.13 Summary endpoint is per-account

Cross-account totals (net worth, all-account spend) belong in the transactions module ([`04-transactions.md`](04-transactions.md)) and the Phase 2 dashboard.

---

## 4. Open questions

- **Default account for quick-add.** When user taps "+" to log a transaction, which account is pre-selected? Last used / user-marked default / first in sort order? Phase 2 decision.
- **Closing-credit-card UX.** When closing a credit card with outstanding balance: offer a final "final balance" transaction + archive? Phase 2 polish.
- **Account grouping (folders).** "Savings accounts," "Investment-ish accounts," etc. Phase 2 or 3 if real demand appears.
- **Account-level recurring scheduling.** `statement_date` exists but isn't yet used to remind the user. Phase 2 notifications will connect the dots.
- **Manual adjustment editable after creation?** User creates an Adjustment transaction and later wants to edit the amount. Treated as any other transaction — editable. Or lock it? Proposal: editable; UI labels it as "Adjustment" so the user knows what it is.
- **Re-opening a closed/archived account.** Reverse-flow (`PUT /v1/accounts/:id` with `status: active`) works technically. Keep as-is; no special endpoint needed unless a specific UX calls for it.

---

## 5. Status

- **Phase** — spec; Phase 1a implementation pending
- **Last updated** — 2026-04-24; 0.4.0-2 notes 2026-10-20 (effective balance §3.2a, month flow + card payments §2.5b / §2.7, wallet pages §2.9)
- **Version** — 0.2 (balance-as-cache; opening-balance auto-transaction; adjust-balance endpoint; `status` enum; type/currency mutable; loans/savings via other modules; institution dropped)

## 0.4.3 institutions (migration 9)

- `institutions`: the user's banks / card issuers / finance companies / stores (kind bank | card | finance | store | other), optionally from a central `payment_providers` row (one own row per provider; providers gained phone / website and kinds finance / store). A debt counterparty that is not a person; never in person pickers. Delete only while nothing points at it (`INSTITUTION_IN_USE`), else archive.
- A wallet may belong to one (`accounts.institution_id`, `institution` on every wallet view). Quick create "ผ่อน" on a card wallet needs it: the installment item's counterparty is the wallet's institution.
