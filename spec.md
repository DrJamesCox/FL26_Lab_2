# spec.md — Campus Split Expense API

Domain and invariant specification for the Campus Split Financial Services backend. This document states what the system does. It does not choose modules, files, or libraries; those decisions live in `plan.md`.

Client: Campus Split Financial Services  
Product: Multi-user shared expense REST API  
Persistence: one SQLite database file that survives process restarts

## 1. Scope

Version 1 of this API provides:

1. User registration, lookup by id, and listing.
2. Recording an expense paid by a registered user.
3. Splitting one existing expense evenly across a list of registered participants, with no lost or invented cents.
4. A monthly spending summary: total, totals by category, and the category with the highest spend.

Version 1 does not provide authentication, passwords, updates, deletes, pagination, or multi-currency support. Currency values are exact decimal amounts of one unnamed currency, stored and returned with two decimal places.

## 2. Shared types

### 2.1 Money

Every amount, balance, split share, and report total is an exact decimal with two decimal places.

- The JSON representation of money is a string, for example `"33.34"`.
- A money string contains optional leading `-` only where a signed total is impossible under these rules (amounts in this API are never negative), digits, and an optional fractional part of at most two digits. `"100"`, `"100.5"`, and `"100.50"` are the same value as `100.00`, `100.50`, and `100.50`.
- `"100.555"` is rejected. The API does not round client input.
- A JSON number is rejected for any money field. Binary floating point is not a valid input or storage form.
- Stored and returned money always compares equal at two decimal places. `"10.5"` is stored and returned as `"10.50"`.

### 2.2 Category

Exactly one of these strings:

| Value | Meaning |
| --- | --- |
| `food` | Meals and groceries |
| `transport` | Transit and travel |
| `utilities` | Household bills |
| `entertainment` | Leisure |
| `other` | Anything else |

Any other string, or a different capitalization, is a semantic validation failure.

### 2.3 Dates

`expense_date` is a calendar date in ISO form `YYYY-MM-DD`. There is no time and no timezone. `2026-02-31` is invalid.

### 2.4 Identifiers

`id` values are positive integers assigned by storage. Clients do not send an `id` when creating a user or an expense.

### 2.5 Error body

Domain failures use:

```json
{"detail": "human-readable message"}
```

Schema failures produced by request parsing may use the framework list form:

```json
{"detail": [{"loc": ["body", "amount"], "msg": "...", "type": "..."}]}
```

## 3. Entity data models

### 3.1 User

Table name: `user`

| Field | Type | Constraints |
| --- | --- | --- |
| `id` | integer | Primary key. Assigned on insert. |
| `name` | string | Required. Full name. Stored trimmed. Length 1–120 after trimming. |
| `email` | string | Required. Unique. Stored trimmed and lowercased. Length 1–254. Must contain one `@` with a non-empty local part and a non-empty domain. |

`UserCreate` (request): `name`, `email`.  
`UserRead` (response): `id`, `name`, `email`.

### 3.2 Expense

Table name: `expense`

