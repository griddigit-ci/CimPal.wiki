# Tools > Quality Reports

The **Tools > Quality Reports** menu moves Quality Assessment Report (QAR) data between spreadsheets and CIM instance files, and converts the QoCDC rule catalogue to Excel.

## Generate QAR based on xls

### What it does
Builds QAR instance files from a spreadsheet of findings. Results are collected in Excel but must be exchanged as CIM instance data; this tool generates one correctly named QAR file per region, ready for the exchange process.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| QAR spreadsheet | Yes | An `*.xlsx` workbook of findings including the identifiers to use. Each worksheet is imported. |

### Outputs
- One QAR XML file per region, named `GLOBAL_<timestamp>_<process>_<region>_IGM_<version>.xml`, in an `Output` subfolder next to the input workbook.

## Create xlsx template from QAR

### What it does
The reverse direction: reads existing QAR instance files and produces the matching spreadsheet template. Use it to get a correctly structured workbook for the next reporting round, or to bring published QAR content back into Excel for analysis.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| QAR model files | Yes | QAR instance files (`*.xml`, `*.zip`) to derive the template from. |

### Outputs
- An `.xlsx` template reflecting the structure and content of the supplied files.

## QoCDC 3.2.1 xml to Excel

### What it does
Converts the QoCDC from XML into a spreadsheet so people can read, review and cross-reference the rules against implemented constraints. Each rule's name, severity, level, description and message are extracted.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| QoCDC XML file | Yes | The `*.xml` rule catalogue. UML restriction rules are read from the CGM-BP extensions namespace. |

### Outputs
- An Excel workbook with one row per rule: name, severity, level, description, message.

## Related
- [[GUI-Tools-Instance-Data-and-Models]]
- [[GUI-Tools-SHACL-Constraints]]
