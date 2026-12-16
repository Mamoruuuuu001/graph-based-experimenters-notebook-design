# 01 — Problem Brief: Graph-Based Experimenters' Notebook

| Item | Value |
|---|---|
| Course | Production Management Systems — Final Capstone, Option B |
| Milestone | M1 — `git commit -m "M1: Problem brief, Use Cases, CRC"` |
| Source | Stakeholder interview (feature points 1–7) + Capstone handout (Option B) |
| Tech stack (locked in `AGENTS.md`) | Python 3.11+, PyYAML, pytest, NiceGUI (`ui.mermaid`) |

---

## 1. Stakeholder Context

Empirical researchers run their experiments step by step. One baseline run often branches into several variations whenever the **code/version** or the **parameters** change. Linear notebooks (paper, Word, Jupyter, spreadsheets) hide this branching lineage. Experiments that are only *planned* are easily forgotten.

The stakeholder wants a **lightweight, single-user notebook**. Each experiment is a node in a graph. Each node is stored as a human-readable Markdown file. The notebook must show the experiment tree, support planned (incomplete) experiments, and let the user search and export results.

## 2. Problem Statement

> Researchers cannot see *how* their experiments relate to each other, cannot track which ideas are still planned, and cannot quickly find or export results across a growing tree of runs.

## 3. Goals

| ID | Goal | Interview ref. |
|---|---|---|
| G-1 | Record experiments in any domain (biology, chemistry, CS/AI, …). | §1 |
| G-2 | Make branching lineage visible as an interactive graph. | §2 |
| G-3 | Let users plan experiments now and complete them later. | §5 |
| G-4 | Store flexible, user-defined parameters and results. | §3, §4 |
| G-5 | Find experiments by keyword and by combined filters. | §7 |
| G-6 | Export one branch or the whole tree to a file. | §7 |

## 4. Scope

### 4.1 In scope (version 1)

1. **Projects**
   - Projects are domain-agnostic.
   - Each project is stored in **one folder**.
   - There is **no hard limit** on the number of experiments per project.
2. **Experiment records**
   - Core metadata: title / algorithm name, version, random seed, timestamps, short notes, experimenter (person in charge).
   - **Arbitrary user-defined parameters**: any key, any number, any YAML-serialisable value.
3. **Branching**
   - A user can branch a child from any experiment.
   - The child **inherits a copy of all parent parameters**. The user can then change inherited values and add new parameters.
4. **Results**
   - One experiment can have **several result cards**.
   - `MetricCard` holds quick metrics. Accuracy, F1 and AUC are suggested; any metric name is allowed.
   - `TableCard` holds a free-form table with user-defined columns and rows.
5. **Lifecycle**
   - There are four states: **PLANNED, IN_PROGRESS, COMPLETED, ABANDONED** (ABANDONED also covers "paused").
   - An ABANDONED experiment can be resumed.
   - Experiments can be deleted. Deletion is permanent (no restore).
6. **Editing**
   - Every experiment stays editable, including COMPLETED ones.
7. **Graph UI**
   - A Mermaid DAG shows the experiments, coloured by status.
   - Each node shows its title and date.
   - The user can zoom in and out.
   - Clicking a node opens a detail window.
8. **Search**
   - Keyword search over notes (and title).
   - Optional combined filters (AND): status, experimenter, metric threshold, parameter value.
9. **Export**
   - Export a selected branch (a node and all its descendants) or the whole tree.
   - Formats: Markdown or CSV.

### 4.2 Out of scope (version 1)

| Excluded | Reason |
|---|---|
| Image or plot attachments, binary files | Stakeholder: text and tables only for now (§4). |
| Login, passwords, user accounts, audit trail | Single-user, open access (§6). |
| Restoring deleted experiments (trash bin) | Stakeholder: no restore needed (§5). |
| Automatic expiry or locking of old experiments | Stakeholder: experiments stay open indefinitely (§5). |
| Running experiments or calling external tools | The notebook only *records* experiments. |
| Multi-user concurrency / file locking | Single-user tool. |

## 5. Actors

| Actor | Description |
|---|---|
| **Researcher** (primary) | The single user. Creates, plans, runs, edits, searches and exports experiments. No authentication. |
| **File System** (secondary) | Stores the project folder and the `.md` node files. |

> The **experimenter** field is a free-text label for the person in charge of a run. It is *not* a user account and grants no permissions.

## 6. Glossary

| Term | Meaning |
|---|---|
| **Project** | One folder that holds one experiment graph. |
| **Experiment / Node** | One run (or one planned run), represented by an `ExperimentNode`. |
| **Branch (verb)** | Create a new PLANNED child that inherits the parent's parameters. |
| **Branch (noun)** | A node together with all its descendants. Used for export. |
| **Tree / Graph** | All nodes in a project, linked parent → child. A node normally has one parent. Extra parent links are allowed, as long as the graph stays acyclic (a DAG). |
| **Result card** | One block of results attached to an experiment: a `MetricCard` or a `TableCard`. |
| **Finish** | End an IN_PROGRESS experiment. It becomes COMPLETED if it has results and ABANDONED if it has none. |

