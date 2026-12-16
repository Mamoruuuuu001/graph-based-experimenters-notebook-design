# 02 Use Cases: Graph-Based Experimenters' Notebook

**Primary actor:** Researcher (single user; **no login needed**: anyone with the URL can use the notebook, R18)
**System boundary:** the React web app → REST API (`/api`) → `experimentService` / `projectService` → domain layer (`ExperimentNode`, `ExperimentGraph`, `GraphSearchEngine`, `NodeStorageRepository`) → MySQL (main storage) and the project folder (one `.json` file per experiment)
**Rule:** every use case follows Prof. Loke's interview. Requirement ids **R1–R18** and invariant ids **I1–I9** come from `01_problem_brief.md`. Steps or whole use cases marked **(T)** are team additions that Prof. Loke did not ask for; they never change a requirement.

## Use Case Overview

| ID    | Name                               | Prof. Loke's requirements   | Main classes                                                                      | Main guards / errors                                        |
| ----- | ---------------------------------- | --------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| UC-00 | Manage Project                     | R3 (one folder per project) | `projectService`, `NodeStorageRepository`                                         | `VALIDATION_ERROR`, `INVALID_IMAGE`                         |
| UC-01 | Create Experiment                  | R1, R2, R4, R5, R6          | `experimentService`, `ExperimentNode`, `ExperimentGraph`, `NodeStorageRepository` | `DomainValidationError` (I5)                                |
| UC-02 | Branch Experiment                  | R9                          | `ExperimentNode.branchChild()`, `ExperimentGraph`                                 | `NodeNotFoundError`, `CycleDetectedError` (I3, I4)          |
| UC-03 | Run Experiment Lifecycle           | R7, R10, R11, R12, R14      | `ExperimentNode.transitionTo()`, `TRANSITIONS`                                    | `IllegalTransitionError` (I1), `NO_RESULTS_ABANDONED` (I2)  |
| UC-04 | Record Results and Edit Experiment | R7, R8, R13                 | `ExperimentNode.updateFields()`                                                   | `DomainValidationError` (I5), `CompletedAtLockedError` (I7) |
| UC-05 | Search Experiments                 | R17                         | `GraphSearchEngine`                                                               | `VALIDATION_ERROR`                                          |
| UC-06 | Download Branch or Tree            | R2, R15                     | `experimentService` (export), `ExperimentGraph`                                   | `NodeNotFoundError`                                         |
| UC-07 | View Experiment Graph              | R16                         | `ExperimentGraph` (front end: React Flow)                                         | (none)                                                      |
| UC-08 | Delete Experiment (T)              | (none)                      | `ExperimentGraph.removeNode()`, `NodeStorageRepository`                           | `NodeNotFoundError` (I9)                                    |
| UC-09 | Compare Experiments (T)            | (none)                      | front end only (reads experiments)                                                | (none)                                                      |

```
                 ┌────────────────── Experimenters' Notebook ──────────────────┐
                 │  (UC-00 Manage Project)                                      │
                 │  (UC-01 Create Experiment)          ──include──┐             │
                 │  (UC-02 Branch Experiment)          ──include──┤             │
   Researcher ───┤  (UC-03 Run Experiment Lifecycle)   ──include──┼─► (UC-07    │
                 │  (UC-04 Record Results / Edit)      ──include──┤   View      │
                 │  (UC-08 Delete Experiment) (T)      ──include──┘   Graph)    │
                 │  (UC-05 Search Experiments)                                  │
                 │  (UC-06 Download Branch or Tree)                             │
                 │  (UC-09 Compare Experiments) (T)                             │
                 └──────────────────────────────────────────────────────────────┘
```

**Shared precondition for every use case:** the researcher has opened the notebook URL. No login, password or account is required (R18).
**Shared postcondition for every change (UC-00 to UC-04, UC-08):** the change is saved to MySQL and the experiment's JSON file in its project folder at once (R2, R3). If a check fails, nothing is saved.

---

## UC-00: Manage Project

