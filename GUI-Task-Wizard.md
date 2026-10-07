# Task Wizard

The Task Wizard is a guided, multi-step runner for model manipulation tasks. Each task is a self-contained transformation of instance data; the wizard walks you through choosing the tasks, supplying their inputs and running them. Two families matter most in practice: **scaling** (multiplying a base model into a large synthetic system to test performance and assembly) and **negative testing** (deliberately breaking a valid model, by deleting required properties or making datatypes non-conformant, to prove that a constraint set detects the defect). The identifier tasks resolve the recurring mismatch between an object's `rdf:ID` and its mRID.

The tasks are chained. They run in the order selected, on one model held in memory: the first task loads the base instance model and every later task works on the result of the one before. Only the last task writes into the output folder. Each earlier task saves its intermediate result in the working folder unless you untick **Save Result to Working Dir** on its panel. If a task fails the run stops, because the next task would be working on a half-changed model.

The wizard works on CGMES grid models and on ENTSO-E Network Codes (NC) datasets. Which tasks it offers depends on the RDFS profile version chosen on the first page.

## Where to find it

Tab **Dataset Operations ▸ Task Wizard**.

## The three pages

| Step | Page | What you do |
|---|---|---|
| 1 | Task Selection | Choose the RDFS profile version and the base instance model files, then pick the tasks in the order they should run. **Next** checks that nothing is missing. |
| 2 | Task Input | Fill in the inputs of each selected task and choose the working and output folders. **Next** becomes **Execute** on this page: it checks every input and, when all is well, starts the run. |
| 3 | Task Execution Status | Shows status and progress of each task while the run is going, with messages and errors in the **Execution output** panel. |

The three buttons above the page only show which step you are on. Move between pages with **Back** and **Next**.

<!-- screenshot: GUI-Task-Wizard-page1.png -->
<!-- screenshot: GUI-Task-Wizard-page2.png -->
<!-- screenshot: GUI-Task-Wizard-page3.png -->

## How to use it

1. On Task Selection, choose the **RDFS Profile Version** (and, for Other CIM version, the base namespace and RDFS files).
2. Select the **Base Instance Model** files, all files of a whole model together.
3. Click tasks in the list to add them, in the order they should run, to **Selected tasks**.
4. Press **Next**. Fix anything it reports.
5. On Task Input, fill in each task panel, then choose the **Working Directory** (if any task keeps its result) and the **Output Directory**.
6. Press **Execute**. The run starts on the Task Execution Status page.
7. When done, use **Open Output Directory** to inspect the result.

## Profile versions

The profile version tells the wizard which RDFS files describe the data and which family of models it is working on.

| Profile version | Models | Base namespace / meaning |
|---|---|---|
| IEC 61970-600-1&2 (CGMES 3.0.0) | CGMES | `http://iec.ch/TC57/CIM100` |
| IEC 61970-45x (CIM17) | CGMES | `http://iec.ch/TC57/CIM100` |
| IEC TS 61970-600-1&2 (CGMES 2.4.15) | CGMES | `http://iec.ch/TC57/2013/CIM-schema-cim16` |
| IEC 61970-45x (CIM16) | CGMES | `http://iec.ch/TC57/2013/CIM-schema-cim16` |
| Network Codes profiles, release 2.4 | NC | The 18 vocabularies of the ENTSO-E Network Codes profiles 2.4, bundled with CimPal. Base namespace `https://cim.ucaiug.io/ns`. |
| Other CIM version | CGMES | Your own RDFS files (Browse) and base namespace, treated as CGMES. |

**File naming.** CGMES files must follow the CGMES naming convention `<datetime>_<process>_<TSO>_<profile>_<version>`, for example `20240101T0000Z_1D_TSO1_SSH_001.xml`. The wizard takes the profile (EQ, SSH, TP, SV, ...) from the name and refuses a file that does not follow it, naming the file. NC datasets are named freely; the wizard reads their profile from the model header, from the profile named in `dcterms:conformsTo` (for example `https://ap.cim4.eu/Contingency/2.3`) or, failing that, from `dcat:keyword`. A file without a `dcat:Dataset` header is refused while an NC version is selected.

Tasks can be chosen before the profile version. If you then switch to the NC version, **Next** names the chosen tasks that cannot run on NC datasets so you can remove them.

## Inputs

### Task Selection page

