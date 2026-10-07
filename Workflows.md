# Workflows

End-to-end scenarios that chain several CimPal tools. Each has a diagram (GitHub renders the Mermaid blocks) and a placeholder where you can add screenshots later. Put images in the wiki's `images/` folder and replace the comment line with `![caption](images/<file>.png)`.

---

## 1. Publishing a constraint set for a new profile version

```mermaid
flowchart LR
  A[RDFS profile files] --> B[RDFS to SHACL]
  B --> C[Shapes .ttl]
  C --> D[Validate SHACL shapes]
  C --> E[Test SHACL rules<br/>Conform / NonConform suite]
  E -->|all rules pass| F[Export constraint info to Excel]
  E -->|failures| G[Edit via Excel / Modify .ttl]
  G --> E
  F --> H[Release]
```

1. [[GUI-RDFS-to-SHACL]]: load the profile RDFS files, select profiles, set namespace and base URI, press *Create*, save the `.ttl` shapes. CLI: [[CLI-rdfs2shacl]].
2. Confirm the shapes are conformant: tick *Validate generated SHACL shapes* in step 1 or use *Tools ▸ SHACL Constraints ▸ Validate SHACL shapes* ([[GUI-Tools-SHACL-Constraints]]).
3. [[GUI-Constraints-Operations]] ▸ *Test SHACL rules*: run the shapes over a suite of Conform / NonConform models. Every rule must fire on the models that break it and on none that conform.
4. Fix failing rules with the Excel authoring routines of the same tab ([[CLI-excel2shacl]], [[CLI-organize]]), then re-run the test.
5. *Tools ▸ SHACL Constraints ▸ Export SHACL constraints information to Excel* produces the human-readable constraint documentation for the release.

<!-- screenshot: Workflow1-rule-test-results.png -->

---

## 2. Reviewing what changed between two profile releases

```mermaid
flowchart LR
  A[Profile v1 RDFS] --> N1[Convert to sorted Turtle<br/>optional]
  B[Profile v2 RDFS] --> N2[Convert to sorted Turtle<br/>optional]
  N1 --> C[RDF Comparison]
  N2 --> C
  C --> D[Difference report]
```

1. Optionally normalise both files with [[GUI-Convert]] (sorted Turtle) so any remaining textual diff is meaningful.
2. [[GUI-RDF-Comparison]]: load both files, choose the matching RDFS format, tick *Same CIM namespace* if the version suffix differs, run.
3. CLI: [[CLI-compare]] writes the same differences to text, JSON, CSV or Excel.

<!-- screenshot: Workflow2-comparison-result.png -->

---

## 3. Checking a received dataset

```mermaid
flowchart TD
  D[Received dataset] --> V[SHACL Validation]
  S[Constraint set] --> V
  V --> R[Report .xlsx / .ttl]
  R --> X[Visualisation:<br/>open the named objects]
  D --> C[Dataset Comparison<br/>vs reference or previous]
  R --> A[AI Assistant:<br/>explain findings]
  D --> Q[SPARQL Query<br/>ad-hoc questions]
```

1. [[GUI-SHACL-Validation]]: use *Validate selected files together* when you pick data and constraint files yourself, or a mapping workflow when a CSV decides which constraints apply to which input. CLI: [[CLI-validate]].
2. [[GUI-Dataset-Comparison]] against the reference or previous version ([[CLI-compare-instances]]).
3. [[GUI-Visualisation]] to look at the objects a report or comparison named.
4. [[GUI-SPARQL-Query]] for anything the reports did not cover.
5. [[GUI-AI-Assistant]] can explain a validation report (`.ttl` reports are best).

<!-- screenshot: Workflow3-validation-report.png -->

---

## 4. Producing test data for a constraint set

```mermaid
flowchart LR
  P[Profile RDFS] --> G[Generate:<br/>Excel template]
  G --> F[Fill in the template]
  F --> I[Convert to CIMXML]
  I --> W[Task Wizard:<br/>multiply, new IDs, inject errors]
  W --> Z[Zip into Conform / NonConform<br/>folder of the rule]
  Z --> T[Test SHACL rules]
```

1. [[GUI-Generate-Instance-Data]]: create an Excel template from the profile, fill it, convert to CIMXML. CLI: [[CLI-gen-instances]].
2. [[GUI-Task-Wizard]]: multiply the base model, regenerate identifiers, or deliberately introduce non-conformities.
3. Zip each model into the `Conform` or `NonConform` folder of the rule it tests.
4. Run *Test SHACL rules* ([[GUI-Constraints-Operations]]).

<!-- screenshot: Workflow4-task-wizard.png -->

---

## 5. Automated validation in CI

```mermaid
flowchart LR
  G[Git push / schedule] --> J[CI job]
  J --> C[docker run cimpal validate<br/>--format json]
  C -->|exit 0| OK[Pass]
  C -->|exit 1| V[Violations: fail build,<br/>publish report]
  C -->|exit 2 or 3| E[Input / internal error]
```

Exit code `1` means violations were found (a result, not a crash); `2` is bad input; `3` is an internal error. See [[CLI-Overview]], [[CLI-CI-Pipeline]] and [[CLI-Docker]]. Chain several commands in one declarative file with [[CLI-run]].

---

## 6. Letting an AI agent drive CimPal

Run CimPal as an MCP server for Claude Desktop ([[CLI-mcp]]) or as a local HTTP daemon with async jobs ([[CLI-serve]]). Both expose the same operations as the CLI commands.

---

*Add your own workflows below this line.*
