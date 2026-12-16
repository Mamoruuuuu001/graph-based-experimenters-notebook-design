# 07 Test Plan: Graph-Based Experimenters' Notebook

| Item              | Value                                                                                                                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| System under test | The planned Experiment Notebook web app: React front end, Express + Prisma (MySQL) back end. Tests are written from the use cases and CRC cards before and during implementation.                                               |
| Framework         | Vitest (`npm test` in `back-end/`), TypeScript                                                                                                                                                                                  |
| Scope             | Automated: the domain layer in `back-end/src/domain/` (ExperimentNode, state machine, ExperimentGraph, GraphSearchEngine, NodeStorageRepository) and the service/API layer. Manual: the web UI once it is built.                |
| Isolation         | Domain tests (U) run fully offline with no database. File tests (I) write only to a temporary folder (`mkdtemp` in the OS temp directory). Service/API tests (S) need a separate test MySQL database, never the production one. |
| Traceability      | Each test name starts with its TC id (for example `TC-05 completing with zero metrics abandons the node`) and the TC row names the UC / guard it checks.                                                                        |
| Exit criteria     | 100 % of TC rows pass. Every **[MUT]** row fails when its guard is commented out (mutation guard check). All manual checks D-1 to D-12 pass on the deployed app.                                                                |

## 1. Test Files and Fixtures

| File                   | Covers                                                                                                    |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| `tests/domain.test.ts` | State machine, ExperimentNode, branchChild, ExperimentGraph, GraphSearchEngine, NodeStorageRepository     |
| `tests/node.test.ts`   | Node rules: defaults, title, metrics, codes, parameterDiff                                                |
| `tests/api.test.ts`    | Service/API flows against a test database: projects, create, grid, status, export, import, delete, access |

**Fixtures**

| Fixture           | Provides                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------ |
| `node(id, extra)` | `new ExperimentNode({ id, code: "exp-001", title: "Baseline", ...extra })`, status PLANNED |
| `running`         | A node moved to IN_PROGRESS with `transitionTo("IN_PROGRESS")`                             |
| `withMetrics`     | A node with `metrics: { accuracy: 0.91, f1: 0.90 }`                                        |
| `chain graph`     | A → B → C, plus a second branch A → D                                                      |
| `tmp dir`         | A fresh `mkdtemp` folder for NodeStorageRepository, removed after the tests                |
| `api` (S only)    | The Express app with a test database, two users and one project each                       |

## 2. Test Cases

Legend:

- **[MUT]**: mutation-guard test. It must fail if the named guard is removed from `src/domain/`.
- **U**: unit test, no I/O.
- **I**: integration test that uses the file system.
- **S**: service/API test that uses the test database.

### 2.1 State machine (UC-03)

| TC    | Ref                    | Lvl | Scenario                                   | Steps / Input                                                                                                                   | Expected                                                                                                                                                     |
| ----- | ---------------------- | --- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TC-01 | UC-03                  | U   | Transition table                           | Read `TRANSITIONS`                                                                                                              | PLANNED → IN_PROGRESS, ABANDONED. IN_PROGRESS → COMPLETED, PAUSED, ABANDONED. PAUSED → IN_PROGRESS, ABANDONED. ABANDONED → IN_PROGRESS. COMPLETED → nothing. |
| TC-02 | UC-03 2a **[MUT]**     | U   | Illegal transitions (parametrised)         | `transitionTo` from COMPLETED to every status; PLANNED → COMPLETED / PAUSED; PAUSED → COMPLETED; ABANDONED → COMPLETED / PAUSED | Each raises `IllegalTransitionError`. Status is unchanged.                                                                                                   |
| TC-03 | UC-03 Start            | U   | Execution time recorded once               | PLANNED → IN_PROGRESS → PAUSED → IN_PROGRESS                                                                                    | `executedAt` is set on the first start and is not changed by the second.                                                                                     |
| TC-04 | UC-03 main             | U   | Complete with metrics                      | `withMetrics` running node → COMPLETED                                                                                          | `completedAt` is set, `progress == 100`, `interim == false`.                                                                                                 |
| TC-05 | UC-03 3a **[MUT]**     | U   | Complete with zero metrics                 | Running node with no metrics → COMPLETED                                                                                        | Status becomes **ABANDONED** and the result has notice `NO_RESULTS_ABANDONED`. `completedAt` stays null.                                                     |
| TC-06 | UC-03 2a               | U   | Zero-metric complete from an illegal state | PLANNED node with no metrics → COMPLETED                                                                                        | Raises `IllegalTransitionError` (not abandoned).                                                                                                             |
| TC-07 | UC-03 Resume / Restart | U   | Back to In Progress                        | PAUSED → IN_PROGRESS; ABANDONED → IN_PROGRESS, each with metrics and a table                                                    | Status is IN_PROGRESS. `executedAt`, metrics and tables are kept.                                                                                            |
| TC-08 | Interview (no timeout) | U   | No automatic expiry                        | IN_PROGRESS node with `executedAt` 365 days ago                                                                                 | Status is still IN_PROGRESS. No time-based logic exists.                                                                                                     |

