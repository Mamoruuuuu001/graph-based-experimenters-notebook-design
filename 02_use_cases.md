# 02 — Use Cases: Graph-Based Experimenters' Notebook

**Primary actor:** Researcher (single user, no login)
**System boundary:** the NiceGUI app (`src/ui/app.py`) → `NotebookService` → domain layer → project folder

## Use Case Overview

| ID | Name | Main classes | Main guards / errors |
|---|---|---|---|
| UC-01 | Create Experiment | `NotebookService`, `ExperimentNode`, `ExperimentGraph`, `NodeStorageRepository` | `InvalidFieldError` |
| UC-02 | Branch or Link Experiments | `ExperimentGraph`, `ExperimentNode` | `CycleDetectedError`, `NodeNotFoundError` |
| UC-03 | Run Experiment Lifecycle (start, record results, finish, abandon, resume) | `ExperimentNode`, `MetricCard`, `TableCard` | `ExperimenterRequiredError`, `ResultsRequiredError`, `InvalidStateError`, `InvalidFieldError` |
| UC-04 | Edit or Delete Experiment | `ExperimentNode`, `ExperimentGraph`, `NodeStorageRepository` | `InvalidFieldError`, `ResultsRequiredError`, `HasChildrenError` |
| UC-05 | Search and Filter Experiments | `GraphSearchEngine`, `SearchQuery`, `FilterCriterion` | `InvalidFieldError` |
| UC-06 | Export Branch or Tree | `GraphExporter`, `ExperimentGraph` | `NodeNotFoundError` |

**Included sub-function:** *View Experiment Graph.* After every use case, the UI redraws the Mermaid graph from `ExperimentGraph.to_mermaid()`. Opening a project loads the graph with `NodeStorageRepository.load_graph()`; see SD-00 in `06_sequence_diagrams.puml`.

```
                 ┌──────────────── Experimenters' Notebook ────────────────┐
                 │  (UC-01 Create Experiment)                              │
                 │  (UC-02 Branch / Link Experiments) ──include──┐         │
   Researcher ───┤  (UC-03 Run Experiment Lifecycle)  ──include──┼─► (View │
                 │  (UC-04 Edit / Delete Experiment)  ──include──┤  Graph) │
                 │  (UC-05 Search & Filter)           ──include──┘         │
                 │  (UC-06 Export Branch / Tree)                           │
                 └─────────────────────────────────────────────────────────┘
```

---

## UC-01 — Create Experiment

| Field | Description |
|---|---|
| **Goal** | Record a new root experiment, either run now or planned for later. |
| **Actor** | Researcher |
| **Preconditions** | A project folder is open (`NotebookService.open_project()`). |
| **Trigger** | The researcher clicks **New Experiment**. |
| **Postconditions (success)** | A new `ExperimentNode` with status PLANNED is in the graph and saved as `nodes/<node_id>.md`. The graph view shows it. |
| **Invariants** | INV-02, INV-13, PR-02, PR-05 |

**Main flow**

1. The researcher clicks **New Experiment**.
2. The system shows a form with these fields:
   - title (required)
   - version, seed, experimenter, notes (all optional)
   - a parameter editor (key/value rows)
3. The researcher enters a title and, optionally, the other fields and any number of parameters.
4. The researcher clicks **Save**.
5. The UI calls `NotebookService.create_experiment(title, version, seed, experimenter, notes, parameters)`.
6. The service calls `ExperimentNode.create(...)`. This generates a `node_id`, sets status PLANNED and sets `created_at`/`updated_at`.
7. The service calls `ExperimentGraph.add_node(node)`, then `NodeStorageRepository.save(node)`.
8. The system redraws the graph. The new node appears as a PLANNED root, labelled with its title and date.

**Alternative flows**

- **A1 — Planned and unassigned (step 3).** The researcher leaves experimenter, version and seed empty. The node is still created as PLANNED (incomplete fields are allowed).
- **A2 — Many parameters (step 3).** There is no limit on the number of parameters or experiments. The flow is the same.

**Exception flows**

