# tasks.md — Campus Split Expense API

Execution plan for `spec.md` and `plan.md`. Each task is one feature, lands on one Git branch, and is complete only when the verification gate passes. Do not start a task by editing files outside its allowed list.

The specification documents themselves are already the work of branch `feat/sdd-documents`. The branches below are the implementation sequence that follows them.

Suggested order is top to bottom. Later tasks assume the earlier branch has been merged, because each one calls the service layer the previous task introduced.

## Verification gate

Run from the repository root after the task's tests exist:

```bash
pytest
ruff check .
mypy --strict src tests
```

All three commands must exit 0. A task is not complete while any of them reports an error. Do not mark the task done because the new code "looks right" without this gate.

## Task 1 — User service layer

**Branch:** `feat/task-1-user-service-layer`

**Goal:** Move user persistence out of the router so `POST /users`, `GET /users`, and `GET /users/{user_id}` keep the contract already locked by `tests/test_users.py`, and so later features have a service layer and a domain-error type to copy.

**Spec sections:** 3.1, 5.2, 5.3, 5.4, 6 (user `201`, `200`, `404`, `409`, and invalid JSON `400`).

**Allowed files:**

- `src/services/__init__.py`
- `src/services/errors.py`
- `src/services/user_service.py`
- `src/api/routers/users.py`
- `src/api/main.py`
- `tests/test_users.py`

**Work:**

1. Add `NotFoundError`, `ConflictError`, and `UnprocessableError` in `src/services/errors.py` as `plan.md` section 4 describes.
2. Implement `create_user`, `get_user`, and `list_users` in `user_service.py`. Preserve the current detail strings: duplicate email contains `already exists`, and a missing user is `User with ID {user_id} not found.`
3. Rewrite `users.py` so it only injects `get_session`, calls the service, and maps those exceptions to `409` and `404`.
4. Add the invalid-JSON handler in `main.py` (`plan.md` section 5).
5. Annotate the existing pytest fixtures and add one test that posts a non-JSON body to `/users` and expects `400`.

**Done when:** the existing three user tests still pass, the new `400` test passes, and the verification gate is clean. Email normalization (`Ada@School.edu` matching `ada@school.edu`) is part of this task's `create_user` behavior; add a test for it.

## Task 2 — Record and read expenses

**Branch:** `feat/task-2-expense-records`

**Goal:** A registered user can record an expense, and any client can list expenses or fetch one by id. Rows come from SQLite through the service layer.

**Spec sections:** 2.1, 2.2, 2.3, 3.2, 4 (invariants 2, 3, 4, 10), 5.5, 5.6, 5.7, 6.

**Allowed files:**

- `src/api/models.py`
- `src/services/money.py`
- `src/services/expense_service.py`
- `src/api/routers/expenses.py`
- `tests/test_expenses.py`

**Work:**

1. Add `parse_money`, `to_cents`, and `from_cents` in `money.py`. Wire `parse_money` into `ExpenseCreate.amount` as a before-validator.
2. Implement `create_expense`, `get_expense`, and `list_expenses` from `plan.md` section 7. A missing payer raises `NotFoundError` and writes nothing.
3. Replace the expenses router stub. Success statuses are `201` for create and `200` for list and get. Map `NotFoundError` to `404`.
4. Tests, using the in-memory session override from `tests/test_users.py`:
   - Create then get returns `201` then `200` with amount `"10.50"`, the submitted category, date, and payer.
   - `GET /expenses` returns rows in ascending id order.
   - Payer id `9999` returns `404` and leaves the list empty.
   - `"amount": "0.00"`, `"amount": "-1.00"`, `"amount": "1.234"`, a JSON number amount, and category `"rent"` each return `422`.

**Done when:** those tests pass and the verification gate is clean. `split_group_id` on a new expense is `null`.

## Task 3 — Even splits and penny invariance

**Branch:** `feat/task-3-penny-splits`

**Goal:** Split an existing expense across verified users so the shares sum to the original amount and every remainder cent is assigned to the first participant.

**Spec sections:** 3.3, 4 (invariants 5 through 9), 5.8, 5.9, 6, and the worked penny table.

**Allowed files:**

- `src/api/models.py`
- `src/services/money.py`
- `src/services/split_service.py`
- `src/api/routers/expenses.py`
- `tests/test_splits.py`

**Work:**

1. Add the `expense_split` table and `SplitCreate`, `SplitShare`, and `SplitRead` schemas from `plan.md` section 9.
2. Add `split_evenly` to `money.py`. Unit-test it directly for the five rows in the `spec.md` penny table, including `1.00` across six people (`0.20` then five times `0.16`) and `0.01` across two people (`0.01`, `0.00`).
3. Implement `create_split` and `get_split`. One commit writes the share rows and sets `split_group_id` to `expense-{id}`.
4. Add `POST /expenses/{expense_id}/splits` (`201`) and `GET /expenses/{expense_id}/splits` (`200`) on the expenses router.
5. HTTP tests:
   - `100.00` across three users matches `33.34`, `33.33`, `33.33`, and the sum of the returned strings parsed as `Decimal` equals `Decimal("100.00")`.
   - The following `GET` returns the same shares in position order, and `GET /expenses/{id}` shows `split_group_id` `expense-{id}`.
   - A second split returns `409`.
   - An unknown expense id returns `404`.
   - An unknown participant, a duplicate id, and an empty list each return `422` and do not set `split_group_id`.

**Done when:** the penny table and the HTTP cases pass and the verification gate is clean.

## Task 4 — Monthly summary

**Branch:** `feat/task-4-monthly-summary`

**Goal:** Given a year and a month, return the total spent, the five category totals, and the winning category.

**Spec sections:** 3.4, 4 (invariant 11), 5.10, 6, and the highest-category rule.

**Allowed files:**

- `src/api/models.py`
- `src/services/report_service.py`
- `src/api/routers/reports.py`
- `src/api/routers/__init__.py`
- `src/api/main.py`
- `tests/test_reports.py`

**Work:**

1. Add `CategoryTotal` and `MonthlySummary` to `models.py`.
2. Implement `monthly_summary`. Sum `Expense.amount` for the calendar month. Always return five categories in enum order. Set `highest_category` to `null` when the total is `0.00`. Break ties by enum order.
3. Add `GET /reports/monthly` and mount the router at `/reports` in `main.py`. Validate `year` from 2000 to 2100 and `month` from 1 to 12 with query constraints so out-of-range values are `422`.
4. Tests:
   - March 2026 with food `30.00` and transport `12.50` returns `total` `"42.50"`, those category totals, zeros for the other three, and `highest_category` `"food"`.
   - A month with no rows returns `"0.00"`, five zeros, and `highest_category` `null`.
   - Food `10.00` and transport `10.00` in the same month returns `highest_category` `"food"`.
   - An expense dated in April is absent from the March report.
   - `month=13` returns `422`.
   - A split expense contributes its full `amount` once, not the sum of its shares.

**Done when:** those cases pass and the verification gate is clean.

## Branch rules

- One task, one branch, created from the latest `main` after the previous task is merged: `git checkout -b feat/task-N-...`.
- A pull request for a task contains only that task's allowed files, plus whatever those files must import from earlier merged work.
- If a task appears to need a file outside its list, stop and update `plan.md` and this file in a separate documentation change before editing that file.