### 2.2 ExperimentNode create and edit (UC-01, UC-04)

| TC    | Ref                          | Lvl | Scenario                  | Steps / Input                                                                               | Expected                                                                                                                  |
| ----- | ---------------------------- | --- | ------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| TC-09 | UC-01                        | U   | New node defaults         | `new ExperimentNode({ id, code, title: "Baseline" })`                                       | Status PLANNED, `metrics == {}`, `tables == []`, `createdAt` set, `executedAt` and `completedAt` null.                    |
| TC-10 | UC-01 3a, UC-04 6a **[MUT]** | U   | Empty title               | Constructor with title `"   "`; `updateFields({ title: "" })` on a valid node               | Both raise `DomainValidationError` "title must not be empty". The valid node keeps its old title.                         |
| TC-11 | UC-04 4a **[MUT]**           | U   | Edit a COMPLETED node     | Completed node: `updateFields({ notes, parameters })`, then `updateFields({ completedAt })` | Notes and parameters change and status stays COMPLETED. Changing `completedAt` raises `CompletedAtLockedError`.           |
| TC-12 | UC-04 **[MUT]**              | U   | Status and progress rules | `updateFields({ status })`; `updateFields({ progress: 101 })` and `-1`                      | Status patch raises `DomainValidationError` (use a transition). Progress outside 0 to 100 raises `DomainValidationError`. |
| TC-13 | UC-04 6b **[MUT]**           | U   | Metric not a number       | `updateFields({ metrics: { accuracy: NaN } })` and `Infinity`                               | Raises `DomainValidationError`. Old metrics are kept.                                                                     |
| TC-14 | UC-01 step 4                 | U   | Experiment code           | `formatCode(1)`, `formatCode(11)`, `parseCodeSeq("exp-011")`, `parseCodeSeq("x")`           | `exp-001`, `exp-011`, `11`, `null`.                                                                                       |

### 2.3 Branch (UC-02)

| TC    | Ref          | Lvl | Scenario                    | Steps / Input                                                                  | Expected                                                                                                                                                                                                                 |
| ----- | ------------ | --- | --------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TC-15 | UC-02        | U   | Branch inherits             | `parent.branchChild({ id, code, title, parameters: { lr: 0.01 } })`            | Child is PLANNED. It has the parent's parameters with `lr` overridden, plus seed, version, algorithm and assignee. Metrics, tables and attachments are empty. `parentIds == [parent.id]` and the parent lists the child. |
| TC-16 | UC-02        | U   | Overrides win               | Branch with explicit seed, version and algorithm                               | The child uses the given values.                                                                                                                                                                                         |
| TC-17 | UC-02        | U   | Deep copy and parent status | Branch from a COMPLETED parent, then change the child's parameters             | The parent's parameters are unchanged and the parent stays COMPLETED.                                                                                                                                                    |
| TC-18 | UC-02 step 4 | U   | Parameter diff              | `parameterDiff({ lr: 0.01, bs: 32, wd: 1 }, { lr: 0.001, bs: 32 })`; root node | `lr` changed, `bs` inherited, `wd` new. A root node gives `{}`.                                                                                                                                                          |

### 2.4 ExperimentGraph (UC-02, UC-07, UC-08)

