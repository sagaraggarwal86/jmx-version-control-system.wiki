# Configuration

Everything lives in `<JMETER_HOME>/bin/user.properties`. JVCS writes its defaults there automatically on first activation, under a `# JVCS Settings` header with inline documentation. You don't need to create or edit anything — defaults work out of the box.

All settings are also available in the [[Settings dialog|GUI Overview#settings-dialog]] (Tools > Version Control > Settings).

---

## Settings

| Setting | Property | Default | Range | Description |
|---|---|---|---|---|
| Storage Location | `scm.storage.location` | `.history` | Any valid path | Where version files are stored. Relative paths resolve from the `.jmx` file's directory. Absolute paths work too. |
| Max Retention | `scm.max.retention` | `20` | 1 – 1000 | Maximum versions kept per test plan. Oldest unpinned versions are pruned when the limit is reached. |
| Stale Lock Timeout | `scm.lock.stale.minutes` | `60` | 1 – 10080 (7 days) | Minutes before a lock is considered abandoned and eligible for automatic acquisition. |
| Auto-Checkpoint | `scm.autosave.enabled` | `false` | true/false | Enable periodic auto-checkpoints in the background. |
| Auto-Checkpoint Interval | `scm.autosave.interval.minutes` | `5` | 1 – 60 | How often auto-checkpoints fire (in minutes). Only applies when auto-checkpoint is enabled. |
| Toolbar Visible | `scm.toolbar.visible` | `true` | true/false | Show or hide the JVCS toolbar buttons. Keyboard shortcuts and the Tools menu still work when hidden. |

---

## How Settings Are Resolved

`user.properties` is the single source of truth for all settings. If a property is missing, blank, or invalid, the hardcoded default kicks in silently (with a WARN in the log).

**Max retention** has one exception: `index.json` can store a per-plan override. Resolution order: per-plan value in index.json > global value in user.properties > hardcoded default (20).

---

## Self-Healing

- Delete a property from `user.properties` → default value is used
- Delete `user.properties` entirely → `ensureDefaultsPersisted()` recreates all JVCS entries on next activation
- Set an invalid value (negative number, non-numeric string) → default value is used, warning logged

You can't break the plugin by editing the properties file. The worst that happens is you get default behavior.

---

## Editing user.properties Directly

You can edit the file by hand instead of using the Settings dialog. A few things to know:

- Backslashes in paths are escaped automatically when written through the dialog. If editing by hand on Windows, use forward slashes (`C:/my/path`) or double backslashes (`C:\\my\\path`).
- Changes to `scm.storage.location` made by hand require a JMeter restart. The Settings dialog handles live migration — hand edits don't.
- JVCS detects properties using line-anchored pattern matching, so don't put settings inside comments or append them to other lines.

---

## Storage Location

The default `.history` creates a folder next to each `.jmx` file. This keeps versions local and portable — move the `.jmx` and its `.history` folder together, and everything still works.

An absolute path stores all version histories in one central location. Useful if you want a single backup target or your test plans are in a read-only directory.

### Changing Location via Settings Dialog

The dialog offers three options when you change the path:

| Option | What happens |
|---|---|
| **Migrate** | Disposes current context, moves all files to the new path, reinitializes. Per-file error handling — partial failures are reported. |
| **Reset** | Backs up existing files to `<stem>_backup_<yyyyMMdd_HHmmss>.zip` in the parent directory, deletes originals, starts fresh at the new path. |
| **Cancel** | Reverts the field to the previous value. Nothing changes. |

### Changing Location by Hand

If you edit `scm.storage.location` directly in `user.properties`, `ensureDefaultsPersisted()` writes step-by-step manual migration instructions as comments in the file. Move the `.history` folder yourself before restarting JMeter.
