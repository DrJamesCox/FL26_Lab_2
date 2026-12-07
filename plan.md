# plan.md — Campus Split Expense API

Architectural blueprint for fulfilling `spec.md` in this repository. Behavior, money rules, and status codes are defined only in `spec.md`. This document decides layers, dependencies, and the exact files that implement them.

## 1. Technology choices

| Concern | Choice |
| --- | --- |
| Language | Python 3.11+ |
| HTTP | FastAPI |
| Models and queries | SQLModel (`select`, `session.exec`, `session.get`). No raw SQL strings. |
| Database | SQLite file `database.db` at the process working directory, via `src/api/database.py`. |
| Validation models | Pydantic v2 models through SQLModel. |
| Server | Uvicorn. |
| Tests | pytest and FastAPI `TestClient`. Tests override `get_session` with an in-memory SQLite engine using `StaticPool`. |
| Lint and types | `ruff check` and `mypy --strict`, already configured in `pyproject.toml`. |

The production engine stays file-backed so rows survive a restart. Tests do not open `database.db`.

## 2. Layer separation

Three layers. Each layer may call the one below it. A lower layer does not import a higher one.

### 2.1 Routing layer — `src/api/routers/`

Routers accept HTTP, declare the status code of the success path, call one service function, and translate domain exceptions into the status codes in `spec.md` section 6.

A router function does not call `select`, `session.add`, `session.commit`, or `session.get`. It does not compute split shares or monthly totals.

### 2.2 Service layer — `src/services/`

Services enforce the invariants in `spec.md` section 4, read and write through a `Session` argument, and return model objects. They raise the domain exceptions in section 4 of this plan. They do not import FastAPI and they do not raise `HTTPException`.

### 2.3 Storage layer — `src/api/models.py` and `src/api/database.py`

`models.py` holds table models (`table=True`) and the request or response schemas (`UserCreate`, `UserRead`, `ExpenseCreate`, `ExpenseRead`, split schemas, and `MonthlySummary`).

`database.py` owns the engine, `init_db()`, and `get_session()`. Those functions already exist and stay the only place that calls `create_engine`.

`src/api/main.py` constructs the FastAPI app, runs `init_db()` on startup, mounts routers, and registers the JSON parse handler in section 5.

## 3. Dependency management

Route functions take the database session with FastAPI dependency injection:

```python
session: Session = Depends(get_session)
```

The router passes that session into the service. Services never construct a session or an engine. Tests replace `get_session` through `app.dependency_overrides` and do not patch global state inside services.

## 4. Domain exceptions

File: `src/services/errors.py`

| Exception | Mapped HTTP status | Raised when |
| --- | --- | --- |
| `NotFoundError` | 404 | A user id or expense id required by the URL or by `paid_by_id` is absent. `detail` matches the strings in `spec.md` section 6. |
| `ConflictError` | 409 | Normalized email already exists, or the expense already has a split. |
| `UnprocessableError` | 422 | A domain rule failed after the body parsed: unknown participants, duplicate participants, empty participants. |

Each exception carries `detail: str`.

Router pattern, repeated in each router and not inside services:

```python
try:
    user = user_service.create_user(session, user_in)
except ConflictError as exc:
    raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=exc.detail) from exc
```

Schema failures (wrong types, missing fields, query `year` or `month` out of range, category enum mismatch) stay on FastAPI's `422` validation response. Services do not re-implement those checks.

## 5. Invalid JSON

`src/api/main.py` registers a handler for `RequestValidationError`. When the error is a JSON decode failure, the handler returns `400` with `{"detail": "Request body is not valid JSON."}`. Every other request-validation error stays `422`. This is what makes the `400` versus `422` split in `spec.md` hold on FastAPI's default parser.

## 6. Money handling

File: `src/services/money.py`

All three functions are fully typed and use `decimal.Decimal` and `int` only.

| Function | Contract |
| --- | --- |
| `parse_money(value: object) -> Decimal` | Accepts only a `str`. Rejects JSON numbers, more than two fractional digits, and values that are not exact at the cent. Returns a `Decimal` quantized to `Decimal("0.01")`. |
| `to_cents(amount: Decimal) -> int` | `int((amount * 100).to_integral_value())` for a value already quantized to the cent. |
| `from_cents(cents: int) -> Decimal` | `Decimal(cents) / Decimal(100)`, quantized to `Decimal("0.01")`. |
| `split_evenly(amount: Decimal, count: int) -> list[Decimal]` | Implements `spec.md` invariant 9. Index 0 receives every remainder cent. `count` is at least 1. The returned list sums to `amount`. |

`ExpenseCreate.amount` uses a Pydantic `BeforeValidator` that calls `parse_money`, then the existing `gt=Decimal("0.00")` constraint. A zero or negative amount remains a `422`.

`Expense.amount` and `ExpenseSplit.amount` stay `Decimal` columns with `decimal_places=2`. Nothing in the money path annotates a value as `float`.

## 7. Service interfaces

Signatures are the ones implementation tasks are allowed to call. Extra public helpers need a change to this plan first.

`src/services/user_service.py`

```python
def create_user(session: Session, data: UserCreate) -> User: ...
def get_user(session: Session, user_id: int) -> User: ...
def list_users(session: Session) -> list[User]: ...
```

