# Lab 09 patterns: QBO config and monthly allocation

Dec 15, 2026 · @zhe

The reusable patterns from Lab 09: QBO input configuration, QBO monthly allocation, and the crop allocation extension. Each pattern says what it is and the problem that made it necessary.

## 1. Scope

Lab 09 closed on 2026-12-15 with the full suite green (399 tests). It built three systems on one stack (FastAPI + SQLite, React):

| System | Backend | Frontend |
| --- | --- | --- |
| QBO input configuration | Configurations, actuals, batch source initialization | QBO page: categories, source tiles, actual and projection editing |
| QBO monthly allocation | No-crop GET and atomic replace | View and edit dialogs, three methods, revision 1 only |
| Crop monthly allocation | Coverage GET, crop GET, crop PUT, all-crops PUT | Crop card entry point and badge, one dialog with view and edit, any revision |

The contract for the crop extension, with its dated decisions D1–D10, is in the separate doc *Lab 09 extension: crop allocation contracts*. Debt Schedule is the last configuration system and comes next.

## 2. Persistence and backend

**One row per month, modify-only.** `monthly_allocation` holds one row per client + forecast year + source + crop + month. Even, Spread and Manual are frontend ideas only; the database never records which method produced a schedule. A schedule is configured if and only if it has at least one row, so no status column is needed.

**Replace-on-save.** Every save deletes the rows for its identity and inserts the new ones, inside one `unit_of_work`. There is no partial update and no audit trail.

**Zero is never stored.** Every persisted `perc` is greater than 0 and at most 100. Zero months are left out of the payload, and an all-zero save is rejected rather than treated as a delete. Without this, "configured" and "not configured" would need a separate flag.

**Validate before the transaction.** Paired array lengths, months (at least one, 1–12, no duplicates) and percentages are checked before `unit_of_work` opens. Two gaps showed why this matters:

- Empty arrays passed the length check, ran the delete and inserted nothing: a silent delete.
- Duplicate months reached the unique index and came back as "allocation already exists", which blamed the data instead of the payload.

**Atomic batch writes.** The all-crops PUT loops over the given crops inside a single transaction. A failure on the second crop rolls back the first.

**The backend executes requests (D5).** It does not enforce business rules: it doesn't check that a crop is in the plan, that a source belongs to the crop plan, or which crops "all crops" means. The frontend decides when a request is sent and sends the crop IDs. A stale write can leave unused rows; those can be cleaned up later. Shape validation still belongs to the backend, because a bad payload can corrupt what a row means.

**`crop_id` is nullable.** NULL means a QBO (no-crop) schedule; a value means a crop schedule. SQLite treats NULLs as distinct in a unique index, so the no-crop path relies on atomic replace for uniqueness.

**Route order is behaviour.** FastAPI matches routes in registration order. `/crop-coverage/{client}/{year}` has three segments, like `/{client}/{year}/{source}`, and was caught by it until it was registered first. Literal routes go above parameterised routes with the same number of segments.

## 3. Adapters

**Every path ends in `return` or `throw`.** An adapter either returns validated data or throws one of three things:

| Outcome | Thrown as | Example |
| --- | --- | --- |
| Known rejection, nothing written | `ApiError('non-retryable', code, message)` | `INVALID_VALUE`, `SERVICE_BUSY` |
| FastAPI's list-shaped `detail` | `ApiError('non-retryable', 'REQUEST_VALIDATION', …)` | A missing body field |
| Anything else, outcome unknown | `unknownMutationOutcome()` | Network failure, 500, unknown code, odd body |

**Only a validated success resolves.** A 200 isn't enough; the body must have the expected shape. The crop PUTs return an empty 200, which FastAPI serialises as JSON `null`, so the adapter accepts exactly `null` and treats any other 200 body as an unknown outcome.

**A GET throws the recovery it needs.** Reads fold every failure into one `ApiError` whose type names the recovery: `refresh` for the crop plan, `refresh-coverage` for coverage, `dismiss` for a crop schedule. An empty array is a valid result, never an error.

**Shared interpretation, separate requests.** The single and all-crops PUTs share `interpretReplaceResponse` because their routes return the same codes. Each keeps its own `fetch` and network-failure path, so the URL and body stay visible per call.

**Tests run the same cases over every call.** `describe.each` over the reads and over the writes covers every status branch, empty and malformed bodies, full precision and the exact body keys, without copying tests per adapter.

## 4. Frontend ownership

**The page owns what crosses the page; the workflow owns itself.** Crop allocation was built to touch `Overview` as little as possible:

| Component | Owns |
| --- | --- |
| `Overview` | Coverage and badges, `allocationContext`, the opening check, the PUT handler through `runWrite`, error dialogs and recovery |
| `CropCard` | The entry point and the badge; drafts get neither |
| `CropAllocationDialog` | The crop schedule GET and its rows, the selected source, view/edit mode, local loading |
| `CropAllocationEditDialog` | The draft, the three methods, Apply to all crops, validation and the payload |

