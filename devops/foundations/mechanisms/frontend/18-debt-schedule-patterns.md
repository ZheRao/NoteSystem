# Lab 10 — Debt Schedule patterns

Dec 23, 2026 · @zhe

The reusable patterns from Lab 10, the last configuration lab: a debt schedule whose loans are consolidated into the forecast engine’s existing QBO inputs on every write. The contract it was built against is “Lab 10 — Debt Schedule implementation contract and test scenarios”.

## 1. Scope

Lab 10 added one new input system that writes into another system’s tables, without giving the forecast engine a new pathway.

| Layer | What was built | Tests |
| --- | --- | --- |
| Database | `debt_schedule` and `debt_schedule_payments`; FKs, unique month per loan, cascade delete | Service suite (SQLite) |
| Service | Create, update, delete, retrieve; consolidation into `qbo_configurations` and `monthly_allocation` in one `unit_of_work` | 70 service tests |
| API | `GET`, `POST`, `PATCH`, `DELETE` under `/forecast/inputs/debt-schedules` | 34 API tests |
| Adapters | `getDebtSchedule`, `postDebtSchedule`, `patchDebtSchedule`, `deleteDebtSchedule` | 41 adapter tests |
| Page | Source groups, loan cards, add/edit dialog, delete confirmation | 37 interaction tests |

Deferred: a table layout for sources with many loans (one client has 16 equipment loans), and per-scope concurrency control for the February 2027 PostgreSQL migration.

## 2. Persistence and consolidation

**Authoritative rows and derived rows are different things.** Loans and payments are the system of record. The QBO projections and monthly allocations they produce are derived, owned by the debt schedule even though they sit in QBO’s tables. Ownership is decided by source, not by table.

**Delete and rebuild the whole scope on every write.** Consolidation deletes every debt-owned QBO configuration (all revisions) and no-crop allocation in the client and year, then inserts fresh rows computed from all loans in the scope. Removing a source that no longer has loans needs no separate cleanup step, and there is no diff logic to get wrong.

**One transaction covers the mutation and its consequences.** The loan change, the read of the post-mutation dataset, and the derived delete and insert all run in one `unit_of_work`. Any failure, including a consolidation outcome raised as `ConsolidationError`, rolls back the loan change too. The derived rows can never be left describing a dataset that was not committed.

**Write first; let the row count prove existence.** Update and delete run the scoped `UPDATE` or `DELETE` as the first statement and treat a row count of 0 as not found. Nothing is read before the write, so SQLite takes the write lock before consolidation reads the scope. The transaction is serialized or fails; it never consolidates a stale dataset.

**Scope as a filter makes fields immutable without a rule.** `WHERE client_id = ? AND forecast_year = ? AND loan_id = ?` means a loan cannot be reached from another scope, and no write path ever sets `client_id` or `forecast_year`. The update payload simply has no such fields.

**Hardcoded ownership needs a catalog test.** `DEBT_SOURCE_IDS` names the four debt sources by id. Two tests pin it to the seed: each id’s `name_standardized` equals its key with the Debt Schedule `config_source_id`, and that config source owns exactly those four. A reseed (the PostgreSQL migration) that shifts ids fails the tests instead of deleting another system’s rows.

**Split validation by what each layer can see.** The database enforces references, uniqueness and cascading delete. Field values (ranges, positivity, non-empty name, two decimals) are checked by the service before the transaction opens. Anyone who writes to the database directly skips those checks; the contract records what each bypass can cause.

**The unique index is the last line for the reserved source.** A loan written directly onto the interest source would make consolidation insert two sets of interest allocation rows. `uq_monthly_allocation` rejects the second set, so the write fails and rolls back rather than storing duplicates.

## 3. Service and API

**Return the post-mutation dataset from every write.** Create, update and delete return the scope’s dataset as assembled inside the transaction. The frontend replaces its data with it and never sends a reload request after a write.

**Each `ORDER BY` column carries its own direction.** `ORDER BY principal_outstanding, loan_id DESC` sorts principal ascending; `DESC` binds only to `loan_id`. The correct clause is `ORDER BY principal_outstanding DESC, loan_id DESC`. Tests where every row tied on principal could not catch this.

