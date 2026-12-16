# 07 — Test Plan: Graph-Based Experimenters' Notebook

| Item | Value |
|---|---|
| Framework | `pytest`, Python 3.11+ |
| Scope | `src/domain/` only: entities, state machine, graph, repository, search, export, service |
| Isolation | Fully offline. All file tests use pytest's `tmp_path`. No NiceGUI import in `tests/`. |
| Traceability | Each test function's name starts with its TC id (e.g. `test_tc12_finish_without_results_abandons`), and its docstring names the UC / INV / guard. |
| Exit criteria | 100 % of TC rows pass. Every **[MUT]** row fails when its guard is commented out (mutation guard check). |

## 1. Test Files and Fixtures

| File | Covers |
|---|---|
| `tests/conftest.py` | Shared fixtures |
| `tests/test_results.py` | `MetricCard`, `TableCard`, `ResultCard.from_dict` |
| `tests/test_node_lifecycle.py` | `ExperimentNode` states, guards and editing |
| `tests/test_graph.py` | `ExperimentGraph`: link, cycle, branch, subtree, remove, Mermaid |
| `tests/test_repository.py` | `NodeStorageRepository`: round trip and file format |
| `tests/test_search.py` | `GraphSearchEngine`, `SearchQuery`, `FilterCriterion` |
| `tests/test_exporter.py` | `GraphExporter`: Markdown and CSV |
| `tests/test_notebook_service.py` | End-to-end use-case flows, write-through saving and rollback |

**Fixtures (`conftest.py`)**

| Fixture | Provides |
|---|---|
| `planned_node` | `ExperimentNode.create("Baseline", experimenter="Alice", parameters={"lr": 0.001, "opt": "adam"})` |
| `running_node` | `planned_node` after `start()` |
| `metric_card` | `MetricCard("Val", {"accuracy": 0.91, "f1": 0.90})` |
| `table_card` | `TableCard("Per-class", ["class", "acc"], [["cat", 0.93]])` |
| `chain_graph` | A → B → C, plus a second branch A → D |
| `service` | `NotebookService(tmp_path / "proj")` |

## 2. Test Cases

Legend:

- **[MUT]** — mutation-guard test. It must fail if the named guard is removed from `src/domain/`.
- **U** — unit test. **I** — integration test (uses the file system via `tmp_path`).

### 2.1 Result cards (INV-11)

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-01 | INV-11 | U | Valid metric card | `MetricCard("Val", {"accuracy": 0.9, "custom_loss": 0.3})` | Created. `get_metric("accuracy") == 0.9`. `kind == "metric"`. Custom metric names are allowed. |
| TC-02 | INV-11 **[MUT]** | U | Empty or non-numeric metric card | `MetricCard("Val", {})` and `MetricCard("Val", {"acc": "high"})` | Both raise `InvalidFieldError`. |
| TC-03 | INV-11 **[MUT]** | U | Table row length mismatch | `TableCard("T", ["a", "b"], [[1]])`; `add_row([1, 2, 3])` | Both raise `InvalidFieldError`. A table with no columns also raises `InvalidFieldError`. |
| TC-04 | PR-03 | U | Card dict round trip | `ResultCard.from_dict(card.to_dict())` for both card types | Gives the same subclass with equal data. |

### 2.2 ExperimentNode creation and editing

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-05 | UC-01, INV-02 | U | Create a planned node | `create("Baseline")` with no other fields | `status == PLANNED`. `node_id` matches `exp-[0-9a-f]{8}`. `results == []`. `started_at is None`. `created_at` is set. |
| TC-06 | UC-01 E1, INV-02 **[MUT]** | U | Empty title | `create("   ")`; then `update_fields(title="")` on a valid node | Both raise `InvalidFieldError`. The node is unchanged. |
| TC-07 | INV-13 | U | Arbitrary parameters | `set_parameter("dropout", 0.5)`, `set_parameter("layers", [64, 32])`, `remove_parameter("lr")` | The parameters dict reflects all changes. Its size is not fixed. |
| TC-08 | INV-13 | U | Invalid parameter key | `set_parameter("", 1)` | Raises `InvalidFieldError`. |
| TC-09 | UC-04, INV-10 | U | Edit a COMPLETED node | Complete the node (with a card), record `ended_at`, then call `update_fields(notes="x")` and `set_parameter("lr", 0.01)` | Both edits succeed. `status` stays COMPLETED. `ended_at` is unchanged. `updated_at` has increased. |

