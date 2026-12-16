# 03 — CRC Cards: Graph-Based Experimenters' Notebook

## Stereotypes

| Stereotype | Meaning |
|---|---|
| **Information Holder** | Knows and protects data, and enforces its own invariants. |
| **Structurer** | Maintains relationships between objects. |
| **Service Provider** | Does work on request and holds little state. |
| **Interfacer** | Connects the domain to an external system (here, the file system). |
| **Controller / Coordinator** | Directs a use case by delegating to other objects. |

## Class Overview

| # | Class | Stereotype | Layer |
|---|---|---|---|
| 1 | `ExperimentNode` | Information Holder (+ state machine) | `src/domain/node.py` |
| 2 | `ResultCard` (abstract) with `MetricCard` and `TableCard` | Information Holder | `src/domain/results.py` |
| 3 | `ExperimentGraph` | Structurer | `src/domain/graph.py` |
| 4 | `NodeStorageRepository` | Interfacer / Service Provider | `src/domain/repository.py` |
| 5 | `GraphSearchEngine` | Service Provider | `src/domain/search.py` |
| 6 | `GraphExporter` | Service Provider | `src/domain/exporter.py` |
| 7 | `NotebookService` | Controller / Coordinator (facade) | `src/domain/notebook_service.py` |

**Supporting types (not counted as core classes):**

- Enums `NodeStatus`, `ExportFormat`, `CompareOp` (`enums.py`)
- Value objects `SearchQuery`, `FilterCriterion` (`search.py`)
- Exceptions under `NotebookError` (`errors.py`)

---

## 1. ExperimentNode — *Information Holder*

**Responsibilities**

- Know its identity and metadata:
  - `node_id`, `title`, `version`, `seed`, `experimenter`, `notes`;
  - the timestamps `created_at`, `started_at`, `ended_at`, `updated_at`.
- Know its user-defined `parameters` (`dict[str, Any]`, with no fixed keys or count).
- Know its result cards (`list[ResultCard]`) and whether any exist (`has_results()`).
- Know its lineage ids (`parent_ids`, `child_ids`). The graph maintains these.
- Own the **lifecycle state machine**: `start()`, `complete()`, `finish()`, `abandon()`, `resume()`.
- Enforce the state guards:
  - an experimenter is required to start or resume (INV-04);
  - results are required to complete (INV-05);
  - no results while PLANNED (INV-03);
  - only ABANDONED can be resumed (INV-07);
  - a COMPLETED node keeps at least one card (INV-05).
- Validate edits: a non-empty title (INV-02) and valid parameter keys and values (INV-13).
- Keep `ended_at` fixed during edits and refresh `updated_at` (INV-10).
- Create a branched child that holds a deep copy of its parameters (`branch_child()`, INV-08).

**Collaborators**

- `ResultCard` (contains them)
- `NodeStatus`
- Errors: `InvalidStateError`, `ExperimenterRequiredError`, `ResultsRequiredError`, `InvalidFieldError`

---

## 2. ResultCard (abstract) → MetricCard, TableCard — *Information Holder*

### ResultCard

**Responsibilities**

- Know `card_id`, `title` and its `kind` (`"metric"` / `"table"`).
- Report whether it is empty (`is_empty()`).
- Turn itself into a plain dict for YAML (`to_dict()`).
- Rebuild the right subclass from a dict (`ResultCard.from_dict()` factory).

**Collaborators:** `MetricCard`, `TableCard`

### MetricCard

**Responsibilities**

- Know named numeric metrics (`dict[str, float]`).
- Offer the built-in names `accuracy`, `f1` and `auc`. Any other name is also allowed.
- Reject empty metric sets and non-numeric values (INV-11).
- Return a metric by name (`get_metric()`).

**Collaborators:** `InvalidFieldError`

### TableCard

**Responsibilities**

- Know the free-form `columns` and `rows`.
- Reject a table with no columns and rows whose length differs from the number of columns (INV-11).
- Append rows (`add_row()`).

**Collaborators:** `InvalidFieldError`

---

## 3. ExperimentGraph — *Structurer*

**Responsibilities**

- Hold all nodes of one project, indexed by `node_id`. There is no size limit.
- Add a node and look one up (`add_node()`, `get_node()` → `NodeNotFoundError`).
- Create parent → child edges and keep each node's `parent_ids` and `child_ids` consistent (`link()`, `unlink()`).
- **Reject cycles and self-loops** (`would_create_cycle()`, `CycleDetectedError`, INV-01).
- Branch a child from a parent, add it and link it (`branch()`).
- Return roots, all nodes, and the subtree under a node in topological order (`roots()`, `all_nodes()`, `subtree()`).
- Remove a node. Reject it if the node has children, unless `cascade=True`. Clean up the edges and return the removed ids (`remove_node()`, INV-09).
- Produce Mermaid flowchart text (`to_mermaid()`):
  - each node is coloured by status (`classDef`) and labelled with its title and date;
  - optional search highlighting;
  - click callbacks.

**Collaborators**

- `ExperimentNode`
- `NodeStatus`
- Errors: `CycleDetectedError`, `NodeNotFoundError`, `HasChildrenError`

---

## 4. NodeStorageRepository — *Interfacer / Service Provider*

**Responsibilities**

