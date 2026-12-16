# 01 Problem Brief: Graph-Based Experimenters' Notebook

**Project:** Final Project Option B
**Stakeholder:** Prof. Loke (research lead), interviewed for this project
**Sources:** stakeholder interview recording; course brief "Final Capstone Briefs (Student Handout)", Option B
**System to be built:** Experiment Notebook web app
**Rule for conflicts:** where the interview and the course brief disagree, this brief follows **Prof. Loke**. Section 7 lists every such conflict and the reason.

---

## 1. Problem statement

Researchers, mostly in computer science and AI, run many variations of the same experiment. One baseline run is repeated with different parameters, program versions, and random seeds, and each variation can spawn further variations. Today these runs live in linear notebooks, spreadsheets, or loose files. As a result:

- **Lineage is lost.** It is hard to see which run was derived from which, and which parameter changed between them.
- **Planned runs are forgotten.** Experiments that were intended but not yet executed have no place to live, and nobody remembers who was supposed to run them.
- **Results are inconsistent.** Each run records results in a different format: sometimes a single accuracy number, sometimes a table, sometimes free text.
- **Finding and comparing past work is slow.** There is no way to search notes, to ask "which completed runs reached accuracy above 0.9?", or to put two runs side by side.
- **Unfinished runs pollute the record.** Runs that ended without results look the same as finished ones.

The planned Experimenters' Notebook will record every experiment as a node in a branching graph, track each one through a clear lifecycle, and make the whole history searchable, comparable, and exportable.

## 2. Stakeholders and users

| Stakeholder | Interest |
|-------------|----------|
| Researcher (primary user, the only actor) | Record runs quickly, branch from earlier runs without retyping parameters, attach results in any format, find and compare old runs. |
| Prof. Loke (research lead) | Reproducibility (seed and version recorded), visible lineage, planned work that can be assigned, results exportable per branch or for the whole tree. |
| Assigned researcher | Sees which planned experiments are assigned to them. "Person in charge" is a text field on the experiment. |

Each researcher will log in with their own account and will only see their own projects.

## 3. Goals

1. Keep each research project separate, with a name, description, due date, colour, and cover image.
2. Record each experiment with title, code (for example exp-011), date and time, random seed, software version, algorithm, notes, person in charge, run progress, and free-form parameters.
3. Plan future experiments in advance: every new experiment starts as **Planned**.
4. Branch an experiment into a child that **inherits the parent's parameters, seed, version, and algorithm**, which the user can then change or extend. Grid search creates one branch for every combination of parameter values and seeds.
5. Track each experiment through five statuses: **Planned, In Progress, Paused, Completed, Abandoned**.
6. Attach multiple results per experiment: metrics (accuracy, F1, AUC, loss, or a custom metric), free tables, and text attachments.
7. Show the experiments as an interactive tree (code, title, status colour, and a chosen metric per node; zoom; click for details), with a graph view and a table view of the same data.
8. Search by keyword in titles, notes, attachments, and tables, with optional combined filters.
9. Compare 2 to 4 experiments side by side.
10. Export one branch or the whole tree as a file, and import experiments from Markdown files.

## 4. Scope

**In scope (first version)**

| Area | Features | Use cases |
|------|----------|-----------|
| Projects | Create, open, edit, delete; cover image up to 5 MB | UC-00 |
| Experiments | Create (always Planned), edit at any status, delete without restore | UC-01, UC-04, UC-08 |
| Branching | Child inherits parent parameters, seed, version, and algorithm, then overrides or adds; grid search over parameter values and 1, 3, or 5 seeds (at most 100 runs) | UC-02 |
| Lifecycle | Start, pause, resume, abandon, restart, complete; complete without metrics gives Abandoned | UC-03 |
| Results | Metrics (accuracy, F1, AUC, loss, custom; interim or final), free tables, text attachments; several per experiment | UC-04 |
| Search | Keyword in title, notes, attachments, and tables (case-insensitive); filters by status, person in charge, date range, metric condition, parameter condition | UC-05 |
| Export and import | One branch as CSV or Markdown; whole tree as CSV, JSON, or Markdown; import `.md` files | UC-06 |
| Graph view | Tree with code, title, status colour, and metric per node; zoom; click to highlight path and open details; graph and table views | UC-07 |
| Compare | 2 to 4 experiments side by side; differing values and best metric marked; metric charts; "only differences" option | UC-09 |

**Out of scope (first version)**

- Image or chart attachments on experiments (Prof. Loke: text and tables first).
- Sharing projects between accounts, roles, or permissions.
- Automatic expiry, timeouts, or auto-locking of experiments.
- Restore or undo after delete.
- Running experiments from the app; the notebook only records them.

## 5. Domain invariants

These rules must hold at all times. Each one will be owned by a class in `04_class_diagram_simple.puml` and will have at least one test that fails if the rule is removed.