| Field                        | Description                                                                                                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Goal**                     | Keep each research project separate, in its own folder.                                                                                                                              |
| **Requirements**             | R3 (one folder per project). Description, due date, colour and cover image are team additions (T).                                                                                   |
| **Actor**                    | Researcher                                                                                                                                                                           |
| **Preconditions**            | The notebook is open.                                                                                                                                                                |
| **Trigger**                  | On the Projects page the researcher clicks **New project**, or opens a project's menu and chooses **Edit project** or **Delete project**.                                            |
| **Postconditions (success)** | Create: a project exists with its own folder `storage/projects/<project-slug>/`. Edit: its details are updated. Delete: the project, all its experiments and its folder are removed. |
| **Invariants**               | I5 (project name not empty, cover at most 5 MB)                                                                                                                                      |

**Main flow: create**

1. The researcher clicks **New project**.
2. The system shows a dialog with:
   - Name (required)
   - Description, due date, colour and cover image (optional) (T)
3. The researcher enters a name and clicks **Create project**.
4. The system creates the project and its folder, and shows "Project created".
5. The researcher opens the project. The system loads its experiments and edges and draws the graph (UC-07).

**Alternative flows**

- **A1: Edit (T).** The researcher chooses **Edit project**, changes the details and clicks **Save**. The system shows "Project updated".
- **A2: Delete.** The researcher chooses **Delete project**. The system warns that every experiment in it will be removed and cannot be restored. On confirmation, the project, its experiments and its folder are deleted and the system shows "Project deleted".

**Exception flows**

- **E1: Empty name (step 3).** 400 `VALIDATION_ERROR`. Nothing is created.
- **E2: Bad cover image (A1, T).** A file that is not an image gives "Unsupported image" (`INVALID_IMAGE`); a file over 5 MB gives "Image too large". The old cover is kept.

---

## UC-01: Create Experiment

| Field                        | Description                                                                                                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Goal**                     | Record a new experiment, either to run now or **planned in advance** and assigned to a researcher.                                                                                         |
| **Requirements**             | R1, R2, R4, R5, R6                                                                                                                                                                         |
| **Actor**                    | Researcher                                                                                                                                                                                 |
| **Preconditions**            | A project is open (UC-00).                                                                                                                                                                 |
| **Trigger**                  | The researcher clicks **New experiment**.                                                                                                                                                  |
| **Postconditions (success)** | A new experiment with status **Planned** and the next code (for example `exp-012`) is saved to MySQL and as `exp-012.json` in the project folder, and appears as a root node in the graph. |
| **Invariants**               | I3 (starts as Planned), I5                                                                                                                                                                 |

**Main flow**

1. The researcher clicks **New experiment**.
2. The system shows a dialog with the metadata Prof. Loke asked for (R5):
   - Experiment title (required)
   - Person in charge (Owner), random seed (whole number), software version, algorithm, notes (all optional)
   - a Parameters editor (any number of key/value rows)
3. The researcher enters a title and, optionally, the other fields and parameters.
4. The researcher clicks **Create experiment** (disabled while the title is empty).
5. The service builds an `ExperimentNode` with status **Planned**, the next code and the creation date and time (`createdAt`).
6. The service adds the node to the project's `ExperimentGraph`, saves it to MySQL and writes its JSON file (`NodeStorageRepository`).
7. The system shows "Experiment created". The graph redraws with the new node, showing its title and date (UC-07).

**Alternative flows**

- **A1: Plan for later and assign (R6).** The researcher fills in only the title, the plan in the notes, and the person in charge. The experiment stays Planned until someone starts it (UC-03). Empty fields are allowed.
- **A2: Many experiments or parameters (R4).** There is no limit on the number of experiments or parameters. The flow is the same.
- **A3: Grid search (T).** From **Grid search** the researcher picks values for one or more parameters and 1, 3 or 5 seeds. The system creates one Planned child of the chosen experiment for every combination, at most 100 per action (I6). An empty grid or more than 100 runs (`GRID_TOO_LARGE`) creates nothing.
- **A4: Import Markdown files (T).** From the import/export menu the researcher uploads `.md` experiment files. Every file is checked first; if any file is invalid, nothing is imported.

**Exception flows**

- **E1: Empty title (step 5).** The UI blocks it; a direct API call gets `DomainValidationError("title must not be empty")` (400). Nothing is saved.
- **E2: Invalid field (step 5).** For example a seed that is not a whole number, or a parameter with an empty key. 400 `VALIDATION_ERROR`. Nothing is saved.

