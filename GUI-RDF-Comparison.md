# RDF Comparison

Compares two RDFS profile definitions, typically two releases of the same profile, and reports the semantic differences: classes and properties added or removed, changed multiplicities, changed datatypes and value types. It answers "what actually changed in this release?" without reading a textual diff of two large RDF files, and it works across a namespace change so a version bump does not look like a wholesale rewrite.

## Where to find it

Main window, tab **RDF Operations > Comparison**.

<!-- screenshot: GUI-RDF-Comparison-main.png -->

## How to use it

1. Select **Model A** (the first file).
2. Select **Model B** (the file to compare against).
3. Choose the **Scope / RDFS format** that matches your files.
4. Optionally tick **Same CIM namespace** and/or **Profile namespace** (with a prefix) to ignore namespace-only differences.
5. Run the comparison. A modal result window opens.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Model A | Yes | First model: RDF/XML (`.xml`, `.rdf`), Turtle (`.ttl`) or a ZIP archive of model files. |
| Model B | Yes | Second model, compared against Model A. |
| Scope / RDFS format | Yes | Version/format of the RDFS profile describing the models: *RDFS (augmented) by CimSyntaxGen*, *RDFS (augmented) by CimSyntaxGen with CIMTool*, or *Universal method incl. SHACL Shapes* (which also compares SHACL shape graphs). |
| Same CIM namespace | No | Treats both models as using the same CIM base namespace even if the actual URIs differ slightly (for example a version suffix). |
| Profile namespace | No | Ignores differences in the profile/ontology namespace URI and normalises comparisons using the prefix you give. |

## Outputs

- A modal **Comparison RDFS profiles** window listing the differences, with the two compared file names as column headings.
- If nothing differs beyond the namespace: the message "The two models are identical if the CIM namespace would be the same."
- An error message if a file has no header and its profile namespace prefix is not declared.

## Tips and pitfalls

- If a file has no ontology header, declare the profile namespace prefix, otherwise the comparison reports an error.
- Use the namespace options when comparing releases with different version suffixes, to avoid noise.
- This tab compares profiles. For instance data see the comparison under Dataset Operations.

## Related

- [[CLI-compare]] for the command-line equivalent
- [[CLI-compare-instances]] for instance data comparison
- [[GUI-Dataset-Comparison]]
- [[GUI-RDFS-Union]]
