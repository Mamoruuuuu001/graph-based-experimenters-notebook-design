# 01 Problem Brief: Graph-Based Experimenters' Notebook

**Project:** Final Project Option B
**Stakeholder:** Prof. Loke (research lead), interviewed for this project
**Sources:** stakeholder interview recording ("Prof Loke.m4a"); course brief "Final Capstone Briefs (Student Handout)", Option B
**System:** Experiment Notebook web app
**Rules for decisions:**

1. What Prof. Loke asked for is a **requirement**. Section 3 lists each one.
2. Where the interview and the course brief disagree, this brief follows **Prof. Loke**. Section 8 lists every such conflict.
3. Features Prof. Loke did not ask for are **team additions**, marked **(T)**. They must never break a requirement. Section 4 lists them.

---

## 1. Problem statement

Researchers, mostly in computer science and AI, run many variations of the same experiment. One baseline run is repeated with different parameters, program versions and random seeds, and each variation can lead to further variations. Today these runs live in linear notebooks, spreadsheets or loose files. As a result:

- **Lineage is lost.** It is hard to see which run was derived from which, and which parameter changed between them.
- **Planned runs are forgotten.** Experiments that are intended but not yet run have no place to live, and nobody remembers who was supposed to run them.
- **Results are inconsistent.** Each run records results in a different form: sometimes a single accuracy number, sometimes a table, sometimes free text.
- **Past work is hard to find.** There is no way to search notes or to ask "which completed runs reached accuracy above 0.9?".
- **Unfinished runs pollute the record.** Runs that ended without results look the same as finished ones.

The Experimenters' Notebook records every experiment as a node in a branching graph, tracks each one through a clear lifecycle, and keeps the whole history searchable and downloadable.

## 2. Stakeholders, users and access

| Stakeholder                               | Interest                                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Researcher (primary user, the only actor) | Record runs quickly, branch from earlier runs without retyping parameters, attach results in any format, find old runs.                                             |
| Prof. Loke (research lead)                | Reproducibility (seed and version recorded), visible lineage, planned work that can be assigned to a person, results downloadable per branch or for the whole tree. |
| Person in charge                          | The researcher a planned experiment is assigned to. "Person in charge" is a text field on the experiment; it is not a separate account.                             |

**Access (Prof. Loke):** the notebook is a single-user tool with **no mandatory login**. Anyone with the URL can open the shared notebook and use every experiment feature. There are no passwords or permission levels on the experiments themselves.

**Personal accounts (T):** a researcher _may_ register an account to keep private projects. This is optional and never required to use the notebook.

## 3. Requirements from the interview

Each row is something Prof. Loke asked for, with the feature that meets it.

| #   | Prof. Loke asked for                                                                                         | Feature in the notebook                                                                                                                | Use case     |
| --- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| R1  | A general tool, used mainly for CS and AI programs                                                           | Free-form parameters, plus fields for random seed, software version and algorithm                                                      | UC-01        |
| R2  | Records saved in **JSON**                                                                                    | Every experiment is saved as one JSON file, and experiments can be downloaded as JSON (see Section 7)                                  | UC-01, UC-06 |
| R3  | **One folder per project**                                                                                   | `storage/projects/<project>/` holds that project's files                                                                               | UC-01        |
| R4  | **No hard cap** on the number of experiments (typical use is 20 to 30); limited only by system capacity      | No limit on experiments, parameters or results per project                                                                             | All          |
| R5  | Metadata: **random seed, software version, algorithm notes, title, timestamp/date, person in charge**        | All six are fields of every experiment; dates are set automatically                                                                    | UC-01        |
| R6  | **Plan future experiments** as unfilled nodes and assign them to a researcher                                | Every new experiment starts as Planned; the person in charge can be set before it runs                                                 | UC-01        |
| R7  | Built-in metric fields: **accuracy, F1 score, AUC**                                                          | Built-in metric fields, plus any custom metric name                                                                                    | UC-04        |
| R8  | **Free-form tables and text attachments**; text and tables before images                                     | Several tables and text attachments per experiment; no image attachments                                                               | UC-04        |
| R9  | **Hierarchical branching**: a child inherits the parent's parameters, which can then be edited or extended   | Branch creates a child with a copy of the parent's parameters, seed, version and algorithm; changed and new parameters are highlighted | UC-02        |
| R10 | Five statuses: **Planned, In Progress, Completed, Paused, Abandoned**                                        | Lifecycle with exactly these five statuses                                                                                             | UC-03        |
| R11 | Paused or Abandoned runs can go back to **In Progress**                                                      | Resume (from Paused) and Restart (from Abandoned)                                                                                      | UC-03        |
| R12 | Completing a run **with no results** marks it **Abandoned**                                                  | Completing without any metric gives Abandoned, with a notice                                                                           | UC-03        |
| R13 | Past completed runs can be **revised**; no strict locks                                                      | Every field stays editable in every status                                                                                             | UC-04        |
| R14 | **No automatic timeout or deletion**                                                                         | Experiments never expire or change status by themselves                                                                                | UC-03        |
| R15 | Results can be **downloaded per branch or for the whole tree**                                               | Download a branch or the whole tree                                                                                                    | UC-06        |
| R16 | **Graph view** showing node **titles and dates**, with **zoom in/out** and **expanding a node to full view** | Interactive tree: each node shows code, title, date and status colour; zoom and fit controls; clicking a node opens its details        | UC-07        |
| R17 | **Keyword search in notes**, with optional **combined filters**                                              | Case-insensitive keyword search; filters combined with AND                                                                             | UC-05        |
| R18 | Single user, **no login**, accessible to anyone with the URL                                                 | Shared notebook opens without login (Section 2)                                                                                        | All          |

