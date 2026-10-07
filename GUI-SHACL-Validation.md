# SHACL Validation

The SHACL Validation tab validates datasets against a SHACL constraint set. The **Validation workflow** choice selects one of three routes, and the rest of the form enables only the fields that route reads. Use mapping validation for production-scale runs where a CSV declares which constraint files apply to which inputs, the timestamped variant to watch validation results as a trend across releases, and "selected files together" as an acceptance check for a dataset you received.

## Where to find it

Tab **Dataset Operations ▸ SHACL Validation**.

<!-- screenshot: GUI-SHACL-Validation.png -->

## The workflows

- **Validate by mapping file**: a mapping CSV declares which constraint files apply to which inputs. CimPal executes the whole matrix and produces the reports, summaries and ZIP deliverables in one run.
- **Validate by timestamped mapping**: as above, but it also discovers timestamped input files, organises the reports by timestamp, and can compare each run's totals against the previous run's.
- **Validate selected files together**: validates one dataset without a mapping file. All the instance data files you pick (RDF/XML, or ZIP archives of them, nested archives included) are merged into one dataset, so references between them (SSH to EQ, or to the boundary set) resolve. The dataset is validated against all the constraint files you pick at once.

Testing the rules of a constraint set against models known to conform or not (formerly this tab's "manual" workflow) now lives under **SHACL Generation ▸ Constraints Operations ▸ Test SHACL rules**. It tests constraints, not datasets, and is GUI-only.

CLI note: [[CLI-validate]] supports the two mapping workflows (`mapping`, `timestamped`). It has no equivalent of "Validate selected files together", and `--workflow manual` is removed (exit code 2).

### How the data is loaded

All three workflows load their models through the datatype map and base URI. The map gives literals their datatypes as the RDF/XML is parsed. A constraint on a numeric range or boolean value can only fire against a typed literal; parsed untyped, every value is a plain string and such a constraint passes a model it should reject. That is why "selected files together" reads the same two fields as the mapping workflows.

ZIP model archives are read directly from their entries into memory; CimPal does not extract input XML into temporary folders. After a timestamp or model has been validated its data graph can be released while the resolved shapes remain available for the next validation. The ZIP files that mapping validation creates in the output folder are intentional deliverables, not extracted input.

## How to use it

1. Pick the **Validation workflow**.
2. For a mapping workflow: select the **Mapping CSV file**, the **Models / input root folder** and the **Constraints root folder**. For selected files together: select the **SHACL constraint files** and the **Instance data files**.
3. Select the **Output folder**.
4. Choose the **Datatype map** and **Base URI** matching your data.
5. For the timestamped workflow, optionally select a **Previous comparison CSV**.
6. Adjust engine, workers and the sample/diagnostic options if needed; tick **Also save each validation report as Turtle (.ttl)** if you want to use the reports in [[GUI-AI-Assistant]].
7. Run the validation. Progress shows on the status-line progress bar and messages in the Output window.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Validation workflow | Yes | Which of the three routes to run. Changing it enables or disables the other fields. |
| SHACL constraint files | Selected files together only | SHACL files (`.ttl`, `.rdf`) or ZIP archives of them. Several can be selected and are combined into one shapes graph; `owl:imports` are followed, and imports between files of an archive resolve inside it. Disabled for the mapping workflows, which take constraint files from the mapping CSV. |
| Instance data files | Selected files together only | RDF/XML (`.xml`) or ZIP archives of them, validated as one dataset. |
| Mapping CSV file | Both mapping workflows | CSV with the XML input definitions and SHACL constraint files. Only `.csv` is accepted. Disabled for selected files together. |
| Models / input root folder | Both mapping workflows | Models root (normal mapping), or the root folder containing timestamped XML/ZIP files (timestamped mapping). Disabled for selected files together. |
| Constraints root folder | Both mapping workflows | Root where SHACL files live; constraint paths in the mapping file resolve relative to it. Disabled for selected files together. |
| Output folder | Yes | Where reports, timestamped summaries and ZIP files are written. Selected files together writes its one workbook here. |
| Also save each validation report as Turtle (.ttl) | No | Writes the standard SHACL ValidationReport graph as Turtle for every result. All three workflows. Lets a report and finding be selected in the AI Assistant. |
| Datatype map | Yes | CGMES/NC combination whose datatype map is loaded: CGMES 3.0 / NC 2.5 (CIM17 / CGMES 3 / NC 2.5 map), CGMES 3.0 / NC 2.4 (CIM17 / CGMES 3 / NC 2.4 map), CGMES 2.4 / NC 2.2 (CIM16 / CGMES 2.4 / NC 2.2 map). **Other** reveals a field and Browse button for your own `.properties` map in the same format as the bundled ones; the run refuses to start if Other is chosen with no file. |
| Base URI | Yes | Base URI used when loading RDF/XML; relative URIs resolve against it. Choose a preset and the field is filled and locked; choose **Other** to edit it. See the presets below. |
| Previous comparison CSV | No | Timestamped workflow only (hidden for the others). CSV of the previous run's totals, header `region,dataset,total`, where total = warnings + infos + violations. Same shape the comparison workbook emits, so each run's output can feed the next. If empty, the comparison has an empty previous column. |
| SHACL validation engine | No | **Apache Jena** is the production engine and default. The Python choices (pySHACL (RDFLib), pySHACL + Oxigraph, SHACL Rust Python binding) are experimental comparison engines receiving the same resolved shapes graph and datatype-enhanced data graph. They may reject shape constructs Jena accepts, or run slower. |
| Parallel validation workers | No | Number of independent model validations run concurrently. **Auto (memory-aware)** sizes a work budget from CPU cores and Java heap, first dividing it between concurrent timestamp validations, then giving unused workers to independent SHACL target shapes of a single graph (each retains the complete resolved shapes graph, so imports, references, deactivated constraints, prefixes and messages stay correct; findings are merged into the usual report). This also applies with only one timestamp or data graph. Raise explicit values gradually: each worker holds validation state, and Python engines also start a Python process. |
| Sample validation: stop after 10 results per shape | No | Keeps at most ten findings per source shape (violations, warnings, infos). Jena stops that target shape and marks the report **Partial**. Python engines finish validation and then apply the same cap. |
| Write validation diagnostic log | No | Writes input-loading, shape-loading, validation and report-writing timings to `cimpal_validation_debug.log` in CimPal's per-user application-data folder (normally `C:\Users\<user>\AppData\Local\CimPal`). Serializes worker log writes, so leave it off for ordinary performance runs. |

### Base URI presets

Any preset except Other fills the field and makes it read-only, so a mistyped base URI cannot silently produce a model whose subjects resolve nowhere.

| Selection | Base URI |
|---|---|
| CIM 16 | `http://iec.ch/TC57/2013/CIM-schema-cim16` |
| CIM 17 | `http://iec.ch/TC57/CIM100` (default) |
| Stable CIM | `https://cim.ucaiug.io/ns` |
| ENTSO-E extensions prior 2021 | `http://entsoe.eu/CIM/SchemaExtension/3/1` |
| EU extensions prior 2026 | `http://iec.ch/TC57/CIM100-European` |
| EU extensions 2026 on | `https://cim.ucaiug.io/ns/eu` |
| EU NC extensions | `https://cim4.eu/ns/nc` |
| DCAT | `http://www.w3.org/ns/dcat` |
| DCTERMS | `http://purl.org/dc/terms` |
| Other | Editable. Switching to Other keeps the current text, since the wanted URI is usually a variant of a preset. |

## Remote constraints and inputs, and what is remembered

A mapping CSV may name an `https://` URL where it would name a local file; GitHub blob, raw and tree links are accepted as written. The same applies to the `owl:imports` a constraint file pulls in.

- Downloaded files are kept in a cache folder, but nothing is reused unchecked: each run starts by discarding what it holds in memory, and every cached file is revalidated against the server before reuse. An unchanged file costs one request and no download; a file edited upstream is downloaded again. Editing a constraint on GitHub and re-running picks up the edit, with no restart or Reset needed.
- Remote files are fetched only over HTTPS from GitHub hosts. An `owl:imports` that cannot be found, or points elsewhere (another host, a local network address, a network share), stops that row with an error naming the import. The row is not validated without those shapes, because that could report a non-conformant model as conformant.
- `raw.githubusercontent.com` serves its own cached copy for a few minutes after a commit, so a re-run in that window may get the previous content. If you suspect a stale file otherwise, use **File ▸ Clear cached remote data...** to empty the cache folders.
- Between sessions the tab remembers only the paths you picked (mapping CSV, models root, constraints root, output folder, previous comparison CSV, custom datatype map file), never validation data or results.

## Outputs

- Mapping workflows: validation report files per input in the output folder, plus ZIP deliverables assembled from the reports. With Turtle export, each validation also has a separate `*.ttl` SHACL report.
- Timestamped workflow: additionally timestamp-based summaries and a comparison workbook against the previous run's totals.
- Validate selected files together: one workbook `validation_report__<yyyyMMdd_HHmmss>.xlsx` in the mapping report's layout, with a validation row for each constraint file and each finding under the file that declares its shape; with Turtle export, its `.ttl` report beside it. A dialog gives the result counts and any warnings, such as an archive's RDF files that were not read.
- Progress on the status-line progress bar and messages in the Output window.

## Tips and pitfalls

- Zero violations on rules you know should fire usually means a wrong base URI or datatype map; check those first.
- Use the sample option to get a quick impression of a very noisy constraint set; reports marked Partial are capped.
- Turn on the Turtle export before running if you want to use the AI Assistant on the results.
- Keep the diagnostic log off for performance measurements.

## Related

- [[CLI-validate]]
- [[GUI-AI-Assistant]]
- [[CLI-run]] and [[CLI-serve]] for automated validation