- Know the project folder (`project_dir`) and the nodes folder (`nodes_dir`). Create them if they are missing (PR-01).
- Know the file path for a node id (`node_path()`, PR-02).
- Save one node as a `.md` file:
  - YAML frontmatter via `yaml.safe_dump`, holding metadata, parameters, results and `parent_ids`;
  - the Markdown body holds `notes` (`save()`, PR-03).
- Delete a node file (`delete()`, PR-06).
- Load every `.md` file, parse it with `yaml.safe_load`, rebuild the nodes and result cards, and **rebuild `child_ids` from `parent_ids`** into a new `ExperimentGraph` (`load_graph()`, PR-04, PR-09).
- Never apply lifecycle rules. It only converts between objects and text.

**Collaborators**

- `ExperimentNode`, `ResultCard`, `ExperimentGraph`
- File system, PyYAML

---

## 5. GraphSearchEngine — *Service Provider*

**Responsibilities**

- Run a `SearchQuery` against a graph and return the matching nodes (`search()`).
- Match keywords case-insensitively against `notes` and `title`.
- Filter by status set and by experimenter.
- Apply every `FilterCriterion` with AND semantics.
- Return nodes in a stable order: by `created_at`, then by `node_id`.
- Never change any node (read-only).

**Collaborators:** `ExperimentGraph`, `ExperimentNode`, `SearchQuery`, `FilterCriterion`

### Value objects used by the search engine

| Class | Responsibilities | Collaborators |
|---|---|---|
| `SearchQuery` | Know the keyword, statuses, experimenter and criteria. Report whether it is empty. | `NodeStatus`, `FilterCriterion` |
| `FilterCriterion` | Know the target (`"metric"` / `"param"`), key, operator and value. Validate them: an ordering operator needs a numeric value. Evaluate itself against a node: find the metric (first `MetricCard` that has it) or the parameter, then compare. | `ExperimentNode`, `MetricCard`, `CompareOp` |

---

## 6. GraphExporter — *Service Provider*

**Responsibilities**

- Export either a branch (`graph.subtree(root_id)`) or the whole tree (`root_id=None`).
- Format the output as Markdown (one section per node, with metadata, parameters, all result cards as tables, and notes) or as CSV (one row per node, with `param.*` and `metric.*` columns).
- Write the file to `exports/<root_id|tree>_<timestamp>.<ext>` and return its path (PR-07).
- Read only; never change the graph.

**Collaborators:** `ExperimentGraph`, `ExperimentNode`, `MetricCard`, `TableCard`, `ExportFormat`

---

## 7. NotebookService — *Controller / Coordinator (facade)*

**Responsibilities**

- List the project folders in a workspace (`list_projects()`). Open or create a project folder and load its graph (`open_project()`).
- Offer **one entry point per use-case step**:
  - `create_experiment`, `branch_experiment`, `link_experiments`
  - `update_experiment`, `set_parameter`, `remove_parameter`
  - `start_experiment`, `add_result`, `remove_result`
  - `finish_experiment`, `complete_experiment`, `abandon_experiment`, `resume_experiment`
  - `delete_experiment`, `search`, `export`, `graph_mermaid`
- Delegate the rules to `ExperimentNode` and `ExperimentGraph`. It holds **no** business rules itself.
- Save changed nodes through `NodeStorageRepository` after every successful change (PR-05). Roll back the in-memory graph if creating, branching or saving fails.
- Let domain exceptions pass up unchanged, so the UI can show them.

**Collaborators**

- `ExperimentGraph`, `ExperimentNode`
- `NodeStorageRepository`, `GraphSearchEngine`, `GraphExporter`
- `SearchQuery`, `ResultCard`, `ExportFormat`

---

## Boundary (not a domain class): `src/ui/app.py`

**Responsibilities**

- Show the project picker, the Mermaid graph (with zoom), the detail dialog, the search and filter bar, and the export menu.
- Turn user input into `NotebookService` calls.
- Catch `NotebookError` and show it with `ui.notify`.

**Collaborators:** `NotebookService` **only**. It never touches the repository, the files or entity attributes directly.

---

## Responsibility Coverage Check (Invariants → Owner)

| Invariant | Owner |
|---|---|
| INV-01 Acyclic graph | `ExperimentGraph.link` |
| INV-02 Non-empty title | `ExperimentNode.create` / `update_fields` |
| INV-03 No results while PLANNED | `ExperimentNode.add_result` |
| INV-04 Experimenter needed to start or resume | `ExperimentNode.start` / `resume` |
| INV-05 COMPLETED needs ≥ 1 result | `ExperimentNode.complete` / `remove_result` |
| INV-06 Finish with no results → ABANDONED | `ExperimentNode.finish` |
| INV-07 Resume only from ABANDONED | `ExperimentNode.resume` |
| INV-08 Branch deep-copies parameters | `ExperimentNode.branch_child` |
| INV-09 Edge integrity on delete | `ExperimentGraph.remove_node` |
| INV-10 `ended_at` fixed during edits | `ExperimentNode` |
| INV-11 Non-empty, well-formed cards | `MetricCard` / `TableCard` |
| INV-13 Valid parameters | `ExperimentNode.set_parameter` |
| PR-03 / PR-04 File format and edge rebuild | `NodeStorageRepository` |
