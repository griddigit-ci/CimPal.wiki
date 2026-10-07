# Visualisation

A read-only browser for RDF, for the moment when a comparison report or a validation message names a resource and the next question is simply what that object looks like. It loads RDF in any syntax Apache Jena can parse and presents one unified **Graph browser**: the top level is the named graph, and the levels below are subjects, predicates and objects. The tree can be left flat, grouped by `rdf:type`, or nested by references between resources. Nothing is written to the loaded source files.

Every loaded file becomes its own named graph, and so does every RDF entry of a loaded ZIP archive. Graphs stay in the browser until you remove them. Select one or more top-level graph rows to make them the scope for merge, filtering and SPARQL; select a resource or folder to focus the active view on that part of the tree.

Beside the tree there is a switchable **Graph view / Table view**. Graph view draws a node-link diagram: one node per resource and one arrow per triple whose object is another resource. It suits structural questions (which classes specialise which, what a class relates to). Filter the predicate to `rdfs:subClassOf` and the diagram is the class hierarchy of the loaded profile. Table view pivots the selected resources: subjects are rows, predicates are columns. The optional **G** control adds graph metadata.

For a CGMES study, CimPal can also prepare a native PowSyBl IIDM network from the original profiles. Switch the left browser from **RDF Browser** to **PowsyBl Browser** to inspect the IIDM hierarchy; a third, explicitly generated **Grid view** shows PowSyBl Network-Area and Single-Line diagrams.

Use it for looking around before you can formulate a question; [[GUI-SPARQL-Query]] answers questions you can already formulate, and comparison tells you that a triple changed while this shows the object it belongs to.

## Where to find it

Main window, tab **RDF Operations > Visualisation** (also a direct toolbar button, "Visualise").

<!-- screenshot: GUI-Visualisation-main.png -->
<!-- screenshot: GUI-Visualisation-graph-view.png -->

## How to use it

1. Choose a **Base URI** if you will load related RDF/XML (CGMES) files.
2. Click **Load RDF files...** (or **Add files...** to keep what is loaded).
3. Browse the **Graph browser**; pick a **Group by** mode.
4. Narrow the view with the filter fields and **Apply**.
5. Turn on the **Refresh** icon to draw the Graph or Table view from the current selection; switch Graph/Table as needed.
6. Optionally **Merge** graphs, **Prepare PowsyBl** for IIDM browsing, diagrams and power flow.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Load RDF files... | Yes | Replaces whatever is loaded. Any Jena syntax: RDF/XML (`.rdf`, `.xml`, `.owl`), Turtle (`.ttl`), N-Triples (`.nt`), N-Quads (`.nq`), TriG (`.trig`), JSON-LD (`.jsonld`), RDF/JSON (`.rj`), TriX (`.trix`), and `.zip` archives of them. Syntax comes from the extension; non-RDF archive entries are skipped. |
| Base URI | No | Preset or custom base URI, set before loading RDF/XML. Use the same base for related CGMES profile files so relative identifiers resolve consistently across EQ, SSH, TP and SV. The SPARQL Query tab offers the same control. |
| Add files... | No | Same, but keeps what is already loaded, for side-by-side browsing. |
| Merge | No | Combines the selected top-level named graphs into a new **Merged Graph**. Sources remain; duplicate triples appear once. |
| Remove selected | No | Unloads every highlighted named graph (Ctrl/Shift-click for several). |
| Reset | No | Unloads everything and clears the filters. |
| Prepare PowsyBl | No | Builds one cached IIDM network from the selected original CGMES source files. The set must contain EQ, TP and SSH of the same study; include SV when available. It reads the original files/archive entries directly, not the in-memory graph. A Merged Graph is derived data: select the original profile rows instead. Can take time and memory for a large study; done once per profile set and reused by browsing, diagrams and power flow. |
| Release PowsyBl | No | Releases the cached IIDM network and its temporary staging. Use before preparing a different study or when memory is needed. |
| Browser | No | *RDF Browser* shows loaded named graphs. *PowsyBl Browser* (after preparation) shows the IIDM containment structure (Network, Substation, Voltage level, equipment); its Class grouping collects elements by actual type, other groupings keep the containment hierarchy. |
| Graph browser | - | One top-level row per graph with actual subject and triple counts. Ctrl/Shift-click graph rows for a multi-graph scope; select subjects, class folders or reference branches to focus a view. Initially shows the first 5,000 matching subjects per graph; the infinity button switches to all. |
| Subject contains, Predicate contains, Object contains | No | Keep only triples whose term contains the text, case-insensitive, against both the shortened form in the tree and the full URI or literal (so `cim:Breaker.normalOpen` or a URI fragment both work). Non-empty fields must all match. |
| Full text search | No | Keeps a triple when any of subject, predicate or object matches. Use it for an mRID or value when you do not know which position it occupies. |
| SPARQL subject filter | No | Load or enter a SELECT query, run against the complete in-memory model of the selected graph(s), not only the first 5,000 tree subjects. A query returning `?s` also narrows the browser; any other SELECT is shown in Table view. With no graph selected, all loaded graphs are in scope. The label beside Apply states the scope. |
| Apply | - | Runs filters and the optional query. Applied on demand (each run rescans the in-memory models); Enter in any filter field does the same. |
| Clear filters | - | Empties text and SPARQL filters and shows the selected scope again (or all graphs). |
| Group by | No | Arrangement of each graph's subjects; takes effect at once with no rescan (see below). |
| Hide graph browser (and the `«` button) | No | Folds the browser away so the active view has full width. Show graph browser restores it. |
| Graph view / Table view / Grid view | - | Switches the right-hand area. RDF Browser offers Graph and Table; PowsyBl Browser adds Grid. In Table view properties are columns and selected elements are rows; the XLS icon exports the table with a formatted header, filters, column widths and a frozen first row. |
| Grid diagram + Generate | PowsyBl Browser only | *Network-Area diagram* draws the whole prepared IIDM network; *Single-Line diagram* draws the selected Substation or Voltage level (first Substation if none suitable is selected). Rendering starts only when you press Generate. |
| Grid interaction | - | Mouse wheel zooms at the pointer; drag the background to pan; +, - and Fit use the same viewport. Right-click a primitive with an IIDM identity to show its properties in Table view or reveal it in the PowsyBl Browser tree. Not every SVG primitive is a single IIDM element; CimPal says so rather than jumping elsewhere. |
| Power flow (gear icon) | No | Opens the PowSyBl load-flow settings and runs power flow against the prepared network in the background; completion or failure is shown in the status bar and a dialog. Never changes the loaded RDF files. |
| Refresh icon | No | Controls automatic updates from browser selection. Off by default to avoid expensive redraws. When off, Graph and Table views stay empty; when turned on, the active view refreshes immediately and on every selection change. |
| Include literals | No | Adds attribute values as their own nodes. Off by default because even a few resources produce a dense fan of value nodes. |
| Layout | No | *Force-directed*, *Radial* or *Grid* arrangement for Graph view. The diagram is capped, so select a graph, class or resource when a full dataset is too dense. |
| +, -, Fit | - | Zoom in, zoom out, fit all in view. The wheel zooms about the pointer, dragging the background pans, dragging a node moves it and its arrows. |

