# 01 Problem Brief: Graph-Based Experimenters' Notebook

**Project:** Final Project Option B
**System to be built:** Experiment Notebook web app
**Planned stack:** TypeScript, with Express, Prisma and MySQL on the back end, React with Vite on the front end, and vitest for tests

---

## 1. Problem statement

Researchers in computer science and AI run many versions of the same experiment. They take one baseline run and repeat it with other parameters, program versions and random seeds, and each version can lead to more versions. They keep these runs in linear notebooks, spreadsheets or loose files, which causes five problems:

- **Lost lineage.** You can't tell which run came from which, or which parameter changed between two runs.
- **Forgotten plans.** A run you plan has no place to sit, and the team forgets who should run it.
- **Mixed result formats.** Each researcher writes results their own way: one accuracy number, a table, or free text.
- **Slow search and comparison.** You can't search notes, ask "which completed runs reached accuracy above 0.9?", or put two runs next to each other.
- **Unfinished runs look finished.** A run that ended with no results looks the same as a completed run.

In our Experimenters' Notebook, each experiment is a node in a branching graph with a fixed lifecycle. The researcher can search, compare and export the whole history.

## 2. Stakeholders and users

| Stakeholder | Interest |
|-------------|----------|
| Researcher (primary user, the only actor) | Record runs fast, branch from older runs without retyping parameters, attach results in any format, find and compare old runs. |
| Research lead | Reproducibility (seed and version recorded), visible lineage, planned work they can assign, results they can export per branch or for the whole tree. |
| Assigned researcher | Sees which planned experiments belong to them. "Person in charge" is a text field on the experiment. |

The notebook has no user accounts and no login. The team works in one shared workspace, and everyone sees the same projects. The only setting is appearance.

## 3. Goals

1. Keep each research project separate, with a name, description, due date, colour and cover image.
2. Record each experiment with title, code (for example exp-011), date and time, random seed, software version, algorithm, notes, person in charge, run progress and free-form parameters.
3. Let the researcher plan experiments ahead: each new experiment starts as **Planned**.
4. Branch an experiment into a child that **inherits the parent's parameters, seed, version and algorithm**, which the researcher can then change or extend. Grid search creates one branch for each combination of parameter values and seeds.
5. Track each experiment through five statuses: **Planned, In Progress, Paused, Completed, Abandoned**.
6. Attach several results to one experiment: metrics (accuracy, F1, AUC, loss or a custom metric), free tables and text attachments.
7. Show the experiments as an interactive tree (code, title, status colour and a chosen metric on each node; zoom; click for details), plus a graph view and a table view of the same data.
8. Search by keyword in titles, notes, attachments and tables, with optional combined filters.
9. Compare 2 to 4 experiments side by side.
10. Export one branch or the whole tree as a file, and import experiments from Markdown files.

## 4. Scope

**In scope**

| Area | Features |
|------|----------|
| Projects | Create, open, edit, delete; cover image up to 5 MB |
| Experiments | Create (always Planned), edit at any status, delete without restore |
| Branching | Child inherits parent parameters, seed, version and algorithm, then overrides or adds; grid search over parameter values and 1, 3 or 5 seeds (100 runs max) |
| Lifecycle | Start, pause, resume, abandon, restart, complete; complete with no metrics gives Abandoned |
| Results | Metrics (accuracy, F1, AUC, loss, custom; interim or final), free tables, text attachments; several per experiment |
| Search | Keyword in title, notes, attachments and tables (case-insensitive); filters by status, person in charge, date range, metric condition, parameter condition |
| Export and import | One branch as CSV or Markdown; whole tree as CSV, JSON or Markdown; import `.md` files (2 MB each, 200 files at most) |
| Graph view | Tree with code, title, status colour and metric on each node; zoom; click to highlight path and open details; graph and table views |
| Compare | 2 to 4 experiments side by side; differing values and best metric marked; metric charts; "only differences" option |

**Out of scope**

- Image or chart attachments on experiments. Attachments are text and tables only.
- User accounts, login, roles and permissions. The team shares one workspace.
- Notifications and reminders, such as daily summaries, deadline reminders or chat-bot messages.
- Automatic expiry, timeouts or auto-locking of experiments.
- Restore or undo after delete.
- Running experiments from the app. The notebook only records them.

## 5. Domain invariants

These rules must hold at all times. Each rule gets at least one test that fails if someone removes the rule.