| Field | Type | Constraints |
| --- | --- | --- |
| `id` | integer | Primary key. Assigned on insert. |
| `amount` | decimal(2) | Required. Strictly greater than `0.00`. Exact to the cent. |
| `category` | category | Required. One of the five category values. |
| `description` | string | Required. Stored trimmed. Length 1–280 after trimming. |
| `expense_date` | date | Required. Calendar date the money was spent. |
| `paid_by_id` | integer | Required. Foreign key to `user.id`. The payer must already exist. |
| `split_group_id` | string or null | Null until the expense is split. After a successful split, exactly `expense-{id}` (the expense's own id). |

`ExpenseCreate` (request): `amount`, `category`, `description`, `expense_date`, `paid_by_id`.  
`ExpenseRead` (response): every expense column, including `split_group_id`.

### 3.3 ExpenseSplit

Table name: `expense_split`

One row is one participant's share of one expense.

| Field | Type | Constraints |
| --- | --- | --- |
| `id` | integer | Primary key. Assigned on insert. |
| `expense_id` | integer | Required. Foreign key to `expense.id`. |
| `user_id` | integer | Required. Foreign key to `user.id`. |
| `amount` | decimal(2) | Required. Greater than or equal to `0.00`. Exact to the cent. |
| `position` | integer | Required. Zero-based index of this user in the request's `participant_ids` list. |

Unique constraint: `(expense_id, user_id)`.  
An expense has either zero split rows or one complete set. A share may be `0.00` when the expense has fewer cents than participants. A share is never negative.

`SplitCreate` (request):

```json
{"participant_ids": [1, 2, 3]}
```

`participant_ids` is an ordered list of one to fifty integers. Order is part of the contract: index 0 is the first participant.

`SplitRead` (response):

```json
{
  "expense_id": 1,
  "split_group_id": "expense-1",
  "shares": [
    {"user_id": 1, "amount": "33.34", "position": 0},
    {"user_id": 2, "amount": "33.33", "position": 1},
    {"user_id": 3, "amount": "33.33", "position": 2}
  ]
}
```

`shares` is ordered by `position` ascending. Before a split exists, `split_group_id` is `null` and `shares` is `[]`.

### 3.4 MonthlySummary

Not a stored table. Computed from `expense` rows.

```json
{
  "year": 2026,
  "month": 3,
  "total": "42.50",
  "by_category": [
    {"category": "food", "total": "30.00"},
    {"category": "transport", "total": "12.50"},
    {"category": "utilities", "total": "0.00"},
    {"category": "entertainment", "total": "0.00"},
    {"category": "other", "total": "0.00"}
  ],
  "highest_category": "food"
}
```

`by_category` always contains all five categories, in the enum order listed in section 2.2. `total` equals the sum of those five totals, and that sum equals the sum of `expense.amount` for rows whose `expense_date` falls in the requested calendar month.

## 4. Relational invariants

These rules hold after every successful request. A request that would break one of them is rejected and leaves storage unchanged.

1. **Unique email.** No two users have the same email after trim-and-lowercase. `Ada@School.edu` and `ada@school.edu` are the same email.
2. **Positive expense.** `expense.amount` is greater than `0.00` and exact to the cent.
3. **Known payer.** Every `expense.paid_by_id` references an existing `user.id`.
4. **Known category.** Every `expense.category` is one of the five allowed values.
5. **One split set.** An expense has at most one split. Creating a second split is a conflict.
6. **Known participants.** Every `expense_split.user_id` references an existing `user.id`. The payer does not have to appear in `participant_ids`.
7. **Unique participant within a split.** The same user id appears at most once in one split request and at most once in the stored rows for that expense.
8. **Penny invariance.** For a split expense, the sum of `expense_split.amount` equals `expense.amount` exactly. No cent is dropped and no cent is created.
9. **Deterministic remainder.** Convert `amount` to integer cents. Let `n` be the number of participants, `base = total_cents // n`, and `remainder = total_cents % n`. The participant at position 0 owes `base + remainder` cents. Every later participant owes `base` cents. Convert each share back to a two-decimal money value.
10. **Restart safety.** Users, expenses, and splits written by a successful request are still present after the server process stops and starts again.
11. **Monthly identity.** For a year and month, `total` equals the sum of matching expense amounts, and each category total equals the sum of matching expenses in that category. Split shares are not what the monthly report sums. The report sums recorded expenses.

Worked penny examples:

| Expense | `participant_ids` order | Shares in that order |
| --- | --- | --- |
| `100.00` | A, B, C | `33.34`, `33.33`, `33.33` |
| `10.00` | A, B, C | `3.34`, `3.33`, `3.33` |
| `1.00` | A, B, C, D, E, F | `0.20`, `0.16`, `0.16`, `0.16`, `0.16`, `0.16` |
| `0.01` | A, B | `0.01`, `0.00` |
| `40.00` | A | `40.00` |

`100.00` split three ways is the acceptance example: two participants owe `33.33` and the first participant owes `33.34`.

Highest-category rule:

- When `total` is `0.00`, `highest_category` is `null`.
- Otherwise `highest_category` is the category whose total is greatest.
- If two or more categories share that greatest total, the winner is the earliest one in enum order: `food`, then `transport`, then `utilities`, then `entertainment`, then `other`.

Example: food `10.00` and transport `10.00` in March 2026 yields `highest_category` `food`.

## 5. Interface contracts

Base URL is the application root. Successful reads return `200`. Successful creates return `201`.

### 5.1 `GET /health`

Response `200`:

```json
{"status": "ok"}
```

### 5.2 `POST /users`

Request:

```json
{"name": "Alice Smith", "email": "alice@example.com"}
```

Response `201` `UserRead`. The stored email is the trimmed, lowercased form.

### 5.3 `GET /users`

Response `200`: a JSON array of `UserRead`, ordered by `id` ascending. An empty table returns `[]`.

### 5.4 `GET /users/{user_id}`

Response `200`: one `UserRead`.  
`user_id` is an integer path parameter.

### 5.5 `POST /expenses`

Request:

```json
{
  "amount": "100.00",
  "category": "food",
  "description": "Groceries",
  "expense_date": "2026-03-15",
  "paid_by_id": 1
}
```

Response `201` `ExpenseRead` with `split_group_id` set to `null`.

### 5.6 `GET /expenses`

Response `200`: a JSON array of `ExpenseRead`, ordered by `id` ascending. An empty table returns `[]`.

### 5.7 `GET /expenses/{expense_id}`

Response `200`: one `ExpenseRead`.

### 5.8 `POST /expenses/{expense_id}/splits`

Request: `SplitCreate`.  
Response `201`: `SplitRead` for the newly stored split.  
The expense row's `split_group_id` becomes `expense-{expense_id}` in the same commit as the split rows.

### 5.9 `GET /expenses/{expense_id}/splits`

Response `200`: `SplitRead`. When the expense exists and has not been split, `split_group_id` is `null` and `shares` is `[]`.

### 5.10 `GET /reports/monthly`

Query parameters:

| Name | Type | Constraints |
| --- | --- | --- |
| `year` | integer | Required. `2000` through `2100` inclusive. |
| `month` | integer | Required. `1` through `12` inclusive. |

Response `200`: `MonthlySummary`. A month with no expenses returns `total` `"0.00"`, five zero category totals, and `highest_category` `null`.

## 6. Status code invariants

| Code | Name | When it is used |
| --- | --- | --- |
| 200 | OK | Successful retrieval, including empty lists and an unsplit expense's split read. |
| 201 | Created | `POST /users`, `POST /expenses`, and `POST /expenses/{expense_id}/splits` succeed. |
| 400 | Bad Request | The body is not valid JSON. |
| 404 | Not Found | The id in the URL, or the payer id on an expense create, does not exist. `GET /users/9999` returns `404` with detail `User with ID 9999 not found.` `GET` or `POST` on a missing expense returns detail `Expense with ID {id} not found.` A missing payer returns detail `User with ID {paid_by_id} not found.` |
| 409 | Conflict | Unique-constraint violation. Duplicate email detail is `User with email '{email}' already exists.` using the normalized email. Splitting an expense that already has a split returns detail `Expense {id} is already split.` |
| 422 | Unprocessable Entity | The JSON shape was readable, but a field or a domain rule failed. Includes a non-string money value, more than two decimal places, amount less than or equal to `0.00`, an unknown category, a blank name or description, a malformed email, a missing required field, an impossible calendar date, `participant_ids` empty, longer than 50, or containing duplicates, a participant id that is not a registered user, and `year` or `month` outside the ranges in section 5.10. |

Unknown participants are `422`, not `404`, because the URL resource (the expense) exists and the failure is in the body. Detail: `Unknown participant user IDs: 4, 9.` with the missing ids in ascending order.

Duplicate participants detail: `participant_ids must be unique.`  
Empty participants detail: `participant_ids must contain at least one user.`

Status selection when several problems exist:

1. Invalid JSON is `400` before any domain check.
2. A missing URL entity is `404` before body rules are applied.
3. Schema and domain validation failures are `422`.
4. A unique-constraint conflict is `409`.

A rejected request does not insert or update any row.

## 7. Acceptance scenarios

1. Register Alice, then register Alice again with the same email in different capitalization. The second call returns `409`. `GET /users` returns one user.
2. `GET /users/9999` on an empty database returns `404`.
3. Create an expense for a payer id that does not exist. The call returns `404` and `GET /expenses` stays empty.
4. Create a `100.00` food expense, restart the process, and `GET` that expense. Amount, category, date, payer, and id are unchanged.
5. Split that expense across users `[1, 2, 3]`. Shares are `33.34`, `33.33`, and `33.33`. Their sum is `100.00`. A second split call returns `409`.
6. `GET /reports/monthly?year=2026&month=3` includes that expense in `food` and in `total`. `month=4` for the same year returns zeros and `highest_category` `null`.
7. `GET /reports/monthly?month=13` returns `422`.
8. `POST /expenses` with `"amount": 10.5` (a JSON number) or `"amount": "0.00"` returns `422`.
