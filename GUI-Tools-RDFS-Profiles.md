# Tools > RDFS Profiles

The **Tools > RDFS Profiles** menu groups utilities that work on RDFS profile files: exporting their documentation and content to reviewable forms, deriving the information CimPal's writers need for serialisation, and building property inventories and datatype maps. Most results are saved where you choose, with progress shown in the Output window.

## Export RDFS descriptions

### What it does
Extracts the human-readable documentation in an RDFS profile (class and property descriptions written by the modellers) into a reviewable file, so the narrative part of a profile can be proof-read, translated or published separately.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| RDFS profile file | Yes | Single `*.rdf` file whose descriptions are exported. |

### Outputs
- An exported description file at the location you choose.
- Progress messages in the Output window.

## Export RDF tripples to xls

### What it does
Flattens an RDF model into a spreadsheet with one row per triple. It is the lowest-level view of a model: useful for sorting, filtering and pivoting model content when no more specific export fits.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| RDF file | Yes | Single `*.rdf` or `*.xml` file to flatten. |

### Outputs
- An Excel workbook of subject / predicate / object rows at the location you choose.

## Generate information from RDFS - needed for serialisation

### What it does
Pre-computes the profile knowledge CimPal's writers need to serialise instance data as CGMES-conformant CIMXML: which properties are attributes and which are references, their order and their namespace. Run it once per profile release and reuse the output.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| RDFS profile files | Yes | One or more `*.rdf` profiles; several are processed together. |

### Outputs
- The generated serialisation information files, saved where you choose.
- Progress in the Output window.

## Generate properties info from RDFS (xls, ttl, json)

### What it does
Produces the full inventory of properties defined by a set of profiles in three formats at once: a spreadsheet for review and mapping work, Turtle for RDF tooling and JSON for scripts and web front-ends. It is the reference list for building instance data templates or mapping a profile onto another data model.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| RDFS profile files | Yes | One or more `*.rdf` profiles to inventory. |

### Outputs
- The properties inventory as Excel, Turtle and JSON at the location you choose.

## Create datatypes map

### What it does
Builds a datatype map from an RDF model: the lookup from property URI to expected datatype. Instance data comparison and validation by mapping use such a map to type-check values; use this tool when no suitable map exists. It is emitted in three shapes: `.properties` for tooling, RDF/XML for RDF processors and Excel for people.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Source model | Yes | The RDF model from which the mapping is derived. |
| Map save location | Prompted | Save dialog for the `*.properties` map. |
| RDF save location | Prompted | Save dialog for the RDF/XML datatype model (`*.rdf`). |
| Excel save location | Prompted | Save dialog for the spreadsheet view (`*.xlsx`). |

### Outputs
- A `.properties` datatype map.
- An RDF/XML datatype model.
- An `.xlsx` workbook of the same mapping.

### Tips
- Run the serialisation-information step once per profile release rather than per export.
- The `.properties` map is what the validation and conversion tools consume.

## Related
- [[GUI-Tools-SHACL-Constraints]]
- [[GUI-Tools-Reference-Data]]
- [[GUI-Tools-Instance-Data-and-Models]]