### Group by modes

| Mode | Arrangement |
|---|---|
| Subject (flat) | Every subject at one level, sorted by displayed form. Default; best for finding a resource by name. |
| Class (rdf:type) | A folder per `rdf:type` with the member count. A subject with two types appears under both; one with none goes to a "(no rdf:type)" folder, sorted last. |
| Containment (incoming) | Nests each resource under the resources that point at it, so a CGMES dataset reads Region > Substation > VoltageLevel > Bay. Shows where an object sits in the model. |
| References (outgoing) | Nests each resource under what it points to. Shows what an object depends on. |

## What the graph view shows

The view follows the filters and the selected tree scope (the narrowest selection; the union for several rows) and updates automatically only while Refresh is on.

| Selected | Diagram shows |
|---|---|
| A subject | That resource and its immediate neighbours (triples where it is subject or object). |
| Several subjects (Ctrl/Shift-click) | All of them plus neighbours in one diagram; use to compare two resources or find a connection. |
| A class folder | Every subject in the folder and their neighbours (e.g. the whole Breaker population). |
| A named graph | Only that graph. |
| Several named graphs | Those graphs together. |
| Nothing | Everything the filters admitted, across all loaded graphs. |

Node size follows the number of relationships, so model hubs stand out. Clicking a node shows its full URI on the status line. Node labels are drawn at 120 nodes or fewer and predicate labels at 120 relationships or fewer; beyond that, hover a node to see its name.

## Navigating references

An object row whose value is another resource (for example `Terminal.ConductingEquipment` to `loc:_abc`) can be followed when any loaded file describes that resource. A disclosure arrow means the reference leads somewhere; no arrow means nothing loaded describes it.

References are resolved from the in-memory models, not from the rows the tree shows, so a resource excluded by filters or beyond the subject cap can still be opened. Where several files describe the same resource, opening it shows all their triples together (for example EQ name and type beside SSH state values); an identical triple stated twice is listed once.

