# Tools > Reference Data

The **Tools > Reference Data** menu converts reference data, the shared codelists and boundary definitions that exchanged models point at, and derives the common data set from it.

## Convert Reference Data

### What it does
Converts reference data instance files using a datatype map so value types are resolved correctly. Reference data passes through several standard versions, so converting it faithfully, with datatypes preserved, is a recurring maintenance job.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Instance data files | Yes | Reference data files (`*.xml`, `*.zip`) to convert. |
| Datatype map | Yes | A `*.properties` map used to resolve property datatypes. |

### Outputs
- The converted reference data files.
- Conversion messages in the Output window.

### Tips
- Create a datatype map with **Create datatypes map** in [[GUI-Tools-RDFS-Profiles]] if you do not have one.

## Convert Reference data to Common data

### What it does
Derives the common data set from a reference data file: the subset of reference content shared by all participants that must be identical in every exchange. Generating it mechanically guarantees every party starts from the same basis.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Reference data file | Yes | The `*.rdf` reference data to derive common data from. |

### Outputs
- The generated common data file.
- Messages in the Output window.

## Related
- [[GUI-Tools-RDFS-Profiles]]
- [[GUI-Tools-Instance-Data-and-Models]]
