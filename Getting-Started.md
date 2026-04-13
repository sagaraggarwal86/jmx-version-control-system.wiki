# Getting Started

## Install

**Manual:** Download the JAR from [Maven Central](https://central.sonatype.com/artifact/io.github.sagaraggarwal86/jmx-version-control-system) or [GitHub Releases](https://github.com/sagaraggarwal86/jmx-version-control-system/releases), drop it into `<JMETER_HOME>/lib/ext/`, restart JMeter.

**From source:**
```bash
git clone https://github.com/sagaraggarwal86/jmx-version-control-system.git
cd jmx-version-control-system
mvn clean verify
cp target/jmx-version-control-system-*.jar $JMETER_HOME/lib/ext/
```

That's it. No configuration files to create, no properties to set, no dependencies to install separately. The plugin ships as a single thin JAR — everything it needs is already on JMeter's classpath.

---

## First Use

1. Open any `.jmx` file in JMeter.
2. Save it (Ctrl+S). JVCS creates a `.history` folder next to your test plan and stores the first version snapshot.
3. Press Ctrl+H (or click the **H** toolbar button) to open the Version History panel at the bottom.
4. Make changes, save again. Each save creates a new version automatically. Duplicate saves are skipped — if nothing changed, no new version is created.
5. Click **Restore** on any row to roll back. Your current state is auto-saved first, so you can't lose anything.

Zero configuration. JVCS activates automatically the first time you save or open a file.

---

## Quick Tour

After a few saves, your history panel will show something like this:

- **Version numbers** that never reset, even after pruning
- **Trigger type** for each snapshot — was it a manual checkpoint, an auto-save, or a pre-restore backup?
- **Relative timestamps** ("3m ago", "1h ago") with full timestamps in the tooltip
- **Notes** you can add or edit by double-clicking the Note column

From here you can restore, freeze, export, or delete any version. See [[GUI Overview]] for the full walkthrough.
