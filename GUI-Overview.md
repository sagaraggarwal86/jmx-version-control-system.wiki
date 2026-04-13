# GUI Overview

JVCS adds three things to JMeter's interface: toolbar buttons, a bottom panel for version history, and a submenu under Tools. Everything is purely additive — if the plugin can't install a UI component (reflection failure, different JMeter version), JMeter keeps working normally.

---

## Toolbar

Five buttons inserted into JMeter's main toolbar, sized and styled to match the native buttons:

| Button | Tooltip | Shortcut | What it does |
|---|---|---|---|
| **C** | Save Checkpoint (Ctrl+K) | Ctrl+K | Opens the checkpoint dialog |
| **H** | Show History (Ctrl+H) | Ctrl+H | Toggles the history panel |
| **I** | *(varies)* | — | Dirty state indicator (green/amber/red) |
| **L** | *(varies)* | — | Lock status and actions |
| **D** | Delete Versions | — | Deletes selected versions from the history panel |

Toolbar visibility can be toggled off in [[Configuration|Configuration]]. The buttons disappear, but the keyboard shortcuts and Tools menu still work.

---

## Version History Panel

A dockable panel at the bottom of JMeter's main window. Toggle it with Ctrl+H or the H button. It opens at roughly 30% of the window height.

### Header Bar

Shows at a glance:
- **Title** — "Version History (Ctrl+H)"
- **Version count** — how many versions exist
- **Storage size** — total disk usage (formatted as B, KB, or MB)
- **Dirty indicator** — "Modified since vN" when you have unsaved changes
- **Retention status** — turns red at capacity

### Table Columns

| Column | What it shows |
|---|---|
| ☐ (checkbox) | Select for deletion. Header checkbox toggles select-all. Disabled for the latest version and frozen versions. |
| # | Version number |
| Trigger | Color-coded: CHECKPOINT (purple), AUTO_CHECKPOINT (blue), RESTORE (orange) |
| Timestamp | Relative time ("3m ago") with full timestamp in tooltip |
| Note | User note. Double-click to edit (500 character limit). Latest version shows "Current version". |
| Actions | Three buttons: Restore, Freeze/Unfreeze, Export |

### Action Buttons

**Restore** — Rolls back to that version. Disabled for the latest row and missing snapshot files. Shows a confirmation dialog before proceeding. See [[How It Works#restore]].

**Freeze / Unfreeze** — Toggle. Green "Freeze" button turns into red "Unfreeze" when active. Disabled for the latest version. Frozen rows render in bold across all columns. See [[How It Works#freezing-pinning]].

**Export** — Saves the snapshot as a `.jmx` file wherever you want. Default filename: `<jmx-name>_v<N>.jmx`. Disabled for missing snapshot files.

### Delete

Select versions using the checkboxes (or the header checkbox for select-all), then click the **D** toolbar button or use the menu. A confirmation dialog tells you exactly how many versions will be deleted. The latest version and frozen versions are always skipped — if you selected any, the dialog tells you how many were excluded and why.

### Legend Bar

At the bottom of the panel:
- **CHECKPOINT** = Manual (Ctrl+K)
- **AUTO_CHECKPOINT** = Periodic (*N*m) or Disabled
- **RESTORE** = Pre-restore backup

### Retention Warning

When you're at max capacity, a bold red banner appears:
- *"At limit. Next checkpoint will replace oldest version."* — pruning will happen on next save
- *"At limit. All versions frozen."* — pruning is blocked, nothing can be deleted automatically

---

## Checkpoint Dialog

Opened via Ctrl+K, toolbar C, or Tools > Version Control > Save Checkpoint.

Two fields:
- **Note** — optional free text, max 500 characters. Leave blank if you don't need one.
- **Freeze this version** — checkbox, unchecked by default. Freezes the checkpoint immediately so it's exempt from retention pruning.

If you're at capacity and all versions are frozen (nothing can be pruned), the checkpoint is blocked with a message directing you to increase retention or unfreeze a version.

---

## Tools Menu

**Tools > Version Control** submenu:

| Item | Shortcut | Description |
|---|---|---|
| Show History | Ctrl+H | Toggle the history panel |
| Save Checkpoint | Ctrl+K | Open the checkpoint dialog |
| Delete Versions | — | Delete selected versions |
| Lock | — | Lock status and management |
| *(separator)* | | |
| Settings | — | Open the settings dialog |
| About | — | Plugin version and info |

---

## Settings Dialog

Access via Tools > Version Control > Settings. See [[Configuration]] for all available settings.

Three buttons at the bottom: **Reset to Defaults** (left side), **OK** and **Cancel** (right side). Escape key dismisses.

Changing the storage location triggers a three-option dialog:

| Option | What happens |
|---|---|
| **Migrate** | Moves all version files to the new location |
| **Reset** | Backs up old files to a timestamped zip, starts fresh |
| **Cancel** | Reverts the change |

Reducing retention below the current version count triggers a confirmation showing exactly how many versions will be deleted. Retention can't go below `frozen count + 1`.