`create_user` trims `name`, trims and lowercases `email`, and checks uniqueness with `select(User).where(User.email == normalized)` before insert. `list_users` orders by `User.id` ascending.

`src/services/expense_service.py`

```python
def create_expense(session: Session, data: ExpenseCreate) -> Expense: ...
def get_expense(session: Session, expense_id: int) -> Expense: ...
def list_expenses(session: Session) -> list[Expense]: ...
```

`create_expense` loads the payer with `session.get(User, data.paid_by_id)` and raises `NotFoundError` when the payer is missing. It writes `split_group_id=None`. `list_expenses` orders by `Expense.id` ascending.

`src/services/split_service.py`

```python
def create_split(session: Session, expense_id: int, participant_ids: list[int]) -> SplitRead: ...
def get_split(session: Session, expense_id: int) -> SplitRead: ...
```

`create_split` loads the expense, rejects an expense that already has `split_group_id` set or already has split rows (`ConflictError`), rejects an empty list, a list longer than 50, or duplicate ids (`UnprocessableError`), and rejects any id that `session.get(User, ...)` cannot find (`UnprocessableError`). It calls `split_evenly`, inserts one `ExpenseSplit` per participant with `position` equal to the list index, sets `expense.split_group_id` to `f"expense-{expense_id}"`, and commits once. `get_split` returns shares ordered by `position` and does not require a split to exist.

`src/services/report_service.py`

```python
def monthly_summary(session: Session, year: int, month: int) -> MonthlySummary: ...
```

The query selects `Expense` rows. The service keeps a row when `expense_date.year == year` and `expense_date.month == month`, sums `amount` with `Decimal`, and fills all five categories. It does not read `expense_split` and it does not use `float`.

## 8. Router map

| Router file | Prefix mounted in `main.py` | Tag | Endpoints |
| --- | --- | --- | --- |
| `src/api/routers/users.py` | `/users` | `Users` | `POST ""`, `GET ""`, `GET "/{user_id}"` |
| `src/api/routers/expenses.py` | `/expenses` | `Expenses` | `POST ""`, `GET ""`, `GET "/{expense_id}"`, `POST "/{expense_id}/splits"`, `GET "/{expense_id}/splits"` |
| `src/api/routers/reports.py` | `/reports` | `Reports` | `GET "/monthly"` |

`GET /health` stays on the app in `src/api/main.py`.

Static paths are declared as they are above. There is no `GET /expenses/summary`, so the monthly report cannot be captured by `/{expense_id}`.

## 9. Model additions

Existing `User`, `UserCreate`, `UserRead`, `Category`, `Expense`, `ExpenseCreate`, and `ExpenseRead` remain the source of those shapes. Changes allowed on top of them:

- `ExpenseCreate.amount` gains the `parse_money` validator from section 6.
- New table `ExpenseSplit` with `__tablename__ = "expense_split"` and `UniqueConstraint("expense_id", "user_id")`.
- New schemas `SplitCreate`, `SplitShare`, `SplitRead`, `CategoryTotal`, and `MonthlySummary` in `src/api/models.py`.

`Category` stays the `str` enum already in `models.py`. `MonthlySummary.by_category` is a `list[CategoryTotal]` in enum declaration order, which keeps the response typed under `mypy --strict`.

## 10. Current code this plan inherits

Already present and kept:

- `src/api/database.py` file engine, `init_db`, and `get_session`.
- `src/api/main.py` lifespan, `/health`, and the users and expenses router mounts.
- `src/api/models.py` user and expense tables, including `Expense.amount` as `Decimal` with `decimal_places=2` and `gt=Decimal("0.00")`, and `paid_by_id` foreign key `user.id`.
- `src/api/routers/users.py` behavior for create (`201`), duplicate email (`409` with `already exists` in the detail), get (`200` or `404`), and list (`200`).
- `tests/test_users.py` covering those three user outcomes.
- `src/api/routers/expenses.py` is a stub. Expense, split, and report behavior is not implemented yet.

Gap to close before new features: `users.py` still queries and commits inside the router. Task 1 moves that work into `user_service` without changing the HTTP contract those tests already lock.

## 11. File tree

Paths are relative to the repository root. Implementation does not add directories beyond this tree.

```
spec.md
plan.md
tasks.md
Story.md
pyproject.toml
.cursorrules
src/api/__init__.py
src/api/main.py
src/api/database.py
src/api/models.py
src/api/routers/__init__.py
src/api/routers/users.py
src/api/routers/expenses.py
src/api/routers/reports.py
src/services/__init__.py
src/services/errors.py
src/services/money.py
src/services/user_service.py
src/services/expense_service.py
src/services/split_service.py
src/services/report_service.py
tests/__init__.py
tests/test_users.py
tests/test_expenses.py
tests/test_splits.py
tests/test_reports.py
```

`database.db` is runtime state. It is not a source file and it is not committed.

## 12. Verification

From the repository root, with the dev extras installed:

```bash
pytest
ruff check .
mypy --strict src tests
```

A change is done only when all three commands exit 0. `pyproject.toml` already sets `mypy` to `strict` and puts `src` on the pytest `pythonpath`. New tests use the same in-memory session override as `tests/test_users.py`, and every test function and fixture has a return annotation.
