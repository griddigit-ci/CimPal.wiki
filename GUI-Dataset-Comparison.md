# Dataset Comparison

Dataset Comparison compares two CGMES instance datasets object by object and property by property, so you can pin down a regression in a model export or the effect of a change in a source system. It understands the CGMES profile split: the volatile parts of a model (topology, state variables, diagram layout) can be excluded, and there is a dedicated mode for comparing power flow solutions (State Variables), where matching by ConnectivityNode instead of Terminal is often the only way to align two models. When a full comparison would be too large to read, it can report instance counts per class instead.

## Where to find it

Tab **Dataset Operations ▸ Comparison**.

<!-- screenshot: GUI-Dataset-Comparison.png -->

## How to use it

1. Select **File A** and **File B**: XML profile files or ZIP archives containing several profile XMLs.
2. Choose the **Profile version** of the data. The **Base namespace** is detected automatically when the files are loaded; correct it if needed.
3. Choose a **Datatype map** (built-in, or browse for a custom one).
4. Tick the exclusions and modes you need (non-persistent classes, SV options).
5. Tick the output options you want.
6. Run the comparison.

## Inputs

| Field | Required | Meaning |
|---|---|---|
| File A | Yes | First CGMES instance data file (XML, or ZIP with several profile XMLs). |
| File B | Yes | Second file, compared against File A. |
| Profile version | Yes | CGMES version of the data; determines which CIM namespaces are expected. |
| Base namespace | No | Base XML namespace of the instance data. Detected automatically on load. |
| Datatype map | No | Datatype mapping used to validate property values during comparison. Pick a built-in map or browse for a custom one. |
| Ignore non-persistent (TP, SV, DL) | No | Checkboxes that exclude TP topology classes, SV state variables (voltages, flows) and DL diagram layout. |
| Compare only SV profile | No | Restricts the comparison to State Variables data. |
| Rely on ConnectivityNodes | No | Matches topology through ConnectivityNodes rather than Terminals. |
| Compare only count | No | Counts instances per class instead of doing a full comparison. |
| Solution overview | No | Summary statistics across all profiles. |
| Show details | No | Lists per-object differences. |
| Compare Diff | No | Shows only the differences. |
| Compare single files | No | Compares individual profile files rather than the assembled model. |

## Outputs

- A modal **Comparison Instance data result** window listing per-object differences when **Show details** is selected.
- Class-count and solution-overview results written to the Output window.
- The message "The two models are identical." when no difference is found.

## Tips and pitfalls

- To compare two power flow results, combine **Compare only SV profile** with **Rely on ConnectivityNodes**.
- Exclude TP, SV and DL when you only care about the persistent equipment data.
- Use **Compare only count** first on very large models to see where the differences are concentrated.

## Related

- [[CLI-compare-instances]] for the command-line equivalent
- [[GUI-Generate-Instance-Data]]
- [[GUI-Task-Wizard]]