**A session is one nullable value.** `allocationContext` is `{ clientId, forecastYear, cropId }` or `null`. Setting it opens the session; setting it to `null` from anywhere (close, failed GET, coverage refresh, context change) unmounts both dialogs. There is no separate open/closed flag to keep in step.

**Key by the full resource identity.** The dialog is keyed by client + forecast year + crop. Every session gets a fresh instance, so its load effect runs once and its state never carries over from another crop.

**One native `<dialog>`, two bodies.** View and edit render inside the same `<dialog>`, so they can never be visible together and Esc has one place to decide: Cancel from edit, close from view, nothing while a write runs.

**Raw rows are state; everything shown is derived.** The dialog stores the GET rows and derives the per-source grouping, configured status and percentages on render. Source tabs switch locally with no request.

**Callbacks that outlive the child go through a ref.** The dialog keeps `onClose` and `onLoadError` in a ref, so its load effect depends only on the resource identity and never re-runs because `Overview` passed a new function.

**Validation lives where the draft lives.** The edit dialog builds the payload and reports an invalid draft through `onValidationError`; `Overview` shows it with `return-to-edit`. `Overview` never sees a draft.

**Fixed reference data can live in code.** The seven crop allocation sources are a constant (`CROP_ALLOCATION_SOURCES`), not a catalog fetch: they're seeded, not configurable, and don't map one-to-one onto crop plan categories. The array order is the tab order, and its first entry is the default tab.

## 5. Async and staleness

**Generation counters guard loads; writes always run to completion.** Each load bumps its own counter (`readNum`, `catalogReadNum`, `coverageReadNum`) and ignores a result whose number is no longer current. A write is never cancelled; only what happens after it is checked.

**Every dataset carries its context tag.** Plan and coverage store the client and year they were loaded for, and display requires the tag to match the URL. This is the second safeguard behind the counter: a result can be current for its own load yet belong to a context the user has left.

**Independent retrievals stay independent.** The first version had `refresh()` call `refreshCoverage()` and return its result. That turned a coverage failure into the blocking crop plan error, and made every field write refetch coverage. The split:

| Function | Global state | Session effect |
| --- | --- | --- |
| `refresh` | Through `partOfWrite` | None |
| `refreshCoverage` | Never touches `sysState` | Closes the allocation session first |
| `refreshAllocation` (dialog) | Local loading only | Failure closes the session |

**A stale guard covers failures too.** Unmounting a component only makes its own `setState` a no-op. A late failure still runs the `catch`, and a `catch` that calls a parent callback can close a newer session or show an error that belongs to nothing on screen. The dialog's load effect checks one `current` flag before acting on success *or* failure.

**A write's refresh belongs to the context it started in.** `runWrite` chooses its refresh function when the write starts, and that function holds the client and year of that render. If the user switched client while the write was in flight, the refresh loaded the old client over the new one and the badges vanished silently. The fix:

1. Keep the latest client + year in a ref, updated on every render.
2. Record the client + year when `runWrite` starts.
3. When the write settles in another context, skip the refresh and open no dialog. Success and failure both go to `notice` instead.

**Initial state never claims what hasn't happened.** Catalog status starts as `loading`; coverage starts as `null` (loading), never as an empty, "complete" result.

## 6. Errors and recovery

**Pass a recovery scenario, not a function.** `runWrite(action, recovery = "refresh")` uses the scenario to choose both the refresh (`refresh-coverage` runs `refreshCoverage`, anything else runs `refresh`) and the recovery written into its errors. Crop plan handlers kept the default and needed no change.

**Two messages after a write, never one.** "Request Rejected" means nothing was written: the dialog stays and the draft is kept (`return-to-edit`). "Change Succeeded, Refresh Failed" means it was written: the dialog closes so Save can't run twice.

**Unknown outcomes take the scenario's recovery.** `{ ...UNKNOWN_ERROR, recovery }` makes an unknown allocation write recover with `refresh-coverage`, which closes the session. The user reopens Allocation to see what was actually saved; coverage alone can't tell whether a replace succeeded.

| Scenario | Recovery |
| --- | --- |
| Crop plan retrieval failure | `refresh` |
| Catalog initialization failure | `refresh-catalog` |
| Coverage retrieval failure | Non-blocking notice, badges hidden, no dialog |
| Crop allocation retrieval failure | `dismiss` |
| Validation failure or explicit rejection | `return-to-edit` |
| Unknown crop plan write outcome | `refresh` |
| Unknown allocation write outcome | `refresh-coverage` |
| Crop plan write succeeded, refresh failed | `refresh` |
| Allocation write succeeded, refresh failed | `refresh-coverage` |

**`dismiss` needs no branch.** Closing the error dialog is already the shared first step of recovery. A failed crop schedule GET closes the session first, then reports; nothing is retried automatically.

**Non-blocking failures stay non-blocking.** A coverage failure hides the badges and shows one line under the Crops header. It never sets `error`, so it never makes the page busy.

## 7. Allocation mechanics

The pure helpers live in `monthly-allocation/allocationHelpers.js` and serve both QBO and crop allocation.

