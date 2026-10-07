# Generate Instance Data

Generate Instance Data creates CGMES instance data from a spreadsheet, in two stages. First it generates an Excel template whose worksheets and columns are derived from the RDFS profile, optionally pre-populated from an existing dataset. Someone then fills the template in with a tool they already know, with no RDF syntax involved. Second, CimPal converts the filled template into valid CIMXML instance data. Use it to produce small, purpose-built test models and examples without hand-writing RDF/XML.

## Where to find it

Tab **Dataset Operations ▸ Generate**.

<!-- screenshot: GUI-Generate-Instance-Data.png -->

## How to use it

Stage 1, create the template:

1. Choose the **Use method**. **Advanced template** is the recommended method and supports the full CIM property set.
2. Load one or more **RDFS** profile files.
3. Optionally load **instances** (XML or ZIP) to pre-populate the template with sample values.
4. Optionally tick **Hide empty sheets** to keep the file compact.
5. Create the template and save the `.xlsx` where you choose.

Stage 2, generate the data:

1. Fill in the template in Excel (or another spreadsheet tool).
2. Select the filled **xls template**.
3. Set the sorting, prefix and extension options.
4. Run the generation and choose the output location.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Use method | Yes | Template generation strategy. Advanced template is the current recommended method. |
| Load RDFS | Required for the template | RDFS profile files (`.xml`, `.rdf`) defining the CIM class and property structure. Load one or more. |
| Load instances | No | CGMES instance data files (XML or ZIP). When loaded, the template is pre-populated with sample values. |
| Hide empty sheets | No | Hides worksheet tabs that have no instance data. |
| xls template | Required for generation | The filled-in `.xlsx` to convert to CIMXML. Must follow the structure produced in stage 1. |
| Sorting options | No | Checkbox plus choice. Sort alphabetically orders subjects by URI; the secondary strategy sorts by local name or by prefix. |
| Strip prefixes | No | Removes namespace prefix declarations not used in the generated XML. |
| Export extensions | No | Includes extension attributes or classes identified in the template in the CIMXML output. |

## Outputs

- An Excel template (`.xlsx`) saved where you choose, with one worksheet per class of the loaded profiles.
- CIMXML instance data files generated from the filled template, written to the selected location.
- Progress and any template structure problems in the Output window.

## Tips and pitfalls

- Do not change the sheet or column structure of the template; the generator expects the structure it produced.
- Loading an existing dataset as instances gives you example rows to copy from.
- Template structure problems are reported in the Output window, so check it if nothing is generated.

## Related

- [[CLI-gen-instances]] for the command-line equivalent
- [[GUI-Task-Wizard]]
- [[GUI-Dataset-Comparison]]