**Keep the router a translation table.** Each endpoint maps outcomes to status codes and `ERROR_DETAIL` bodies and raises `RuntimeError` for anything unexpected, which becomes a 500. Update has no 409 branch because preflight makes `DUPLICATED` unreachable; delete has no 422.

**Override dependencies through the app, not the module.** `Depends(current_user)` stores the function object at route registration, so rebinding the name later changes nothing. Tests use `app.dependency_overrides[current_user]`, keyed by that same object.

## 4. Adapters

**Validate the shape the endpoint actually returns.** Every debt schedule endpoint returns one object. Checking `Array.isArray(data) && data.every(...)`, copied from a list endpoint, rejected every valid response. Check `isValidDebtSchedule(data)` directly.

**Guard nested arrays before calling methods on them.** `data?.loans.every(...)` throws a `TypeError` when `loans` is missing, because `?.` stops before `.every`. Inside a GET’s `try` that becomes a refresh error; in a mutation adapter, where the check runs outside the `try`, it escapes as a raw `TypeError`. Use `Array.isArray(data?.loans) && data.loans.every(...)`.

**Map only the statuses the endpoint can return.** A status an endpoint never produces (409 on update, 422 on delete) falls through to the unknown-outcome error, which is the honest classification.

**A malformed success is a refresh error, not a failure.** The write may have happened, so the adapter raises `refresh` and the page reloads from the backend instead of telling George it failed.

## 5. Frontend structure

**Native `<details>` with a fixed `open` is enough for collapsible groups.** React applies `open` once when the group mounts and leaves it alone after, so the browser keeps George’s choice across saves. Groups only render while `isDataCurrent` holds, so changing client or year remounts them expanded. Controlled state (`open` + `onToggle`) is only needed if groups must survive unmounting.

**Let the backend own ordering.** Loans arrive sorted by principal, then `loan_id`, both descending. `data.loans.filter(...)` per source keeps that order, so the page has no sort of its own to drift from the contract.

**One selected loan, several actions.** `editTarget` holds the loan for both the edit dialog and the delete confirmation; `action` (`'add' | 'edit' | 'delete'`) decides which dialog is open. Only one is ever open.

**Every `<form>` in a dialog must cancel its own submit.** The delete confirmation’s `onSubmit` handed the event straight to an async handler that never called `preventDefault()`. The browser then submitted the form as a GET to the current page, replacing the query string with the form’s (empty) fields, so client and year disappeared from the URL. Call `event.preventDefault()` in the form’s own handler and pass plain values on.

**Validate on submit, return to the draft.** `validateDraft` runs when Save is pressed and shows an error dialog with `return-to-edit`; closing it returns to the dialog with the draft intact. Money inputs are checked as text against `/^\d+(\.\d{1,2})?$/`, which rejects `""`, `"-5"`, `"abc"`, `"12.345"` and `"15,000"` in one rule. `Number()` would accept some of those, and turns a blank into 0.

## 6. Async and scope safety

**Read the scope after the `await`, not before.** A pending write that compares its response with `client_id` and `forecast_year` holds the values from when it started. If the browser navigates to another year mid-request, the old response still matches and overwrites the new year’s data. The fix keeps the latest scope in a ref set on every render, and reads it after the response arrives:

```js
const scopeRef = useRef({ client_id, forecast_year })
scopeRef.current = { client_id, forecast_year }

// in runWrite, after await mutationService()
const currentScope = scopeRef.current
if (result.client_id === currentScope.client_id && result.forecast_year === currentScope.forecast_year) {
    ++readNum.current
    setData(result)
}
```

Reading the ref at the top of `runWrite` is the same bug again: a value read before an `await` is a snapshot of that moment.

**Generation counters still guard reads.** `refresh` increments `readNum` and drops any response that is no longer the latest, so it needs no ref. `runWrite` increments `readNum` only when it accepts a result, so a write for an old scope cannot cancel the new scope’s load.

**Block Escape while busy, for every dialog at once.** A capture-phase `keydown` listener on `document`, active only while `isSysBusy`, calls `preventDefault()` on Escape. The dialog never receives its close request, so a save in flight cannot lose its dialog or draft.

## 7. Errors and recovery