**Infer the method; never store it.** `allocationModeClassifier` ignores 0% rows. If the rest are equal within ε = 0.01 and total 100 within ε, it returns `even` (12 months) or `spread` (fewer). Anything else, including no rows, is `manual`. The classifier only picks the opening tab, so opening and saving can never rewrite a schedule the user didn't touch.

**One draft slot per method.** The draft is `{ mode, spread: 12 booleans, manual: 12 strings }`. Switching tabs never destroys work, and a tab is pre-filled only when the stored schedule classifies as its method. Manual keeps exactly what was typed, so validation can point at the bad month.

**Percentages are derived at save, never stored in the draft.** `buildAllocationPayload` returns `{ month_ids, percs }` or `{ error }`. It sends full precision (100/12, 100/k), only non-zero months, and refuses an all-blank or all-zero schedule.

**Totals inform, they don't block.** A schedule may total 40%; current production sales often do. The running total shows under / complete / over and colours only "complete".

**One grid, three behaviours.** Crop allocation uses the same 12-cell grid for the view and all three methods: read-only cells (view, Even), toggle cells (Spread), input cells (Manual). Zero months are greyed out. Percentages only, no money: the dialog repeats no engine maths, which is also why it is identical in every revision (D9).

**The edit body mounts per session.** The draft and Apply to all crops are plain component state. Mounting on Edit and unmounting on Cancel or close resets both, with no reset code.

## 8. Testing

**Test each failure at the layer that can produce it.**

| Layer | Tool | What it proves |
| --- | --- | --- |
| Service | pytest, calling the service directly | Validation returns before the transaction; mid-batch failure rolls back; SQLite errors map to outcomes |
| API | pytest + `TestClient` | Routes, status codes and error codes; outcome mapping via patched services |
| Adapter | Vitest, `fetch` stubbed | Every status branch; only a validated success resolves |
| Page | Vitest + Testing Library, adapters mocked | The behavioural contract, named after its IDs |

**Prove "before the transaction" by making the transaction fail the test.** The service tests replace `unit_of_work` with a function that raises if it's ever opened, then check the rows are unchanged.

**Force a failure partway through a batch.** Wrap the insert helper so the second call raises. Asserting the call count proves the first crop really was written inside the transaction before the rollback.

**Hand-built SQLite errors carry no error code.** `sqlite3.OperationalError("database is locked")` isn't recognised as BUSY by a code-based translator. Service tests patch the translator for the busy case and test the translator separately.

**Deferreds control timing.** Every stale-response and double-submit test holds a request open with a deferred, changes context or clicks again, then resolves it. That's how EDIT-13 caught the write-across-context bug.

**Query by role and label, scoped to the dialog.** Tests find the session with `getByRole('dialog', { name: /Monthly allocation/ })` and query inside it, which keeps "Save", "Close" and "Cancel" unambiguous across stacked dialogs.

**Mock every adapter the page imports.** The old crop plan suite broke once `Overview` started calling the coverage adapter. Adding a module that `Overview` calls means adding its mock to every page suite.

**When a test fails unexpectedly, rebuild the smallest page that runs it.** A scratch Vite project with stubs for the unsent files showed EDIT-13 passing with the fix and failing with exactly the reported error without it. That separated "the fix is wrong" from "the fix isn't in the running code" (the file hadn't been saved).

**Limits to know.** jsdom doesn't fire `cancel` on Escape, so Esc handling is checked by hand. StrictMode doubles effects in development, so two GETs appear there; the stale guard ignores the first.

## 9. Lessons for Debt Schedule

1. **Settle the data model before any UI.** The "all crops" storage choice (copies vs default plus overrides) changed the engine contract, so it came first. Model A won because it needs no resolution rule and is easy to reason about; "apply to all" became an operation scope, not a resource.
2. **Cut until each part has one job.** The design lost the all-crops dialog, the mixed-state classification, the centralised matrix, auto-initialisation and the revision lock. Each cut removed a mechanism and its tests.
3. **Keep business rules in one place.** Backend checks for crop-in-plan, source type and target crop set were proposed, then dropped (D1, D5). The frontend decides; the backend validates shape and executes.
4. **Write the contract with IDs, then name tests after them.** COV, VIEW, EDIT and CP items mapped one-to-one onto test names, which made it obvious what each failure meant and what a design change touched.
5. **Ask "whose context is this?" for every async result.** Every staleness bug in this lab was a result landing in a context it didn't belong to: a stale coverage response, a late GET failure, a write refreshing the old client.
6. **Defer decisions that the next step doesn't need.** D2's edit-tab half and D3 stayed open through the build without blocking anything.
7. **Promote shared CSS the day a second page needs it.** The allocation button moved to `config-pages.css` when the crop card reused it; crop-only styles stayed in `CropPlan.css` under one prefix.

**Open items carried forward:** the notice banner (cut for now; `notice` is set but not rendered), D2's edit opening tab for an unconfigured source, D3, D4 endpoint naming, and the engine reading crop rows by `crop_id`.
