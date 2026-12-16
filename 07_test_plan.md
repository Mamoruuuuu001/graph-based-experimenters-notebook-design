# 07 Test Plan: Experiment Notebook

| Item              | Value                                                                                                                                                                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| System under test | The Experiment Notebook web app: a React front end, and an Express + Prisma (MySQL) back end.                                                                                                                                                                                                    |
| What is tested    | Prof. Loke's requirements R1–R18 and the invariants I1–I9 (`01_problem_brief.md`), through the use cases UC-01 to UC-07 (`02_use_cases.md`). Class and method names follow `03_crc_cards.md` and `04_class_diagram.puml`.                                                                        |
| Framework         | Vitest (`npm test` in `back-end/`), TypeScript.                                                                                                                                                                                                                                                  |
| Scope             | **Automated:** the domain classes in `back-end/src/domain/` (`ExperimentNode`, `StateMachine`, `ExperimentGraph`, `ParameterDiff`, `GraphSearchEngine`, `NodeStorageRepository`) and the API (`ExperimentService`, `ProjectService`, `Workspace`). **Manual:** the web screens on the live site. |
| Isolation         | Unit tests (U) need no database and no files. File tests (I) write only to a temporary folder (`mkdtemp`). API tests (S) use a separate test MySQL database, never the live one.                                                                                                                 |
| Traceability      | Each test name starts with its TC id (for example `TC-05 completing with zero metrics abandons the node`). The **Ref** column names the use case, requirement and invariant it checks.                                                                                                           |
| Exit criteria     | Every TC row passes. Every **[MUT]** row fails when its guard is removed from the code. The manual checks M-1 to M-10 pass on the live site.                                                                                                                                                     |

## 1. Test files and fixtures

| File                   | Covers                                                                                                                            | State                  |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `tests/domain.test.ts` | `StateMachine`, `ExperimentNode`, `branchChild`, `ParameterDiff`, `ExperimentGraph`, `GraphSearchEngine`, `NodeStorageRepository` | Exists (53 tests pass) |
| `tests/node.test.ts`   | The remaining node rules: defaults, title, metric values, codes, no timeout                                                       | Planned                |
| `tests/api.test.ts`    | The API on a test database: no login, create, branch, status, edit, search, download                                              | Planned                |

The **Code** column in Section 2 shows which test file holds each TC:

- ✓ = already in `tests/domain.test.ts`;
- _planned_ = to be written in the file above.

**Fixtures**

| Fixture        | Provides                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------ |
| `node(extra)`  | `new ExperimentNode({ id, code: "exp-001", title: "Baseline", ...extra })`, status PLANNED |
| `running`      | A node moved to IN_PROGRESS with `transitionTo("IN_PROGRESS")`                             |
| `withMetrics`  | A node with `metrics: { accuracy: 0.91, f1: 0.90 }`                                        |
| `chain graph`  | A → B → C, plus a second branch A → D                                                      |
| `tmp dir`      | A fresh `mkdtemp` folder for `NodeStorageRepository`, removed after the tests              |
| `api` (S only) | The Express app on a test database with one shared workspace and one project               |

## 2. Test cases

Legend:

- **U** = unit test, no I/O.
- **I** = uses the file system.
- **S** = uses the API and a test database.
- **[MUT]** = mutation-guard test: it must fail if the named guard is removed from `back-end/src/domain/`.

### 2.1 Status changes (UC-03; R10, R11, R12, R14; I1, I2, I7)