| ID | Invariant | Owned by | What happens otherwise |
|----|-----------|----------|------------------------|
| I1 | Status changes only follow the lifecycle: Planned to In Progress or Abandoned; In Progress to Paused, Completed, or Abandoned; Paused to In Progress or Abandoned; Abandoned to In Progress. Completed is final. | `StatusController.ALLOWED_TRANSITIONS`, `can_change()` | The change is rejected and the status stays the same. |
| I2 | An experiment that is completed without at least one metric becomes **Abandoned**, never Completed. | `StatusController.complete()`, `ExperimentNode.has_metrics()` | The status is redirected to Abandoned and the researcher is told why. |
| I3 | Every new experiment starts as **Planned**. A branched child also gets a copy of the parent's parameters, seed, version, and algorithm at the moment of branching; results are not copied, and later changes to the parent do not affect the child. | `ExperimentGraph.branch_child()`, `branch_grid()` | (none) |
| I4 | Parent-child links never form a cycle. A child is always added under an existing experiment. | `ExperimentGraph` | The link is rejected. |
| I5 | Every experiment has a non-empty title; the random seed, if given, is a whole number; progress is 0 to 100; metric values are numbers; a project name is not empty; a cover image is at most 5 MB. | `ExperimentNode`, `ResultCard`, `ProjectRepository` | Nothing is saved and the reason is shown. |
| I6 | A grid search has at least one parameter with at least one value and creates at most 100 experiments. | `ExperimentGraph.branch_grid()` | Nothing is created and the reason is shown. |
| I7 | The execution time is set the first time an experiment is started and is not overwritten by later resumes. The completion time is set when it is completed and is read-only afterwards. | `StatusController.start()`, `complete()` | (none) |
| I8 | Editing details, parameters, and results is allowed in **every** status, including Completed. | (no lock exists by design) | (none) |
| I9 | Deleting an experiment removes it and its links; its children are kept. | `ExperimentGraph.remove_node()` | (none) |

## 6. Persistence rules

- **Database:** MySQL, accessed through Prisma. It will store accounts, projects, experiments, and the parent-child edges between experiments.
- **File mirror:** every experiment will also be written as plain, human-readable files in one folder per project:

  ```
  storage/
    projects/
      <project-slug>/
        exp-001.md     # YAML front matter with every field, then notes, attachments and tables
        exp-001.json   # the same experiment as one JSON object
  ```

- **Experiment fields:** id, code, title, status, algorithm, software version, random seed, person in charge, progress, notes, parameters, metrics (with interim flag), tables, attachments, created, executed and completed times, and parent and child links.
- **When data is written:** every successful change will be saved immediately to the database and the experiment's mirror files. A failed validation will write nothing.
- **Deletion:** deleting an experiment will remove its record, its links, and its files; its children stay. Deleting a project will remove all of its experiments and files. There is no restore.
- **Loading:** opening a project will read its experiments and edges and rebuild the full graph.
- **Limits:** no fixed cap on experiments per project (typical use is 20 to 30); a single grid search creates at most 100.
- **Access:** only `ProjectRepository` will read or write stored data. The UI will never touch the database or files directly.

## 7. Decisions where the interview overrides the course brief

| # | Topic | Course brief | Prof. Loke (adopted) | Reason and impact |
|---|-------|--------------|----------------------|-------------------|
| 1 | Storage | One `.md` file per node with YAML front matter | MySQL database, mirrored to one `.md` (YAML front matter) and one `.json` file per experiment, one folder per project | Prof. Loke asked for JSON. The `.md` mirror keeps the brief's one human-readable file per node, and the `.json` mirror meets the stakeholder's request. |
| 2 | Editing after Completed | Parameters become immutable; new parameters require branching | All fields stay editable at any status; only the completion time is locked | Prof. Loke said strict locks are unnecessary and past runs must be revisable. The lost guard is replaced by I1, I2, I5, and I6, which keep at least three tested guards. |
| 3 | Number of statuses | 4: Planned, In Progress, Completed, Abandoned | 5: adds Paused | Requested by the stakeholder. Still meets the "at least 4 states" requirement. |
| 4 | Leaving Abandoned | Terminal | Abandoned can return to In Progress; Completed stays final | Requested by the stakeholder. |
| 5 | Finishing without results | Transition to Completed is rejected | Experiment becomes Abandoned automatically | Prof. Loke's rule. Still a tested guard (I2): with the rule removed, the test expecting Abandoned fails. |
| 6 | Graph shape | DAG; a node may have many parents | Branching tree with parameter inheritance | An experiment is either a root or branched from exactly one parent. Comparing runs (UC-09) covers the need to relate runs from different branches. The cycle guard stays (I4). |
| 7 | Domain focus | General empirical experiments | General, but mainly CS/AI | Adds random seed, software version, algorithm, person in charge, ML metrics (accuracy, F1, AUC, loss), and grid search. |

Everything the interview did not address follows the course brief: PlantUML diagrams, the milestone and Git-tag workflow, automated tests, and a UI that delegates all business logic to `NotebookService`. The app will be built in TypeScript: Express, Prisma, and MySQL on the back end, React with Vite on the front end, and vitest for tests.

## 8. Related artifacts

- `02_use_cases.md`, `02_use_case_diagram.puml`: use cases UC-00 to UC-09
- `03_crc_cards.md`: CRC cards for the 10 classes
- `04_class_diagram_simple.puml`: classes named in Sections 5 and 6, with role stereotypes