## 4. Team additions (T)

These were not asked for in the interview. They support the requirements above and do not change any of them.

| Addition                                                                                                                                                                             | Why                                                                                    | Use case (T additions have none) |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- | -------------------------------- |
| Project details: description, due date, colour, cover image (up to 5 MB)                                                                                                             | Tell projects apart at a glance                                                        | (none)                           |
| Experiment code (for example `exp-011`), run progress (0–100 %), interim metrics                                                                                                     | Refer to runs briefly; follow long runs                                                | UC-01, UC-04                     |
| Extra built-in metric: **loss**                                                                                                                                                      | Common in ML training                                                                  | UC-04                            |
| **Grid search:** one branch per combination of parameter values and 1, 3 or 5 seeds, at most 100 runs per action                                                                     | Plan many related runs at once (R6, R9)                                                | (none)                           |
| Extra search fields and filters: titles, tables and attachments as well as notes; filters by status, person in charge, date range, metric condition, parameter condition; sort order | Answer questions like "which completed runs reached accuracy above 0.9?" (extends R17) | UC-05                            |
| Extra download formats: CSV and Markdown, besides JSON                                                                                                                               | Open results in a spreadsheet or read them as text                                     | (none)                           |
| Import experiments from Markdown files                                                                                                                                               | Bring in notes written outside the app                                                 | (none)                           |
| Graph and table views of the same experiments; a metric shown on each node                                                                                                           | Other ways to read the tree (extends R16)                                              | UC-07                            |
| **Compare** 2 to 4 experiments side by side, with differing values and the best metric marked                                                                                        | Decide which run to branch from next                                                   | (none)                           |
| Delete an experiment (no restore)                                                                                                                                                    | Remove mistakes                                                                        | (none)                           |
| Optional personal accounts                                                                                                                                                           | Keep private projects (Section 2)                                                      | (none)                           |

## 5. Scope

**In scope (first version):** every requirement in Section 3 and every addition in Section 4.

**Out of scope (first version):**

- Image or chart attachments on experiments (Prof. Loke: text and tables first).
- Sharing projects between accounts, roles or permissions.
- Automatic expiry, timeouts or auto-locking of experiments (R14).
- Restore or undo after delete.
- Running experiments from the app; the notebook only records them.

## 6. Domain invariants

These rules must hold at all times. Each one is owned by a class and has at least one test that fails if the rule is removed.

| ID  | Invariant                                                                                                                                                                                                                                     | Source   | Owned by                                             | What happens otherwise                                                                |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------- |
| I1  | Status changes only follow the lifecycle: Planned → In Progress or Abandoned; In Progress → Paused, Completed or Abandoned; Paused → In Progress or Abandoned; Abandoned → In Progress. Completed is final.                                   | R10, R11 | `ExperimentNode.transitionTo()`, `TRANSITIONS` table | The change is rejected (`IllegalTransitionError`) and the status stays the same.      |
| I2  | An experiment completed without at least one metric becomes **Abandoned**, never Completed.                                                                                                                                                   | R12      | `ExperimentNode.transitionTo()`, `hasMetrics`        | The status becomes Abandoned and the researcher is told why (`NO_RESULTS_ABANDONED`). |
| I3  | Every new experiment starts as **Planned**. A branched child gets a copy of the parent's parameters, seed, version and algorithm at the moment of branching; results are not copied, and later changes to the parent do not affect the child. | R6, R9   | `ExperimentNode.branchChild()`                       | (none)                                                                                |
| I4  | Parent-child links never form a cycle, and a node is never its own parent.                                                                                                                                                                    | R9       | `ExperimentGraph.link()`                             | The link is rejected (`CycleDetectedError`).                                          |
| I5  | Every experiment has a non-empty title; the random seed, if given, is a whole number; progress is 0 to 100; metric values are finite numbers.                                                                                                 | R5, R7   | `ExperimentNode`                                     | Nothing is saved and the reason is shown.                                             |
| I6  | A grid search has at least one parameter with at least one value and creates at most 100 experiments per action.                                                                                                                              | (T)      | `experimentService` (grid)                           | Nothing is created and the reason is shown.                                           |
| I7  | The execution time is set the first time an experiment is started and is not overwritten by later resumes. The completion time is set when it is completed and is read-only afterwards.                                                       | R5       | `ExperimentNode.transitionTo()`, `updateFields()`    | Changing the completion time is rejected (`CompletedAtLockedError`).                  |
| I8  | Editing details, parameters and results is allowed in **every** status, including Completed.                                                                                                                                                  | R13      | (no lock exists by design)                           | (none)                                                                                |
| I9  | Deleting an experiment removes it and its links; its children are kept and become roots if they have no other parent.                                                                                                                         | (T)      | `ExperimentGraph.removeNode()`                       | (none)                                                                                |