| Field | Required | Meaning |
|---|---|---|
| Select RDFS Profile Version | Yes | Profile version of the data (see above). The RDFS files of the chosen version are listed beside it. |
| Base Namespace | No | XML base namespace of the profile. Fixed for the listed versions; type it in for Other CIM version. |
| Browse (RDFS) | Only for Other CIM version | Select the RDFS files (`.rdf` or `.ttl`). |
| Base Instance Model | Yes | Instance data to work on: XML files or ZIP archives of them. Select the files of a whole model together; a ZIP may hold several files. |
| Select tasks in order of execution | Yes | Click a task to add it to the end of Selected tasks. A greyed-out task cannot be chosen under the current profile version: marked "(CGMES only)" when it does not work on NC datasets, "(not available)" when it is not finished. |
| Selected tasks | - | The tasks in run order. Double-click **Remove** in the Action column to take one out. |

### Task Input page

| Field | Required | Meaning |
|---|---|---|
| Task panels | Per task | One panel per selected task with that task's inputs (see the task list). |
| Save Result to Working Dir | No (on by default) | On every task panel. Saves that task's result in the working folder, in a subfolder named after the task, so an intermediate result can be inspected. The last task's result always goes to the output folder regardless. |
| Select Working Directory | While any task keeps its result | Where intermediate results are kept. |
| Select Output Directory | Yes | Where the result of the last task is written. |
| Compress files to zip | No (on by default) | Writes each result file as a ZIP archive of the same name instead of plain XML. |

## The tasks

"Works on" says which models a task can run on. While the NC profile version is selected, CGMES-only tasks are greyed out.

| Task | Works on | What it does and needs |
|---|---|---|
| Regenerate rdf:ID and mRID | CGMES and NC | Gives every object in the selected files a new identifier, including the id of each file's model header, and updates the mRIDs that repeat those ids and every reference to them. An NC dataset's `dcterms:identifier` follows its header. Objects a file only refers to (`rdf:about`) and that none of the selected files defines (for example the EQ objects of an SSH chosen without its EQ, or grid equipment an NC dataset points at) keep their ids so references still resolve. No input. |
| Replaces mRID with rdf:ID | CGMES and NC | Makes every mRID equal to its object's identifier (the `rdf:ID` without the leading underscore, or the UUID of a `urn:uuid:` id), and adds an mRID to objects whose profile defines one but that have none. No input. |
| Delete Required Properties | CGMES and NC | Removes every property the SHACL constraints require (`sh:minCount` of 1 or more), to test that the constraints report the missing values. Input: one or more SHACL files (Browse). Shapes whose `sh:path` is an alternative path (as in some NC constraints) cannot be read; they are skipped and named once in the Execution output. |
| Make Non-Conform Datatypes | CGMES and NC | Replaces attribute values, enumeration values and association targets with deliberately wrong ones, to test that datatype, enumeration and association constraints catch them. Input: one or more SHACL files (Browse); unreadable shapes are skipped and named as above. |
| Change Model Header Description | CGMES and NC | Rewrites the description in each file's model header: `md:Model.description` in CGMES, `dcterms:description` in an NC dataset (language-tagged, English unless the dataset already had a language). Input: the new text. Plain text replaces the description or sets it where a file has none. `fixChars\|find\|replace` edits the existing description instead: every match of *find* (a regular expression) is replaced by *replace*. |
| Multiply base model N times | CGMES and NC | Builds a larger dataset from copies of the base model. Input: **Number of models in the result**, 2 or more, where the base model counts as one (3 gives the base model and two copies). The base model is kept as is. Every copy gets new `rdf:ID`s and mRIDs (objects the files only refer to keep theirs) and a timestamped file name, one second apart from the previous copy: a CGMES file gets the timestamp in place of the date-time at the start of its name; an NC dataset has it added before the extension (for example `Dataset_CO_20260929T101500Z.xml`). |
| Multiply and connect | CGMES only | Builds one larger network from copies of the base model. Inputs: **Number of models in the result** (2 or more, base counts as one) and **Connect at Connectivity Node Id** (with or without leading underscore). Each copy is chained to the previous one by a new short line (an ACLineSegment in a Line of its own) between that connectivity node and its copy, at the base voltage of the node, which is worked out from the model. The copies are merged into the existing files, so the result has the same files as the input; the model header, geographical regions, control areas and load areas are shared rather than copied. Needs an EQ file among the selected models; SSH and TP files, when present, receive the data of the new terminals. |
| Multiply IGM from Config xls | CGMES only | Builds individual grid models from the base IGM (its EQ, SSH, TP and SV files) as a configuration spreadsheet describes: new date-times and business processes, each with new model headers declaring their dependencies (EQ on the EQBD; SSH and TP on the new EQ; SV on the new TP and SSH and on the TPBD). Inputs: **IGM multiply config file** (XLSX); **Persistent EQ** (keeps the existing EQ for all new models instead of generating a new one each); **EQBD ID** and **TPBD ID**, typed or read with **Browse** from the boundary ZIP files. Also writes `FileMASData.xlsx` (see Outputs). |
| Multiply CGM from Config xls | CGMES only | Builds the SSH and SV datasets of common grid models from IGM files, as a configuration spreadsheet describes. Inputs: **Multiply CGM config XLS**; **Loaded MAS File** (XLSX listing file name, profile, MAS and model id of each IGM file), or **Use generated MAS** to take that table from a Multiply IGM from Config xls task earlier in the same run; **Persistent EQ**; **TPBD ID**, which the new SV datasets declare as a dependency (typed, or read with Browse from the TPBD ZIP file). |
| Modify MAS of SV Header | CGMES only | Sets the Modelling Authority Set in the header of the State Variables files. Input: **New CGM MAS and SV**. |
| Rename | CGMES only | Renames the model from a configuration spreadsheet (**Rename multiply config file**, XLSX) with one row per TSO: the TSO in the file name, the modelling authority set in the header and, in the EQ, the names of the geographical region and of the interchange control area together with its EIC code. |
| Generate Instance Data Model | not available | Not finished; listed greyed out and not selectable. To generate instance data from an Excel template, use [[GUI-Generate-Instance-Data]]. |