### 2.3 Lifecycle state machine and guards

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-10 | UC-03, G1 **[MUT]** | U | Start without experimenter | `create("X")` (experimenter `None`), then `start()` | Raises `ExperimenterRequiredError`. Status stays PLANNED. |
| TC-11 | UC-03 | U | Happy path | `planned_node.start()` → `add_result(metric_card)` → `finish()` | `finish()` returns COMPLETED. `started_at` and `ended_at` are set. |
| TC-12 | UC-03 A1, G3 **[MUT]** | U | Finish without results | `running_node.finish()` with no cards | Returns **ABANDONED**. `status == ABANDONED`. `ended_at` is set. |
| TC-13 | INV-05, G2 **[MUT]** | U | Explicit complete without results | `running_node.complete()` | Raises `ResultsRequiredError`. Status stays IN_PROGRESS. |
| TC-14 | INV-03, G5 **[MUT]** | U | Results on a PLANNED node | `planned_node.add_result(metric_card)` | Raises `InvalidStateError`. `results == []`. |
| TC-15 | UC-03 A2 | U | Abandon (pause) | `abandon()` on a PLANNED node; `abandon()` on an IN_PROGRESS node | Both nodes become ABANDONED. Only the IN_PROGRESS one gets `ended_at`. |
| TC-16 | UC-03 A3, G4 | U | Resume an abandoned node | Abandoned node with experimenter → `resume()` | Status is IN_PROGRESS. `ended_at is None`. Existing partial results are kept. |
| TC-17 | G4 **[MUT]** | U | Resume from the wrong state | `resume()` on PLANNED, IN_PROGRESS and COMPLETED nodes | Each raises `InvalidStateError`. Status is unchanged. |
| TC-18 | G1 | U | Resume without experimenter | Abandoned node, `update_fields(experimenter=None)`, then `resume()` | Raises `ExperimenterRequiredError`. |
| TC-19 | UC-03 E2 | U | Illegal transitions (parametrised) | `start()` on IN_PROGRESS / COMPLETED / ABANDONED; `finish()` and `complete()` on PLANNED / COMPLETED; `abandon()` on COMPLETED | Each raises `InvalidStateError`. Status is unchanged. |
| TC-20 | INV-05, G6 **[MUT]** | U | Remove the last card of a COMPLETED node | Completed node with one card → `remove_result(card_id)` | Raises `ResultsRequiredError`. The card is still present. |
| TC-21 | UC-04 | U | Remove a card when another one remains | Completed node with two cards → remove one | Succeeds. One card is left. Status stays COMPLETED. |
| TC-22 | UC-03 A4 | U | Add results after completion | `add_result(table_card)` on a COMPLETED node | Succeeds. `len(results) == 2`. |
| TC-23 | INV-12 | U | No automatic expiry | Create an IN_PROGRESS node with `started_at` set 365 days in the past; check its status | Still IN_PROGRESS. No time-based logic exists. |