| TC    | Ref                  | Lvl | Scenario                      | Steps / Input                                       | Expected                                                                            |
| ----- | -------------------- | --- | ----------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- |
| TC-19 | UC-07                | U   | Rebuild edges                 | Build a graph from nodes that only list `parentIds` | `childIds`, `descendants`, `ancestors` and `roots` are correct.                     |
| TC-20 | Graph rule **[MUT]** | U   | Self-link                     | `link(A, A)`                                        | Raises `CycleDetectedError`.                                                        |
| TC-21 | Graph rule **[MUT]** | U   | Direct cycle                  | A → B, then `link(B, A)`                            | Raises `CycleDetectedError`. Edges are unchanged.                                   |
| TC-22 | Graph rule **[MUT]** | U   | Indirect cycle                | A → B → C, then `link(C, A)`                        | Raises `CycleDetectedError`.                                                        |
| TC-23 | UC-02                | U   | Extra parent                  | `link(D, C)`                                        | C has parents B and D.                                                              |
| TC-24 | UC-02                | U   | addNode with declared parents | Add node E with `parentIds: [C]` to the chain graph | E's parent is C and C lists E as a child (linked through the cycle-checked `link`). |
| TC-25 | UC-08 step 5         | U   | Delete keeps children         | `removeNode(B)` in A → B → C                        | B and all its edges are gone. C still exists and becomes a root.                    |
| TC-26 | UC-03 1a, UC-08 4a   | U   | Unknown node                  | `get("missing")`; `link("missing", A)`              | Both raise `NodeNotFoundError`.                                                     |

### 2.5 Search (UC-05)

| TC    | Ref          | Lvl | Scenario                                   | Steps / Input                                                              | Expected                                                                |
| ----- | ------------ | --- | ------------------------------------------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| TC-27 | UC-05        | U   | Keyword in title                           | `search(nodes, { q: "RESNET" })`                                           | Case-insensitive match with a snippet around the keyword.               |
| TC-28 | UC-05 step 3 | U   | Keyword in notes, text attachments, tables | Keyword that appears only in each place                                    | All three nodes match.                                                  |
| TC-29 | UC-05 step 2 | U   | Status and person filter                   | `{ status: ["COMPLETED"], assignee }`                                      | Only nodes meeting both.                                                |
| TC-30 | UC-05 step 2 | U   | Date range                                 | `{ from, to }`                                                             | Only nodes created in the range.                                        |
| TC-31 | UC-05 step 2 | U   | Metric condition                           | `accuracy >= 0.8` and every operator                                       | Correct nodes for each operator. Nodes without the metric are excluded. |
| TC-32 | UC-05 step 2 | U   | Parameter condition                        | `lr <= 0.01`; `optimizer = adam`                                           | Numeric and string comparisons both work.                               |
| TC-33 | UC-05        | U   | Sort                                       | `sort: "newest" / "oldest" / "metric"`                                     | Results in the right order.                                             |
| TC-34 | UC-05 3a     | U   | No match and read-only                     | Keyword that matches nothing; snapshot all nodes before and after a search | Returns `[]`. The nodes are unchanged.                                  |

### 2.6 File storage (NodeStorageRepository, UC-00, UC-01)

| TC    | Ref                | Lvl | Scenario                    | Steps / Input                                                       | Expected                                                                                                                                           |
| ----- | ------------------ | --- | --------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| TC-35 | Storage            | I   | Round trip                  | `saveAll` then `load` for a chain graph                             | Nodes, fields, parameters, metrics, tables and edges are equal after loading. One `.md` and one `.json` file per experiment in the project folder. |
| TC-36 | UC-06 1b           | I   | Hand-written file           | Parse a `.md` file without generated sections                       | Parsed correctly.                                                                                                                                  |
| TC-37 | Storage            | I   | Sync removes stale files    | Save, delete a node, `sync`                                         | Its `.md` and `.json` files are removed.                                                                                                           |
| TC-38 | Storage            | U   | Invalid JSON                | `parseJson("{")` and a non-object                                   | Raises `DomainValidationError`.                                                                                                                    |
| TC-39 | UC-06 1b           | U   | No frontmatter              | `parse("just text")`                                                | Raises `DomainValidationError`.                                                                                                                    |
| TC-40 | Interview (no cap) | I   | Many nodes and tricky notes | Save and load 300 nodes; notes with headings, code and a `---` line | All 300 load. Notes are kept exactly.                                                                                                              |

### 2.7 Service and API (S, test database)