## 7. Core Domain Entities (summary)

These are the seven core classes. Full detail is in `03_crc_cards.md` and `04_class_diagram.puml`.

| Class | Role |
|---|---|
| `ExperimentNode` | Experiment data, plus the state machine and its guards. |
| `ResultCard` (abstract) → `MetricCard`, `TableCard` | One result block. A node can have several. |
| `ExperimentGraph` | Holds the nodes and edges, enforces acyclicity, handles branching, deletion and subtrees. |
| `NodeStorageRepository` | Saves and loads each node as `<project>/nodes/<node_id>.md` (YAML frontmatter + Markdown notes). |
| `GraphSearchEngine` | Runs keyword search and combined filters (`SearchQuery`, `FilterCriterion`). |
| `GraphExporter` | Writes a branch or the whole tree to a `.md` or `.csv` file. |
| `NotebookService` | Facade used by the UI. Coordinates the domain classes and saves after every change. |

Supporting types:

- **Enums:** `NodeStatus`, `ExportFormat`, `CompareOp`
- **Value objects:** `SearchQuery`, `FilterCriterion`
- **Exceptions:** `NotebookError` and its subclasses

## 8. Lifecycle (State Machine)

```
           start [experimenter set]                 finish [has results]
PLANNED ───────────────────────────► IN_PROGRESS ─────────────────────► COMPLETED
   │                                   │      ▲
   │ abandon                 abandon / │      │ resume [experimenter set]
   │                finish [no results]│      │
   └──────────────────────────────►  ABANDONED ┘
```

| From | Event | Guard | To |
|---|---|---|---|
| PLANNED | `start()` | experimenter is set (G-STATE-1) | IN_PROGRESS |
| PLANNED | `abandon()` | — | ABANDONED |
| IN_PROGRESS | `complete()` | at least one result card (G-STATE-2) | COMPLETED |
| IN_PROGRESS | `finish()` | has results → | COMPLETED |
| IN_PROGRESS | `finish()` | no results → (G-STATE-3) | ABANDONED |
| IN_PROGRESS | `abandon()` | — | ABANDONED |
| ABANDONED | `resume()` | experimenter is set | IN_PROGRESS |
| COMPLETED | — | no status transitions; fields stay editable | — |
| any | delete | node has no children, or `cascade=True` (G-GRAPH-2) | (removed) |

Any other transition raises `InvalidStateError`.

## 9. Domain Invariants

| ID | Invariant | Enforced by | Error |
|---|---|---|---|
| INV-01 | The experiment graph is always acyclic, and no node is its own parent. | `ExperimentGraph.link()` | `CycleDetectedError` |
| INV-02 | `title` is never empty or whitespace only. | `ExperimentNode.create()`, `update_fields()` | `InvalidFieldError` |
| INV-03 | A PLANNED node has no result cards and no `started_at`. | `add_result()` | `InvalidStateError` |
| INV-04 | A node can enter IN_PROGRESS (via `start` or `resume`) only if `experimenter` is set. | `start()`, `resume()` | `ExperimenterRequiredError` |
| INV-05 | A COMPLETED node always has at least one non-empty result card. This holds both when it is completed and afterwards: removing its last card is rejected. | `complete()`, `remove_result()` | `ResultsRequiredError` |
| INV-06 | `finish()` never produces COMPLETED without results. It routes to ABANDONED instead. | `finish()` | — |
| INV-07 | Only an ABANDONED node can be resumed. | `resume()` | `InvalidStateError` |
| INV-08 | A branched child gets a **deep copy** of its parent's parameters. Later edits on either node never affect the other. | `branch_child()` | — |
| INV-09 | Every id in `parent_ids` or `child_ids` refers to a node in the graph. Deleting a node that has children requires `cascade=True`. | `ExperimentGraph.remove_node()` | `HasChildrenError`, `NodeNotFoundError` |
| INV-10 | `ended_at` is set once, when the node reaches COMPLETED or ABANDONED from IN_PROGRESS, and later field edits never change it. Edits update `updated_at` only. Resuming clears `ended_at`. | `ExperimentNode` | — |
| INV-11 | A result card is never empty. A `MetricCard` has at least one metric, and every value is numeric. A `TableCard` has at least one column, and every row has exactly as many cells as there are columns. | `MetricCard`, `TableCard` | `InvalidFieldError` |
| INV-12 | Status never changes automatically over time. There is no expiry and no auto-abandon. | (no timer exists) | — |
| INV-13 | Parameter keys are non-empty strings. Values must be YAML-serialisable scalars, lists or dicts. | `set_parameter()` | `InvalidFieldError` |

## 10. Persistence Rules