| Failure | Title | Recovery |
| --- | --- | --- |
| `ApiError` type `refresh` | Request Completed; Refresh Failed | Reload from the backend, close the dialog |
| `ApiError` code `NOT_FOUND` (edit or delete) | Loan Not Found | Reload, close the dialog: the loan is gone |
| `ApiError` type `non-retryable` | Request Failed | Return to the draft |
| Validation on submit | Field-specific title | Return to the draft |
| Anything else, including non-`ApiError` exceptions | `UNKNOWN_ERROR` | Reload from the backend; never retry the write |

**Check `instanceof ApiError` in every branch.** Nesting the branches inside one `if (err instanceof ApiError)` left plain exceptions with no dialog at all. Each branch checks the type itself, and the final `else` catches everything else.

**Log the unknown branch.** A coding mistake (a misspelled variable inside the mutation builder) and a genuinely unknown server outcome look identical in the UI. `console.error(err)` in that branch tells them apart immediately.

## 8. Testing

**Test each layer for what it adds.**

| Suite | Tool | What it guards |
| --- | --- | --- |
| Service | pytest, fresh seeded SQLite per test | Consolidation, full replacement, scope isolation, rollback, catalog integrity |
| API | FastAPI `TestClient` | Paths, status codes, error bodies, response shape, `modified_by` from the signed-in user |
| Adapters | Vitest, `fetch` stubbed | Request shape, response validation, status-to-error mapping |
| Page | Vitest + React Testing Library, API modules mocked | What George sees and sends, recovery from every failure class, scope safety |

**Compare whole snapshots to prove “nothing changed”.** Every rejection, not-found and rollback test dumps the four involved tables before and after and asserts they are equal. One assertion covers loans, payments and both derived tables, including rows a narrower check would miss.

**Force failures where the code calls them.** Rollback tests replace `_post_allocation_debt_sources` on the service module with a function that raises; API tests replace the service function on the router module. Both work because the caller looks the name up in its own module at call time.

**Don’t let a helper depend on the order under test.** `_created_loan_id` took the first loan in the result, which was the newest only while loans were sorted by `loan_id`. It now takes the largest `loan_id`, which is order-independent because `AUTOINCREMENT` never reuses ids.

**Give ordering tests a difference in every sort column.** The original ordering test created loans that tied on principal, so it only exercised the `loan_id` tie-break and passed with principal sorted the wrong way. The replacement creates a small loan first and two tied larger loans after it, so the expected order differs from both creation order and id order.

**Assert with the app’s own formatter.** The summary uses `formatValue`, whose output the tests guessed wrong. Comparing against `formatValue(32500)` keeps the tests aligned with whatever the helper does.

**Write scenarios that can fail for the right reason.** The navigation test held a POST open, navigated to another year, then released the old response. It failed until the scope check read the ref after the `await`, which is exactly the bug it was written to find.

**Test what jsdom can’t show through the mechanism.** jsdom’s `<dialog>` ignores Escape, so the Escape test dispatches a `keydown` and checks whether the page’s handler cancelled it: not while idle, cancelled while a save is pending.

**Setup that a Vitest suite needs without `globals: true`:**

- `import "@testing-library/jest-dom/vitest"` registers `toBeEnabled`, `toHaveValue` and the rest; without it every such assertion fails as an invalid Chai property.
- `cleanup()` in `afterEach`: React Testing Library only removes rendered trees automatically when Vitest globals are on. Without it, pages from earlier tests pile up and queries find several copies.
- A minimal `showModal` / `close` polyfill for `<dialog>`, installed only if missing.
- `DEFAULT_SUCCESS_DURATION` mocked to 0, so tests don’t wait for the success dialog.
- `createMemoryRouter` + `RouterProvider` when a test must navigate mid-request; `MemoryRouter` everywhere else.
- user-event cannot select a disabled `<option>`, so the “no source” case simply never picks one.

## 9. Styling

**Never put a darker layer inside a lighter one.** Twice in this lab a black or near-black element sat inside a grey surface (inputs inside the grey dialog, then paid months inside the grey card), and both read as holes. Surfaces should step one way only: page, then card or dialog, then content that is the same or lighter.

