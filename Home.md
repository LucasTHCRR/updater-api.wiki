# updater-api

A plugin-agnostic Java library that gives Bukkit/Paper plugins one update
mechanism across **Modrinth, Hangar, CurseForge, GitHub Releases,
Codeberg/Gitea Releases and Maven repositories**.

Configure the platforms you publish on, ask once whether something newer
exists, and let the library download and stage it. It never replaces the
running jar.

```java
UpdaterAPI updater = UpdaterAPI.builder(getDescription().getVersion(), userAgent)
        .addProvider(new ModrinthProvider("AANobbMI", userAgent))
        .addProvider(new HangarProvider("Author", "Slug", userAgent))
        .build();

Bukkit.getScheduler().runTaskAsynchronously(this, () -> {
    AutoUpdater.Result result = new AutoUpdater(updater, userAgent)
            .checkAndStage(getFile(), Bukkit.getUpdateFolderFile());
    // STAGED -> installed on the next restart
});
```

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Adding the dependency and the first working integration |
| [Providers](Providers) | All six providers, their arguments and their quirks |
| [Staging and Results](Staging-and-Results) | How `AutoUpdater` works and what each `Status` means |
| [Writing a Provider](Writing-a-Provider) | Supporting a platform that is not built in |
| [Config Upgrading](Config-Upgrading) | `ConfigUpgrader` and `VersionedUpgrader`, keeping config files current |
| [Auto Update in One Call](Auto-Update-in-One-Call) | `PluginUpdates`, the shortest way to a working auto update |
| [Security](Security) | What the library guarantees, and what it does not |
| [Troubleshooting](Troubleshooting) | Symptoms, causes, fixes |

## Design in one paragraph

`UpdateProvider` is an interface with one real method. Each platform gets an
implementation that returns an `UpdateVersion` — a version number, a file name,
an HTTPS download URL, optionally a hash, and a size. `UpdaterAPI` asks every
registered provider and keeps the highest version it saw. `AutoUpdater` takes
that result, downloads it, verifies it, and writes it into Bukkit's update
folder under the plugin's own file name. Nothing else touches the disk.

## Facts

- **Version:** 1.7.0
- **Coordinates:** `de.empireblocks:updater-api:1.7.0`
- **Registry:** `https://codeberg.org/api/packages/LucasTHCR/maven`
- **Requires:** Java 17, and Gson on the runtime classpath (Bukkit/Paper ship it)
- **Size:** ~44 KB, no transitive dependencies
- **Licence:** Apache-2.0 — usable in closed-source plugins