### 2.4 ExperimentGraph

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-24 | UC-02, INV-08 | U | Branch inherits parameters | `graph.branch(A)`, then change the child's `lr`, then compare with A's `lr` | The child is PLANNED, its title ends with " (branch)", its parameters equal A's at creation time, and `parent_ids == [A]`. After the change, A's `lr` is unchanged (deep copy; also check nested lists). |
| TC-25 | UC-02 | U | Branch keeps the parent's status | Branch from a COMPLETED parent | The parent stays COMPLETED and gets the new id in `child_ids`. |
| TC-26 | INV-01 **[MUT]** | U | Cycle rejected | `chain_graph.link(C, A)` | Raises `CycleDetectedError`. The edges are unchanged. |
| TC-27 | INV-01 **[MUT]** | U | Self-loop rejected | `link(A, A)` | Raises `CycleDetectedError`. |
| TC-28 | UC-02 A2 / E3 | U | Valid extra parent; duplicate link | `link(D, C)` once, then again | C's `parent_ids == [B, D]` with no duplicate. The second call does nothing. |
| TC-29 | UC-02 E1 | U | Unknown node | `get_node("exp-00000000")`; `branch("nope")` | Both raise `NodeNotFoundError`. |
| TC-30 | UC-04 E3, INV-09 **[MUT]** | U | Delete a node that has children | `remove_node(B)` | Raises `HasChildrenError`, and its `child_ids` contains C. Nothing is removed. |
| TC-31 | UC-04 E3 | U | Cascade delete | `remove_node(A, cascade=True)` | Returns {A, B, C, D}. The graph is empty. |
| TC-32 | UC-04 E3 (shared) | U | Cascade keeps a node shared with another branch | Graph A→B→C, X→C; `remove_node(A, cascade=True)` | Returns {A, B}. C survives with `parent_ids == [X]`. |
| TC-33 | UC-06 | U | Subtree order | `subtree(A)` | Contains A, B, C, D. Each parent comes before its children. |
| TC-34 | UI-02 | U | Mermaid output | `to_mermaid(highlight={B})` | Starts with `flowchart`. Has one node line per node, containing the title and date. Has a `classDef` for each status. Has the edges A-->B and B-->C. B gets the highlight class. Quotes in titles are escaped. Each node has a `click` line. |

### 2.5 Persistence (NodeStorageRepository)

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-35 | PR-02, PR-03 | I | File format | Save a completed node with both card types | `nodes/<id>.md` exists. The text starts with `---`. `yaml.safe_load` of the frontmatter contains `status: COMPLETED`, `parameters` and `results`. The body equals `notes`. |
| TC-36 | PR-04 | I | Round trip with edges | Save every node of `chain_graph`, then `load_graph()` | The node ids, fields, parameters, cards, statuses and timestamps are equal. `child_ids` are rebuilt correctly. No file contains `child_ids`. |
| TC-37 | PR-01, PR-09 | I | Empty and many nodes | Load an empty folder; save and load 300 nodes | Empty folder → empty graph. All 300 nodes load (no cap). |
| TC-38 | PR-06 | I | Delete a file | `repo.delete(id)` | The file is gone. Deleting a missing id does not raise. |
| TC-39 | PR-03 | I | Notes with Markdown and `---` | Notes contain headings, a code block and a `---` line | The round trip keeps the notes exactly. The parser splits only on the first frontmatter block. |

### 2.6 Search (UC-05)

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-40 | UC-05 | U | Keyword | `SearchQuery(keyword="PLATEAU")` | Returns the nodes whose notes or title contain "plateau" (case-insensitive) and no others. |
| TC-41 | UC-05 | U | Combined filters (AND) | keyword + `statuses={COMPLETED}` + `FilterCriterion("metric", "accuracy", GTE, 0.9)` | Only nodes that meet all three conditions. |
| TC-42 | UC-05 | U | Parameter criterion | `FilterCriterion("param", "opt", EQ, "adam")` | Nodes with `opt == "adam"`. Nodes without the key are excluded and no error is raised. |
| TC-43 | UC-05 E1 | U | Invalid criterion | `FilterCriterion("metric", "acc", GT, "abc")`; `FilterCriterion("color", ...)` | Raises `InvalidFieldError`. |
| TC-44 | UC-05 A1 | U | Empty query | `SearchQuery()` | Returns all nodes, sorted by `created_at`. |
| TC-45 | UC-05 | U | Search is read-only | Snapshot every node's dict, search, compare | The snapshots are identical. |

