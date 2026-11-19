# Auto Update in One Call

`PluginUpdates` wraps the usual setup: providers, user agent, Minecraft version, release channel,
check, staging and logging.

```java
if (getConfig().getBoolean("auto-update", false)) {
    PluginUpdates.autoUpdate(
            PluginUpdates.of("MyPlugin", "Author", getDescription().getVersion(),
                            getFile(), Bukkit.getUpdateFolderFile(), getLogger())
                    .contactUrl("https://example.org")
                    .modrinth("AANobbMI").hangar("Author", "MyPlugin"),
            task -> Bukkit.getScheduler().runTaskAsynchronously(this, task));
}
```

## What it decides for you

- **User agent:** `Author/MyPlugin/1.2.3 (https://example.org)`. A website, never a mail address.
- **Minecraft version:** read from the running server. This works on Paper and on Spigot, where
  `Bukkit.getMinecraftVersion()` does not exist.
- **Channel:** a build whose version ends in `-RELEASE` follows releases only, anything else
  (beta, alpha) follows releases and betas.
- **Result:** logged the same way as `AutoUpdater.logResult`. The new jar lands in the update
  folder and is applied at the next restart.

Providers available on the options: `modrinth(projectId)`, `hangar(owner, slug)` and
`codeberg(owner, repo)`. Releases on Codeberg are verified when they carry a `.sha256` or
`.sha512` asset, see [Security](Security).

`PluginUpdates.checkAndStage(options)` is the blocking variant for when you run the task yourself.
Never call it on the main thread.

Need more control, a different provider mix or your own scheduling? Use `UpdaterAPI`,
`AutoUpdater` and `UpdateNotifier` directly, see [Getting Started](Getting-Started) and
[Staging and Results](Staging-and-Results).
