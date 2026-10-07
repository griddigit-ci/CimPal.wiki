# CimPal Wiki

**CimPal** is an open-source toolset by [gridDigIt](https://griddigit.eu) for CIM / CGMES semantic work. It is licensed under the EUPL-1.2-or-later and comes in two forms that share one engine:

- **The desktop application (GUI)** for interactive, multi-step work.
- **The command-line interface (CLI)** for scripts, CI pipelines, Docker, Airflow and AI-agent integration.

It works on three kinds of artefact and on the relationships between them:

| Artefact | What it is |
|---|---|
| **RDFS profile definitions** | The machine-readable description of a data exchange profile (classes, properties, multiplicities). |
| **SHACL constraint sets** | The executable rules that decide whether a dataset conforms to a profile. |
| **RDF instance datasets** | The exchanged models: CGMES IGM / CGM, reference and boundary data, Network Codes datasets. |

New here? Start with [[Installation]] and [[Getting-Started]]. A worked example of template-based data creation is in [[Instance-data-generation]]; the original entry page is [[Users-Manual]].

## GUI reference

| Area | Pages |
|---|---|
| Quick actions | [[GUI-Visualisation]] · [[GUI-Convert]] · [[GUI-SPARQL-Query]] · [[GUI-AI-Assistant]] |
| SHACL | [[GUI-RDFS-to-SHACL]] · [[GUI-Constraints-Operations]] |
| RDF | [[GUI-RDF-Comparison]] · [[GUI-RDFS-Union]] |
| Dataset | [[GUI-Dataset-Comparison]] · [[GUI-Generate-Instance-Data]] · [[GUI-Task-Wizard]] · [[GUI-SHACL-Validation]] |
| Tools menu | [[GUI-Tools-RDFS-Profiles]] · [[GUI-Tools-SHACL-Constraints]] · [[GUI-Tools-Reference-Data]] · [[GUI-Tools-Instance-Data-and-Models]] · [[GUI-Tools-Quality-Reports]] · [[GUI-Tools-Top-Level]] |
| Settings and integration | [[GUI-Settings]] · [[GUI-Automation-Integration]] |

## CLI reference

Start with [[CLI-Overview]] (how to run, exit codes, config files).

| Command | Purpose | GUI equivalent |
|---|---|---|
| [[CLI-validate]] | SHACL validation (mapping and timestamped workflows) | [[GUI-SHACL-Validation]] |
| [[CLI-sparql]] | SPARQL SELECT over model files | [[GUI-SPARQL-Query]] |
| [[CLI-manifest]] | CGMES manifest generation | [[GUI-Tools-Instance-Data-and-Models]] |
| [[CLI-convert]] | RDF format conversion, union, sorting | [[GUI-Convert]] |
| [[CLI-rdfs2shacl]] | RDFS profile to SHACL shapes | [[GUI-RDFS-to-SHACL]] |
| [[CLI-compare]] | RDFS / SHACL profile comparison | [[GUI-RDF-Comparison]] |
| [[CLI-compare-instances]] | Instance data comparison | [[GUI-Dataset-Comparison]] |
| [[CLI-excel2shacl]] | Excel-driven SHACL authoring | [[GUI-Constraints-Operations]] |
| [[CLI-organize]] | Split / reorganise SHACL files | [[GUI-Constraints-Operations]] |
| [[CLI-gen-instances]] | Excel template to CIMXML instance data | [[GUI-Generate-Instance-Data]] |
| [[CLI-run]] | Declarative JSON pipeline runner | none |
| [[CLI-serve]] | Local HTTP daemon | none |
| [[CLI-mcp]] | MCP server for Claude and other agents | none |

Deployment: [[CLI-Docker]] · [[CLI-CI-Pipeline]]

## Workflows

Step-by-step end-to-end scenarios that combine several tools: [[Workflows]].

## More documentation

- In-app help: press **F1** or use *Help ▸ Help Contents*.
- Repository: <https://github.com/griddigit-ci/CimPal>
- The user guide in the repository (`docs/guide/`) covers installation, sizing, security and deployment.