| ID | Invariant | What happens otherwise |
|----|-----------|------------------------|
| I1 | Status changes follow the lifecycle only: Planned to In Progress or Abandoned; In Progress to Paused, Completed or Abandoned; Paused to In Progress or Abandoned; Abandoned to In Progress. Completed is final. | The system rejects the change and the status stays the same. |
| I2 | If the researcher completes an experiment that has no metric, it becomes **Abandoned**, never Completed. | The system sets the status to Abandoned and tells the researcher why. |
| I3 | Each new experiment starts as **Planned**. A branched child also gets a copy of the parent's parameters, seed, version and algorithm at the moment of branching. The child gets no results, and later changes to the parent don't affect it. | (none) |
| I4 | Parent-child links never form a cycle. A new child always goes under an existing experiment. | The system rejects the link. |
| I5 | Each experiment has a title; the random seed, if given, is a whole number; progress is 0 to 100; metric values are numbers; a project has a name; a cover image is 5 MB or smaller. | The system saves nothing and shows the reason. |
| I6 | A grid search has at least one parameter with at least one value and creates 100 experiments at most. | The system creates nothing and shows the reason. |
| I7 | The system sets the execution time the first time the researcher starts an experiment, and later resumes don't overwrite it. It sets the completion time on completion, sets progress to 100, and nobody can edit the completion time after that. | (none) |
| I8 | The researcher can edit details, parameters and results in any status, Completed included. | (none) |
| I9 | Deleting an experiment removes it and its links but keeps its children. | (none) |

## 6. Persistence rules

- **Database:** MySQL through Prisma. It will store projects, experiments and the parent-child edges between experiments.
- **File mirror:** the system will also write each experiment as plain, readable files, one folder per project:

  ```
  storage/
    projects/
      <project-slug>/
        exp-001.md     # YAML front matter with every field, then notes, attachments and tables
        exp-001.json   # the same experiment as one JSON object
  ```

- **Experiment fields:** id, code, title, status, algorithm, software version, random seed, person in charge, progress, notes, parameters, metrics (with interim flag), tables, attachments, created, executed and completed times, and parent and child links.
- **When data is written:** the system saves each valid change to the database and the experiment's mirror files at once. If validation fails, it writes nothing.
- **Deletion:** deleting an experiment removes its record, its links and its files; its children stay. Deleting a project removes all its experiments and files. There is no restore.
- **Loading:** opening a project reads its experiments and edges and rebuilds the full graph.
- **Limits:** no fixed cap on experiments per project (a normal project has 20 to 30); one grid search creates 100 at most.
- **Access:** one storage layer reads and writes stored data. The user interface never touches the database or files.

## 7. Use Cases & Requirements

- **7.1 Use Case Overview**
The Experimenters' Notebook provides a set of functions that allow researchers to organize projects, create and manage experiments, track experiment progress, explore experiment relationships, and analyze experimental results.

The primary actor is the Researcher, who interacts with the system through a shared workspace. The system does not require user accounts or login. The person responsible for an experiment is recorded as a text field rather than a separate system user.

The following table summarizes the use cases represented in the Use Case Diagram.

|ID	    | Use Case	                        | Description
|UC-00	| Create / Open Project	            | Create a new research project or open an existing project. Each project maintains its own experiment records.
|UC-01	| Create Experiment	                | Create a new experiment record with its initial information and save it with Planned status.
|UC-02	| Branch Experiment	                | Create a child experiment based on an existing experiment, inheriting its parameters and selected metadata.
|UC-03	| Change Experiment Status	        | Manage the experiment lifecycle by starting, pausing, resuming, abandoning, or completing an experiment.
|UC-04	| Edit Experiment & Record Results	| Update experiment information and record experimental results, including metrics, tables, and text.
|UC-05	| Search Experiments	              | Find experiments using keywords and available filters.
|UC-06	| Export Branch or Tree	            | Export an individual experiment branch or the entire experiment tree into supported file formats.
|UC-07	| View Experiment Graph	            | Explore experiment relationships through a graph visualization, including zooming and opening experiment details.
|UC-08	| Delete Experiment	                | Permanently delete an experiment record while preserving its descendants.
|UC-09	| Compare Experiments	              | Compare two to four experiments side by side to identify differences in parameters and results.

Some use cases also contain optional or conditional extensions:
- Assign Person in Charge extends UC-01 when the researcher wants to assign responsibility during experiment creation.
- Grid Search extends UC-02 when the researcher wants to generate multiple experiment branches from parameter combinations.
- Auto-Abandon When Completed Without Results extends UC-03 when an experiment is completed without any numerical metric.
- Combine Filters extends UC-05 when the researcher wants to apply multiple search conditions simultaneously.