| TC    | Ref                         | Lvl | Scenario                               | Steps / Input                                                                | Expected                                                                                                                                                     | Code    |
| ----- | --------------------------- | --- | -------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| TC-01 | UC-03, R10, I1              | U   | Transition table                       | Read `StateMachine.TRANSITIONS`                                              | PLANNED → IN_PROGRESS, ABANDONED. IN_PROGRESS → COMPLETED, PAUSED, ABANDONED. PAUSED → IN_PROGRESS, ABANDONED. ABANDONED → IN_PROGRESS. COMPLETED → nothing. | ✓       |
| TC-02 | UC-03 E1, I1 **[MUT]**      | U   | Every move, allowed or not             | `transitionTo` for every pair of statuses                                    | Allowed pairs change the status. Every other pair throws `IllegalTransitionError` and the status stays the same.                                             | ✓       |
| TC-03 | UC-03, R5, I7               | U   | Start time recorded once               | PLANNED → IN_PROGRESS → PAUSED → IN_PROGRESS                                 | `executedAt` is set on the first start and not changed by the second.                                                                                        | ✓       |
| TC-04 | UC-03 main                  | U   | Complete with a metric                 | `withMetrics` running node → COMPLETED                                       | Status COMPLETED, `completedAt` set, `progress == 100`, `interim == false`.                                                                                  | ✓       |
| TC-05 | UC-03 A1, R12, I2 **[MUT]** | U   | Complete with no metric                | Running node with no metrics → COMPLETED                                     | Status becomes **ABANDONED** with notice `NO_RESULTS_ABANDONED`. `completedAt` stays null.                                                                   | ✓       |
| TC-06 | UC-03 E1, I1                | U   | No-metric complete from a wrong status | PLANNED node with no metrics → COMPLETED                                     | Throws `IllegalTransitionError` (not abandoned).                                                                                                             | ✓       |
| TC-07 | UC-03 A3, R11               | U   | Back to In Progress                    | PAUSED → IN_PROGRESS; ABANDONED → IN_PROGRESS, each with metrics and a table | Status IN_PROGRESS. `executedAt`, metrics and tables are kept.                                                                                               | planned |
| TC-08 | UC-03 A5, R14               | U   | No automatic expiry                    | IN_PROGRESS node with `executedAt` 365 days ago                              | Still IN_PROGRESS. Nothing changes or is deleted by time.                                                                                                    | planned |

### 2.2 Create and plan (UC-01; R1, R4, R5, R6; I3, I5)

| TC    | Ref                    | Lvl | Scenario                | Steps / Input                                                                     | Expected                                                                                                              | Code    |
| ----- | ---------------------- | --- | ----------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------- |
| TC-09 | UC-01, R6, I3          | U   | New experiment defaults | `new ExperimentNode({ id, code, title: "Baseline", assignee: "Researcher B" })`   | Status PLANNED, assignee kept, `metrics == {}`, `tables == []`, `createdAt` set, `executedAt` and `completedAt` null. | planned |
| TC-10 | UC-01 E1, I5 **[MUT]** | U   | Empty title             | Constructor with title `"   "`; `updateFields({ title: "" })` on a valid node     | Both throw `DomainValidationError` "title must not be empty". The valid node keeps its old title.                     | planned |
| TC-11 | UC-01, R1              | U   | Any parameters          | Node with parameters of any names and text, number and true/false values          | All parameters are kept exactly.                                                                                      | planned |
| TC-12 | UC-01                  | U   | Experiment code         | `formatCode(1)`, `formatCode(11)`, `parseCodeSeq("exp-011")`, `parseCodeSeq("x")` | `exp-001`, `exp-011`, `11`, `null`.                                                                                   | planned |

### 2.3 Record results and edit (UC-04; R7, R8, R13; I5, I7, I8)

| TC    | Ref                             | Lvl | Scenario                       | Steps / Input                                                                                   | Expected                                                                                                                                         | Code    |
| ----- | ------------------------------- | --- | ------------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| TC-13 | UC-04, R7, R8                   | U   | Built-in metrics, tables, text | `updateFields({ metrics: { accuracy, f1, auc, loss }, tables: [...], attachments: [...] })`     | All are saved; a custom metric such as `loss` is allowed.                                                                                        | planned |
| TC-14 | UC-04 A1, R13, I7, I8 **[MUT]** | U   | Edit a COMPLETED run           | Completed node: `updateFields({ title, notes, metrics })`, then `updateFields({ completedAt })` | The edits are saved and the status stays COMPLETED. Changing `completedAt` throws `CompletedAtLockedError`.                                      | ✓       |
| TC-15 | UC-04, I1, I5 **[MUT]**         | U   | Status and progress rules      | `updateFields({ status })`; `updateFields({ progress: 101 })` and `-1`                          | A status patch throws `DomainValidationError` (status changes only through a transition). Progress outside 0–100 throws `DomainValidationError`. | ✓       |
| TC-16 | UC-04 E1, I5 **[MUT]**          | U   | Metric not a number            | `updateFields({ metrics: { accuracy: NaN } })` and `Infinity`                                   | Throws `DomainValidationError`. The old metrics are kept.                                                                                        | planned |

