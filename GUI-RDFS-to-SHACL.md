# RDFS to SHACL

This is CimPal's primary function: it turns an RDFS profile definition into an executable SHACL shapes graph. Load one or more profile RDFS files, pick the profiles to process from the tree, decide how associations, inheritance, abstract classes and cross-profile references are constrained, and CimPal writes a Turtle shapes file per profile. Because the shapes are derived from the profile rather than written by hand, the constraint set cannot drift away from the profile it enforces. Use it whenever you need a constraint release for a new or updated profile. The tab can also produce optional companions: a datatype map for later instance-data validation, a datatypes-only shapes file and the class inheritance tree.

## Where to find it

Main window, tab **SHACL Generation > RDFS to SHACL**.

<!-- screenshot: GUI-RDFS-to-SHACL-main.png -->

## How to use it

1. Click **Load RDFS profiles** and select one or more profile files (`.rdf`). The **Profiles** tree is populated and the option controls are enabled.
2. Select the profiles to generate shapes for in the tree. With nothing selected the run stops with "Error - no profile selected".
3. Choose **RDFS format** and **Profile(s) version** to match the loaded files.
4. Set the shapes namespace (prefix and URI), base URI and optional `owl:imports` list. Tick **Apply default namespace** / **Apply default base URI** to take them from Preferences.
5. To give a single profile its own namespace, select it in the tree, edit the fields and press **Apply**.
6. Choose **Save datatypes map** and tick the generation options you need (see the table).
7. Run the conversion. You are asked for an output folder, and for a datatype-map location when **Per profile** is chosen.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Load RDFS profiles | Yes | One or more profile RDFS files (`.rdf`). Loading populates the Profiles tree. |
| Profiles tree | Yes | Profiles to generate shapes for. |
| Save datatypes map | No | *No map; No save* skips it. *All profiles in one map* writes one map covering all loaded profiles. *Per profile* prompts for a location after each profile's shapes are created. The map is later used to validate instance data against shape graphs. |
| Profile(s) version | Yes | CGMES/CIM version of the profiles. Affects how namespaces, datatypes and profile relationships are resolved. Choose the version the profiles were made for. |
| Shapes namespace | No | Prefix (short Turtle alias such as `cim-sh`) and the full URI it expands to. "Apply default namespace" uses the Preferences value. |
| Shapes base URI | No | Base IRI of the generated shapes graph. "Apply default base URI" uses the Preferences value. |
| Shapes owl:imports URIs | No | Comma-separated URIs written as `owl:imports` in the header, declaring imported ontologies or shape libraries. |
| RDFS format | Yes | *RDFS (augmented, v2020)* is the current CimSyntaxGen format; *RDFS (augmented, v2019)* the older one; *Merged OWL CIMTool* is not yet supported and is rejected with an explicit message. |
| Generate shapes for local properties of concrete and abstract classes | No | No inheritance tracing: property shapes only for properties defined directly on each class. |
| Export inheritance tree | No | Adds the class hierarchy, saved as a separate model. |
| Use sh:in for association value type constraint | No | When an association allows several value types, generates `sh:in` with a list of all allowed classes instead of `sh:class` and `sh:or`. |
| Use sh:class ... in case value type is one class only | No | If only one value type is allowed, uses the simpler `sh:class` instead of `sh:in`. |
| Exclude IdentifiedObject.mRID for Description stereotypes | No | Omits the mRID constraint for classes with the CIM Description stereotype (not individually identifiable). |
| Consider related profiles for cross profile value type shapes | No | When an association target is defined in another profile, uses that profile's shapes for the value type constraint. Ticking prompts for the related profile file set; a 2nd and 3rd set can be added the same way. |
| Ignore namespace if class not found in base profile | No | Falls back to matching by class local name when the full namespace match fails in the related profile. |
| Create constraints for checking multiplicity of inverse association's end | No | Generates `sh:minCount` / `sh:maxCount` for the inverse end of bidirectional associations. |
| Create constraints for checking presence of additional properties | No | Closed-world constraints that flag any instance property not defined in the profile. |
| Create sh:Info constraints to count number of classes | No | Informational shapes reporting the instance count of each class. The namespace type decides whether they use the profile's own namespace or the custom prefix and URI next to it. |
| Treat URI datatype as rdf:resource | No | Maps properties typed as URI to `rdf:resource` references rather than `xsd:anyURI` literals. |
| Skip value type checks for associations to nc:PropertyReference | No | Suppresses value type constraints for associations targeting `nc:PropertyReference`. |
| Validate generated SHACL shapes | No | Runs SHACL-on-SHACL validation on the output to check the shapes are themselves conformant. |
| Generate separate SHACL shapes for datatypes validation | No | Writes an additional file with only the datatype validation shapes. |
| Apply | No | Applies the namespace prefix, namespace URI and base URI in the fields to the single profile selected in the tree, so profiles can carry different namespaces. |

## Outputs

- One SHACL shapes file (Turtle) per selected profile, in the output folder you choose after generation.
- A datatypes-only shapes file per profile (name prefixed `datatype-`) when the separate-datatype option is ticked.
- An inheritance model file when **Export inheritance tree** is ticked.
- A datatype map (`.properties`) according to **Save datatypes map**.
- SHACL-on-SHACL validation reports in the Output window when validation is enabled.

## Tips and pitfalls

- Pick the **Profile(s) version** carefully; a wrong version changes how namespaces and datatypes resolve.
- Do not load Merged OWL (CIMTool) files; they are rejected.
- Cross-profile value type shapes only work if you supply the related profile set when prompted.
- Keep the generated datatype map: instance-data validation needs it to type literals correctly.

## Related

- [[CLI-rdfs2shacl]] for the command-line equivalent
- [[GUI-Constraints-Operations]] for modifying, splitting and testing the generated constraints
- [[GUI-RDFS-Union]] for composing profiles before generation
