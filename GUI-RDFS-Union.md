# RDFS Union

The profile-composition workspace. It keeps merging and profile-specific transformations separate from the general-purpose Convert tab. Choose **Simple union** to merge any selected RDFS datasets as they are, or **Detailed RDFS union** to create a cleaned combined profile from a main RDFS dataset and, where required, one deviation and one extended dataset. The source syntax of every selected file is inferred automatically.

## Where to find it

Main window, tab **RDF Operations > RDFS Union**.

<!-- screenshot: GUI-RDFS-Union-main.png -->

## How to use it

1. Choose the **Union type**.
2. Simple union: select the RDFS datasets to merge; tick **Keep ontology headers** if needed.
3. Detailed union: select the main dataset and, optionally, a deviation and an extended dataset; set the result package, result ontology, deletion stereotype and transformations as needed.
4. Pick the output format (RDF/XML, Turtle or JSON-LD); for RDF/XML set the writer options.
5. Run, then choose the output location. If the inheritance-list transformation is selected, a separate file location is requested for it.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Union type | Yes | *Simple union* merges one or more selected RDFS datasets. *Detailed RDFS union* applies profile-cleanup rules and creates a combined result profile. |
| Select RDFS datasets | Simple union | Datasets to merge. *Keep ontology headers* retains ontology header resources from all selected datasets; otherwise the normal union processing determines the result. |
| Main RDFS dataset | Detailed union | The primary profile dataset; the main reference for detailed processing. |
| Deviation / Extended RDFS dataset | No | Optional datasets merged with the main one. One file in each role. |
| Result profile package | No | Package resource assigned to the result: a full URI or a prefix-qualified identifier such as `gb:Package_EQProfile`; declared prefixes are resolved from the loaded datasets. |
| Result ontology / Configure ontology | No | Result ontology URI (full URI or `prefix:name`). *Configure ontology...* reads all ontology-header properties from the main, deviation and extended datasets; select which properties and values to retain, or add a value for the combined ontology. |
| Deletion stereotype | No | Detailed union removes resources marked with this stereotype. Blank means automatic detection of a stereotype containing `notDefined`. |
| RDFS transformations | No | *Process inheritance properties only* restricts processing to the class hierarchy. *Generate inheritance list* also writes that hierarchy as Turtle; *Concrete classes only* narrows that list. *Add OWL* adds OWL class and property declarations. |
| Output format | Yes | RDF/XML, Turtle or JSON-LD. RDF/XML options include the normal Jena RDF/XML styles and CimPal's RDFS CIMXML / IEC 61970-501 writer. |
| RDF/XML writer options | No | Base URI, declaration, relative-URI, sorting and unused-prefix controls, available for RDF/XML output. |

## Outputs

- The combined RDFS profile in the chosen format at the chosen location.
- A Turtle inheritance-list file, requested separately, when that transformation is selected.

## Tips and pitfalls

- Use Simple union for a plain merge; use Detailed union only when you need cleanup, deletion of marked resources or ontology-header curation.
- Only one deviation and one extended dataset are accepted.
- For plain format conversion without union rules use [[GUI-Convert]].

## Related

- [[GUI-Convert]]
- [[GUI-RDF-Comparison]]
- [[GUI-RDFS-to-SHACL]]
