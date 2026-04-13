# FAQ and Troubleshooting

## FAQ

**Why not just use Git?**

You can. But not every test plan lives in a repo, and not everyone on the team is comfortable with Git. JVCS gives you a safety net that works silently in the background without any workflow changes. You save your test plan the way you always do.

**Does it change how JMeter works?**

No. JVCS is purely additive — it hooks into save and open events but never modifies or removes any JMeter behavior. All integration uses reflection with graceful fallback. If the plugin fails, JMeter keeps working exactly as it always did.

**Does it slow down saving?**

The checksum computation and file copy happen after the native save completes. In practice it adds a few milliseconds — the checksum runs outside any lock, and the file copy is a single OS-level operation. You won't notice it.

**What about network drives?**

Works, but the lock stale detection relies on system clock consistency across machines. If two machines have significantly different clocks, stale lock detection might not work as expected.

**Can two people work on the same test plan?**

JVCS is designed for single-user use. The lock file prevents concurrent writes, but it's application-level — not an OS-level file lock. If two people genuinely need to collaborate on test plans, use Git or SVN alongside JVCS.

**What happens if I rename my .jmx file?**

JVCS creates a new storage folder based on the new filename. The old `.history/<old-name>/` folder stays where it is. If you want to carry history over, rename the subfolder to match the new filename.

**Can I move my test plan to a different folder?**

If you're using the default relative storage (`.history`), just move the `.history` folder along with the `.jmx` file. Everything is path-relative.

**What JMeter versions are supported?**

Built and tested against JMeter 5.6.3. Other versions might work since the integration is reflection-based with fallback, but they're untested. The toolbar or bottom panel might not appear on different versions — JMeter will still work fine.

---

## Troubleshooting

**Plugin not visible after install**

Check that the JAR is in `<JMETER_HOME>/lib/ext/`. Restart JMeter (not just reload). Verify Java 17 and JMeter 5.6.3.

**Toolbar buttons missing**

Check `scm.toolbar.visible=true` in `user.properties`. If it's true and buttons still don't appear, the MainFrame reflection likely failed — this can happen on non-5.6.3 JMeter versions. The Tools menu and keyboard shortcuts should still work.

**"Read-Only Mode" dialog on open**

Another JMeter instance holds the lock. If that instance crashed or was closed without releasing the lock, use the **L** toolbar button to force-release it. The dialog shows the hostname and PID of the lock holder so you can verify.

**History panel is empty**

Save the test plan at least once. New or unsaved plans have no history. If you've saved before and it's still empty, check that the `.history` folder exists next to your `.jmx` file.

**Restore button is greyed out**

The snapshot file is missing from disk. The `.jmxv` file was deleted outside of JVCS. Delete the orphaned entry from the history table to clean it up.

**"Cannot reduce retention" error in Settings**

You have too many frozen versions. The retention floor is `frozen count + 1` (the latest version always needs to fit). Unfreeze some versions first, then reduce retention.

**Versions aren't being pruned at max retention**

All non-latest versions are frozen. Unfreeze at least one to allow FIFO pruning, or increase the retention limit.

**Checkpoint blocked — "at capacity"**

All versions except the latest are frozen, and you're at max retention. Nothing can be pruned to make room. Either increase retention in Settings or unfreeze a version.

**Storage migration failed partially**

Some files couldn't be moved to the new location (permissions, disk full). JVCS handles this per-file — successfully moved files are at the new location, failed ones stay at the old location. Check the JMeter log for details on which files failed.

---

## Debug Logging

JVCS logs to JMeter's standard log (`<JMETER_HOME>/bin/jmeter.log`). Look for entries from `io.github.sagaraggarwal86.jmeter.scm.*`. Self-healing events, lock conflicts, and file operation failures are logged at WARN level.

The audit log inside the storage folder (`audit.log`) also records all actions — see [[Storage and Files#auditlog]].

## Report a Bug

[github.com/sagaraggarwal86/jmx-version-control-system/issues](https://github.com/sagaraggarwal86/jmx-version-control-system/issues) — include your JMeter and Java versions, steps to reproduce, and the relevant section of `jmeter.log`.
