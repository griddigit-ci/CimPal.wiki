# CLI: rdfs2shacl

Generates SHACL shape files from augmented RDFS CIM profile files (as exported by cimsyntaxgen or cimcontextor). One `.ttl` shape file is written per input profile. Use it to scaffold shapes for a new profile version.

**GUI equivalent:** [[GUI-RDFS-to-SHACL]]

## Synopsis

```
java -jar CimPal-CLI.jar rdfs2shacl --rdfs-files <f1,f2,...> --output-dir <dir> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--rdfs-files <list>` | yes | none | Comma-separated RDFS profile `.rdf` files |
| `--output-dir <dir>` | yes | none | Folder for the generated `.ttl` files; created if missing |
| `--rdfs-format` | no | `2020` | `2020` (augmented RDFS with `owl:Ontology` header) or `2019` (older, without) |
| `--cims-namespace <uri>` | no | `http://iec.ch/TC57/1999/rdf-schema-extensions-19990926#` | CIMS extensions namespace |
| `--io-prefix <s>` | no | `mRID` | Local name of the IdentifiedObject mRID property |
| `--io-uri <uri>` | no | `http://iec.ch/TC57/CIM100#IdentifiedObject.mRID` | Full URI of the mRID property. For CIM16 use `http://iec.ch/TC57/2013/CIM-schema-cim16#IdentifiedObject.mRID`. |
| `--shapes-base-uri <uri>` | no | empty | Base URI of the generated shape graphs (the `owl:Ontology` subject); empty means no ontology header |
| `--shapes-namespace-prefix <s>` | no | empty | Prefix for the shapes namespace |
| `--shapes-namespace-uri <uri>` | no | empty | URI for the shapes namespace |
| `--closed-shapes` | no | off | Generate `sh:closed true` shapes (very strict) |
| `--split-datatypes` | no | off | Also write `datatype-<name>.ttl` with the datatype constraints |
| `--export-inherit-tree` | no | off | Also write `inheritance-<name>.ttl` with the class hierarchy |
| `--validate-shapes` | no | off | Run SHACL-SHACL validation on the output and print the result |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

| Flag | Key |
|---|---|
| `--rdfs-files` | `rdfsFiles` (array) |
| `--output-dir` | `outputDir` |
| `--rdfs-format` | `rdfsFormat` |
| `--cims-namespace` | `cimsNamespace` |
| `--io-prefix` | `ioPrefix` |
| `--io-uri` | `ioUri` |
| `--shapes-base-uri` | `shapesBaseUri` |
| `--shapes-namespace-prefix` | `shapesNsPrefix` |
| `--shapes-namespace-uri` | `shapesNsUri` |
| `--closed-shapes` | `closedShapes` |
| `--split-datatypes` | `splitDatatypes` |
| `--export-inherit-tree` | `exportInheritTree` |
| `--validate-shapes` | `validateShapes` |

```json
{
  "rdfsFiles": ["profiles/EQ.rdf", "profiles/TP.rdf"],
  "outputDir": "generated-shapes",
  "rdfsFormat": "2020"
}
```

## Examples

One profile:

```
java -jar CimPal-CLI.jar rdfs2shacl --rdfs-files EQ.rdf --output-dir generated
```

Several profiles, closed shapes, datatype constraints in a separate file:

```
java -jar CimPal-CLI.jar rdfs2shacl --rdfs-files EQ.rdf,TP.rdf,SV.rdf --output-dir generated \
  --closed-shapes --split-datatypes
```

CGMES 2.4 (CIM16) profile, check the generated SHACL:

```
java -jar CimPal-CLI.jar rdfs2shacl --rdfs-files EQ.rdf --output-dir generated \
  --io-uri "http://iec.ch/TC57/2013/CIM-schema-cim16#IdentifiedObject.mRID" --validate-shapes
```

## Output

For each input `<Name>.rdf`: `<Name>.ttl` (always), `datatype-<Name>.ttl` (with `--split-datatypes`), `inheritance-<Name>.ttl` (with `--export-inherit-tree`). Existing files with the same name are overwritten. Shapes cover every non-abstract class, with cardinalities from `cims:multiplicity`, `sh:datatype` from `rdfs:range`, and `sh:class` for associations.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Shapes generated |
| 2 | Bad input: no RDFS files, output folder not creatable |
| 3 | Internal error (parse or generation failure) |

## Pitfalls

- Namespaces are read from the profile's `owl:Ontology` header. For non-standard profiles set `--shapes-namespace-prefix`, `--shapes-namespace-uri` and `--cims-namespace` explicitly.
- Use `--io-uri` for CIM16/CGMES 2.4; the default is the CIM17 URI.
- `--closed-shapes` makes any undeclared property a violation.
- The output is a scaffold; refine it by hand, then tidy it with [[CLI-organize]].

## Full reference

[docs/cli/rdfs2shacl.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/rdfs2shacl.md)
