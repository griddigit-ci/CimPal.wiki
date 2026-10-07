# Constraints Operations

Operations on a constraint set itself: authoring it from spreadsheets for the cases the automatic RDFS to SHACL derivation cannot cover, and testing its rules. Four routines share the tab, each in its own collapsible section with its own Reset and Run. Filling in one does not affect the others, and only one section is open at a time. Use them when domain experts author constraints in Excel, when a released constraint set needs a targeted correction, when a set must be split into deliverable files, or before a release to regression-test the rules.

The third routine was previously a separate SHACL Organizer tab. The fourth was the "Validate by manual selection" workflow of the SHACL Validation tab, and before that the SHACL tester tab; it lives here because it tests constraints rather than datasets.

## Where to find it

Main window, tab **SHACL Generation > Constraints Operations**.

<!-- screenshot: GUI-Constraints-Operations-main.png -->

## The four routines

| Routine | Purpose |
|---|---|
| Generate SHACL constraints based on Excel template | Takes an RDFS ontology plus a spreadsheet where each row defines one constraint, and builds the SHACL shapes graph. |
| Modify SHACL .ttl based on Excel input | Applies a spreadsheet of modifications to an already-published shapes file: targeted corrections without regenerating. |
| Split SHACL Constraints .ttl based on Excel template | Restructures a constraint set into separate deliverable files according to a spreadsheet plan. |
| Test SHACL rules against Conform / NonConform models | Checks that each rule fires on the models that must break it and on none of the models that must pass it. The rules are under test and the models are the fixtures. |

## How to use it

Open the section for the routine, fill in its inputs, press **Run**.

1. **Generate from Excel:** select the RDFS file and format, the Excel file, base URI and prefix/namespace; Run; choose where to save the shape model in the "Save as for shape model" dialog.
2. **Modify from Excel:** select the Excel file and the constraints `.ttl`; Run; choose a new file to save the result to.
3. **Split:** select the constraint files and the Excel template; Run; the split files are written as the spreadsheet specifies.
4. **Rule test:** select constraint files, the test suite folder, datatype map and base URI, set the report options; Run. Progress is in the status bar; at the end a dialog shows the totals and the rules that did not pass.

## Inputs

### 1. Generate SHACL constraints based on Excel template

| Field | Required | Meaning |
|---|---|---|
| RDF file | Yes | RDFS ontology file (`.xml`, `.rdf`) with the CIM class and property definitions; base for the generated shapes. |
| RDFS format | No | Format/version of the RDFS profile (for example the augmented CimSyntaxGen format). |
| Input - Excel file | Yes | `.xls`/`.xlsx` with the constraint definitions; each row defines a constraint derived from the RDFS model. |
| Base URI - Shape graph | No | Base IRI of the generated shapes graph, used as the graph name in the output. |
| Prefix / Namespace | No | Short Turtle alias and the full namespace URI for the generated graph. |

### 2. Modify SHACL .ttl based on Excel input

| Field | Required | Meaning |
|---|---|---|
| Input from Excel .xlsx | Yes | Workbook with the modifications; each row is one change to the constraints file below. |
| Constraints .ttl to modify | Yes | Existing SHACL file the changes are applied to. The result is written to a new file you choose; the original is not overwritten. |

### 3. Split SHACL Constraints .ttl based on Excel template

| Field | Required | Meaning |
|---|---|---|
| SHACL Constraints files (.ttl) | Yes | Constraint files to split. Several files can be selected and are combined before splitting. |
| Excel template file | Yes | `.xlsx` defining how constraints are grouped into the resulting files. Produced by the SHACL constraints information export, or created manually. The first worksheet is read. |

### 4. Test SHACL rules against Conform / NonConform models

| Field | Required | Meaning |
|---|---|---|
| SHACL constraint files | Yes | The constraint set under test: SHACL files (`.ttl`, `.rdf`) or ZIP archives of them. All are read as one shapes graph and their `owl:imports` are followed. An unresolvable import, or constraints Jena cannot parse, stop the run with the reason. |
| Test suite folder | Yes | Folder of rule folders (layout below). The results workbook is written into it and each model's report beside the model. |
| Datatype map | Yes | The CGMES / NC map the models are typed with, or *Other* for your own `.properties` map. Match it to the models' CGMES version; read untyped, a rule on a numeric range or boolean can fire on a conforming model. |
| Base URI | Yes | Choice plus text; the base URI the models' RDF/XML is parsed with, as on the SHACL Validation tab. |
| Save each model's validation report beside it (.xlsx) | No (on by default) | Writes `<model>_report.xlsx` beside every model with every finding of every rule, for comparing what Conform and NonConform models trigger. Clear it for a faster run. |
| Also as Turtle (.ttl) | No | Also writes `<model>_report.ttl`, the standard SHACL ValidationReport graph, which the AI Assistant can explain. |

