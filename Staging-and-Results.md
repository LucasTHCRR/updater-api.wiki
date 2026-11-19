# Staging and Results

## Why nothing is ever overwritten in place

A running plugin's jar is open and its classes are loaded. Replacing that file
while the server runs does not upgrade anything — at best the change is ignored
until restart, at worst the plugin breaks mid-flight when the classloader
reaches for a class that is no longer where it was.

Bukkit solves this with the update folder. A file placed in `plugins/update/`
whose name matches an installed plugin jar is moved into place on the next
start, before anything is loaded. So the only correct shape for an auto-updater
is *download now, apply on restart*, and that is the only shape this library
offers.

`AutoUpdater` writes exactly one file, and it carries the name of your own jar.
It cannot replace, damage or leave something staged for another plugin,
whatever the remote serves.

## The two entry points

```java
Result checkAndStage(File ownJar, File updateFolder)
Result stage(UpdateVersion version, File ownJar, File updateFolder)
```

`checkAndStage` runs the check itself and stages only if something newer was
found. `stage` takes a version you already have — use it for a manual
`/myplugin update` command, where the check has usually just run and you want to
download the result the admin was shown.

Both block. Both are safe to call from two threads at once: the second caller
gets `FAILED` with *"a download is already in progress"* rather than two threads
writing the same partial file.

## Status values

| Status | Meaning | Typical handling |
|---|---|---|
| `STAGED` | Downloaded and verified; sits in the update folder | Tell the admin to restart |
| `ALREADY_STAGED` | That exact version is already waiting there | Tell the admin to restart |
| `UP_TO_DATE` | The running version is the newest found | Say nothing on startup |
| `FAILED` | Nothing was staged; `detail()` says why | Log it |
| `DISABLED` | Never returned by the library | Yours to use when config disables updating |

`ALREADY_STAGED` is decided by hashing the file already in the update folder and
comparing it to the expected hash, so it is only reachable for platforms that
publish one. Without a hash a re-run downloads again rather than assume.

`logResult(Result, Logger, String)` handles the common startup case: loud for
`STAGED`, a single line for `ALREADY_STAGED`, a warning for `FAILED`, silence
otherwise. For a command you usually want your own wording:

```java
sender.sendMessage(switch (result.status()) {
    case STAGED -> "Downloaded " + result.version() + ", restart to apply it.";
    case ALREADY_STAGED -> "Version " + result.version() + " is already waiting.";
    case FAILED -> "Update failed: " + result.detail();
    default -> "Up to date.";
});
```

## What happens during a stage

1. Refuse if the update folder resolves to the plugins folder itself.
2. Create the update folder if missing.
3. If a matching file is already staged and its hash agrees, stop with `ALREADY_STAGED`.
4. Download to `<jarname>.part`, hashing while streaming.
5. Verify the hash if one exists, otherwise the declared file size.
6. Move `.part` onto the final name.
7. Delete `.part` no matter how the attempt ended.

The partial file is cleaned up on every path, not only on hash mismatch. A
dropped connection used to leave one behind in a folder whose whole job is to
install things at startup — harmless, since Bukkit only acts on an exact name
match, but not the sort of litter to leave lying there.

## The update folder trap

`settings.update-folder` in `bukkit.yml` is a path relative to the plugins
folder. If it is empty, it resolves to the plugins folder *itself* — and staging
under your own file name would then write directly onto the running jar, which
is precisely what the mechanism exists to avoid.

`AutoUpdater` detects this and refuses:

> the update folder resolves to the plugins folder itself — check
> settings.update-folder in bukkit.yml; refusing to overwrite the running jar

If you see it, fix `bukkit.yml`; the default value is `update`.