## 7. Data flow and persistence

**Main storage: MySQL (team decision).** Prof. Loke asked for JSON and one folder per project (R2, R3) but did not name a database. The team keeps MySQL (through Prisma) as the main store because it makes search, filtering and safe concurrent writes simple. JSON is used at every step of the flow:

```
Researcher (web UI)
   │  experiment data sent as JSON
   ▼
REST API (/api) ──► domain checks (ExperimentNode, ExperimentGraph)
   │
   ├─► 1. MySQL (main storage)
   │      projects, experiments and parent-child edges;
   │      parameters, metrics, tables and attachments are JSON columns
   │
   └─► 2. JSON file per experiment, one folder per project (R2, R3)
          storage/projects/<project-slug>/exp-001.json
          storage/projects/<project-slug>/exp-001.md   (readable copy, T)
   │
   ▼
Download: JSON for one branch or the whole tree (R15); CSV and Markdown (T)
```

- **Experiment fields:** id, code, title, status, algorithm, software version, random seed, person in charge, progress, notes, parameters, metrics (with interim flag), tables, attachments, created, executed and completed times, and parent and child links.
- **When data is written:** every successful change is saved immediately to MySQL and to the experiment's JSON (and Markdown) file. A failed check writes nothing.
- **Deletion:** deleting an experiment removes its record, its links and its files; its children stay. Deleting a project removes all of its experiments and its folder. There is no restore.
- **Loading:** opening a project reads its experiments and edges and rebuilds the full graph.
- **Limits:** no fixed cap on experiments, parameters or results (R4); the only limit is the server's storage capacity. A single grid search creates at most 100 runs but can be repeated.
- **Access:** only the service layer reads or writes stored data. The UI never touches the database or files directly.

## 8. Decisions where the interview overrides the course brief

| #   | Topic                     | Course brief                                                  | Prof. Loke (adopted)                                                                                                                             | Reason and impact                                                                                                                                                 |
| --- | ------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Storage format            | One `.md` file per node with YAML front matter                | Records saved as **JSON**, one folder per project. The team stores them in MySQL and writes one `.json` file (plus a `.md` copy) per experiment. | R2, R3. The `.md` copy still meets the brief's "one readable file per node". MySQL is a team decision (Section 7).                                                |
| 2   | Editing after Completed   | Parameters become immutable; new parameters require branching | All fields stay editable in every status; only the completion time is locked                                                                     | R13: strict locks are unnecessary and past runs must be revisable. The lost guard is replaced by I1, I2, I4 and I5, so at least three tested guards remain.       |
| 3   | Number of statuses        | 4: Planned, In Progress, Completed, Abandoned                 | 5: adds **Paused**                                                                                                                               | R10. Still meets "at least 4 states".                                                                                                                             |
| 4   | Leaving Abandoned         | Terminal                                                      | Abandoned can return to In Progress; Completed stays final                                                                                       | R11.                                                                                                                                                              |
| 5   | Finishing without results | Transition to Completed is rejected                           | The experiment becomes **Abandoned** automatically                                                                                               | R12. Still a tested guard (I2): with the rule removed, the test expecting Abandoned fails.                                                                        |
| 6   | Graph shape               | DAG; a node may have many parents                             | **Hierarchical branching** with parameter inheritance                                                                                            | R9. In the UI an experiment is either a root or branched from one parent. The model still accepts an extra parent through the API, so the cycle guard (I4) stays. |
| 7   | Login                     | (not specified)                                               | **No mandatory login**; anyone with the URL can use the notebook                                                                                 | R18. Personal accounts are an optional addition (T).                                                                                                              |
| 8   | Domain focus              | General empirical experiments                                 | General, but mainly CS/AI                                                                                                                        | R1, R5, R7: adds random seed, software version, algorithm, person in charge, and accuracy, F1 and AUC fields.                                                     |

Everything the interview did not address follows the course brief: PlantUML diagrams, the milestone and Git-tag workflow, automated tests, and a UI that delegates all business logic to the service layer. The app is built in TypeScript: Express, Prisma and MySQL on the back end, React with Vite on the front end, and Vitest for tests.

## 9. Related artifacts

- `02_use_cases.md`, `02_use_case_diagram.puml`: use cases UC-01 to UC-07 (Prof. Loke's requirements only)
- `03_crc_cards.md`: CRC cards for the domain and service classes
- `04_class_diagram_simple.puml`: the classes named in Sections 6 and 7
- `07_test_plan.md`: tests for every invariant in Section 6