### 2.7 Export (UC-06)

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-46 | UC-06 | I | Branch export to Markdown | `export(graph, B, MARKDOWN, tmp_path)` | A file `B_<timestamp>.md` exists. It has sections for B and C only, the parameter table, the metric and table cards as Markdown tables, and the notes. |
| TC-47 | UC-06 A1/A2 | I | Whole tree to CSV | `export(graph, None, CSV, tmp_path)`; read it with the `csv` module | One row per node. Has `param.lr` and `metric.accuracy` columns. Missing values are empty strings. Has a `table_cards` count column. |
| TC-48 | UC-06 E1 | I | Unknown root | `export(graph, "exp-deadbeef", MARKDOWN, tmp_path)` | Raises `NodeNotFoundError`. No file is created. |

### 2.8 NotebookService (integration, write-through)

| TC | Ref | Lvl | Scenario | Steps / Input | Expected |
|---|---|---|---|---|---|
| TC-49 | UC-01, PR-05 | I | Create persists | `service.create_experiment("Run 1")`, then open a new `NotebookService` on the same folder | The node is present after reload. |
| TC-50 | UC-02 | I | Branch with overrides persists | `branch_experiment(A, {"version": "v2", "parameters": {"lr": 0.01}})`, then reload | The child has `version == "v2"`, `lr == 0.01`, and the other inherited parameters. The graph edge survives the reload. |
| TC-51 | UC-03 | I | Full lifecycle persists | start → add_result → finish, then reload | The status is COMPLETED and the card is present after reload. |
| TC-52 | PR-05 | I | A failed guard writes nothing | Record the file's mtime and content; call `start_experiment` on a node with no experimenter | Raises `ExperimenterRequiredError`. The file content is unchanged. |
| TC-53 | UC-01 E3 | I | Save failure rolls back | Monkeypatch `NodeStorageRepository.save` to raise `OSError`; call `create_experiment("X")` | `OSError` is propagated. The node is not in `service.graph`. |
| TC-54 | UC-04 | I | Delete with cascade removes files | `delete_experiment(A, cascade=True)` | The returned ids match. The `nodes/` folder is empty. Reloading gives an empty graph. |
| TC-55 | PR-01 | I | Projects | `open_project(ws, "p1")` and `open_project(ws, "p2")`; then `list_projects(ws)` | Returns `["p1", "p2"]`. Each project has its own `nodes/` folder. |

## 3. Mutation Guard Checklist (instructor audit)

| Guard (in `src/domain/`) | Test that must fail when it is commented out |
|---|---|
| G1 experimenter required (`start` / `resume`) | TC-10, TC-18 |
| G2 results required (`complete`) | TC-13 |
| G3 finish → ABANDONED without results | TC-12 |
| G4 resume only from ABANDONED | TC-17 |
| G5 no results while PLANNED | TC-14 |
| G6 COMPLETED keeps ≥ 1 card | TC-20 |
| Cycle detection (`link`) | TC-26, TC-27 |
| HasChildren on delete | TC-30 |
| Title validation | TC-06 |
| Card validation | TC-02, TC-03 |

## 4. Manual UI Demo Checklist (Phase 4, not automated)

Each check is run live against `src/ui/app.py`.

| # | Check | Use case |
|---|---|---|
| D-1 | Open or create a project, and the graph renders. | SD-00 |
| D-2 | Create a planned experiment with no experimenter. | UC-01 A1 |
| D-3 | Branch an experiment and edit the inherited parameters. | UC-02 |
| D-4 | Link to an extra parent; a cyclic link shows a notification. | UC-02 A2 / E2 |
| D-5 | Start without an experimenter shows a notification. Assign one, start, add a metric card and a table card, then finish → COMPLETED (green). | UC-03 |
| D-6 | Finish a run without results → ABANDONED, with a notification. Resume it. | UC-03 A1 / A3 |
| D-7 | Edit a COMPLETED node; removing its last card shows a notification. | UC-04 / E2 |
| D-8 | Delete a node with children → prompt → delete the whole branch. | UC-04 E3 |
| D-9 | Keyword plus metric-threshold search highlights the matching nodes. | UC-05 |
| D-10 | Export a branch (Markdown) and the whole tree (CSV); both download. | UC-06 |
| D-11 | Zoom in, zoom out and reset work. Clicking a node opens its detail dialog. | UI-03, UI-04 |