| Element | Surface | Marked by |
| --- | --- | --- |
| Loan dialog | `--surface-card` (`.dialog.loan-dialog`) | Its own background |
| Fields inside the dialog | Transparent | `--border-strong`, `--border-raised` on hover |
| Empty month on a card | Transparent | `--border` and faint text |
| Paid month on a card | `--surface-raised`, lighter than the card | Brighter border, white bold amount |

**Highlight by lifting, not by contrast against black.** The paid month is the only filled box in the grid, so it stands out without a darker layer. Empty months recede by having no fill at all.

**Draw radios by hand when the native ones are too subtle.** `appearance: none` gives a hollow grey ring when off and a light ring with a solid dot when on; an inset shadow in the dialog’s colour draws the gap between ring and dot. The unselected label dims through `:has(input:not(:checked))`.

**Quiet destructive actions until intent shows.** The pencil and trash look the same grey at rest; only the trash turns `--danger` on hover or focus, with a 4px gap between them.

**Cap a responsive grid at four columns with `max()`.** `repeat(auto-fill, minmax(max(120px, (100% - 3 * gap) / 4), 1fr))` keeps the minimum column at a quarter of the row, so the grid never exceeds four months per row and wraps to fewer when a month would drop below 120px.

**Scope overrides to the feature.** Every override lives under `.loan-dialog`, `.loan-card` or `.month-tile` in `DebtSchedule.css`, so the shared `global.css` and `config-pages.css` stay untouched.

## 10. Bug log and lessons

Every bug Lab 10 found, newest first, with the guard that now catches it.

| Bug | Cause | Guard |
| --- | --- | --- |
| An old write’s response wiped the newly navigated year | Scope compared with values captured before the `await` | Ref read after the `await`; navigation interaction test |
| Same bug survived the first fix | Ref read at the top of `runWrite`, before the `await` | Same test |
| Interaction tests found several copies of the page | No `cleanup()` with Vitest globals off | `afterEach(cleanup)` |
| Plain exceptions showed no error dialog | Fallback `else` nested inside `instanceof ApiError` | Every branch checks the type; unknown-error interaction test |
| A non-retryable error crashed the `catch` | Typo `rr.type` | Backend-rejection interaction test |
| Delete cleared client and year from the URL | Confirmation form submitted natively as GET | `preventDefault` in the form; scope-kept assertion |
| Escape could crash the delete confirmation | `onCancel` read an undefined `isPending` | Uses the `isBusy` prop; page-wide Escape guard |
| POST reported an unknown outcome, no request sent | `interest_included` was an undefined variable | Exact-payload interaction test |
| GET rejected every valid response | Validity check inverted when moving from array to object | Adapter tests |
| Adapters expected an array | List-endpoint check copied to an object endpoint | Adapter tests |
| Loans sorted principal ascending | `DESC` applied to `loan_id` only | Ordering test with differing principals |
| Test helper picked the wrong new loan | Assumed newest-first order | Helper takes the largest `loan_id` |
| Month labels all showed the forecast year | Read `fiscal_year_end` from an id | Fiscal ordering card test |
| Card months crashed on real data | `for…of` over a plain object | `Object.entries` |

### Lessons

1. Decide ownership by source, not by table, and rebuild the derived rows of the whole scope in the same transaction as the change that caused them.
2. Let the write prove existence: a scoped `UPDATE` or `DELETE` whose row count is 0 needs no read beforehand, and keeps the transaction write-first.
3. Hardcoded ids are fine when a test pins them to the seed.
4. In SQL, each `ORDER BY` column needs its own direction; in tests, each sort column needs data that differs.
5. In async code, anything read before an `await` is a snapshot. Read the latest state through a ref after the response arrives.
6. Every `<form>` handler cancels the native submit itself, before doing anything async.
7. Check `instanceof` in each error branch and keep one unconditional fallback; log what the fallback catches.
8. Validate the shape an endpoint actually returns, and guard nested arrays before calling methods on them.
9. When the tests disagree with the code, check the tests’ assumptions first (formatter output, test setup), then the code. Lab 10 had both kinds.
10. Surfaces step lighter, never darker: highlight by lifting an element, and let the rest recede.

**Open items:** a table layout for sources with many loans; per-scope concurrency control and a recheck of `DEBT_SOURCE_IDS` in the February 2027 PostgreSQL migration.