- **7.2 User Stories**
This section describes the requirements from the Researcher's perspective. Each use case may contain multiple user stories to represent different needs or actions within the same functionality.

*UC-00: Create / Open Project*
- US-00.1 | Create a Project: As a researcher, I want to create a new project with a project name and description so that I can organize experiments under a specific research topic.
- US-00.2 | Customize Project Information: As a researcher, I want to provide project details such as a due date, colour, and cover image so that I can identify and distinguish my projects easily.
- US-00.3 | Open an Existing Project: As a researcher, I want to open an existing project so that I can access and manage its experiment records.

*UC-01: Create Experiment*
- US-01.1 | Create an Experiment: As a researcher, I want to create a new experiment with a title and relevant information so that I can record a planned or upcoming experiment.
- US-01.2 | Record Experiment Parameters: As a researcher, I want to define experiment parameters, random seed, software version, and algorithm information so that I can maintain reproducibility.
- US-01.3 | Assign Responsibility: As a researcher, I want to record the person responsible for an experiment so that the assigned person is clearly identified.
- US-01.4 | Save an Experiment as Planned: As a researcher, I want every newly created experiment to start with Planned status so that experiments can be documented before execution.

*UC-02: Branch Experiment*
- US-02.1 | Create a Branch: As a researcher, I want to create a new experiment from an existing experiment so that I can explore alternative experimental configurations without recreating all information manually.
- US-02.2 | Inherit Parent Information: As a researcher, I want the new experiment to inherit the parent's parameters, random seed, software version, and algorithm so that I can maintain a clear relationship between experiments.
- US-02.3 | Modify Inherited Parameters: As a researcher, I want to modify inherited parameters or add new ones so that I can test different experimental configurations.
- US-02.4 | Generate Multiple Branches: As a researcher, I want to use grid search to generate multiple experiment branches from different parameter combinations and random seeds so that I can explore several configurations efficiently.

*UC-03: Change Experiment Status*
- US-03.1 | Start an Experiment: As a researcher, I want to change a Planned experiment to In Progress when I begin executing it so that its current lifecycle status is accurately recorded.
- US-03.2 | Pause an Experiment: As a researcher, I want to pause an experiment when execution is temporarily interrupted so that I can resume it later.
- US-03.3 | Resume an Experiment: As a researcher, I want to resume a Paused or Abandoned experiment so that I can continue working on it.
- US-03.4 | Abandon an Experiment: As a researcher, I want to mark an experiment as Abandoned when I decide not to continue it so that its outcome is clearly documented.
- US-03.5 | Complete an Experiment: As a researcher, I want to complete an experiment after recording its results so that its execution can be marked as finished.

*UC-04: Edit Experiment & Record Results*
- US-04.1 | Edit Experiment Information: As a researcher, I want to update experiment details, parameters, and notes so that I can correct or improve existing records.
- US-04.2 | Record Numerical Metrics: As a researcher, I want to record numerical results such as Accuracy, F1 Score, AUC, Loss, or custom metrics so that I can evaluate experiment performance.
- US-04.3 | Record Tables: As a researcher, I want to attach customizable tables to an experiment so that I can document structured experimental outputs.
- US-04.4 | Record Text Results: As a researcher, I want to add text attachments containing additional observations or explanations so that I can preserve important findings.
- US-04.5 | Update Completed Experiments: As a researcher, I want to correct information and results even after an experiment is completed so that the record remains accurate when corrections are necessary.

*UC-05: Search Experiments*
- US-05.1 | Search by Keyword: As a researcher, I want to search experiments using keywords so that I can quickly find relevant experiment records.
- US-05.2 | Filter by Status and Responsibility: As a researcher, I want to filter experiments by status and person in charge so that I can find experiments with specific progress or responsibilities.
- US-05.3 | Filter by Date: As a researcher, I want to filter experiments by date range so that I can review experiments conducted during a specific period.
- US-05.4 | Filter by Metrics and Parameters: As a researcher, I want to search based on metric values and parameter conditions so that I can identify experiments that meet specific criteria.
- US-05.5 | Combine Search Filters: As a researcher, I want to combine multiple filters so that I can narrow down search results more precisely.

