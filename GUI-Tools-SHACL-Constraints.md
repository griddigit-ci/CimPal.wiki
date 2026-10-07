# Tools > SHACL Constraints

The **Tools > SHACL Constraints** menu helps you document, check and edit SHACL constraint sets: exporting them to readable spreadsheets, validating the shapes themselves and rebuilding executable Turtle from reviewed CSV.

## Export SHACL constraints information to Excel

### What it does
Turns a SHACL constraint set into constraint documentation: a spreadsheet of what is checked, on what, with what severity and message. It supports review and approval of a constraint release.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| SHACL files | Yes | One or more `*.ttl` constraint files. |
| Single file or one per input | Prompted | Whether all selected files go into one workbook or each into its own. |

### Outputs
- One Excel workbook, or one per input file, according to your choice.

## Export All SHACL constraints information to Excel

### What it does
The exhaustive variant for cases where the summary is not enough. **Complete SHACL Predicate Export** writes every predicate present in the shapes, useful for reverse-engineering or auditing. **EA Import Format** shapes the same content for import into Enterprise Architect, carrying constraints back into the UML environment where the profile originates.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| SHACL files | Yes | One or more `*.ttl` constraint files. |
| Single file or one per input | Prompted | One combined workbook or one per input file. |
| Export format | Yes | Complete SHACL Predicate Export, or EA Import Format. |

### Outputs
- Excel workbook(s) in the chosen format at the selected location.

## Validate SHACL shapes

### What it does
Validates a shapes graph against the SHACL specification's own shapes ("SHACL-on-SHACL"). A malformed shapes file can silently fail to catch the errors it was written for, so run this on any hand-edited or newly generated constraint file before publishing it.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Shapes files | Yes | One or more `*.rdf` or `*.ttl` shapes graphs; each is reported separately. |

### Outputs
- A conformance verdict per file in the Output window, followed by the full SHACL validation report for any file that does not conform.

## Restore ttl from constraint csv

### What it does
Rebuilds SHACL Turtle files from their CSV form. CSV diffs well and non-RDF users can edit it, but only Turtle is executable; this tool turns the reviewed CSV back into a working shapes file.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Constraint CSV files | Yes | One or more `*.csv` constraint definitions. |
| Output folder | Yes | Where the restored Turtle files are written. |

### Outputs
- One restored `.ttl` file per input CSV in the output folder.
- A progress dialog during the run and a summary in the Output window.

### Tips
- Run **Validate SHACL shapes** on restored or hand-edited files before publishing.

## Related
- [[GUI-Tools-RDFS-Profiles]]
- [[GUI-SHACL-Validation]]
- [[GUI-Tools-Top-Level]]
