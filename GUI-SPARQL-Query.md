# SPARQL Query

The escape hatch for questions no report anticipates. Select any set of models, load them as one combined RDF dataset when the query runs, and execute a SPARQL SELECT query: count objects matching a condition, find the instances behind a validation failure, or extract a tabular slice of a model for a colleague. Queries can be saved and reloaded, so a useful investigation becomes a reusable check. The tab also accepts a review-approved SPARQL Update script (a "repair") that is run on a temporary in-memory copy and saved as a new file. File selection, loading, completion and errors are reported in the shared status bar at the bottom of CimPal; the tab does not duplicate those messages.

## Where to find it

Main window, tab **Dataset Operations > SPARQL Query** (also reachable as a direct toolbar button).

<!-- screenshot: GUI-SPARQL-Query-main.png -->

## How to use it

1. Click **Select model files...** and choose one or more RDF files or ZIP archives. Alternatively click the **◫** button to reuse models already held in memory by Visualisation or SPARQL.
2. Set the **Base URI** (preset or custom) if the files are related RDF/XML with relative identifiers.
3. Type a query in the text area, or click **Load query...** to open a `.sparql`, `.rq` or `.ru` file.
4. Click **Run query / update**. The models are loaded as one combined dataset and the query runs.
5. Read the results in the results window; click **Export** there to write them to Excel.
6. Use **Save query...** or **Save as...** to keep the query; **Clear** empties the editor.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Select model files... | Yes (or a workspace model) | One or more RDF/XML / CIM XML, Turtle, N-Triples, N-Quads, TriG, JSON-LD, RDF/JSON, TriX files, or ZIP archives of them. Loaded as a combined RDF dataset. |
| ◫ (workspace model) | Alternative | Pick one or more in-memory graphs (loaded earlier in SPARQL or Visualisation, or restored workspace artifacts) as the working model. Source files are not read again. A released or stale model must be chosen again. |
| Base URI | No | Preset or custom base URI used when loading related RDF/XML files. Same purpose as the Visualisation base URI: a consistent base lets relative CGMES identifiers join across profile files. |
| SPARQL query | Yes | A SELECT query, or a SPARQL Update script containing `INSERT` or `DELETE`. Type it or load it from a file. |
| Load query... / Save query... / Save as... | No | Import or write the query text (`.sparql`, `.rq`; updates are saved as `.ru`). |
| Clear | No | Empties the query editor. |
| Repair output | For updates | Output format for the repaired model: CIM XML / RDF/XML (IEC 61970-552, default), RDF/XML, Turtle, N-Triples, N-Quads, TriG, JSON-LD, RDF/JSON. |
| Select output repository... | No | Choose a local cloned Git repository (a folder containing `.git`) as the starting location for saved repairs. The choice is remembered. |
| Commit saved repair... | No | Stages and commits only the last repair file saved in this session, after you enter a commit message and confirm. The file must lie inside the selected repository. |

## Running a SPARQL Update (repair)

- Updates run only after you confirm in a dialog. They are applied to a temporary in-memory copy; the original files are never modified.
- Afterwards you are asked where to save the repaired copy in the chosen Repair output format; the status bar reports the number of triples removed and added. If you cancel the save, the repair existed only in memory.
- For safety the tab refuses scripts that use `LOAD`, `SERVICE`, `CLEAR`, `DROP`, `CREATE`, `MOVE`, `COPY` or `ADD`, and scripts without an `INSERT` or `DELETE`.
- Nothing is committed automatically; committing is a separate, confirmed step.

## Outputs

- A results window presenting the SELECT bindings as a table, with an **Export** button that writes them to Excel (light-blue filtered header, practical column widths, frozen first row).
- Query parse errors and execution failures in the status bar and a diagnostic dialog.
- The status bar shows the selected-file count, loading/query state and result count; a completed selection or successful query is indicated by a full green progress bar.
- For updates: a new repaired model file, and optionally a Git commit of it.

## Tips and pitfalls

- A SELECT without `LIMIT` triggers a warning showing the triple count and asks you to confirm; add `LIMIT` for large datasets.
- Use the same Base URI for related profile files (EQ, SSH, TP, SV) so identifiers join.
- Use this tab to look up the `sh:targetClass` and `sh:path` a model really uses when debugging a rule.
- Update scripts can be generated and reviewed in the AI Assistant and transferred here.

## Related

- [[CLI-sparql]] for the command-line equivalent
- [[GUI-Visualisation]] (shares the Base URI idea and in-memory models)
- [[GUI-AI-Assistant]]
- [[GUI-Constraints-Operations]]