*UC-06: Export Branch or Tree*
- US-06.1 | Export an Experiment Branch: As a researcher, I want to export a selected experiment branch so that I can share or archive a specific experiment lineage.
- US-06.2 | Export the Entire Experiment Tree: As a researcher, I want to export the entire experiment tree so that I can preserve the complete history of a research project.
- US-06.3 | Select an Export Format: As a researcher, I want to export experiment records in supported formats such as CSV, JSON, or Markdown so that I can use the data in other tools or for documentation.

*UC-07: View Experiment Graph*
- US-07.1 | View Experiment Relationships: As a researcher, I want to view experiments as a graph so that I can understand how experiments are connected through parent-child relationships.
- US-07.2 | Zoom the Graph: As a researcher, I want to zoom in and out of the graph so that I can explore projects containing many experiment nodes.
- US-07.3 | Open Experiment Details: As a researcher, I want to select a graph node and view its details so that I can inspect its parameters, status, and results.
- US-07.4 | Identify Experiment Information: As a researcher, I want to see experiment codes, titles, and status indicators on graph nodes so that I can identify experiments quickly.

*UC-08: Delete Experiment*
- US-08.1 | Delete an Experiment: As a researcher, I want to permanently delete an experiment record so that I can remove records that are no longer needed.
- US-08.2 | Preserve Descendant Experiments: As a researcher, I want descendant experiments to remain available after deleting a parent experiment so that other experiment records are not unintentionally lost.

*UC-09: Compare Experiments*
- US-09.1 | Select Experiments for Comparison: As a researcher, I want to select two to four experiments for comparison so that I can evaluate different experimental configurations.
- US-09.2 | Compare Parameters and Results: As a researcher, I want to compare experiment parameters and results side by side so that I can identify which configurations differ.
- US-09.3 | Highlight Differences: As a researcher, I want the system to highlight differences between selected experiments so that I can identify important changes more easily.
- US-09.4 | Evaluate Metric Performance: As a researcher, I want to compare numerical metrics so that I can identify which experiment performs better based on the selected metric.

- **7.3 Acceptance Criteria**
The following acceptance criteria provide high-level conditions for determining whether the main use cases work as expected.

|Use Case   | Acceptance Criteria
|UC-00	    | A researcher can create a project with a valid name and open an existing project to access its experiments.
|UC-01	    | A researcher can create an experiment with a valid title, enter its metadata and parameters, and save it with Planned status.
|UC-02	    | A researcher can branch an existing experiment, and the child receives the correct inherited information without inheriting the parent's results. Invalid or excessive grid search requests are rejected.
|UC-03	    | A researcher can perform valid lifecycle transitions. Invalid transitions are rejected, and completing an experiment without numerical metrics results in Abandoned status.
|UC-04	    | A researcher can edit experiment details and record multiple metrics, tables, and text results. Completed experiments remain editable without changing their status or completion timestamp.
|UC-05	    | A researcher can search by keyword and apply multiple filters to narrow down the experiment results.
|UC-06	    | A researcher can export a selected branch or the entire experiment tree in the supported formats while preserving relevant experiment information and relationships.
|UC-07	    | A researcher can view the experiment graph, zoom in and out, and select a node to inspect its details.
|UC-08	    | A researcher can permanently delete an experiment, while its descendant experiments remain available.
|UC-09	    | A researcher can compare two to four experiments side by side and identify differences in their parameters and results.

## 8. Proposed Solution & Workflow

- *8.1 Proposed Solution*
The proposed solution is a web-based application called Experiment Notebook, a Graph-Based Experimenters' Notebook, designed to help researchers organize, track, and analyze their research experiments in a structured environment.

Unlike traditional notebooks or spreadsheets that store experiment records in a linear format, Experiment Notebook represents each experiment as an individual node within a directed graph. Each node contains its own experiment information, including metadata, parameters, lifecycle status, and recorded results. Parent-child relationships between nodes allow researchers to trace how an experiment evolves from an initial baseline into multiple variations.