---

## UC-02: Branch Experiment

| Field                        | Description                                                                                                                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Goal**                     | Create a child experiment that **inherits the parent's parameters**, then change or add parameters, so the lineage stays visible (hierarchical branching).                                                      |
| **Requirements**             | R9                                                                                                                                                                                                              |
| **Actor**                    | Researcher                                                                                                                                                                                                      |
| **Preconditions**            | The project is open and the parent experiment exists (any status).                                                                                                                                              |
| **Trigger**                  | On an experiment's page, or in the panel that opens when a graph node is clicked, the researcher clicks **Branch experiment**.                                                                                  |
| **Postconditions (success)** | A new **Planned** child exists under the parent, with a copy of the parent's parameters, seed, version and algorithm plus the researcher's changes. It is saved, and the graph shows a new edge parent → child. |
| **Invariants**               | I3, I4                                                                                                                                                                                                          |

**Main flow**

1. The researcher opens an experiment from the list or by clicking its node in the graph.
2. The researcher clicks **Branch experiment**. The dialog "Branch from exp-00X" opens.
3. The dialog is pre-filled with the parent's person in charge, seed, version, algorithm and **all its parameters**.
4. The researcher enters a title for the child and **edits inherited values or adds new parameters**. Changed parameters are highlighted in magenta, new ones in blue.
5. The researcher clicks **Create branch**.
6. The service calls `parent.branchChild(overrides)`. It returns a new Planned node with a deep copy of the parent's parameters and the changes applied on top. Results (metrics, tables, attachments) are **not** copied.
7. `graph.addNode(child)` links parent → child. The service saves the child and the edge.
8. The system shows "Branch created" and the graph redraws with the new edge.

**Alternative flows**

- **A1: Branch from a branch.** The parent is itself a child. The flow is the same; the tree grows another level.
- **A2: Later changes to the parent.** Editing the parent after branching does not change the child (I3).

**Exception flows**

- **E1: Parent not found (step 6).** For example, it was deleted in another tab. `NodeNotFoundError` (404). Nothing is created.
- **E2: Empty title (step 5).** The UI blocks it; a direct API call gets `DomainValidationError` (400). Nothing is created.
- **E3: Cycle (API only).** An extra parent link that would form a cycle, or a self-link, is rejected with `CycleDetectedError` (409). There is no button for extra parents; the UI always builds a tree.

---

## UC-03: Run Experiment Lifecycle

| Field                        | Description                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Goal**                     | Move an experiment through the five statuses Prof. Loke defined.                                                                                        |
| **Requirements**             | R10, R11, R12, R14                                                                                                                                      |
| **Actor**                    | Researcher                                                                                                                                              |
| **Preconditions**            | The experiment exists.                                                                                                                                  |
| **Trigger**                  | On the experiment's page the researcher clicks **Start run**, **Pause**, **Mark completed** or **Abandon**. Only buttons for allowed changes are shown. |
| **Postconditions (success)** | The status and its times are updated, saved, and the node's colour changes in the graph.                                                                |
| **Invariants**               | I1, I2, I7                                                                                                                                              |

**Statuses and allowed changes (R10, R11)**

| From        | Allowed to                   | Button                         |
| ----------- | ---------------------------- | ------------------------------ |
| Planned     | In Progress, Abandoned       | Start run, Abandon             |
| In Progress | Completed, Paused, Abandoned | Mark completed, Pause, Abandon |
| Paused      | In Progress, Abandoned       | Start run (resume), Abandon    |
| Abandoned   | In Progress                  | Start run (restart)            |
| Completed   | (none; final)                | (none)                         |

**Main flow: start → record results → complete**

1. The researcher opens a Planned experiment and clicks **Start run**.
2. `node.transitionTo("IN_PROGRESS")` checks the table above, sets the status and sets the execution time the first time only (I7). The node is saved.
3. The researcher records results while it runs (UC-04): for example accuracy, F1 score and AUC.
4. The researcher clicks **Mark completed**.
5. `node.transitionTo("COMPLETED")` sees that the experiment has at least one metric, so the status becomes **Completed** and the completion time is set. The node is saved.
6. The graph redraws with the node in the Completed colour.