- **E1 — Empty title (step 6).** `ExperimentNode.create` raises `InvalidFieldError("title must not be empty")`. The UI shows a notification. Nothing is added to the graph and no file is written.
- **E2 — Invalid parameter (step 6).** A parameter key is empty, or a value cannot be serialised to YAML. → `InvalidFieldError`. Nothing is saved.
- **E3 — Disk write fails (step 7).** The repository raises `OSError`. The service removes the node from the graph again (rollback) and re-raises. The UI shows "Could not save experiment".

---

## UC-02 — Branch or Link Experiments

| Field | Description |
|---|---|
| **Goal** | Create a sub-experiment when the code or parameters change, keeping the lineage visible. |
| **Actor** | Researcher |
| **Preconditions** | The project is open and the parent experiment exists (any status). |
| **Trigger** | In a node's detail dialog, the researcher clicks **Branch Experiment**. |
| **Postconditions (success)** | A new PLANNED child exists. It has `parent_ids == [parent.node_id]` and a deep copy of the parent's parameters. Both files are saved. The graph shows a new edge parent → child. |
| **Invariants** | INV-01, INV-08, INV-09, PR-04 |

**Main flow**

1. The researcher opens a node by clicking it in the graph. The detail dialog appears.
2. The researcher clicks **Branch Experiment**.
3. The UI calls `NotebookService.branch_experiment(parent_id, overrides)`. At this point `overrides` is empty.
4. The service calls `ExperimentGraph.branch(parent_id)`, which:
   1. calls `get_node(parent_id)`;
   2. calls `parent.branch_child()`. This returns a new PLANNED node that copies the title (with the suffix " (branch)"), version, seed and a **deep copy** of the parameters;
   3. calls `add_node(child)` and `link(parent_id, child.node_id)`.
5. The service applies any `overrides` with `child.update_fields(...)` and `child.set_parameter(...)`.
6. The service saves the child. The parent's file does not change, because `child_ids` are not stored (PR-04).
7. The system opens the new child's detail dialog. Inherited parameters are pre-filled.
8. The researcher changes inherited values and/or adds new parameters (see UC-04, editing), then saves.

**Alternative flows**

- **A1 — Branch with changes (step 3).** The researcher fills in the new version or parameter values in the branch dialog *before* confirming. These are passed as `overrides` in one call.
- **A2 — Link to an extra parent (separate trigger).** The researcher chooses **Link to parent…**, picks an existing node P, and the UI calls `NotebookService.link_experiments(P, current_id)`. The graph adds the edge after checking for cycles. The child's `parent_ids` gets P and the child is saved.

**Exception flows**

- **E1 — Parent not found (step 4.1).** Example: the node was deleted in another browser tab. → `NodeNotFoundError`. The UI shows a notification and reloads the graph.
- **E2 — Cycle (A2).** Linking P → C when C is already an ancestor of P (or P == C) raises `CycleDetectedError`. The graph and files are unchanged.
- **E3 — Duplicate link (A2).** The edge already exists. `link()` does nothing (idempotent), with no error and no extra save.
- **E4 — Invalid override (step 5).** Example: an empty title. → `InvalidFieldError`. The service rolls back by removing the new child from the graph. No file is written.

---

## UC-03 — Run Experiment Lifecycle

| Field | Description |
|---|---|
| **Goal** | Move an experiment through its lifecycle and record its results. |
| **Actor** | Researcher |
| **Preconditions** | The experiment exists. |
| **Trigger** | In the detail dialog, the researcher clicks **Start**, **Add Result**, **Finish**, **Abandon** or **Resume**. |
| **Postconditions (success)** | The status, timestamps and result cards are updated according to the state machine (`05_state_diagram.puml`), and the file is saved. |
| **Invariants** | INV-03, INV-04, INV-05, INV-06, INV-07, INV-10, INV-11, INV-12 |

**Main flow — start → record → finish (with results)**

1. The researcher opens a PLANNED experiment whose experimenter is set, and clicks **Start**.
2. The UI calls `NotebookService.start_experiment(id)`. The node runs `start()`: the guard checks that the experimenter is set, then the status becomes IN_PROGRESS and `started_at` = now. The node is saved.
3. The researcher clicks **Add Result** and chooses a **Metric card**. They enter metric values; accuracy, F1 and AUC are offered as quick fields, and custom names are allowed.
4. The UI builds a `MetricCard(title, metrics)` and calls `NotebookService.add_result(id, card)`. The node runs `add_result(card)` and is saved.
5. *(Optional, repeatable)* The researcher adds a **Table card** with custom columns and rows. Any number of cards can be added.
6. The researcher clicks **Finish**.
7. The UI calls `NotebookService.finish_experiment(id)`. `node.finish()` sees that `has_results()` is true, so the status becomes COMPLETED and `ended_at` = now. The node is saved and the call returns `COMPLETED`.
8. The graph redraws with the node in the COMPLETED colour.