### 2.4 Branch (UC-02; R9; I3, I4)

| TC    | Ref           | Lvl | Scenario                  | Steps / Input                                                                                                                              | Expected                                                                                                                                                                                                                                                                 | Code    |
| ----- | ------------- | --- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| TC-17 | UC-02, R9, I3 | U   | Branch inherits           | Completed parent with parameters, seed, version, algorithm and results; `branchChild({ title, parameters: { lr: 0.1, augment: "flip" } })` | The child is PLANNED with the parent's parameters, `lr` changed and `augment` added, and the same seed, version and algorithm. Metrics, tables and attachments are empty. `parentIds == [parent.id]`; the parent lists the child; the parent's parameters are unchanged. | ✓       |
| TC-18 | UC-02, R9     | U   | Inherited / changed / new | `ParameterDiff.compare(child, parent)` from TC-17                                                                                          | `lr` changed, `batch_size` and `optimizer` inherited, `augment` new.                                                                                                                                                                                                     | ✓       |
| TC-19 | UC-02         | U   | Overrides win             | Branch with explicit seed, version and algorithm                                                                                           | The child uses the given values.                                                                                                                                                                                                                                         | ✓       |
| TC-20 | UC-02 A1      | U   | Branch from a branch      | Branch from a child                                                                                                                        | Three levels: the grandchild's ancestors are the child and the root.                                                                                                                                                                                                     | planned |

### 2.5 Graph (UC-02, UC-07; R4, R9, R16; I4, I9)

| TC    | Ref          | Lvl | Scenario                         | Steps / Input                                       | Expected                                                                 | Code    |
| ----- | ------------ | --- | -------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------ | ------- |
| TC-21 | UC-07, R16   | U   | Rebuild links                    | Build a graph from nodes that only list `parentIds` | `childIds`, `descendants`, `ancestors` and `roots` are correct.          | ✓       |
| TC-22 | I4 **[MUT]** | U   | Self-link                        | `link(A, A)`                                        | Throws `CycleDetectedError`.                                             | ✓       |
| TC-23 | I4 **[MUT]** | U   | Direct cycle                     | A → B, then `link(B, A)`                            | Throws `CycleDetectedError`. Links are unchanged.                        | ✓       |
| TC-24 | I4 **[MUT]** | U   | Indirect cycle                   | A → B → C, then `link(C, A)`                        | Throws `CycleDetectedError`.                                             | ✓       |
| TC-25 | UC-02        | U   | Extra parent                     | `link(D, C)`                                        | C has parents B and D.                                                   | ✓       |
| TC-26 | UC-02        | U   | Add a node with declared parents | Add E with `parentIds: [C]`                         | E's parent is C and C lists E (linked through the cycle-checked `link`). | ✓       |
| TC-27 | I9 (T)       | U   | Delete keeps children            | `removeNode(B)` in A → B → C                        | B and its links are gone. C remains and becomes a root.                  | ✓       |
| TC-28 | UC-07        | U   | Unknown experiment               | `get("missing")`; `link("missing", A)`              | Both throw `NodeNotFoundError`.                                          | planned |

### 2.6 Search (UC-05; R17)

| TC    | Ref          | Lvl | Scenario                          | Steps / Input                                                                            | Expected                                                                              | Code    |
| ----- | ------------ | --- | --------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------- |
| TC-29 | UC-05, R17   | U   | Keyword, ignoring case            | `search(nodes, { q: "RESNET" })`                                                         | Matches regardless of case, with a snippet around the keyword.                        | ✓       |
| TC-30 | UC-05 step 3 | U   | Keyword in notes, text and tables | A keyword that appears only in notes, only in a text attachment, or only in a table cell | All three experiments match.                                                          | ✓       |
| TC-31 | UC-05 step 2 | U   | Status and person filters         | `{ status: ["COMPLETED"], assignee }`                                                    | Only experiments that meet both.                                                      | ✓       |
| TC-32 | UC-05 step 2 | U   | Date range                        | `{ from, to }`                                                                           | Only experiments created in the range.                                                | ✓       |
| TC-33 | UC-05 step 2 | U   | Metric condition                  | `accuracy >= 0.8`, and every operator                                                    | The right experiments for each operator; experiments without the metric are left out. | ✓       |
| TC-34 | UC-05 step 2 | U   | Parameter condition               | `lr <= 0.01`; `optimizer = adam`                                                         | Both number and text comparisons work.                                                | ✓       |
| TC-35 | UC-05        | U   | Sort                              | `sort: "newest" / "oldest" / "metric"`                                                   | Results in the right order.                                                           | ✓       |
| TC-36 | UC-05 A1     | U   | No match, read only               | A keyword that matches nothing; compare all nodes before and after                       | Returns `[]`. No experiment is changed.                                               | planned |