**Alternative flows**

- **A1: Complete with no results (R12, step 5).** The experiment has no metric, so the status becomes **Abandoned** instead (I2). The system shows "Marked as Abandoned: No results were recorded, so this run cannot be Completed."
- **A2: Pause (R10).** While In Progress, the researcher clicks **Pause**. The status becomes Paused.
- **A3: Resume a paused run (R11).** The researcher clicks **Start run**. The status returns to In Progress; the first execution time is kept (I7).
- **A4: Abandon.** While Planned, In Progress or Paused, the researcher clicks **Abandon**. The status becomes Abandoned.
- **A5: Restart an abandoned run (R11).** The researcher clicks **Start run**. The status returns to In Progress and the flow continues at step 3.
- **A6: Leave it open (R14).** The researcher does nothing. The system never times out, expires, abandons or deletes an experiment by itself.

**Exception flows**

- **E1: Illegal change (API only).** For example Completed → In Progress or Planned → Completed. `IllegalTransitionError` (409). The status is unchanged.

---

## UC-04: Record Results and Edit Experiment

| Field                        | Description                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| **Goal**                     | Attach results in any form, and revise any field of any experiment, including completed ones. |
| **Requirements**             | R7 (built-in accuracy, F1, AUC), R8 (free tables and text attachments), R13 (no strict locks) |
| **Actor**                    | Researcher                                                                                    |
| **Preconditions**            | The experiment exists, in **any** status, including Completed.                                |
| **Trigger**                  | On the experiment's page the researcher changes fields or results and clicks **Save**.        |
| **Postconditions (success)** | The fields and results are updated and saved. The completion time is unchanged.               |
| **Invariants**               | I5, I7, I8                                                                                    |

**Main flow**

1. The researcher opens an experiment.
2. In **Results** the researcher enters metric values in the built-in fields **accuracy, F1 score and AUC** (R7), and any custom metric (loss is built in too, T).
3. _(Optional, repeatable)_ The researcher adds a **free table** (for example "Results per class") with their own columns and rows (R8).
4. _(Optional, repeatable)_ The researcher adds a **text attachment** with a title and free text (R8).
5. _(Optional)_ The researcher changes the title, notes, seed, version, algorithm, person in charge or parameters.
6. The researcher clicks **Save**.
7. `node.updateFields(patch)` checks every value (I5) and applies it. The service saves the node and rewrites its JSON file.
8. The system shows "Saved". The page and graph refresh.

**Alternative flows**

- **A1: Edit a completed run (R13).** The experiment is Completed. Every field can still be changed (I8); the status stays Completed.
- **A2: Progress and interim values (T).** While In Progress the researcher sets the run progress (0–100 %) and ticks **Interim values**.
- **A3: No images (R8).** Only text and tables can be attached; image attachments are out of scope.

**Exception flows**

- **E1: Invalid value (step 7).** An empty title, a seed that is not a whole number, progress outside 0–100, or a metric that is not a number. `DomainValidationError` (400). Nothing is saved.
- **E2: Change the status or completion time by editing (API only).** The status can only change through UC-03. Changing the completion time of a Completed experiment raises `CompletedAtLockedError`. Nothing is saved.

---

## UC-05: Search Experiments

| Field                        | Description                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| **Goal**                     | Find experiments by **keyword in their notes**, optionally combined with filters.     |
| **Requirements**             | R17                                                                                   |
| **Actor**                    | Researcher                                                                            |
| **Preconditions**            | A project is open.                                                                    |
| **Trigger**                  | On the **Search** page the researcher types a keyword and/or sets filters.            |
| **Postconditions (success)** | Matching experiments are listed with a snippet of the matching text. No data changes. |
| **Invariants**               | Search is read-only.                                                                  |

**Main flow**

1. The researcher types a keyword, for example `augmentation`.
2. _(Optional)_ The researcher adds filters. All filters are combined with **AND** (R17):
   - status (one or more);
   - person in charge;
   - date range (T);
   - one metric condition, for example `accuracy >= 0.80` (T);
   - one parameter condition, for example `lr = 0.01` (T).
