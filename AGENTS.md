# AGENTS.md — Contract for OpenCode (Graph-Based Experimenters' Notebook)

This file is the **binding contract** for every AI coding agent (OpenCode PLAN and BUILD modes) and every human contributor.

The design files in `design/` are the source of truth:

- `01_problem_brief.md`
- `02_use_cases.md`
- `03_crc_cards.md`
- `04_class_diagram.puml`
- `05_state_diagram.puml`
- `06_sequence_diagrams.puml`
- `07_test_plan.md`

**If code and design disagree, the design wins.** Stop and report the mismatch. Do not silently "fix" either side.

---

## 1. Tech Stack (locked)

| Item | Rule |
|---|---|
| Language | Python **3.11+**. Use type hints everywhere, with `X \| None` syntax and `from __future__ import annotations`. |
| Persistence | Markdown files with YAML frontmatter, parsed with **PyYAML** `yaml.safe_load` / `yaml.safe_dump` only. No regex parsing of YAML. No pickle, JSON database, SQLite or other binary blobs. |
| Tests | **pytest** only. Tests are offline and use `tmp_path` for every file operation. |
| UI | **NiceGUI**. The graph is drawn with `ui.mermaid`. No custom canvas or graph renderer. |
| Dependencies | Only `pyyaml`, `nicegui` and `pytest` (plus the standard library). Ask before adding anything else. |

## 2. Repository Layout (do not change)

```
AGENTS.md
design/            01_problem_brief.md … 07_test_plan.md
src/
  domain/
    __init__.py          # re-exports public classes
    enums.py             # NodeStatus, ExportFormat, CompareOp
    errors.py            # NotebookError + subclasses
    results.py           # ResultCard, MetricCard, TableCard
    node.py              # ExperimentNode
    graph.py             # ExperimentGraph
    repository.py        # NodeStorageRepository
    search.py            # SearchQuery, FilterCriterion, GraphSearchEngine
    exporter.py          # GraphExporter
    notebook_service.py  # NotebookService
  ui/
    app.py               # NiceGUI app (boundary only)
tests/             # see 07_test_plan.md §1
workspace/         # default project root at runtime (git-ignored)
```

## 3. UML-to-Code Fidelity Rules

1. Implement **exactly** the classes, attributes and method signatures in `04_class_diagram.puml`. Names, parameter names, defaults and return types must match.
2. **Do not create domain classes that are not modelled.**
   - Private helper *functions* in the same module are allowed.
   - A new public method or class needs a design change first (see §8).
3. Every public domain method has a docstring that names its use case and invariant or guard. Example:

   ```python
   def finish(self) -> NodeStatus:
       """UC-03 / G3, INV-06: COMPLETED if has_results() else ABANDONED."""
   ```

4. Exceptions are exactly the ones modelled. All of them subclass `NotebookError`:
   - `InvalidStateError`
   - `InvalidFieldError`
   - `ExperimenterRequiredError`
   - `ResultsRequiredError`
   - `CycleDetectedError`
   - `NodeNotFoundError`
   - `HasChildrenError(child_ids)`
