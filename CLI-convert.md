# CLI: convert

Converts RDF files between RDF/XML, Turtle and JSON-LD, optionally merging several files into one (model union), with CGMES-specific RDF/XML serialisation and deterministic sorting. Use it to turn instance files or profiles into git-friendly Turtle, or to write canonical CGMES RDF/XML.

**GUI equivalent:** [[GUI-Convert]]

## Synopsis

```
java -jar CimPal-CLI.jar convert --input <file> --output <file> [options]
java -jar CimPal-CLI.jar convert --input-files <f1,f2,...> --output <file> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--input <file>` | one of `--input` / `--input-files` | none | Single source file |
| `--input-files <list>` | one of the two | none | Comma-separated files merged into one graph before writing |
| `--output <file>` | yes | none | Output file; its extension picks the target format unless `--target-format` is set |
| `--source-format` | no | from input extension | `RDFXML`, `TURTLE`, `JSONLD` |
| `--target-format` | no | from output extension | `RDFXML`, `TURTLE`, `JSONLD` |
| `--xml-base <uri>` | no | none | Base URI that relative identifiers (`rdf:ID`, `rdf:about="#..."`) resolve against; declared as `xml:base` in RDF/XML and `BASE` in Turtle |
| `--rdf-format` | no | `RDFXML_PLAIN` | RDF/XML flavour when the target is RDF/XML: `RDFXML_PLAIN`, `RDFXML_ABBREV`, `RDFXML_PRETTY`, `CIMXML`, `RDFS_CIMXML` |
| `--sort` | no | off | Sort triples for deterministic, diffable output |
| `--sort-by-prefix` | no | off | Sort by namespace prefix (only with `--sort`) |
| `--strip-prefixes` | no | off | Drop namespace prefix declarations |
| `--dry-run` | no | off | Print the resolved configuration and exit |

Extension detection: `.xml` and `.rdf` are RDF/XML, `.ttl` is Turtle, `.jsonld` is JSON-LD.

## Config-file keys

| Flag | Key |
|---|---|
| `--input` | `input` |
| `--input-files` | `inputFiles` (array) |
| `--output` | `output` |
| `--source-format` | `sourceFormat` |
| `--target-format` | `targetFormat` |
| `--xml-base` | `xmlBase` |
| `--rdf-format` | `rdfFormat` |
| `--sort` | `sort` |
| `--sort-by-prefix` | `sortByPrefix` |
| `--strip-prefixes` | `stripPrefixes` |

```json
{
  "input": "EQ.xml",
  "output": "EQ.ttl",
  "xmlBase": "http://iec.ch/TC57/CIM100",
  "sort": true
}
```

## Examples

RDF/XML to sorted Turtle:

```
java -jar CimPal-CLI.jar convert --input EQ.xml --output EQ.ttl --sort
```

Turtle to canonical CGMES RDF/XML (`FullModel` header first):

```
java -jar CimPal-CLI.jar convert --input EQ.ttl --output EQ.xml \
  --target-format RDFXML --rdf-format CIMXML --xml-base http://iec.ch/TC57/CIM100
```

Merge an instance set into one Turtle file:

```
java -jar CimPal-CLI.jar convert --input-files EQ.xml,TP.xml,SV.xml --output merged.ttl --xml-base http://iec.ch/TC57/CIM100
```

## RDF/XML flavours

| Value | Use |
|---|---|
| `RDFXML_PLAIN` | Standard Jena RDF/XML (default) |
| `RDFXML_ABBREV` | Jena abbreviated RDF/XML |
| `RDFXML_PRETTY` | Jena pretty-printed RDF/XML |
| `CIMXML` | CIM style (IEC 61970-552), for CGMES instance data; custom CimPal writer |
| `RDFS_CIMXML` | RDFS style (IEC 61970-501), for profile files; custom CimPal writer |

## Output

A single file at `--output`. Nothing on stdout; messages go to stderr.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Converted |
| 2 | Bad input: missing file, neither input option given, no output |
| 3 | Internal error (parse or write failure) |

## Pitfalls

- Give either `--input` or `--input-files`, not both.
- Without `--xml-base`, CGMES relative identifiers stay relative to the document. A merge of several files then writes full `file:` IRIs, and JSON-LD output always writes full IRIs, so set `--xml-base` for those cases.
- Use `--sort` for files you commit to git; otherwise triple order can change between runs.
- `--rdf-format` only matters when the target is RDF/XML.

## Full reference

[docs/cli/convert.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/convert.md)