3. `GraphSearchEngine.search()` checks each experiment:
   - the keyword must appear, ignoring case, in the **notes** (R17), title, tables or text attachments (T);
   - every chosen filter must match.
4. The system lists the matches (code, title, status, key metrics and a snippet), newest first, or sorted as the researcher chooses (T).
5. The researcher clicks a result to open the experiment (UC-04).

**Alternative flows**

- **A1: Nothing entered.** No search is run until a keyword or filter is given.
- **A2: No matches.** The system shows "No experiments match. Try another keyword or loosen the filters."

**Exception flows**

- **E1: Invalid filter.** An unknown operator or a malformed value. 400 `VALIDATION_ERROR`. The search is not run.
- **E2: Missing metric or parameter.** An experiment without that metric or parameter simply does not match. This is not an error.

---

## UC-06: Download Branch or Tree

| Field                        | Description                                                                                                                                                                             |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Goal**                     | Download results **for one branch or for the whole experiment tree**, as **JSON**.                                                                                                      |
| **Requirements**             | R2 (JSON), R15 (per branch or whole tree). CSV and Markdown are team additions (T).                                                                                                     |
| **Actor**                    | Researcher                                                                                                                                                                              |
| **Preconditions**            | A project is open. For a branch, its root experiment exists.                                                                                                                            |
| **Trigger**                  | On an experiment's page the researcher chooses **Download branch**; on the Experiments page they open the import/export menu and choose **Export tree as JSON** (or CSV / Markdown, T). |
| **Postconditions (success)** | The browser downloads the file. No data changes.                                                                                                                                        |
| **Invariants**               | Download is read-only.                                                                                                                                                                  |

**Main flow: one branch as JSON**

1. The researcher opens experiment R and chooses **Download branch** → JSON.
2. The UI requests `GET /api/projects/:projectId/export?format=json&root=R`.
3. The service loads the graph and collects R and all its descendants, parents before children.
4. The service builds one JSON file: the project, the branch root, the export time, and every experiment with all its fields, results and parent and child links.
5. The browser downloads the file.

**Alternative flows**

- **A1: Whole tree (R15).** The researcher chooses **Export tree as JSON**. No root is sent; every experiment in the project is included.
- **A2: CSV (T).** One row per experiment: core fields, then a column per parameter (`param:<key>`) and per metric (`metric:<name>`).
- **A3: Markdown (T).** One readable section per experiment.
- **A4: Empty project.** The file is still downloaded, with no experiments in it.

**Exception flows**

- **E1: Unknown branch root.** 404 "Experiment not found". No file is downloaded.
- **E2: Request fails.** The system shows "Download failed" with the reason.

---

## UC-07: View Experiment Graph

| Field                        | Description                                                                                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Goal**                     | See all experiments of a project as a graph, zoom in and out, and expand a node to its full view.                                                                      |
| **Requirements**             | R16                                                                                                                                                                    |
| **Actor**                    | Researcher                                                                                                                                                             |
| **Preconditions**            | A project is open.                                                                                                                                                     |
| **Trigger**                  | The researcher opens the **Experiments** page of a project. This use case is also included at the end of UC-01, UC-02, UC-03, UC-04 and UC-08, which redraw the graph. |
| **Postconditions (success)** | The graph is shown. No data changes.                                                                                                                                   |
| **Invariants**               | Viewing is read-only.                                                                                                                                                  |

**Main flow**

1. The researcher opens the Experiments page.
2. The system loads the project's experiments and edges and rebuilds the `ExperimentGraph`.
3. The system draws the tree. Each node shows the experiment's **title and date** (R16), with its code and a status colour.
4. The researcher uses the **zoom in (+)**, **zoom out (−)** and **Fit** controls, or the mouse wheel, to zoom (R16).
5. The researcher clicks a node. Its path to the root is highlighted and a summary panel opens.
6. The researcher clicks **Open full details** to **expand the node to its full view**: the experiment page with all metadata, parameters and results (R16).

**Alternative flows**

- **A1: Other views (T).** The researcher switches to the graph (force layout) or table view of the same experiments.
- **A2: Metric on nodes (T).** The researcher picks a metric to show on every node.
- **A3: Empty project.** The system shows "No experiments yet" and a **New experiment** button (UC-01).

