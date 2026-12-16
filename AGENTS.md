# AGENTS.md — Contract for AI coding agents (Experiment Notebook)

This file is the **binding contract** for every AI coding agent (OpenCode PLAN and BUILD modes, Claude Code and others) and every human contributor.

The stakeholder is **Prof. Loke Kar Seng**. His interview requirements R1–R18 decide what the system does. The design files are the source of truth:

- `01_problem_brief.md`: requirements R1–R18, invariants I1–I9, decisions
- `02_use_cases.md`: UC-01 to UC-07
- `03_crc_cards.md`: the 12 classes and their responsibilities
- `04_class_diagram.puml` (simple) and `04_class_diagram_detailed.puml` (full signatures)
- `05_state_diagram.puml`: the five statuses
- `06_sequence_diagrams.puml`: SD-01 to SD-07
- `07_test_plan.md`: TC-01 to TC-48 and the manual checks M-1 to M-10

**If the code and the design disagree, the design wins.** Stop and report the mismatch. Do not silently "fix" either side. **If the design and Prof. Loke's requirements disagree, Prof. Loke wins.**

---

## 1. Tech stack (locked)

| Item         | Rule                                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Language     | **TypeScript** (strict) in both `back-end/` and `front-end/`.                                                                                              |
| Back end     | Node 22, **Express 5**, **Prisma** with **MySQL 8**, Zod for request checks, Multer for uploads.                                                           |
| Front end    | **React 19** + Vite, React Router 7, TanStack Query, Zustand (UI state only), Tailwind, React Flow for the graph.                                          |
| Storage      | MySQL is the main store. Every experiment is also written as a **JSON** file (R2) in one folder per project (R3), with a readable Markdown copy beside it. |
| Tests        | **Vitest** (`npm test` in `back-end/`). Unit tests are offline; file tests use a temporary folder; API tests use a separate test database.                 |
| Dependencies | Ask before adding a new package.                                                                                                                           |

## 2. Repository layout (do not change)

```
AGENTS.md
README.md, SPEC.md
back-end/
  prisma/              schema.prisma, seed.ts, demo-cat-dog.ts, sync-files.ts
  src/
    domain/            pure logic, no database or HTTP
      types.ts                 NodeStatus, Parameters, Metrics, ResultTable, TextAttachment
      stateMachine.ts          StateMachine
      ExperimentNode.ts        ExperimentNode
      ExperimentGraph.ts       ExperimentGraph
      ParameterDiff.ts         ParameterDiff
      GraphSearchEngine.ts     GraphSearchEngine, SearchQuery
      NodeStorageRepository.ts NodeStorageRepository
      errors.ts                DomainError + subclasses
      ids.ts, index.ts
    services/          graphStore.ts (GraphStore), projectService.ts (ProjectService),
                       experimentService.ts (ExperimentService)
    middleware/        workspace.ts (Workspace), errorHandler.ts (ErrorHandler)
    routes/            projects.ts, experiments.ts, schemas.ts (Zod)
    app.ts, server.ts, config.ts
  tests/               see 07_test_plan.md §1
front-end/src/         pages/, components/, features/, layouts/, hooks/, lib/api.ts, store/ui.ts
back-end/storage/projects/<slug>/   JSON + Markdown copy of each experiment (runtime, git-ignored)
.github/workflows/deploy.yml
```

## 3. UML-to-code fidelity rules

1. Implement **exactly** the classes and public methods in `04_class_diagram_detailed.puml`. Class names, method names and parameter names must match.
2. Every class in the class diagram is an `export class` in the file named there (see `04_class_diagram.md`, "Class diagram vs classes in code").
   - Small private helper _functions_ in the same module are allowed.
   - A new public class or method needs a design change first (§8).
3. Every public domain method has a short doc comment that names its use case and rule. For example:

   ```ts
   /** UC-03, I1, I2 (R12): move along StateMachine.TRANSITIONS; COMPLETED with no metric -> ABANDONED. */
   transitionTo(to: NodeStatus, now: Date = new Date()): TransitionResult
   ```

4. The domain errors are exactly the modelled ones, all subclasses of `DomainError`:
   - `IllegalTransitionError` (409)
   - `CycleDetectedError` (409)
   - `CompletedAtLockedError` (422)
   - `DomainValidationError` (422)
   - `NodeNotFoundError` (404)
