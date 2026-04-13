# Storage and Files

JVCS stores everything on local disk, organized per test plan. No databases, no remote services, no hidden state outside the storage folder.

---

## Folder Structure

```
my-test-plan.jmx                    ← your working file
.history/                            ← storage root (configurable)
  my-test-plan/                      ← one subfolder per test plan
    index.json                       ← version metadata
    .lock                            ← concurrency guard
    audit.log                        ← action history
    my-test-plan_001.jmxv            ← version snapshots
    my-test-plan_002.jmxv
    ...
```

The subfolder name matches the `.jmx` filename (without extension). Inside it, everything JVCS needs to track that test plan's history.

---

## index.json

The metadata file for each test plan's version history.

```json
{
  "schemaVersion": 1,
  "maxRetention": 20,
  "storageLocation": ".history",
  "versions": [
    {
      "versionNumber": 1,
      "trigger": "CHECKPOINT",
      "timestamp": "2025-01-15T10:30:00Z",
      "note": "Initial version",
      "checksum": "sha256:abc123..."
    }
  ],
  "pinnedVersions": [1]
}
```

Key details:
- **schemaVersion** is validated on load. If it's not `1`, JVCS logs a warning.
- **storageLocation** is a record of where files were stored — it's not used for path resolution. `user.properties` is the source of truth for that.
- **versions** is an ordered list. Mutation only happens through explicit methods — `getVersions()` returns an unmodifiable view.
- **pinnedVersions** tracks which version numbers are frozen.

If `index.json` can't be parsed, JVCS renames it to `.bak` and rebuilds from the `.jmxv` filenames on disk.

All writes use temp file + atomic move. The file is never left in a half-written state.

---

## .lock

A JSON file that prevents concurrent writes from multiple JMeter instances.

```json
{
  "pid": 12345,
  "hostname": "my-machine",
  "timestamp": "2025-01-15T10:30:00Z",
  "jmeterVersion": "5.6.3"
}
```

Ownership is determined by matching both `hostname` and `pid` — not PID alone. This prevents false ownership matches when two machines share a network drive.

The timestamp is checked against the stale lock timeout (default: 60 minutes). If a lock looks stale, JVCS tries a polite acquisition.

---

## audit.log

A JSON-lines file (one JSON object per line) that records every action taken on the version history.

```
{"action":"CHECKPOINT","versionNumber":1,"timestamp":"2025-01-15T10:30:00Z",...}
{"action":"AUTO_CHECKPOINT","versionNumber":2,"timestamp":"2025-01-15T10:35:00Z",...}
{"action":"RESTORE","versionNumber":3,"timestamp":"2025-01-15T11:00:00Z",...}
```

When the file reaches 1MB, it rotates to `audit.log.1`. Only one backup is kept — this isn't meant to be a permanent archive, just a recent activity trace for debugging.

Actions logged: CHECKPOINT, AUTO_CHECKPOINT, RESTORE, DELETE, RETENTION_PRUNE, PIN, UNPIN, EXPORT, FORCE_RELEASE_LOCK, STORAGE_MIGRATE, STORAGE_RESET.

---

## .jmxv Files

Version snapshots. Each one is a binary copy of the `.jmx` file at the time it was saved.

Naming convention: `<stem>_NNN.jmxv`

- `<stem>` comes from the `.jmx` filename (without extension)
- `NNN` is the version number, zero-padded to at least 3 digits (`001`, `002`, ... `999`, `1000`, `1001`, ...)
- Padding self-extends at version 1000 and beyond — no rollover issues

`FileOperations.extractStem()` is the single source of truth for parsing the stem from a filename.

---

## Atomic Writes

Every file write in JVCS — index.json, lock file, snapshots — follows the same pattern:

1. Write to a temporary file in the same directory
2. Move the temp file to the target path using `Files.move(ATOMIC_MOVE)`

This means files are never left in a partially written state. If the move fails (disk full, permissions), the original file is untouched.

---

## What's Safe to Delete

| Path | Safe to delete? | What happens |
|---|---|---|
| `.history/<plan>/` folder | Yes | All version history for that test plan is gone. JVCS starts fresh on next save. |
| Individual `.jmxv` files | Sort of | JVCS detects missing files on refresh, disables Restore/Export for those entries. Delete the orphaned index entry to clean up. |
| `index.json` | Yes | Rebuilt from `.jmxv` filenames on next load. Some metadata (notes, pin status) is lost. |
| `.lock` | Yes | Clears the lock. Same as force-releasing. |
| `audit.log` | Yes | History is gone but nothing breaks. |
| Entire `.history/` folder | Yes | All history for all plans in that directory is gone. Fresh start. |

Your `.jmx` files are never inside the storage folder. JVCS only reads from them — never writes to them directly (restores write to a temp file first, then move).