| Gesture | Effect |
|---|---|
| Click a reference row with an arrow | Opens the target's properties underneath the row, so a chain can be traced level by level without losing the starting row. Cycles are not an issue: a row builds its children only when opened. |
| Double-click a reference row with an arrow | Jumps to the resource's own row wherever the current Group by put it (ancestors opened, row selected and scrolled into view). A double click also delivers a single click first; both steps are on the trail. |
| Double-click a reference row with no arrow | Reports that nothing loaded describes the resource and gives its full URI. A single click stays silent. |
| Click the disclosure arrow | Expands or collapses only; this is how a followed row is closed. |
| Right-click anywhere in the tree | Steps back one hop, closing what that hop opened and restoring the earlier highlight. |
| Double right-click anywhere in the tree | Unwinds the whole trace to the start. |

**References across profile files.** A CGMES export normally declares no `xml:base`, so each file resolves `#_abc` against its own location: the same Terminal is `.../EQ.xml#_abc` in the equipment file and `.../SSH.xml#_abc` in the steady-state file. A reference is therefore resolved by URI first, and any graph lacking that URI is then tried by local name (the `_abc` part). Only graphs lacking the exact URI are matched this way, and the status line names the graphs resolved into and says when a local name stood in for a URI. Beware of two unrelated datasets loaded together: they share mRIDs, so their resources would be treated as one.

A double click can report instead of jumping:

| Message | Meaning |
|---|---|
| ... has no row of its own in the tree | The resource is in the models but the tree does not list it (filtered out or past the subject cap). It is opened under the reference row instead. |
| ... is referenced, but nothing loaded describes it | No loaded file states anything about it under its URI or local name: either a dangling reference, or the describing file is not loaded. The full URI is given so you can search for it. |

In the two nested groupings the search for a resource's own row is bounded. If the bound is reached the message says the row could not be located in this grouping; Subject (flat) always finds it.

## Outputs

- The unified graph browser. Named graphs stay at the top; subjects sort alphabetically by displayed form and expand to predicates; a single-valued predicate is on one line, a repeated one becomes a node with a child per value.
- URIs are shortened with the prefixes declared in the source file. Where no prefix applies and the namespace is long enough to crowd the name (a `file:///C:/...` namespace, for instance), it is shown as `loc:`; a graph's second such namespace becomes `loc2:`, a third `loc3:`, assigned per graph in order of first appearance. Short namespaces without a prefix (such as `urn:uuid:`) are left as written. Only the display changes: **Copy value** yields the full URI and filters match it. Literals are shown quoted with language tag or datatype.
- **Copy value** puts the full URI or literal of every highlighted row on the clipboard, one per line, ready for a SPARQL query or a filter field.
- Graph or table content depending on the active view; the status bar reports scope, node and relationship counts, or table rows and columns.
- With PowsyBl prepared: an IIDM browser and manually generated interactive SVG grid diagrams. PowSyBl layout notices about a few unplaced visual cells do not affect the imported network or power flow.

## Tips and pitfalls

- The toolbar has icon buttons for **Expand selected**, **Collapse all** and **Copy value**. Expand selected opens every highlighted branch and everything below it, stopping after 1000 nodes in total; expand the remainder individually. Collapse all closes everything. Neither follows reference rows automatically: following a reference stays a deliberate click.
- Each graph shows the first 5,000 matching subjects; the infinity button toggles all. Table and SPARQL operations always use the complete in-memory graph scope.
- Set the common Base URI before loading related RDF/XML, so references and SPARQL joins resolve across profiles.
- A file that cannot be parsed does not abort the load: the others load and each failure is written to the Output window.
- The diagram is capped at 400 nodes; the line under it says when truncated. Narrow the filters or select a subject to see its neighbourhood.
- The layout is deterministic and recomputed on each redraw, so a dragged node returns to its computed place when the scope changes.
- Class grouping reads `rdf:type` from the triples the filters admitted. A predicate filter excluding `rdf:type` leaves every subject under "(no rdf:type)"; narrow class views with the subject or object filter instead.
- In the nested groupings, a resource with more than eight nested children has them grouped into class folders; fewer, or a grouping giving a single folder, lists them directly.
- References form a graph, not a tree: a resource reached from two parents appears under each, and a cycle is broken where it closes.
- A resource's own properties are listed directly when nothing is nested under it, and behind a "properties" folder when something is.
- Do not load two unrelated datasets sharing mRIDs if you rely on cross-file reference tracing.

## Related

- [[GUI-SPARQL-Query]]
- [[GUI-Convert]]
- [[GUI-RDF-Comparison]]
- [[GUI-Dataset-Comparison]]