## Rule test: folder layout

The test suite folder holds one folder per rule, named exactly like the rule's `sh:name`. Each contains a `Conform` and a `NonConform` folder of model archives: `.zip` files whose `.xml` files hold the model (archives inside them are included). Folder names are matched ignoring case.

```
Test suite\
  ACLineSegmentR\
    Conform\       models that must not trigger ACLineSegmentR
      TC1_T8_Conform.zip
    NonConform\    models that must trigger it
      TC3_T1_NonConform_L3.zip
  SwitchContainment\
    Conform\ ...
    NonConform\ ...
```

## How the rule test decides

- Every model is validated against all selected constraint files, read as one shapes graph with imports followed. A rule is **triggered** by any finding whose source shape has the rule's `sh:name`. Findings of other rules are counted but do not affect its result.
- A rule **passes** only when none of its Conform models triggers it, every NonConform model does, it has at least one model of each kind, and nothing in its folder was left untested. A Conform model that triggers it is an *Unexpected trigger*; a NonConform model that does not is an *Expected trigger not found*. Either fails the rule.
- A rule **could not be tested** (result *Error*) when no shape carries its name, when its shapes are all deactivated, when a model cannot be read, or when the test is incomplete (no Conform or no NonConform model, or archives outside the Conform/NonConform folders). A folder name that no shape carries is never a pass, so a mistyped folder or a renamed rule shows up. A rule that fails stays a failure, and its message says what was also left untested.
- Models are compared by content: a model copied into several rule folders is validated once; two models with the same file name but different content are validated separately.
- Nothing is passed over silently. A model archive not directly inside a Conform or NonConform folder is not tested; it is listed in the Output window and on the workbook's Notes sheet, and blocks its rule from passing. A folder of archives without Conform/NonConform folders is listed as a rule that could not be tested. Other files (reports, notes, unzipped copies) are not models; an unzipped `.xml` where a side has no archive is pointed out in that rule's message.
- The finish dialog says "Rule test passed" only when every rule passed and there are no notes.
- Models are parsed with the chosen datatype map and base URI, as dataset validation does, and validated with Apache Jena.

### When a rule does not fire on a NonConform model

Check in this order:

1. **The datatype map.** Numeric-range and boolean rules compare typed values; a wrong or missing map leaves strings.
2. **The base URI.** If it does not match the models, references between files resolve nowhere and shapes find no focus nodes.
3. **The shape's `sh:targetClass` and `sh:path`** against the class and property the model really uses. [[GUI-SPARQL-Query]] on the model shows them.
4. **That the model breaks the rule at all.** Its report, written beside it, lists every finding.

## Outputs

- Routine 1: a SHACL shapes file at the location chosen in the "Save as for shape model" dialog.
- Routine 2: an updated Turtle file saved through a standard save dialog.
- Routine 3: the reorganised SHACL Turtle files, split as the spreadsheet specifies.
- Routine 4: `rule_test_results_<yyyyMMdd_HHmmss>.xlsx` in the test suite folder with a **Summary** sheet (a row per rule: result, and how many Conform and NonConform models came out as they must), a **Models** sheet (a row per model per rule, with the findings of the rule and of all other rules side by side), a **Notes** sheet when something was not tested, and a **Run** sheet with the inputs and totals. Also reports beside each model, a line per model and per rule in the Output window, and a dialog with the totals and failing rules.
- Progress in the status bar; problems in the Output window.

## Tips and pitfalls

- Run the rule test on a copy of a suite: it writes reports and the workbook into the suite folder.
- Run it before a release or after changing a rule; it is the regression test of a constraint set.
- The rule test is a GUI-only feature; there is no CLI equivalent.
- Routine 2 never overwrites the input file; routine 3 combines multiple input files before splitting.

## Related

- [[CLI-excel2shacl]] and [[CLI-organize]] for command-line equivalents of the Excel and split routines
- [[GUI-RDFS-to-SHACL]] for automatic shape generation
- [[GUI-SPARQL-Query]] for inspecting the models behind a rule
