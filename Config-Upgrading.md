# Config Upgrading

A plugin that ships a new `config.yml` has two problems: new options never reach existing
installs, and rewriting the file with a YAML library throws away every comment. The upgraders
in `de.empireblocks.updaterapi.config` work on the text of the file instead, so comments and the
admin's own values stay where they are. Before anything is written, the file is copied to
`config.yml.bak`.

## ConfigUpgrader: settings

Adds every option that exists in the shipped file and is missing in the user's file, at any depth,
and raises the `version:` marker.

```java
ConfigUpgrader.Result result =
        ConfigUpgrader.upgrade(file, getResource("config.yml"), 3);
```

Options you removed on purpose can be excluded with the overload that takes a set of keys to skip.

## VersionedUpgrader: files that hold content

For jobs, kits or messages an admin deletes entries on purpose, and a plain "add what is missing"
would bring them back on every start. `VersionedUpgrader` compares the shipped file of every
release with the next one and only adds what a release really brought.

- an entry that is in version 2 but not in version 1 is added, after the sibling it follows
- it is only added when its parent still exists
- entries that exist in both versions are never touched, even when the admin deleted them
- every step runs once, the `version:` marker is raised afterwards
- a file that jumps several versions goes through each step in order
- `refreshUntouched = true` also replaces values the admin never changed (for message files)

### In one call

Keep the shipped file of every release in your resources and hand them over:

```java
VersionedUpgrader.Result result = VersionedUpgrader.upgradeFromResources(file, this::getResource,
        Map.of(1, "config-history/1.yml", 2, "config-history/2.yml", 3, "config.yml"),
        "config-version");   // the marker key older releases used, or null
VersionedUpgrader.log(result, getLogger(), "config.yml");
```

The numbers only have to be in the right order. A file without a marker counts as the oldest
version in the map. If an older release called the marker something else, pass that name and the
file gets `version:` instead.

## Backups

Every upgrade writes `config.yml.bak` (the latest state) and a `config.yml.bak-<version>` for the
version the file started from. The second one is never overwritten, so two upgrades in a row do not
lose the original.

## Lists written by Bukkit

Bukkit saves lists with the dash on the same indentation as the key:

```yaml
prefixes:
- owner
- admin
feature: true
```

Since 1.7.0 the upgraders read this correctly. Before that, every key behind such a list was lost
and got added a second time.

## Using only this part

The jar has no dependencies of its own. Shade only the config package and relocate it:

```xml
<filters>
    <filter>
        <artifact>de.empireblocks:updater-api</artifact>
        <includes><include>de/empireblocks/updaterapi/config/**</include></includes>
    </filter>
</filters>
```
