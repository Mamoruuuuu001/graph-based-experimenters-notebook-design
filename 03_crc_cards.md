# 03 — CRC Cards: Experiment Notebook

These cards describe the classes in the delivered code (back end `back-end/src/`, TypeScript). Each responsibility is traced to Prof. Loke's interview requirements (R1–R18, see `01_problem_brief.md`), the domain invariants (I1–I9, same document) and the use cases UC-01 to UC-07 (`02_use_cases.md`). Team additions are marked **(T)**.

## Stereotypes

| Stereotype                   | Meaning                                                                |
| ---------------------------- | ---------------------------------------------------------------------- |
| **Information Holder**       | Knows and protects data, and enforces its own invariants.              |
| **Structurer**               | Maintains the relationships between objects.                           |
| **Service Provider**         | Does work on request and holds little state.                           |
| **Interfacer**               | Connects the domain to an outside system (files on disk, MySQL, HTTP). |
| **Controller / Coordinator** | Directs a use case by delegating to other objects.                     |

## Class overview

Twelve cards, in four layers. Every card is a `class` in the code (see `04_class_diagram.md`, "Class diagram vs classes in code"):

- **Domain** (cards 1–6): pure logic, no database or HTTP.
- **Persistence** (cards 7–8).
- **Application** (cards 9–10).
- **Boundary** (cards 11–12).

| #   | Class                            | Stereotype                       | File                                        | Prof. Loke                   |
| --- | -------------------------------- | -------------------------------- | ------------------------------------------- | ---------------------------- |
| 1   | `ExperimentNode`                 | Information Holder               | `domain/ExperimentNode.ts`                  | R5, R7, R8, R9, R12, R13     |
| 2   | `StateMachine`                   | Information Holder (rules table) | `domain/stateMachine.ts`                    | R10, R11                     |
| 3   | `ExperimentGraph`                | Structurer                       | `domain/ExperimentGraph.ts`                 | R4, R9, R15, R16             |
| 4   | `ParameterDiff`                  | Service Provider                 | `domain/ParameterDiff.ts`                   | R9                           |
| 5   | `GraphSearchEngine`              | Service Provider                 | `domain/GraphSearchEngine.ts`               | R17                          |
| 6   | `DomainError` and its subclasses | Information Holder               | `domain/errors.ts`                          | (supports all rules)         |
| 7   | `NodeStorageRepository`          | Interfacer / Service Provider    | `domain/NodeStorageRepository.ts`           | R2, R3                       |
| 8   | `GraphStore`                     | Interfacer                       | `services/graphStore.ts`                    | R2, R4                       |
| 9   | `ExperimentService`              | Controller / Coordinator         | `services/experimentService.ts`             | R6, R14, R15, UC-01 to UC-07 |
| 10  | `ProjectService`                 | Controller / Coordinator         | `services/projectService.ts`                | R3, R4                       |
| 11  | `Workspace`                      | Interfacer                       | `middleware/workspace.ts`                   | R18                          |
| 12  | REST routes and `ErrorHandler`   | Interfacer (boundary)            | `routes/*.ts`, `middleware/errorHandler.ts` | (all)                        |

**Supporting types (not counted as classes):**

