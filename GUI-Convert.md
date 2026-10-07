# Convert

The general-purpose RDF serialisation workspace. It converts RDF graphs between formats without applying profile-union or RDFS-cleanup rules (use [[GUI-RDFS-Union]] for those). Convert accepts one file or a batch, infers each source syntax automatically, and writes each graph with either CimPal's CIMXML writers or an Apache Jena graph writer. Use the **Source type: Instance data** option only when producing CimPal's IEC 61970-552 / CGMES CIMXML.

## Where to find it

Main window, tab **RDF Operations > Convert**.

<!-- screenshot: GUI-Convert-main.png -->

## How to use it

1. Select one or more **Source** files.
2. Choose the **Target format**; if a Jena syntax is chosen, pick the **Jena writer option**.
3. Set the **Base URI** if the data has relative identifiers.
4. Adjust the RDF/XML, relative-URI, sorting and JSON-LD options that apply to the target.
5. Run. For one file you get a Save dialog; for several files an output-folder chooser.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Source | Yes | One or more RDF files: RDF/XML, Turtle, N-Triples, N3, TriG, TriX, JSON-LD or another supported syntax. No source-format choice is needed; Jena detects the syntax for each file. |
| Source type | No | Enable only for the CimPal IEC 61970-552 / CGMES CIMXML target. Changes the custom writer's identifier and ordering behaviour; generic Jena writers ignore it. |
| Target format | Yes | CimPal CIMXML 61970-552, CimPal RDFS CIMXML 61970-501, or a Jena family: JSON-LD, RDF/XML, Turtle, N-Triples, N-Quads, TriG, TriX, RDF/JSON. |
| Jena writer options | When a Jena target is chosen | Writer style for that syntax, for example pretty, plain, flat, blocks, long, canonical or encoding variants. |
| JSON-LD options | For JSON-LD | Optional context URI, and native JSON types, rdf:type, compact arrays, ordered output. Passed to Jena's JSON-LD writer. |
| Base URI | No | Base for relative identifiers such as `rdf:ID="_123"` and `rdf:about="#_123"`: `#_123` becomes `base#_123` when read. RDF/XML, Turtle and TriG output declare it (`xml:base` / `BASE`) and write identifiers relative to it again. Pick a standard CIM namespace from the dropdown (field is filled and locked; same presets as the SHACL Validation tab) or *Other* to type any URI. Default is *Other* with an empty field, meaning no base declaration. |
| Show XML declaration, Show DOCTYPE declaration, Tab | No | RDF/XML writer details; enabled for the CimPal CIMXML writers and Jena's RDF/XML writer. |
| Relative URIs | No | For CimPal CIMXML writers: the kind of relative reference (same-document, network, absolute, relative, parent, grandparent). For Jena RDF/XML, Turtle and TriG: *relative to base* or *Full IRIs* (writes every IRI in full, no base declaration). Disabled for other Jena writers, which always write full IRIs. |
| Sorting options | No | For CimPal's custom CIMXML writers: *Sorting alphabetically* gives deterministic, diff-friendly output; *Strip declaration of unused prefixes* removes unused namespace declarations. Other Jena writers keep their own order. |

## Outputs

- One source file: a Save dialog with an extension suited to the target writer.
- Several source files: an output-folder chooser; one converted file per source, with a numeric suffix where names would collide.
- Progress and parse or write problems in the Output window.

## Tips and pitfalls

- With an empty Base URI, relative identifiers stay relative to the document (for example `<#_123>` in Turtle).
- N-Triples, N-Quads, JSON-LD, RDF/JSON and TriX always write full IRIs. For those, set a Base URI, otherwise relative identifiers are written as `file:` paths of the source.
- Jena's writer cannot be restricted to one kind of relative reference; it uses same-document, child or parent references under the base.
- Convert does not clean or merge profiles; use [[GUI-RDFS-Union]].

## Related

- [[CLI-convert]] for the command-line equivalent
- [[GUI-RDFS-Union]]
- [[GUI-Visualisation]]