### 2.7 Storage in JSON, one folder per project (UC-01, UC-06; R2, R3, R4)

| TC    | Ref    | Lvl | Scenario                                   | Steps / Input                                                             | Expected                                                                                                                                                                        | Code    |
| ----- | ------ | --- | ------------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| TC-37 | R2, R3 | I   | Save and load                              | `saveAll` then `load` for a small tree                                    | The project folder holds one `.json` (and a readable `.md`) per experiment. The JSON holds every field. After loading, fields, parameters, metrics, tables and links are equal. | ✓       |
| TC-38 | R2     | I   | Deleted experiment removed from the folder | Save, remove one node, `sync`                                             | Its `.json` and `.md` files are removed.                                                                                                                                        | ✓       |
| TC-39 | R2     | U   | Bad files                                  | `parseJson("{")`, a JSON that is not an object, `parse("just text")`      | Each throws `DomainValidationError`.                                                                                                                                            | ✓       |
| TC-40 | R4     | I   | No hard cap                                | Save and load 300 experiments; notes with headings, code and a `---` line | All 300 load. Notes are kept exactly.                                                                                                                                           | planned |

### 2.8 API on a test database (S)

| TC    | Ref           | Lvl | Scenario               | Steps / Input                                                               | Expected                                                                                                                                                | Code    |
| ----- | ------------- | --- | ---------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| TC-41 | R18           | S   | No login               | `GET /api/projects` with no token; `POST /api/auth/login`                   | Projects of the shared workspace are returned (200). There is no login route (404).                                                                     | planned |
| TC-42 | UC-01, R2, R3 | S   | Create experiment      | Create a project, then post two experiments                                 | Codes `exp-001` and `exp-002`, status PLANNED. Their `.json` files exist in the project's folder.                                                       | planned |
| TC-43 | UC-01 E1, I5  | S   | Invalid input          | Post an empty title; post `seed: 1.5`                                       | 400 / 422 with the reason. Nothing is saved.                                                                                                            | planned |
| TC-44 | UC-02, R9     | S   | Branch                 | Branch an experiment with one changed parameter                             | 201. The child is PLANNED under the parent, with `parameterSources` showing inherited / changed / new.                                                  | planned |
| TC-45 | UC-03, R12    | S   | Status change is saved | Start, then complete with and without a metric                              | The status is saved. Without a metric the reply has `NO_RESULTS_ABANDONED` and the status is ABANDONED. An illegal move gives 409 `ILLEGAL_TRANSITION`. | planned |
| TC-46 | UC-04, R13    | S   | Edit a completed run   | Patch notes and metrics of a COMPLETED experiment; then patch `completedAt` | The edit is saved (200). Changing `completedAt` gives 422 `COMPLETED_AT_LOCKED`.                                                                        | planned |
| TC-47 | UC-05         | S   | Search                 | `GET /search?q=...&status=COMPLETED&metric=accuracy&mop=>=&mvalue=0.9`      | Only matching experiments, each with a snippet.                                                                                                         | planned |
| TC-48 | UC-06, R15    | S   | Download as JSON       | Export a branch (`root=<id>`) and the whole tree as JSON                    | The branch file holds the experiment and its descendants only. The tree file holds every experiment.                                                    | planned |

## 3. Mutation-guard checklist (instructor audit)