| ID | Rule |
|---|---|
| PR-01 | One project = one folder: `<workspace>/<project_name>/`. |
| PR-02 | Each node is one file: `<project>/nodes/<node_id>.md`. `node_id` has the form `exp-` + 8 hex characters, for example `exp-3fa91c0d`. |
| PR-03 | File format: YAML frontmatter (metadata, parameters, results, `parent_ids`) between `---` lines, followed by a Markdown body that holds `notes`. The file is parsed **only** with `yaml.safe_load` / `yaml.safe_dump` (no regex parsing). |
| PR-04 | `child_ids` are **not stored**. They are rebuilt from `parent_ids` when the graph is loaded, so the edge data has a single source of truth. |
| PR-05 | Every successful change is saved immediately (write-through). This includes create, edit, status change, result change, link and branch. A failed guard writes nothing. |
| PR-06 | Deleting a node deletes its `.md` file and removes its id from the children's `parent_ids`. With cascade, every descendant's file is deleted too. |
| PR-07 | Exports are written to `<project>/exports/<root-or-tree>_<timestamp>.<md\|csv>`. |
| PR-08 | Timestamps are stored in ISO-8601 format, local time, with seconds. |
| PR-09 | There is no limit on the number of node files. Loading reads every `*.md` file in `nodes/`. |

**Example node file** (`nodes/exp-3fa91c0d.md`)

```markdown
---
node_id: exp-3fa91c0d
title: ResNet18 baseline
version: v1.2
seed: 42
experimenter: Alice
status: COMPLETED
created_at: '2026-12-10T09:15:00'
started_at: '2026-12-10T09:20:00'
ended_at: '2026-12-10T11:02:31'
updated_at: '2026-12-11T08:00:00'
parent_ids: []
parameters:
  learning_rate: 0.001
  batch_size: 64
  optimizer: adam
results:
  - card_id: card-1a2b
    kind: metric
    title: Validation
    metrics: {accuracy: 0.912, f1: 0.903, auc: 0.957}
  - card_id: card-9f8e
    kind: table
    title: Per-class accuracy
    columns: [class, accuracy]
    rows: [[cat, 0.93], [dog, 0.89]]
---
Baseline run on CIFAR-10. Loss plateaued after epoch 30.
```

## 11. User Interface Requirements (NiceGUI)

| ID | Requirement |
|---|---|
| UI-01 | Project picker: list the project folders in the workspace and create a new project folder. |
| UI-02 | `ui.mermaid` flowchart of the graph. Each node is coloured by status and labelled with its title and date (`created_at`, or `ended_at` when set). |
| UI-03 | Zoom in, zoom out and reset buttons (CSS scale on the graph container). |
| UI-04 | Clicking a graph node opens a detail dialog. The dialog shows the metadata, editable parameters, result cards, notes and lifecycle buttons (Start / Finish / Abandon / Resume / Delete). |
| UI-05 | A **Branch Experiment** button in the detail dialog. |
| UI-06 | Search bar (keyword) and filter panel (status, experimenter, metric/parameter criteria). Matching nodes are highlighted in the graph and listed in a table. |
| UI-07 | Export menu: "This branch" or "Whole tree", in Markdown or CSV. The file is offered for download. |
| UI-08 | Every domain exception is shown as a `ui.notify` message. The UI contains **no** business logic and never reads or writes files directly. |

## 12. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Files are plain text and human-readable. They can be inspected and versioned with git. |
| NFR-02 | All domain tests run offline using pytest `tmp_path`. |
| NFR-03 | With about 500 nodes, loading the graph and running a search each take under 2 seconds on a student laptop. |
| NFR-04 | No authentication. Anyone with access to the program or URL can view and edit. |

## 13. Stakeholder Decisions That Change the Handout

| Handout (preliminary idea) | Interview decision | Design result |
|---|---|---|
| "Once COMPLETED, parameters become immutable." | Users must be able to edit **any** past record, even a completed one (§6). | Parameters and fields stay editable in every status. Branching is still the recommended way to try new parameters, but it is not forced. Instead, the COMPLETED guard protects **results**: a completed node can never lose its last result card (INV-05). |
| "COMPLETED (timestamp locked)" | Records are editable. | `ended_at` is set once and is not changed by later edits; `updated_at` records edits (INV-10). |
| States: PLANNED → IN_PROGRESS → COMPLETED or ABANDONED | Abandoned/Paused can be restarted, and an experiment with no results counts as Abandoned. | Added `resume()` (ABANDONED → IN_PROGRESS) and the smart `finish()` routing. |
| Planned items "easily forgotten" | Planned experiments may be assigned to someone. | `experimenter` is optional while PLANNED and required to start. |
| Images / graphs as results | Text and tables only for now. | Only `MetricCard` and `TableCard` exist. `ResultCard` is abstract, so other card types can be added later. |

## 14. Assumptions and Open Questions

| ID | Assumption / question | Current decision |
|---|---|---|
| A-1 | Can a COMPLETED experiment be reopened? | No. It stays COMPLETED but editable. A new run should be a branch. |
| A-2 | What happens when a node with children is deleted? | It is rejected unless the user confirms cascade (delete the whole branch). |
| A-3 | Which values does a branch inherit besides parameters? | Title (with the suffix " (branch)"), version and seed. Notes, results and experimenter start empty. |
| A-4 | When an experiment has several metric cards, which value does a metric filter use? | The first card, in card order, that contains that metric. |
| A-5 | Keyword search scope | Case-insensitive substring search over `notes` and `title`. |