5. `NodeStatus` values are the exact strings `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `ABANDONED`. Use `class NodeStatus(str, Enum)`.

## 4. Domain Rules That Must Be Enforced in `src/domain/` (never in the UI)

These guards are listed in `05_state_diagram.puml`.

| Guard | Rule | Error |
|---|---|---|
| G1 | `start()` and `resume()` need `experimenter` to be set. | `ExperimenterRequiredError` |
| G2 | `complete()` needs `has_results()`. | `ResultsRequiredError` |
| G3 | `finish()` with no results → ABANDONED, never COMPLETED. | — |
| G4 | `resume()` only from ABANDONED. | `InvalidStateError` |
| G5 | `add_result()` is rejected while PLANNED. | `InvalidStateError` |
| G6 | `remove_result()` cannot leave a COMPLETED node with zero cards. | `ResultsRequiredError` |
| — | Any transition not in the state diagram. | `InvalidStateError` (state unchanged) |
| INV-01 | `ExperimentGraph.link()` rejects self-loops and cycles. | `CycleDetectedError` |
| INV-09 | `remove_node()` on a node with children, without `cascade=True`. | `HasChildrenError` |

The cascade does **not** delete descendants that still have a parent outside the deleted subtree.

Other node rules:

- **Editing is allowed in every status** (stakeholder decision). Edits set `updated_at` and never change `ended_at`.
- `branch_child()` uses `copy.deepcopy(self.parameters)`. The child is PLANNED, its title is the parent's plus `" (branch)"`, and it copies `version` and `seed`. `experimenter`, `notes` and `results` start empty.
- **No time-based logic.** No expiry, auto-abandon or scheduler.
- `node_id = "exp-" + uuid4().hex[:8]`. `card_id = "card-" + uuid4().hex[:8]`.
- Timestamps use `datetime.now().replace(microsecond=0)` and are stored as ISO-8601 strings.

## 5. Persistence Rules

- One project = one folder. Each node is stored as `<project>/nodes/<node_id>.md`.
- File layout:
  1. `---`
  2. `yaml.safe_dump(frontmatter, sort_keys=False, allow_unicode=True)`
  3. `---`
  4. a newline
  5. `notes` (the Markdown body)
- When parsing, split **only** on the first frontmatter block, so notes may contain `---`.
- Frontmatter keys, in this order:
  - `node_id`, `title`, `version`, `seed`, `experimenter`, `status`
  - `created_at`, `started_at`, `ended_at`, `updated_at`
  - `parent_ids`, `parameters`
  - `results` (a list of `card.to_dict()`)
- **`child_ids` are never written.** `load_graph()` rebuilds them from `parent_ids`.
- `NotebookService` saves every changed node **immediately after** a successful domain call.
  - If a domain call raises, nothing is written.
  - If creating or branching fails, roll the graph back.
- Exports go to `<project>/exports/<root_id or "tree">_<YYYYmmdd-HHMMSS>.<md|csv>`.

## 6. UI Rules (`src/ui/app.py`)

1. The UI talks **only** to `NotebookService`. It must **not**:
   - import `NodeStorageRepository`, `yaml`, or `open()` on node files;
   - assign entity attributes directly (e.g. `node.status = ...`);
   - duplicate guard logic, for example hiding or disabling buttons as the *only* enforcement. Disabling buttons for convenience is fine; the domain must still raise.
2. Wrap every service call in `try/except NotebookError as e: ui.notify(str(e), type="warning")`. `OSError` → `ui.notify("…failed", type="negative")`.
3. Graph:
   - Draw it with `ui.mermaid(service.graph_mermaid(highlight), config={"securityLevel": "loose"})`.
   - Mermaid text comes **only** from `ExperimentGraph.to_mermaid()`, which emits `click <id> call emitEvent("node_click", "<id>")`. The UI listens with `ui.on("node_click", handler)` and opens the detail dialog.
   - Fallback: if click events are unavailable in the installed NiceGUI version, provide a node `ui.select` that opens the same dialog.
   - Status colours (`classDef`): PLANNED grey, IN_PROGRESS blue, COMPLETED green, ABANDONED orange. Search highlight: thick red border.
   - Zoom: buttons − / + / reset change a CSS `transform: scale(z)` on the graph container (range 0.25–3.0). The container sits inside a `ui.scroll_area`.
4. Detail dialog:
   - metadata fields;
   - a parameter key/value editor (add, edit and remove rows);
   - result cards (add a Metric card with quick accuracy / F1 / AUC inputs plus custom rows; add a Table card with custom columns and rows; remove a card);
   - notes (`ui.textarea`);
   - buttons: Start / Finish / Abandon / Resume / Branch Experiment / Link to parent… / Export branch / Delete.
5. Search bar plus filter panel (status, experimenter, metric/param criteria) → `SearchQuery` → `service.search()`. Show a results table and highlight the matches in the graph.
6. Run the app with `python -m src.ui.app --workspace ./workspace`. No login, no authentication and no user tracking.

## 7. Testing Rules

- Implement **every** TC row in `design/07_test_plan.md`. Each test function is named `test_tcNN_<short_name>`.
- Every **[MUT]** test must fail when its guard is commented out. Assert the specific exception type, not just `Exception`.
- Do not use the network, NiceGUI imports or real user folders in tests. Use `tmp_path` and `monkeypatch` only.
- `pytest -q` must pass 100 % before any milestone tag.

## 8. Workflow and Git Discipline

| Phase | Agent mode | Allowed | Checkpoint |
|---|---|---|---|
| M1 | none | `design/01–03` | `git commit -m "M1: Problem brief, Use Cases, CRC"` |
| M2 | **PLAN (read-only)** | Cross-check `@design/` and `@AGENTS.md` for consistency: class names, method signatures, states, guards, TC ids. Report mismatches; humans fix them. | `git tag m2-design-freeze` |
| M3 | BUILD stage 1 | `src/domain/` and `tests/` **only**. Run `pytest`. Do a manual UML-to-code audit; use `/undo` if the agent invents unmodelled classes. | `git tag m3-domain-verified` |
| M4 | BUILD stage 2 | `src/ui/app.py` only. It delegates 100 % of logic to `NotebookService`. | `git tag m4-final-submission` |

**Late design changes (after `m2-design-freeze`):**

1. Update the affected `design/*.puml` / `.md` files **in the same commit** as the code change.
2. Use the commit message prefix `design-change:`.
3. Record the change for the reflection report.

## 9. Agent Do / Don't

**Do**

- Read `design/` before writing code.
- Cite UC / INV / G ids in docstrings and commit messages.
- Keep functions small.

**Don't**

- Invent features that are out of scope: image attachments, authentication, trash/restore, auto-expiry, a database, a REST API.
- Rename modelled classes or methods.
- Put business rules in the UI.
- Weaken a guard just to make a test pass.