| Guard in `back-end/src/domain/`                                   | Test that must fail when the guard is removed |
| ----------------------------------------------------------------- | --------------------------------------------- |
| Transition check (`StateMachine.canTransition` in `transitionTo`) | TC-02                                         |
| Complete with no metric → ABANDONED                               | TC-05                                         |
| `completedAt` locked once COMPLETED                               | TC-14                                         |
| Status cannot be patched; progress 0 to 100                       | TC-15                                         |
| Title must not be empty                                           | TC-10                                         |
| Metric must be a finite number                                    | TC-16                                         |
| Self-link rejected (`link`)                                       | TC-22                                         |
| Cycle detection (`wouldCreateCycle`)                              | TC-23, TC-24                                  |

## 4. Manual checks on the live site

Each check is run in the browser on https://experiment-note.site.

| #    | Check                                                                                                                         | Use case     | Req      |
| ---- | ----------------------------------------------------------------------------------------------------------------------------- | ------------ | -------- |
| M-1  | Open the site without logging in; the shared notebook opens and every feature works.                                          | (all)        | R18      |
| M-2  | Create a Planned experiment with only a title and a person in charge; it gets the next code and appears in the tree.          | UC-01        | R5, R6   |
| M-3  | Branch an experiment and change one parameter; the child shows under its parent with inherited and changed parameters marked. | UC-02        | R9       |
| M-4  | Start, pause, resume and complete a run that has a metric; it turns Completed.                                                | UC-03        | R10, R11 |
| M-5  | Complete a run with no metric; it becomes Abandoned with the notice. Start it again.                                          | UC-03 A1, A3 | R11, R12 |
| M-6  | Record accuracy, F1 and AUC, add a table and a text attachment; there is no way to attach an image.                           | UC-04        | R7, R8   |
| M-7  | Edit a Completed run; the change is saved and the completion time cannot be changed.                                          | UC-04 A1     | R13      |
| M-8  | Keyword search with a filter (status or accuracy ≥ 0.9) lists matches with snippets.                                          | UC-05        | R17      |
| M-9  | Download one branch as JSON and the whole tree as JSON; open the files and check their contents.                              | UC-06        | R2, R15  |
| M-10 | The tree and graph show titles and dates; zoom in and out, fit, and open a node in full.                                      | UC-07        | R16      |

## 5. Requirement coverage

| Req | Prof. Loke asked for                                              | Tests                           |
| --- | ----------------------------------------------------------------- | ------------------------------- |
| R1  | General tool, mainly CS/AI                                        | TC-11                           |
| R2  | Records saved in JSON                                             | TC-37, TC-38, TC-39, TC-42, M-9 |
| R3  | One folder per project                                            | TC-37, TC-42                    |
| R4  | No hard cap                                                       | TC-40                           |
| R5  | Metadata: seed, version, algorithm, title, date, person in charge | TC-03, TC-09, M-2               |
| R6  | Plan and assign future experiments                                | TC-09, M-2                      |
| R7  | Built-in accuracy, F1, AUC                                        | TC-13, M-6                      |
| R8  | Free tables and text attachments, no images                       | TC-13, M-6                      |
| R9  | Branching with parameter inheritance                              | TC-17 to TC-20, TC-44, M-3      |
| R10 | Five statuses                                                     | TC-01, TC-02, M-4               |
| R11 | Paused / Abandoned back to In Progress                            | TC-07, M-4, M-5                 |
| R12 | No results → Abandoned                                            | TC-05, TC-45, M-5               |
| R13 | Past runs can be revised                                          | TC-14, TC-46, M-7               |
| R14 | No automatic timeout or deletion                                  | TC-08                           |
| R15 | Download per branch or whole tree                                 | TC-48, M-9                      |
| R16 | Graph with titles, dates, zoom                                    | TC-21, M-10                     |
| R17 | Keyword search with optional filters                              | TC-29 to TC-36, TC-47, M-8      |
| R18 | No login                                                          | TC-41, M-1                      |

## 6. Removed from the previous version

These rows no longer apply after following Prof. Loke's interview:

- Accounts and login: the old "only own projects" and "demo account is protected" tests (R18: no login).
- The old use cases UC-00, UC-08 and UC-09: the use cases are now UC-01 to UC-07.
- Manual checks for cover images, grid-search heatmap, Markdown import and the Compare page. These are team additions, not Prof. Loke's requirements.