- `NodeStatus`: `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `PAUSED`, `ABANDONED`.
- `Parameters`, `Metrics`, `ResultTable`, `TextAttachment` (`domain/types.ts`).
- `NodePatch`, `BranchOverrides`, `TransitionResult` (`domain/ExperimentNode.ts`).
- `ExperimentJSON` (`services/graphStore.ts`), `ProjectSummary` (`services/projectService.ts`).
- `SearchQuery`, `SearchHit`, `CompareOp` (`domain/GraphSearchEngine.ts`).
- `ids.ts`: `newId()` and `formatCode()` → `exp-001`, `exp-002`, …

---

## 1. ExperimentNode — _Information Holder_

One experiment (one node of the tree).

**Responsibilities**

- **Know its identity:** `id` and the readable `code` (`exp-001`).
- **Know its metadata (R5):**
  - `title`, `algorithm`, `version`, `seed`;
  - `assignee` (person in charge, R6);
  - the dates `createdAt`, `executedAt`, `completedAt`;
  - `progress` (0–100, optional).
- **Know its parameters** (`Parameters`). Any names, any number, and values that are text, number or true/false (R1).
- **Know its results:**
  - metrics (`Metrics`): the built-in `accuracy`, `f1` and `auc`, plus any other numeric metric such as `loss` (R7);
  - `interim`: whether the metrics are still interim (during the run) or final;
  - free tables (`ResultTable`: title, columns, rows) and text attachments (`TextAttachment`: title, content). There are no images (R8);
  - free-text `notes`.
- **Report whether it has results** (`hasMetrics`).
- **Know its lineage** (`parentIds`, `childIds`). `ExperimentGraph` keeps these consistent.
- **Change status only through `transitionTo()`:**
  - ask `StateMachine` whether the move is allowed; if not, throw `IllegalTransitionError` (I1, R10, R11);
  - completing with no metric gives **Abandoned** instead of Completed, with the notice `NO_RESULTS_ABANDONED` (I2, R12);
  - set `executedAt` the first time it goes to In Progress; later resumes do not overwrite it (I7);
  - on Completed, set `completedAt`, set progress to 100, and mark the metrics as final.
- **Edit fields through `updateFields()`:**
  - allowed in **every** status, including Completed (I8, R13);
  - reject an empty title (I5);
  - reject a metric value that is not a finite number (I5);
  - reject progress outside 0–100 (I5);
  - reject any change to `status` (status only changes through `transitionTo()`);
  - reject any change to `completedAt` (`CompletedAtLockedError`, I7).
- **Create a branched child through `branchChild()`** (I3, R9):
  - the child starts as **Planned**;
  - it gets a deep copy of the parent's parameters, seed, version, algorithm and assignee, and any overrides are applied on top;
  - results and notes are **not** copied;
  - later changes to the parent do not affect the child.
- **Give a plain copy of all its fields** (`toProps()`) for saving and exporting.

**Collaborators**

- `StateMachine`
- `IllegalTransitionError`, `CompletedAtLockedError`, `DomainValidationError`

---

## 2. StateMachine — _Information Holder (rules table)_

The lifecycle Prof. Loke described, as one table.

**Responsibilities**

- **Know the five statuses** (R10).
- **Know the allowed moves:**

| From        | Allowed to                   |
| ----------- | ---------------------------- |
| Planned     | In Progress, Abandoned       |
| In Progress | Completed, Paused, Abandoned |
| Paused      | In Progress, Abandoned       |
| Abandoned   | In Progress                  |
| Completed   | (none, final)                |

- **Allow Paused and Abandoned to go back to In Progress** (R11).
- **Answer whether a move is allowed** (`StateMachine.canTransition()`) and **list the next moves** for the status buttons (`StateMachine.allowedTransitions()`). The table itself is `StateMachine.TRANSITIONS`.
- **Never delete or time out an experiment.** No status change happens automatically (R14).

**Collaborators**

- `NodeStatus`

---

## 3. ExperimentGraph — _Structurer_

All experiments of one project and the parent-child links between them.

**Responsibilities**

- **Hold every node of one project**, indexed by `id`. There is no fixed limit on the number of experiments (R4).
- **Rebuild consistent links** when it is created: `parentIds` is the source of truth, `childIds` is rebuilt from it, and unknown or self parents are dropped.
- **Add a node and find nodes:**
  - `addNode()`;
  - `get()`, which throws `NodeNotFoundError` if the node is missing;
  - `find()`, `has()`, `all()`, `size`.
- **Link a parent to a child** and keep both sides consistent (`link()`, `unlink()`, R9).
- **Reject a link that would create a cycle**, and a node linked to itself (`wouldCreateCycle()`, `CycleDetectedError`, I4).
- **Answer lineage questions:**
  - `roots()`: the baseline experiments;
  - `primaryParent()`: the parent a branch came from;
  - `ancestors()`, `descendants()`: used to download one branch (R15) and to draw the tree and graph (R16).
- **Remove a node** with every link that touches it. Its children are kept and become roots if they have no other parent (`removeNode()`, I9, (T)).

**Collaborators**

- `ExperimentNode`
- `CycleDetectedError`, `NodeNotFoundError`

---

## 4. ParameterDiff — _Service Provider_

Shows which parameters a branch inherited and which it changed.

**Responsibilities**

- **Compare a child's parameters with its parent's** (`ParameterDiff.compare()`) and label each one:
  - `inherited`: same value as the parent;
  - `changed`: same name, different value;
  - `new`: not in the parent.
- **Return nothing for a root experiment**, which has no parent.
- **Never change any node** (read only).

This makes parameter inheritance (R9) visible on the detail page.

**Collaborators**

- `Parameters`

---

## 5. GraphSearchEngine — _Service Provider_

Keyword search with optional filters (R17).

**Responsibilities**

- **Run a `SearchQuery`** over the experiments of one project and return `SearchHit`s (`search()`).
- **Match the keyword** case-insensitively in the title, notes, text attachments and table cells. Return a short snippet around the first match (`makeSnippet()`).
- **Apply the optional filters.** All of them must match:
  - status (one or more);
  - person in charge;
  - date range (`from`, `to`);
  - a metric compared with a number (for example `accuracy >= 0.9`);
  - a parameter compared with a value (for example `lr < 0.01`). Numbers compare as numbers, anything else as text.
- **Sort the results** by newest, oldest, or a metric (best first).
- **Never change any experiment** (read only).

**Collaborators**

- `ExperimentNode`, `SearchQuery`, `CompareOp`, `NodeStatus`

---

## 6. DomainError and its subclasses — _Information Holder_

Tell the user exactly which rule stopped an action.

**Responsibilities**

- **Know an error code, an HTTP status and a readable message.**
- **One subclass per broken rule:**

| Error                    | Code / HTTP                 | When                                               |
| ------------------------ | --------------------------- | -------------------------------------------------- |
| `IllegalTransitionError` | `ILLEGAL_TRANSITION` / 409  | A status move not in the table (I1)                |
| `CycleDetectedError`     | `CYCLE_DETECTED` / 409      | A link would create a cycle (I4)                   |
| `CompletedAtLockedError` | `COMPLETED_AT_LOCKED` / 422 | Editing the completion time (I7)                   |
| `DomainValidationError`  | `INVALID_FIELD` / 422       | Empty title, bad metric or progress, bad file (I5) |
| `NodeNotFoundError`      | `NOT_FOUND` / 404           | The experiment does not exist                      |

**Collaborators**

- `ExperimentNode`, `ExperimentGraph`, `NodeStorageRepository` (they throw them)
- `ErrorHandler` (shows them)

---

## 7. NodeStorageRepository — _Interfacer / Service Provider_

The file copy of each project on disk.

**Responsibilities**

- **Know the folder of each project:** one folder per project, `storage/projects/<slug>/` (`projectDir()`, R3).
- **Know the file paths of each experiment:** `<code>.json` (`jsonPath()`) and `<code>.md` (`filePath()`).
- **Reject unsafe folder or file names**, so no path can point outside the storage folder.
- **Write each experiment as a JSON record** (`serializeJson()`, R2): every field, including notes, parameters, metrics, tables, attachments and parent ids.
- **Write a readable Markdown copy beside it** (`serialize()`): YAML header plus notes, attachments and tables.
- **Read a JSON or Markdown record back** into an `ExperimentNode` (`parseJson()`, `parse()`). Reject a file with no title or that is not valid.
- **Keep the folder in step with the database:**
  - write every experiment and remove files of deleted ones (`sync()`, `saveAll()`, `save()`, `delete()`);
  - delete the folder when the project is deleted (`deleteProject()`).
- **Load a folder back into a graph** (`load()`).
- **Never apply status rules.** It only converts between objects and files.

**Collaborators**

- `ExperimentNode`, `ExperimentGraph`
- `DomainValidationError`
- The file system, js-yaml

---

## 8. GraphStore — _Interfacer_

Moves experiments between MySQL (the main store) and the domain objects.

**Responsibilities**

- **Turn a database row into an `ExperimentNode`** (`rowToNode()`) and a node back into row data (`nodeData()`). Parameters and metrics are kept in their original order.
- **Load the whole graph of a project** from the experiment and link tables (`loadGraph()`).
- **Insert and update experiments and links** (`insertNode()`, `insertEdges()`, `updateNode()`).
- **Hand out the next experiment code per project** (`reserveSeq()`), so codes never repeat. There is no upper limit (R4).
- **Build the JSON sent to the screens and to downloads** (`toExperimentJSON()`), including `parameterSources` from `ParameterDiff`.
- **Rewrite the project's JSON files after every change** (`mirrorProject()`) through `NodeStorageRepository` (R2). A file error is logged and never loses the database change.

**Collaborators**

- `ExperimentNode`, `ExperimentGraph`, `ParameterDiff`, `NodeStorageRepository`
- MySQL through Prisma

---

## 9. ExperimentService — _Controller / Coordinator_

One entry point per use case. It holds **no** business rules itself.

**Responsibilities**

- **Offer one function per use-case step:**

| Use case                        | Function                               | What it does                                                                                    |
| ------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| UC-01 Create or plan experiment | `createExperiment()`                   | New experiment, status **Planned**, with an assignee (R6)                                       |
| UC-02 Branch                    | `branchExperiment()`                   | Calls `ExperimentNode.branchChild()` and adds the child to the graph (R9)                       |
| UC-02 Branch (grid) **(T)**     | `gridExperiments()`                    | One Planned child per parameter combination × seed; at most 100 per action (I6)                 |
| UC-02 Extra parent              | `linkExperiment()`                     | Calls `ExperimentGraph.link()`, which rejects cycles (I4)                                       |
| UC-03 Change status             | `transitionExperiment()`               | Calls `ExperimentNode.transitionTo()` and returns the notice if it became Abandoned (R10–R12)   |
| UC-04 Record results and edit   | `patchExperiment()`                    | Calls `ExperimentNode.updateFields()` in any status (R7, R8, R13)                               |
| UC-05 Search                    | `searchExperiments()`                  | Calls `GraphSearchEngine.search()` (R17)                                                        |
| UC-06 Download results          | `exportProject()`                      | A branch (`root` given) or the whole tree, as **JSON**; CSV and Markdown are also offered (R15) |
| UC-07 View graph                | `listExperiments()`, `getExperiment()` | All experiments with titles, dates and links for the tree and graph (R16)                       |
| Delete                          | `deleteExperiment()`                   | Only on the user's request; calls `ExperimentGraph.removeNode()` (I9, R14)                      |
| Import **(T)**                  | `importMarkdown()`                     | Reads `.md` files and gives them new ids and codes                                              |

- **Load the graph, let the domain objects apply the rules, then save.** Creating, branching and importing run in one database transaction; if any step fails, nothing is saved.
- **Write the JSON files again after every change** (`mirrorProject()`).
- **Check that the experiment belongs to the current workspace.** Otherwise it is reported as not found.
- **Let domain errors pass up unchanged**, so the screen can show the reason.

**Collaborators**

- `ExperimentNode`, `ExperimentGraph`, `GraphSearchEngine`
- `GraphStore`, `NodeStorageRepository`
- `ProjectService`

---

## 10. ProjectService — _Controller / Coordinator_

Projects, each with its own folder (R3).

**Responsibilities**

- **List the projects of the workspace** with a summary (`listProjects()`, `summarize()`):
  - number of experiments per status;
  - progress;
  - best metric;
  - deadline.
- **Create a project** with a unique folder name (slug) (`createProject()`, `uniqueSlug()`). The slug never changes afterwards, because it names the folder.
- **Edit the project's name, description, deadline and colour** (`updateProject()`).
- **Delete a project** with its experiments and its folder (`deleteProject()`). This happens only on the user's request (R14).
- **Set or remove a cover picture** (`setCover()`, `removeCover()`, (T)). This picture is for the project card only; experiment results stay text-only (R8).
- **Check that a project belongs to the workspace** (`getOwnedProject()`). It is used by `ExperimentService` too.

**Collaborators**

- `NodeStorageRepository`
- MySQL through Prisma

---

## 11. Workspace — _Interfacer_

No login (R18).

**Responsibilities**

- **Put every request in one shared workspace** (`middleware`). There is no login, sign-up, password or token: anyone with the URL can use the notebook.
- **Know which user row holds the shared workspace:** the email in `WORKSPACE_EMAIL` (or `DEMO_EMAIL`, or the seed account). Create that row on first use if it is missing (`userId()`).
- **Pass the workspace id to the services** (`Workspace.uid()`).

Projects of other user rows stay in the database but are not shown.

**Collaborators**

- `ProjectService`, `ExperimentService` (through the routes)
- MySQL through Prisma

---

## 12. REST routes and ErrorHandler — _Interfacer (boundary)_

**Responsibilities**

- **Expose the use cases over HTTP** under `/api`:
  - `routes/projects.ts`: projects, the experiment list, search, export, import;
  - `routes/experiments.ts`: detail, edit, transition, branch, grid, link, delete.
- **Check the shape of every request** with Zod schemas (`routes/schemas.ts`) before calling a service.
- **Turn every error into one JSON form**, `{ error: { code, message } }`, with the right HTTP status (`ErrorHandler.handle()`; an unknown route gets `ErrorHandler.notFound()`). It covers `DomainError`, input errors and database errors.
- **Hold no business rules.**

The web screens (React) call only these routes:

- the project list;
- the experiment tree and graph, with titles, dates, zoom and full view (R16);
- the detail page;
- search;
- the download buttons for a branch or the whole tree (R15).

**Collaborators**

- `Workspace`, `ExperimentService`, `ProjectService`, `DomainError`

---

## Responsibility coverage check

### Invariants → owner

| Invariant                                                                 | Prof. Loke | Owner                                               |
| ------------------------------------------------------------------------- | ---------- | --------------------------------------------------- |
| I1 Status changes follow the lifecycle                                    | R10, R11   | `ExperimentNode.transitionTo()` + `StateMachine`    |
| I2 Completing with no metric gives Abandoned                              | R12        | `ExperimentNode.transitionTo()`                     |
| I3 New experiments start Planned; a branch copies the parent's parameters | R6, R9     | `ExperimentNode.branchChild()`                      |
| I4 No cycles, no self-links                                               | R9         | `ExperimentGraph.link()`                            |
| I5 Non-empty title, numeric metrics, progress 0–100                       | R5, R7     | `ExperimentNode.updateFields()`                     |
| I6 Grid search: at least one value, at most 100 experiments               | (T)        | `ExperimentService.gridExperiments()`               |
| I7 `executedAt` set once; `completedAt` locked                            | R5         | `ExperimentNode.transitionTo()`, `updateFields()`   |
| I8 Every status stays editable                                            | R13        | `ExperimentNode.updateFields()` (no lock by design) |
| I9 Deleting keeps the children                                            | (T)        | `ExperimentGraph.removeNode()`                      |

### Prof. Loke's requirements → owner

| Requirement                             | Owner                                                                             |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| R1 General tool, any parameters         | `ExperimentNode` (free `Parameters`)                                              |
| R2 Records in JSON                      | `NodeStorageRepository.serializeJson()`, `GraphStore.mirrorProject()`             |
| R3 One folder per project               | `NodeStorageRepository.projectDir()`, `ProjectService`                            |
| R4 No hard cap                          | `ExperimentGraph`, `GraphStore.reserveSeq()`                                      |
| R5 Metadata                             | `ExperimentNode`                                                                  |
| R6 Plan and assign                      | `ExperimentService.createExperiment()` (Planned + assignee)                       |
| R7 Accuracy, F1, AUC                    | `ExperimentNode` (`Metrics`)                                                      |
| R8 Tables and text, no images           | `ExperimentNode` (`ResultTable`, `TextAttachment`)                                |
| R9 Branching with inheritance           | `ExperimentNode.branchChild()`, `ExperimentGraph`, `ParameterDiff`                |
| R10 Five statuses                       | `StateMachine`                                                                    |
| R11 Paused / Abandoned → In Progress    | `StateMachine`                                                                    |
| R12 No results → Abandoned              | `ExperimentNode.transitionTo()`                                                   |
| R13 Past runs can be revised            | `ExperimentNode.updateFields()`                                                   |
| R14 No automatic timeout or deletion    | `StateMachine` (no automatic moves), `ExperimentService` (delete only on request) |
| R15 Download a branch or the whole tree | `ExperimentService.exportProject()`, `ExperimentGraph.descendants()`              |
| R16 Graph with titles, dates, zoom      | `ExperimentService.listExperiments()` + web screens                               |
| R17 Keyword search with filters         | `GraphSearchEngine.search()`                                                      |
| R18 No login                            | `Workspace`                                                                       |
