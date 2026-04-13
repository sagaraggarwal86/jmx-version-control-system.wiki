# How It Works

JVCS sits between you and JMeter's save mechanism. Every time you save, it hooks in after the native save completes and stores a copy of your test plan. The whole thing runs inside a `try-catch(Throwable)` — if anything goes wrong with the plugin, your normal save still works. JMeter is never blocked.

---

## Snapshots

A snapshot is a binary copy of your `.jmx` file at the moment it was saved. Each snapshot gets a version number that only ever goes up — even if you delete old versions or retention prunes them, the numbers never reset or get reused.

There are three types:

| Trigger | When | Deduplication |
|---|---|---|
| **CHECKPOINT** | You manually create one (Ctrl+K or toolbar C) | Always created, even if nothing changed |
| **AUTO_CHECKPOINT** | Periodic auto-save fires (if enabled) | Skipped if SHA-256 checksum matches the previous version |
| **RESTORE** | You restore an older version | Always created — captures your current state before the rollback |

Manual checkpoints always create a snapshot because you asked for one. Auto-checkpoints skip duplicates to avoid filling your history with identical copies when you haven't changed anything. Restore snapshots always create because you're about to overwrite the current file and need a safety net.

The SHA-256 checksum is computed outside the synchronized block, so it never holds a lock during disk I/O.

---

## Restore

Restoring is append-only — it never deletes history. Here's what happens when you restore version 5:

1. Your current file is saved as a new snapshot (RESTORE trigger, note: "Replaced by v5")
2. Version 5's snapshot is copied over your working `.jmx` file
3. JMeter reloads the file
4. The dirty tracker resets

You can always get back to where you were before the restore, because step 1 captured it. If retention pruning kicks in after the restore snapshot, the target version's file is copied to a temp location first so it survives the prune.

---

## Retention

Each test plan has a maximum number of versions it keeps (default: 20). When a new snapshot pushes you over the limit, the oldest unpinned version is deleted. FIFO — first in, first out.

Rules:
- The latest version is never pruned
- Frozen (pinned) versions are never pruned
- If a file can't be deleted from disk, its index entry is kept too — JVCS won't let the index and disk get out of sync
- Version numbers don't change when versions are pruned

When you're at capacity and all non-latest versions are frozen, the history panel shows a red warning banner. At that point, every new save replaces the oldest unfrozen version — or if there are none, JVCS can't prune at all.

You can reduce retention in Settings, but not below `frozen count + 1`. The latest version always has to fit.

---

## Freezing (Pinning)

Freeze a version to protect it from retention pruning and bulk deletion. Useful for marking known-good states you want to keep around.

- Click the **Freeze** button in the actions column of the history panel, or check the "Freeze this version" checkbox when creating a manual checkpoint
- Frozen rows appear in bold in the history table
- To unfreeze, click the same button again (it toggles to **Unfreeze**)
- The latest version can't be frozen — it's already protected

Freezing too many versions can block retention pruning entirely. If every version except the latest is frozen, JVCS warns you.

---

## Locking

JVCS uses an application-level lock file to prevent two JMeter instances from writing to the same version history at the same time.

The lock stores the hostname, process ID (PID), and a timestamp. Ownership is verified by matching both hostname and PID — not just PID alone, which would give false matches if two machines share a network drive.

What happens when you open a test plan:
- Lock available → acquired silently, full read/write access
- Lock held by another instance → read-only mode. A dialog shows who holds it (hostname, PID, since when)
- Lock looks stale (older than the stale timeout, default 60 minutes) → polite acquisition attempted

The **L** toolbar button reflects the current state and lets you interact with the lock:

| State | Button behavior |
|---|---|
| You hold the lock | Shows "Lock active" |
| Read-only (someone else holds it) | Shows lock details, offers to force-release |
| No context loaded | Shows "No active context" |

Force release shows a confirmation warning about potential corruption. A JVM shutdown hook releases your own lock automatically when JMeter exits.

---

## Dirty Tracking

The **I** toolbar button shows whether you have unsaved changes:

| Color | Meaning |
|---|---|
| Green | Clean — file matches the last snapshot |
| Amber | Dirty — you've changed something since last save |
| Red | Read-only mode — another instance holds the lock |

The dirty state is determined by comparing the current file's SHA-256 checksum against the last saved version. The initial checksum is computed lazily (deferred from context creation to `initialize()`) to avoid blocking the UI thread.

---

## Self-Healing

If `index.json` gets corrupted or can't be parsed, JVCS renames it to `.bak` and rebuilds the index from the `.jmxv` filenames on disk. Version numbers are extracted from the filenames, so the rebuilt history is as complete as possible.

If a snapshot file goes missing but its entry still exists in the index, JVCS detects it on refresh, disables the Restore and Export buttons for that entry, and shows a tooltip explaining why. Deleting the orphaned entry cleans it up.

If `user.properties` gets deleted or entries are removed, all settings self-heal to their defaults on next plugin activation.

---

## Audit Log

Every action is recorded in `audit.log` inside the version storage folder. JSON-lines format, one entry per line. When the file hits 1MB, it rotates to `audit.log.1` (single backup).

Actions logged: CHECKPOINT, AUTO_CHECKPOINT, RESTORE, DELETE, RETENTION_PRUNE, PIN, UNPIN, EXPORT, FORCE_RELEASE_LOCK, STORAGE_MIGRATE, STORAGE_RESET.