**Alternative flows**

- **A1 — Finish without results (step 7).** `has_results()` is false, so `finish()` sets the status to **ABANDONED** (INV-06) and returns `ABANDONED`. The UI notifies: "No results recorded – experiment marked Abandoned".
- **A2 — Pause / abandon (any time while PLANNED or IN_PROGRESS).** The researcher clicks **Abandon**. `abandon()` sets the status to ABANDONED. If the node was IN_PROGRESS, `ended_at` is set.
- **A3 — Resume (status ABANDONED).** The researcher clicks **Resume**. `resume()` checks that the experimenter is set, sets the status to IN_PROGRESS and clears `ended_at`. The flow continues at step 3.
- **A4 — Add results while ABANDONED or COMPLETED.** This is allowed: a paused run can keep partial results, and completed runs stay editable. The status does not change.
- **A5 — Leave the experiment open.** The researcher does nothing. The system never auto-expires or auto-abandons the experiment (INV-12).

**Exception flows**

- **E1 — Start without experimenter (step 2 or A3).** → `ExperimenterRequiredError`. The UI asks the researcher to assign a person first (UC-04). The status is unchanged.
- **E2 — Illegal transition.** Examples: `start()` on an IN_PROGRESS node, `resume()` on a COMPLETED node, `finish()` on a PLANNED node. → `InvalidStateError`. The status is unchanged.
- **E3 — Results on a PLANNED node (step 4).** → `InvalidStateError("start the experiment before recording results")` (INV-03).
- **E4 — Empty or invalid card (step 4/5).** A MetricCard has no metrics or a non-numeric value, or a TableCard has no columns or a row of the wrong length. → `InvalidFieldError`. The card is not attached.
- **E5 — Explicit `complete()` with no results.** This is a service/API call; the UI uses Finish. → `ResultsRequiredError`. The status stays IN_PROGRESS.

---

## UC-04 — Edit or Delete Experiment

| Field | Description |
|---|---|
| **Goal** | Correct or extend any past record, or remove experiments that are no longer wanted. |
| **Actor** | Researcher |
| **Preconditions** | The experiment exists (any status, including COMPLETED). |
| **Trigger** | In the detail dialog, the researcher edits fields and clicks **Save**, or clicks **Delete**. |
| **Postconditions (success)** | Edit: the fields are updated, `updated_at` = now and the file is saved; `ended_at` is unchanged (INV-10). Delete: the node (and, with cascade, its subtree) is removed from the graph and its file(s) are deleted. |
| **Invariants** | INV-02, INV-05, INV-09, INV-10, INV-13, PR-06 |

**Main flow — edit**

1. The researcher opens an experiment. It can be COMPLETED.
2. The researcher changes the title, version, seed, experimenter or notes, and/or adds, changes or removes parameters, and/or removes a result card.
3. The researcher clicks **Save**.
4. The UI calls:
   - `NotebookService.update_experiment(id, **changes)`;
   - `set_parameter` / `remove_parameter` for each parameter change;
   - `remove_result(id, card_id)` for each removed card.
5. The node validates and applies each change, then the service saves it.
6. The graph and detail view refresh.

**Alternative flow — delete**

- **D1.** The researcher clicks **Delete**. The UI asks for confirmation ("Deletion is permanent").
- **D2.** The UI calls `NotebookService.delete_experiment(id, cascade=False)`.
- **D3.** `ExperimentGraph.remove_node(id, cascade=False)` checks that the node has no children. It removes the node id from each parent's `child_ids`, removes the node and returns `[id]`.
- **D4.** The service calls `NodeStorageRepository.delete(id)` for each removed id. The graph redraws.

**Exception flows**