The system provides the following core capabilities:
1. Project Organization: Researchers can create and manage separate research projects, with each project maintaining its own experiment records.
2. Experiment Management: Researchers can create planned experiments, record experiment metadata and parameters, update existing records, and manage experiment results.
3. Experiment Branching: Researchers can create new experiments from existing ones. Child experiments inherit selected information from their parents, allowing researchers to modify parameters without manually re-entering all information.
4. Lifecycle Management: Researchers can track experiment progress through five statuses: Planned, In Progress, Paused, Completed, and Abandoned.
5. Result Documentation: Researchers can record multiple numerical metrics, customizable tables, and text-based observations for each experiment.
6. Graph Visualization: Researchers can explore experiment relationships through an interactive graph and access individual experiment details by selecting a node.
7. Search and Comparison: Researchers can locate experiments using keywords and filters, then compare selected experiments to identify differences in parameters and results.
8. Data Export: Researchers can export an individual experiment branch or an entire experiment tree into supported file formats for documentation and further analysis.
Experiment Notebook focuses on experiment documentation and management rather than experiment execution. It does not train models, execute algorithms, schedule computing resources, or automatically collect experiment outputs. Researchers remain responsible for running experiments externally and manually recording their results in the application.

- *8.2 System Workflow*
The general system workflow describes how a researcher interacts with Experiment Notebook, from creating a research project to managing and reviewing experiment records.

- Step 1: Create or Open a Project
The researcher creates a new project or opens an existing one. Each project acts as an independent workspace containing its own experiment records.
- Step 2: Create an Experiment
The researcher creates an experiment by entering its title, metadata, parameters, and other relevant information. The system automatically assigns a unique identifier and sets the initial status to Planned.
- Step 3: Assign Responsibility and Plan the Experiment
The researcher may record the person responsible for carrying out the experiment. The experiment can remain in Planned status until the researcher is ready to begin execution.
- Step 4: Start and Execute the Experiment
When execution begins, the researcher changes the experiment status to In Progress. The actual experiment is performed outside Experiment Notebook using external tools or computing environments.
- Step 5: Record Experiment Results
After or during execution, the researcher records the experiment's results. These may include numerical metrics, structured tables, and text-based observations. The researcher can also update notes and progress information.
- Step 6: Update Experiment Status
The researcher updates the experiment status according to its progress. An experiment may be paused, resumed, abandoned, or completed. Completion requires at least one numerical metric; otherwise, the system automatically changes its status to Abandoned.
- Step 7: Branch an Existing Experiment
When the researcher wants to explore another configuration, they can create a child experiment from an existing experiment. The child inherits the parent's parameters, random seed, software version, and algorithm, but does not inherit its results. The researcher can then modify or add parameters. Grid Search can also be used to generate multiple branches from different parameter combinations.
- Step 8: Search, Explore, and Compare Experiments
The researcher can search experiment records using keywords and filters, explore their relationships through the graph view, and compare two to four experiments side by side to identify differences in configurations and results.
- Step 9: Export Experiment Records
Finally, the researcher can export a selected experiment branch or the entire experiment tree in supported formats for documentation, reporting, backup, or further analysis.

## 9. Success Criteria

The success of Experiment Notebook will be evaluated based on whether the system can address the main problems identified during the stakeholder interview and provide the expected experiment management capabilities.

The following criteria define the expected outcomes of the project.

|ID     |	Success Criteria	                | Measurement / Expected Outcome
|SC-01  |	Project Organization	            | Researchers can create and open separate projects, with experiment records organized under the correct project.
|SC-02	| Experiment Record Creation	      | Researchers can create an experiment with the required information, and every new experiment is automatically assigned Planned status.
|SC-03	| Experiment Lineage	              | Researchers can create child experiments that inherit the correct parent information, while maintaining clear parent-child relationships without creating graph cycles.
|SC-04	| Experiment Lifecycle Management	  | The system supports all five experiment statuses and prevents invalid status transitions.
|SC-05	| Result Documentation	            | Researchers can record multiple numerical metrics, customizable tables, and text-based observations for an experiment.
|SC-06	| Experiment Search	                | Researchers can find relevant experiments using keywords and supported filters.
|SC-07	| Graph Visualization	              | Researchers can view experiment relationships through an interactive graph, zoom in and out, and access experiment details by selecting nodes.
|SC-08	| Experiment Comparison	            | Researchers can compare two to four experiments and identify differences in their parameters and recorded results.
|SC-09	| Data Export	                      | Researchers can successfully export a selected branch or the entire experiment tree in the supported file formats.
|SC-10	| Data Integrity	                  | Experiment records and their relationships remain consistent after creation, editing, branching, deletion, and reloading the project.
|SC-11	| Input Validation	                | The system rejects invalid inputs and operations, including invalid status transitions, invalid metric values, cyclic relationships, and grid searches exceeding the generation limit.
|SC-12	| Stakeholder Usability	            | The researcher can complete the main experiment management workflow and understand the lineage and status of experiment records through the application.