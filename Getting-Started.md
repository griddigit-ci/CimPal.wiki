# Getting Started

## What CimPal does

CimPal removes the hand-work from the recurring jobs in CIM standardisation and CIM-based data exchange:

- **Deriving constraints from a profile.** An RDFS profile is declarative but not executable. CimPal generates the matching SHACL shapes, so profile and validation rules cannot drift apart. ([[GUI-RDFS-to-SHACL]], [[CLI-rdfs2shacl]])
- **Converting and normalising models.** RDF/XML, Turtle and JSON-LD in, any of them out, with deterministic ordering, controlled prefixes and CGMES-compliant (IEC 61970-552) serialisation. ([[GUI-Convert]], [[CLI-convert]])
- **Comparing two versions.** Two profile releases or two datasets: CimPal reports what was added, removed and changed, not a textual diff. ([[GUI-RDF-Comparison]], [[GUI-Dataset-Comparison]])
- **Validating and producing test data.** Run constraint sets over whole folders of models, and generate, multiply and deliberately corrupt instance data to test the constraints themselves. ([[GUI-SHACL-Validation]], [[GUI-Generate-Instance-Data]], [[GUI-Task-Wizard]])
- **Visualising and querying.** Browse datasets as a graph and query them with SPARQL, exporting results to Excel. ([[GUI-Visualisation]], [[GUI-SPARQL-Query]])

## Installing and running

| Form | How |
|---|---|
| Desktop app | Download `CimPal.exe` or `CimPal.jar` from the [releases page](https://github.com/griddigit-ci/CimPal/releases). The JAR needs Java 25. |
| CLI | `java -jar CimPal-CLI.jar <command> [options]` (Java 25), see [[CLI-Overview]]. |
| Docker | `docker run --rm -v "C:\Data:/data" ghcr.io/griddigit-ci/cimpal:latest <command>`, see [[CLI-Docker]]. |

Detailed installation and sizing guidance is in the repository's `docs/guide/` folder.

## Using the GUI window

<!-- screenshot: Getting-Started-main-window.png -->

- **Operations toolbar.** *Visualise*, *Convert*, *SPARQL* and *AI Assistant* are direct buttons. The *SHACL*, *RDF* and *Dataset* menus hold the area-specific tools. Each tool keeps its state when you switch away.
- **Output panel.** Progress and results are written to the panel at the bottom. The bin icon clears it.
- **Collapsing.** Click the title of *Operations* or *Output* to fold it and give the other the full height, for example to read a long validation log.
- **Status bar.** Shows progress. An indeterminate bar means no percentage is available; a full green bar means success.
- **Help badges.** The small **?** next to a field shows a detailed tooltip on hover.
- **Reset.** Every tab has a *Reset* button that clears its fields and loaded models without touching other tabs.
- **Help window.** **F1** or *Help ▸ Help Contents*. It is non-modal.
- **Tools menu.** Single-shot batch conversions and exports ([[GUI-Tools-RDFS-Profiles]] and the other `GUI-Tools-*` pages).
- **File menu.** Preferences, workspace artefacts and the remote-data cache ([[GUI-Settings]]).

## Glossary

| Term | Meaning |
|---|---|
| CIM | Common Information Model, the semantic model of the electrical power system. |
| CGMES | Common Grid Model Exchange Standard (IEC 61970-600-1 and -2). |
| NC | Network Codes profiles, the ENTSO-E CIM-based profiles for the European network codes. |
| Model header | The first element of a CIM XML file: its id, profile, description and dependencies. `md:FullModel` for CGMES, `dcat:Dataset` for Network Codes. |
| RDFS profile | The definition of one exchange profile (classes, properties, datatypes, multiplicities). CimPal reads the augmented RDFS from CimSyntaxGen or CIMTool. |
| SHACL | Shapes Constraint Language, the W3C language for validating RDF graphs. |
| IGM / CGM | Individual Grid Model (one TSO's part) and Common Grid Model (the merged model). |
| EQ, SSH, TP, SV, DL, GL | CGMES profiles: Equipment, Steady State Hypothesis, Topology, State Variables, Diagram Layout, Geographical Location. |
| mRID | Master Resource Identifier, carried as `IdentifiedObject.mRID`. |
| rdf:ID | The identifier of a resource inside a serialised file. Normally equal to the mRID. |
| MAS | Modelling Authority Set, the header field declaring who is responsible for a model part. |
| QAR | Quality Assessment Report. |
| QoCDC | Quality of CGMES Datasets and Calculations, the ENTSO-E catalogue of quality rules for CGMES v2.4. |
| Reference data | Shared, slowly changing datasets (codelists, boundaries). |
| Datatype map | A `.properties` file mapping profile properties to expected datatypes, used for typing values in comparison and validation. |

## Where next

- Follow an end-to-end scenario in [[Workflows]].
- Pick a tool from [[Home]].
