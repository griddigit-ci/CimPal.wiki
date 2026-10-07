# Settings (File menu)

The **File** menu holds settings and housekeeping: **Preferences...**, **Workspace artifacts...** and **Clear cached remote data...**. Preferences hold values that would otherwise be retyped in every tab; they are stored per user and persist between sessions.

## Preferences...

<!-- screenshot: GUI-Settings-preferences.png -->

### What it does
Opens the settings dialog. The **CIM related** tab defines the namespaces of the standard CimPal works against; set them once and every generated artefact carries consistent namespace declarations. The **Application** tab controls appearance, remembered folders and performance.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| CIM namespace (CIM related) | No | Base CIM namespace URI for classes and properties. |
| CIMS namespace (CIM related) | No | CIM syntax (`cims`) namespace URI used by the augmented RDFS vocabulary. |
| RDF namespace (CIM related) | No | The RDF namespace URI. |
| IO prefix / URI (CIM related) | No | Namespace declaring `IdentifiedObject`, used when generating mRID-related constraints. |
| EU prefix / URI (CIM related) | No | European extension namespace. |
| Other prefix / URI (CIM related) | No | A further custom extension namespace. |
| Clear remembered locations (Application > Remembered locations) | No | Forgets every remembered field value and dialog folder after confirmation; the label shows how many are remembered. Nothing on disk is touched: path fields start empty and dialogs open in your home folder. |
| Theme (Application > Themes) | No | One of ten themes: Minimalist White, Nordic Light, Solarized Light, Sepia (Warm Paper) (light); Sleek Dark Mode, Material Dark, Dracula, Solarized Dark (dark); High-contrast Cyberpunk, High Contrast Black (accessibility). Dracula is the default on a fresh install; an existing choice is kept. Applied immediately as a preview. |
| RDF loading and conversion performance (Application) | No | **Balanced** (default) uses up to four workers for independent Visualise parsing and multi-file Convert jobs. **High performance** uses all processors except one; use it for large batches with enough memory, though the desktop may become less responsive. |

### Outputs
- **OK** saves the values and closes the dialog. They become the defaults for tabs offering *Apply default namespace* and *Apply default base URI*.
- **Default** restores shipped defaults and also forgets remembered locations.
- **Cancel** discards changes, including reverting a previewed theme.

### Tips
- Each path field and each file or folder dialog is remembered separately, so fields come back filled in and dialogs reopen where they were last used. A field's Reset button forgets its remembered path. A deleted remembered folder falls back to the nearest existing folder; a missing file leaves the field empty. Fields showing a list of several files cannot be restored, but their dialogs still remember the folder.
- A theme change applies to open and future windows; if the Help window is open, close and reopen it to repaint.

## Workspace artifacts...

<!-- screenshot: GUI-Settings-workspace-artifacts.png -->

### What it does
Shows an inventory of the RDF graphs CimPal currently holds in its workspace, either loaded in memory or stored locally in a TDB2 store for later sessions. Each entry shows the artifact type, name and whether it is in memory, stored or both (with triple count); a tooltip gives owner, state and recorded sources.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Artifact checkboxes | For most actions | Select the graphs an action applies to. |

### Outputs
The dialog toolbar offers:
- **Refresh**: re-reads the inventory.
- **Check all / Uncheck all**: toggles every listed graph.
- **Release (minus)**: releases checked in-memory artifacts from memory; source files are untouched.
- **Clear memory (x)**: after confirmation, releases all workspace graphs from memory; source files are untouched.
- **Store**: persists checked in-memory graphs for a later session and reports the store path.
- **Restore**: loads all persisted graphs back into memory.
- **Forget**: after confirmation, deletes the persisted copies of checked graphs, leaving memory and source files unchanged.
- **Clear store**: after confirmation, deletes all persisted workspace graphs; memory and source files remain.

### Tips
- If nothing is loaded or stored the dialog says so; load model files or use Restore.

## Clear cached remote data...

### What it does
Empties the two folders where CimPal keeps files downloaded from the web: remote SHACL constraint files (including their `owl:imports`) and remote XML inputs named by a mapping CSV. This is not part of normal use: every cached file is revalidated against the server before reuse, so upstream edits are picked up automatically. Use it only for a corrupt or truncated cached file, or a server that serves changed content under an unchanged validator. The only cost is downloading the files again.

### Inputs
| Field | Required | Meaning |
|---|---|---|
| Confirmation dialog | Yes | Reports how many files are cached and lists the exact folders to be emptied. Cancel leaves everything in place. |

### Outputs
- The cache folders are emptied and the number of deleted files reported. A file that cannot be deleted (for example held open by another program) is named in the message and the rest are still removed.
- Nothing else is touched: local constraint files, models, reports, preferences and remembered locations are unaffected.

### Tips
- The folders live in CimPal's per-user data directory (`%LOCALAPPDATA%\CimPal` on Windows, `~/.cimpal` elsewhere): `shapes-cache` for constraints and `remote-xml-cache` for XML inputs. Each cached file has a small `.meta` file with the server's ETag, which lets the next run ask whether it changed.

## Related
- [[GUI-SHACL-Validation]]
- [[GUI-Tools-Top-Level]]
- [[GUI-Automation-Integration]]
