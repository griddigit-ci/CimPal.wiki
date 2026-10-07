# Tools > Instance Data & Models

The **Tools > Instance Data & Models** menu contains bulk operations on model files: SPARQL-driven transformation, filling in missing attributes from a spreadsheet, generating a manifest and comparing power flow results between tools.

## Model transformation

### What it does
Applies a SPARQL-defined transformation to a set of models. The transformation is data (a file you supply), so migrations such as moving content between profile versions, renaming properties across a corpus or injecting derived triples can be version-controlled outside the application.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Original models | Yes | Models (`*.xml`, `*.zip`) to transform. |
| Transformation definition | Yes | A `*.ttl` or `*.trig` file with the SPARQL-based rules. |

### Outputs
- The transformed models.
- Transformation progress and messages in the Output window.

## Populate missing attributes

### What it does
Fills gaps in existing models from a spreadsheet of attribute values, for example when a profile gains newly mandatory attributes. It brings already published models up to a new requirement without a fresh export from the source system.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Model files | Yes | Models (`*.xml`, `*.zip`) to populate. |
| Attributes template | Yes | An `*.xlsx` workbook with a `ClassAttributes` worksheet mapping classes to the attribute values to inject. |
| Output folder | Yes | Where the populated models are written. |

### Outputs
- Populated models written as RDF/XML in CimPal's custom plain pretty format. The XML base defaults to `https://cim.ucaiug.io/ns` unless the model declares its own `cim` prefix, which then takes precedence.
- Injection counts and any unmatched entries in the Output window.

## Generate Manifest

### What it does
Produces a manifest describing a set of model files: what is in the delivery and where it can be retrieved. A manifest lets a consumer discover and resolve the parts of a distributed dataset and normally accompanies a published model set.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Model files | Yes | Files (`*.xml`, `*.zip`) to describe; all are loaded to read their headers. |
| Access URL | No | Base location from which the files can be retrieved. |
| Output file | Prompted | Save dialog, default `manifest.ttl`. |

### Outputs
- A `manifest.ttl` file at the chosen location.
- A confirmation dialog with the manifest path and the number of files described.

## PSSE-PowerFactory compare

### What it does
Compares power flow results from PSS(R)E with those from PowerFactory. When the same CIM model is imported into two tools the solutions should agree; differences usually point at an ambiguity or defect in the model or in one tool's import.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Result files | Yes | The PSS(R)E and PowerFactory result files, requested by the comparison routine. |

### Outputs
- The comparison result, reported to the Output window and to the generated result file.

## Related
- [[GUI-Tools-Reference-Data]]
- [[GUI-Tools-Quality-Reports]]
- [[GUI-SPARQL-Query]]
