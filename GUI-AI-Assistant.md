# AI Assistant

The AI Assistant is an optional, local-first helper for CIM, CGMES, RDF, SHACL and SPARQL work. It connects only to the Ollama address configured at the top of the tab; CimPal does not send the selected model, validation data or your question to a cloud model. The assistant produces proposals for review. It never changes a model or runs a repair automatically.

## Where to find it

Tab **Dataset Operations ▸ AI Assistant**. Settings are in **File ▸ Preferences ▸ AI Assistant**.

<!-- screenshot: GUI-AI-Assistant.png -->

## How to use it

Before you begin:

1. Install and start Ollama on the same computer.
2. Pull a model, for example `ollama pull qwen3:1.7b`.
3. In the tab, use **Check connection**. The model list is filled from the local Ollama server.
4. Choose a response length: **Fast**, **Normal** or **Complete**. These are named profiles whose token limits you can change in **File ▸ Preferences ▸ AI Assistant**.

Then pick a task:

| Task | What it does |
|---|---|
| Ask CimPal | Answers a general CIM/CGMES/RDF/SHACL/SPARQL question. |
| Draft SHACL | Creates a proposed Turtle SHACL shapes graph. **Verify draft locally** parses it; **Test SHACL on selected model** runs it in memory against the files selected in the SPARQL tab. |
| Draft SPARQL | Creates one read-only SELECT query. **Run & revise SELECT** executes it locally and asks the model to revise it using the local result. **Use in SPARQL tab** transfers the reviewed query to the normal SPARQL workflow. |
| Draft SPARQL repair | Creates a narrow, review-only SPARQL Update proposal. **Preview repair locally** reports its effect without changing files. Save it as `.ru`, or transfer it to the SPARQL tab for explicit review, confirmation and output-file selection. |
| Explain validation report | After **Choose validation report...**, explains a selected local SHACL report. The **Validation problem** list can narrow the explanation to one reported finding. |
| Use selected model summary | Adds a compact, local summary of the files selected in the SPARQL tab (observed namespaces, types, predicates). Improves grounding but may increase response time. |

## Inputs

| Field | Required | Meaning |
|---|---|---|
| Ollama address | Yes | Address of the local Ollama server, configured at the top of the tab. |
| Model | Yes | Model chosen from the list read from Ollama. |
| Response length | Yes | Fast, Normal or Complete; token limits editable in Preferences. |
| Task | Yes | One of the tasks above. |
| Question / prompt | Yes | What you want answered or drafted. |
| Validation report | Only for Explain validation report | A local SHACL report in Turtle (see below). |
| Use selected model summary | No | Adds a local summary of the selected SPARQL-tab files to the prompt. |

## Validation reports

In [[GUI-SHACL-Validation]], tick **Also save each validation report as Turtle (.ttl)** before running any workflow. Each report can then be selected in the AI Assistant, and an explanation or repair proposal can focus on an individual violation.

## Knowledge sources and privacy

Configure knowledge sources in **File ▸ Preferences ▸ AI Assistant**. Add one local folder, public URL, or public GitHub repository URL (optionally followed by `#branch`) per line.

- Local folders are searched on the computer.
- GitHub sources are shallow-cloned into CimPal's local cache; public URLs are cached as public reference material.
- Enable remote sources, and use **Refresh remote sources now** when wanted. **Refresh at application start** checks them when CimPal opens.
- Neither private model data nor your request is sent to those sources.

## Outputs

- Text answers, draft SHACL (Turtle), draft SELECT queries and review-only SPARQL Update proposals (saveable as `.ru`).
- Local verification or test results for drafts.

## Tips and pitfalls

- Review is required. Generated SHACL, SPARQL and repair text can be wrong for a particular profile or model. Verify and test drafts first.
- Read-only SELECT queries are the only assistant-generated operations that can be executed as part of the assisted revision flow. Updates require the normal SPARQL confirmation and save workflow.
- If the model list is empty, check that Ollama is running and that you pulled a model, then use Check connection again.

## Related

- [[GUI-SHACL-Validation]]
- [[CLI-sparql]]
- [[CLI-mcp]]