| TC    | Ref                | Lvl | Scenario                  | Steps / Input                                                                          | Expected                                                                                                                                                                               |
| ----- | ------------------ | --- | ------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TC-41 | UC-00 3a/3b        | S   | Create project and cover  | Empty name; valid project; then upload a cover that is not an image, and one over 5 MB | Empty name gives 400 and nothing is created. The valid project has an empty experiment list. Both bad covers are rejected (`INVALID_IMAGE`, file too large) and the old cover is kept. |
| TC-42 | UC-01              | S   | Create experiment         | POST a title, then another                                                             | Codes `exp-001` and `exp-002`, status PLANNED. `.md` and `.json` files exist.                                                                                                          |
| TC-43 | UC-01 3b           | S   | Seed not a whole number   | POST with `seed: 1.5`                                                                  | 400 `VALIDATION_ERROR`, nothing saved.                                                                                                                                                 |
| TC-44 | UC-02 1a / 1a1     | S   | Grid search               | 2 × 2 grid with 3 seeds; empty grid; grid over 100 runs                                | 12 PLANNED children under the parent. The empty grid is rejected. The large grid gives `GRID_TOO_LARGE` and creates nothing.                                                           |
| TC-45 | UC-03              | S   | Status change persists    | Start, then complete with and without metrics                                          | Status saved. Without metrics the response has `NO_RESULTS_ABANDONED`.                                                                                                                 |
| TC-46 | UC-06              | S   | Export                    | Branch export as CSV and Markdown; whole tree as CSV, JSON and Markdown                | The branch file holds the node and its descendants only. The tree file holds every experiment.                                                                                         |
| TC-47 | UC-06 1b           | S   | Import `.md`              | Two valid files; then one valid and one invalid file                                   | The first returns `imported: 2`. The second names the invalid file and imports nothing.                                                                                                |
| TC-48 | UC-08              | S   | Delete experiment         | Delete B in A → B → C; delete B again                                                  | B and its files are gone and C is kept. The second delete returns 404 "Experiment not found".                                                                                          |
| TC-49 | UC-00 precondition | S   | Only own projects         | User 2 reads or changes user 1's project or experiment                                 | 404, nothing changed.                                                                                                                                                                  |
| TC-50 | Demo               | S   | Demo account is protected | As the demo account: change profile, password or settings                              | 403 `DEMO_READ_ONLY`. Experiments can still be edited.                                                                                                                                 |

## 3. Mutation Guard Checklist (instructor audit)

| Guard (in `back-end/src/domain/`)                          | Test that must fail when it is commented out |
| ---------------------------------------------------------- | -------------------------------------------- |
| Transition table check (`canTransition` in `transitionTo`) | TC-02                                        |
| Complete with zero metrics → ABANDONED                     | TC-05                                        |
| `completedAt` locked once COMPLETED                        | TC-11                                        |
| Status cannot be patched; progress 0 to 100                | TC-12                                        |
| Title must not be empty                                    | TC-10                                        |
| Metric must be a finite number                             | TC-13                                        |
| Self-link rejected (`link`)                                | TC-20                                        |
| Cycle detection (`wouldCreateCycle`)                       | TC-21, TC-22                                 |

## 4. Manual UI Checklist (live site, not automated)

Each check is run in the browser on the deployed app.

| #    | Check                                                                                                         | Use case |
| ---- | ------------------------------------------------------------------------------------------------------------- | -------- |
| D-1  | Create a project with a cover image, open it, edit it and delete it (with the warning).                       | UC-00    |
| D-2  | Create a Planned experiment with only a title; it gets the next code and appears in the tree.                 | UC-01    |
| D-3  | Branch an experiment, change an inherited parameter; the child shows under its parent.                        | UC-02    |
| D-4  | Grid search with 2 parameters and 3 seeds creates every combination; the heatmap shows the best cell.         | UC-02 1a |
| D-5  | Start, pause, resume and complete a run with a metric → green Completed.                                      | UC-03    |
| D-6  | Complete a run with no metrics → Abandoned, with the notice. Restart it.                                      | UC-03 3a |
| D-7  | Edit a Completed run and add a table and a text attachment; the completion time cannot be changed.            | UC-04    |
| D-8  | Keyword search plus a metric filter (accuracy >= 0.9) lists matches with snippets.                            | UC-05    |
| D-9  | Download a branch (CSV, Markdown) and the whole tree (CSV, JSON, Markdown); import a `.md` file.              | UC-06    |
| D-10 | Tree, graph and table views work; zoom in and out; clicking a node highlights its path and shows its summary. | UC-07    |
| D-11 | Delete an experiment that has children; the children stay.                                                    | UC-08    |
| D-12 | Compare 2 to 4 runs: differing values and the best metric are marked; "only differences" hides equal rows.    | UC-09    |