**Ordering rules.** The wizard refuses some orders and names the earlier choice in the way: Multiply IGM from Config xls and Rename cannot be added after Multiply CGM from Config xls; Regenerate rdf:ID and mRID cannot be added after Replaces mRID with rdf:ID; Multiply CGM from Config xls can be added only once.

## Running the tasks

**Execute** checks all inputs first and lists every problem in one dialog: a missing file or value, a number of models below 2, a missing output folder, or a missing working folder while a task is set to keep its result there. The run then starts on the Task Execution Status page, which shows for each task:

- **Queued**: waiting for the tasks before it.
- A progress message and percentage (for example "Loading Base Data" or "Saving ...") while the task runs.
- **Completed**: the task finished.
- **Failed**: the task stopped with an error, written to the Execution output panel.
- **Skipped**: an earlier task failed, so this one did not run.
- **Cancelled**: Cancel was pressed before the task started.

A failed task stops the whole run; later tasks are marked Skipped and the Execution output says the chain stopped.

Buttons:

- **Cancel** does not interrupt the running task, so it cannot leave a truncated file behind. That task finishes and no later task starts.
- **Open Output Directory** opens the output folder in the file explorer.
- **New Execution** stops a run that is still going and clears the selected tasks and inputs, so the next run starts from scratch. Use **Back** to return to Task Selection.

## Outputs

- The result of the last task in the output folder under the file names of the models, or as ZIP archives of the same names when **Compress files to zip** is ticked. Where a task changes a model rather than building a new one, objects are written back the way they were read: an object the input defined with `rdf:ID` is written with `rdf:ID`, and one it only referred to with `rdf:about`.
- Intermediate results of earlier tasks in the working folder, in a subfolder named after the task, for each task with Save Result to Working Dir ticked.
- From Multiply IGM from Config xls, a workbook `FileMASData.xlsx` in the working folder listing file name, profile, MAS and model id of every generated model.
- Per-task progress and result messages in the Execution output panel, including warnings such as a SHACL constraint that could not be used.

## Tips and pitfalls

- Keep the output folder apart from your input files. Results are written under the same file names as the models they come from, so using the input folder as the output folder would overwrite the originals.
- For negative testing, chain Delete Required Properties or Make Non-Conform Datatypes with the SHACL files you want to test, then validate the result in [[GUI-SHACL-Validation]].
- Select all files of a model together (for example EQ with SSH); tasks like Multiply and connect need the EQ.
- If the wizard refuses a CGMES file name, rename it to follow the CGMES naming convention.

## Related

- [[GUI-Generate-Instance-Data]]
- [[GUI-SHACL-Validation]]
- [[GUI-Dataset-Comparison]]
- [[CLI-gen-instances]]