5. `NodeStatus` is exactly `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `PAUSED`, `ABANDONED` (R10).

## 4. Domain rules, enforced in `back-end/src/domain/` (never only in the UI)

| Rule                                                                                                                                                                                                   | Prof. Loke | Where                                            | On failure                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ------------------------------------------------ | ------------------------------------------ |
| I1: Status moves only along the table: Planned → In Progress / Abandoned; In Progress → Completed / Paused / Abandoned; Paused → In Progress / Abandoned; Abandoned → In Progress. Completed is final. | R10, R11   | `ExperimentNode.transitionTo()` + `StateMachine` | `IllegalTransitionError`, status unchanged |
| I2: Completing with no metric gives **Abandoned**, never Completed.                                                                                                                                    | R12        | `transitionTo()`                                 | notice `NO_RESULTS_ABANDONED`              |
| I3: New and branched experiments start **Planned**. `branchChild()` deep-copies parameters, seed, version, algorithm and assignee; results and notes are not copied.                                   | R6, R9     | `branchChild()`                                  | —                                          |
| I4: No self-links and no cycles.                                                                                                                                                                       | R9         | `ExperimentGraph.link()`                         | `CycleDetectedError`                       |
| I5: Non-empty title; whole-number seed; progress 0–100; metrics are finite numbers.                                                                                                                    | R5, R7     | `ExperimentNode`, Zod schemas                    | `DomainValidationError` / 400              |
| I7: `executedAt` is set on the first start only; `completedAt` is set on completion and cannot be edited.                                                                                              | R5         | `transitionTo()`, `updateFields()`               | `CompletedAtLockedError`                   |
| I8: **Editing is allowed in every status**, including Completed.                                                                                                                                       | R13        | `updateFields()`                                 | —                                          |
| I9: Deleting an experiment keeps its children (they become roots if they have no other parent).                                                                                                        | (T)        | `ExperimentGraph.removeNode()`                   | —                                          |
| Status cannot be patched directly; it only changes through a transition.                                                                                                                               | I1         | `updateFields()`                                 | `DomainValidationError`                    |

Other rules:

- **No time-based logic** (R14): no expiry, no auto-abandon, no scheduler, no automatic deletion.
- **No hard cap** on experiments or parameters (R4). The only limit is a grid search, at most 100 per action (team addition).
- Built-in metrics are `accuracy`, `f1` and `auc`; any other numeric metric is allowed (R7).
- Results are metrics, free tables and **text** attachments only. **No images** (R8).

## 5. Persistence rules

- MySQL (via Prisma) is the main store. Services load a project's graph with `GraphStore.loadGraph()`, let the domain apply the rules, then save.
- Creating, branching, grid and import run in **one database transaction**. If any step fails, nothing is saved.
- After **every** successful change, `GraphStore.mirrorProject()` rewrites the project's folder through `NodeStorageRepository`:
  - `back-end/storage/projects/<slug>/<code>.json`: the JSON record (R2);
  - `back-end/storage/projects/<slug>/<code>.md`: a readable copy;
  - one folder per project (R3); files of deleted experiments are removed.
  - A file error is logged and never undoes the database change.
- The project slug never changes after creation, because it names the folder.
- Downloads (R15): `GET /api/projects/:id/export?format=json&root=<id>` gives a branch; without `root` it gives the whole tree. JSON is the main format; CSV and Markdown are also offered.

## 6. API and UI rules

1. **No login** (R18). Do not add login, sign-up, passwords, tokens, roles or user tracking. Every request goes through `Workspace.middleware` and works in the one shared workspace (`WORKSPACE_EMAIL`).
2. Routes only check input (Zod), call a service, and return JSON. **No business rules in routes or in the front end.** `ErrorHandler` turns every error into `{ error: { code, message } }`.
3. The front end talks to the back end only through `front-end/src/lib/api.ts`. It must not duplicate guard logic as the _only_ check. Hiding buttons for moves that are not allowed is fine; the domain must still reject them.
4. Show every error message from the API to the user.
5. **Graph (R16):**
   - The tree and graph views show each experiment's **title and date**, coloured by status.
   - Zoom in, zoom out, fit and open a node in full.
6. **Detail page:**
   - metadata (title, algorithm, version, seed, person in charge, dates);
   - a parameter editor showing inherited / changed / new (`parameterSources`);
   - metrics with quick accuracy / F1 / AUC inputs plus custom metrics;
   - tables, text attachments and notes;
   - buttons for the allowed status changes, Branch, and Download branch (JSON).
7. **Search page (R17):** a keyword plus optional filters (status, person in charge, date, metric or parameter condition). The results show a snippet.

## 7. Testing rules

- Implement **every** TC row in `07_test_plan.md`. Each test name starts with its TC id, for example `it("TC-05 completing with zero metrics abandons the node", ...)`.
- Every **[MUT]** test must fail when its guard is removed. Assert the specific error class (for example `toThrow(IllegalTransitionError)`), never just "throws".
- Unit tests use no network and no database. File tests use `mkdtemp`. API tests use a separate test database, **never** the live one.
- Before merging:
  - `npm run build` and `npm test` pass in `back-end/`;
  - `npm run build` passes in `front-end/`.
    CI (`deploy.yml`) runs the same checks before every deploy.

## 8. Workflow and git discipline

- Work on a branch and open a pull request. **Never push straight to `main`.** Every push to `main` deploys to https://experiment-note.site.
- Do not merge a PR into another feature branch after its base has already been merged: retarget it to `main` first.
- End commit messages with the attribution line your tool requires.
- Never commit `.env`, secrets or `storage/`.

**Design changes:**

1. Update the affected design files (`01`–`07`, `.md` / `.puml`) **in the same PR** as the code change.
2. Use the commit message prefix `design-change:`.
3. Record the change for the reflection report.

## 9. Agent do / don't

**Do**

- Read the design files and this contract before writing code.
- Cite R / UC / I / TC ids in doc comments, commit messages and PR descriptions.
- Keep functions small. Run the typecheck and tests before you say something works.

**Don't**

- Add features Prof. Loke did not ask for without a design change: login or accounts, image attachments, auto-expiry or schedulers, trash/restore, notifications or bots.
- Rename modelled classes or methods.
- Put business rules in routes or in the front end.
- Weaken a guard just to make a test pass.
- Delete user data from the live database, or run seed or reset scripts against it.