**Exception flows**

- **E1: Loading fails.** The system shows an error with a retry button.

---

## UC-08: Delete Experiment (T)

| Field                        | Description                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Goal**                     | Remove an experiment that was created by mistake.                                                                                                             |
| **Requirements**             | Not asked for by Prof. Loke (T). Prof. Loke asked only that the system never deletes anything **by itself** (R14); this is a manual action by the researcher. |
| **Actor**                    | Researcher                                                                                                                                                    |
| **Preconditions**            | The experiment exists.                                                                                                                                        |
| **Trigger**                  | On the experiment's page the researcher opens the menu and chooses **Delete experiment**.                                                                     |
| **Postconditions (success)** | The experiment, its links and its files are removed. Its children are kept.                                                                                   |
| **Invariants**               | I9                                                                                                                                                            |

**Main flow**

1. The researcher chooses **Delete experiment**.
2. The system asks "Delete exp-00X? This removes the experiment and its files. It cannot be restored."
3. The researcher confirms.
4. `graph.removeNode(id)` removes the experiment and every link to it. Each child keeps its other parents, if any; a child with no parent left becomes a root.
5. The service deletes the record and its JSON file. The graph redraws.

**Alternative flows**

- **A1: Cancel (step 3).** Nothing is deleted.

**Exception flows**

- **E1: Unknown experiment.** 404 "Experiment not found".

---

## UC-09: Compare Experiments (T)

| Field                        | Description                                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Goal**                     | Put 2 to 4 experiments side by side to decide which one to branch from next.                         |
| **Requirements**             | Not asked for by Prof. Loke (T). It supports R9 (choosing a parent to branch from).                  |
| **Actor**                    | Researcher                                                                                           |
| **Preconditions**            | A project is open and has at least two experiments.                                                  |
| **Trigger**                  | The researcher opens the **Compare** page, or selects rows in the table view and clicks **Compare**. |
| **Postconditions (success)** | The comparison is shown. No data changes.                                                            |
| **Invariants**               | Comparing is read-only.                                                                              |

**Main flow**

1. The researcher picks 2 to 4 experiments.
2. The system shows them in columns: metadata, parameters and metrics.
3. Rows whose values differ are marked, and the best value of each metric is highlighted.
4. _(Optional)_ The researcher ticks **Only show settings that differ** to hide equal rows.
5. _(Optional)_ The researcher clicks **Export comparison** to download it as CSV.

**Alternative flows**

- **A1: Fewer than two picked.** The system shows "Select at least two experiments".

**Exception flows**

- (none)

---

## Traceability: Prof. Loke's requirements → use cases

| Req | Prof. Loke asked for                                    | Use case                          |
| --- | ------------------------------------------------------- | --------------------------------- |
| R1  | General tool, mainly CS/AI                              | UC-01                             |
| R2  | Records saved in JSON                                   | UC-01 (saved), UC-06 (downloaded) |
| R3  | One folder per project                                  | UC-00                             |
| R4  | No hard cap on experiments                              | UC-01 A2                          |
| R5  | Seed, version, algorithm, title, date, person in charge | UC-01                             |
| R6  | Plan future experiments and assign them                 | UC-01 A1                          |
| R7  | Built-in accuracy, F1, AUC                              | UC-04                             |
| R8  | Free tables and text attachments; no images yet         | UC-04                             |
| R9  | Branching with parameter inheritance                    | UC-02                             |
| R10 | Planned, In Progress, Completed, Paused, Abandoned      | UC-03                             |
| R11 | Paused / Abandoned back to In Progress                  | UC-03 A3, A5                      |
| R12 | No results → Abandoned                                  | UC-03 A1                          |
| R13 | Past runs can be revised                                | UC-04 A1                          |
| R14 | No automatic timeout or deletion                        | UC-03 A6                          |
| R15 | Download per branch or whole tree                       | UC-06                             |
| R16 | Graph with titles and dates, zoom, expand to full view  | UC-07                             |
| R17 | Keyword search in notes, optional combined filters      | UC-05                             |
| R18 | No login; anyone with the URL                           | Shared precondition (all)         |