- **E1 — Empty title (step 5).** → `InvalidFieldError`. The node is unchanged.
- **E2 — Remove the last result card of a COMPLETED node (step 5).** → `ResultsRequiredError` (INV-05). The card is kept. The UI suggests adding a replacement card first.
- **E3 — Delete a node that has children (D3).** → `HasChildrenError(child_ids)`. The UI offers **Delete whole branch**. If the researcher confirms, the UI calls `delete_experiment(id, cascade=True)`, which removes the node and all its descendants.
   - **Shared descendants.** A descendant that also has a parent outside the deleted branch is not deleted. It is only unlinked from the deleted nodes.
- **E4 — Unknown id.** → `NodeNotFoundError`.

---

## UC-05 — Search and Filter Experiments

| Field | Description |
|---|---|
| **Goal** | Find experiments by keywords in their notes, optionally combined with property filters. |
| **Actor** | Researcher |
| **Preconditions** | The project is open. |
| **Trigger** | The researcher types in the search bar and/or sets filters, then presses Enter or clicks **Search**. |
| **Postconditions (success)** | A list of matching nodes is shown, and the matching nodes are highlighted in the graph. The data is unchanged. |
| **Invariants** | Search is read-only. |

**Main flow**

1. The researcher enters a keyword, for example `plateau`.
2. *(Optional)* The researcher adds filters. All filters are combined with **AND**. Available filters:
   - status (multi-select);
   - experimenter;
   - metric criteria, for example `accuracy ≥ 0.9`;
   - parameter criteria, for example `optimizer = adam`.
3. The UI builds a `SearchQuery(keyword, statuses, experimenter, criteria)` and calls `NotebookService.search(query)`.
4. `GraphSearchEngine.search(graph, query)` checks each node:
   - the keyword must appear (case-insensitive) in `notes` or `title`;
   - the status must be in `statuses`, if any were chosen;
   - the experimenter must match, if one was given;
   - every `FilterCriterion.evaluate(node)` must be true.
5. The system lists the matching nodes (title, status, date, key metrics) and calls `graph.to_mermaid(highlight=ids)` to highlight them.
6. The researcher clicks a result to open its detail dialog (see UC-04).

**Alternative flows**

- **A1 — Empty query.** All nodes are returned, and the highlight is cleared.
- **A2 — No matches.** An empty list and the message "No experiments match".

**Exception flows**

- **E1 — Invalid criterion (step 3).** An ordering operator (`>`, `≥`, `<`, `≤`) is used with a value that is not a number. → `InvalidFieldError`. The search is not run.
- **E2 — Missing metric or parameter.** A node that lacks the metric or parameter key simply does not match. This is not an error.

---

## UC-06 — Export Branch or Tree

| Field | Description |
|---|---|
| **Goal** | Download recorded experiments and results as a file. |
| **Actor** | Researcher |
| **Preconditions** | The project is open. For a branch export, the root node exists. |
| **Trigger** | The researcher chooses **Export → This branch** (from a node dialog) or **Export → Whole tree**, and picks Markdown or CSV. |
| **Postconditions (success)** | A file `<project>/exports/<root_id or "tree">_<YYYYmmdd-HHMMSS>.<md\|csv>` exists, and the browser downloads it. |
| **Invariants** | PR-07. Export is read-only for the graph. |

**Main flow**

1. The researcher opens node R and chooses **Export → This branch → Markdown**.
2. The UI calls `NotebookService.export(root_id=R, fmt=ExportFormat.MARKDOWN)`.
3. The service calls `GraphExporter.export(graph, R, MARKDOWN, project_dir / "exports")`.
4. The exporter collects `graph.subtree(R)` in topological order (parents before children).
5. The exporter writes one section per node:
   - metadata, status and lineage;
   - a parameter table;
   - every result card (metric cards as tables, table cards as Markdown tables);
   - the notes.
6. The exporter returns the file path, and the UI calls `ui.download(path)`.

**Alternative flows**

- **A1 — Whole tree.** `root_id=None`. All nodes are exported, ordered by roots and then descendants.
- **A2 — CSV.** One row per node. The columns are the core fields, then `param.<key>`, then `metric.<name>`. Table cards are not flattened; the CSV only notes how many each node has (`table_cards` column).
- **A3 — Empty project, whole tree.** A file containing only the header is created.

**Exception flows**

- **E1 — Unknown root id.** → `NodeNotFoundError`. No file is written.
- **E2 — Disk write fails.** `OSError` is passed up, and the UI shows "Export failed".
