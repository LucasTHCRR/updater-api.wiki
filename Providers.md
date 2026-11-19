# Providers

A provider answers one question: *what is the newest version of this plugin on
this platform?* Register as many as you publish on. `UpdaterAPI` queries every
enabled one and keeps the highest version across all of them, so mixing
platforms is the normal case, not an edge case.

## At a glance

| Provider | Identified by | Integrity | Filters by MC version |
|---|---|---|---|
| `ModrinthProvider` | project ID | SHA-512 | yes |
| `HangarProvider` | author + slug | SHA-256 | no |
| `CurseForgeProvider` | numeric project ID + API key | SHA-1 | yes |
| `GitHubReleasesProvider` | owner + repo | size, hash with a `.sha256` or `.sha512` asset | no |
| `CodebergProvider` | owner + repo | size, hash with a `.sha256` or `.sha512` asset | no |
| `MavenProvider` | repo URL + coordinates | size only | no |
| `SpigotProvider` | numeric resource ID | none, no file | no |

"Size only" means the download is checked against the `Content-Length` the
platform declared. That catches truncation, not tampering — see [Security](Security).

---

## ModrinthProvider

```java
new ModrinthProvider("AANobbMI", userAgent)
new ModrinthProvider("AANobbMI", userAgent, requireMatchingGameVersion)
```

**Use the project ID, not the slug.** The slug is the human-readable part of the
URL; it can be changed by its owner and is not guaranteed unique. Pointing an
auto-updater at a name means that one day it may resolve to somebody else's
project and stage their jar into your plugins folder. The ID is fixed: find it
on the project page under `...` → *Copy ID*, or as the `id` field of
`https://api.modrinth.com/v2/project/<slug>`.

Only versions declaring a server loader (`paper`, `bukkit`, `spigot`, `folia`,
`purpur`) are considered, so a project that also publishes a Fabric build will
not offer you the wrong one.

`requireMatchingGameVersion` defaults to `true`: a version must list the
server's Minecraft version to qualify. Set it to `false` for plugins that work
across many versions without listing each one — otherwise a perfectly good
update goes unnoticed because the author did not tick a box.

## HangarProvider

```java
new HangarProvider("MyAuthor", "MyPluginSlug", userAgent)
```

Author and slug as they appear in the Hangar URL:
`hangar.papermc.io/<author>/<slug>`.

Hangar publishes a SHA-256 checksum per file, which this provider reads and
verifies. Only the `PAPER` platform file is considered.

Hangar's channel names map directly onto `acceptedTypes`, lowercased — a
project using the default channels offers `release` and `snapshot`. If you want
snapshots, pass `acceptedTypes(Set.of("release", "snapshot"))`; the default of
`{"release"}` will otherwise skip them silently.

Versions hosted elsewhere expose an `externalUrl` instead of a download URL.
Those are accepted, still subject to the HTTPS requirement, but carry no hash.

## CurseForgeProvider

```java
new CurseForgeProvider(123456L, apiKeyOrNull, userAgent)
```

The numeric project ID is shown on the project page as *Project ID*.

CurseForge requires an API key, handed out on request. **Registering this
provider without one is safe and expected**: `isEnabled()` returns `false` and
`UpdaterAPI` skips it. That is the whole point of the flag — your code does not
need an `if` around it:

```java
.addProvider(new CurseForgeProvider(123456L, getConfig().getString("curseforge-api-key"), userAgent))
```

A blank or absent key simply means the provider does not participate.

Note that CurseForge's `displayName` is used as the version number, and authors
are free to put anything in it. If yours reads `MyPlugin v1.2.3 for 1.21`,
version comparison falls back to lexicographic order and gets unreliable. Keep
display names version-shaped.

## GitHubReleasesProvider and CodebergProvider

```java
new GitHubReleasesProvider("owner", "repo", userAgent)
new GitHubReleasesProvider("owner", "repo", userAgent, includePrereleases)
new GitHubReleasesProvider("owner", "repo", userAgent, includePrereleases, assetNamePattern)

new CodebergProvider("owner", "repo", userAgent)
new CodebergProvider(baseUrl, "owner", "repo", userAgent, includePrereleases)
new CodebergProvider(baseUrl, "owner", "repo", userAgent, includePrereleases, assetNamePattern)
```

Both walk the fifteen most recent releases, newest first, and return the first
one carrying a suitable jar. Drafts are always skipped; pre-releases are skipped
unless `includePrereleases` is set, in which case they count as type `beta`.

Leading `v` in a tag is stripped, so `v1.2.3` and `1.2.3` compare equal.

`CodebergProvider` takes a base URL because Codeberg is Gitea: point it at any
Gitea or Forgejo instance and it works unchanged. The default is
`https://codeberg.org`.

### Which asset gets picked

**This bit has teeth.** A release often carries more than one jar — the plugin,
plus `-sources.jar` and `-javadoc.jar` — and the API returns them in no
meaningful order. Taking the first `.jar` can hand back a javadoc archive, which
would then be staged into the update folder under your plugin's file name and
loaded as your plugin on the next restart. This is not hypothetical; it is
exactly what happened to this library against its own first release, and it is
why 1.0.1 exists.

The rule now: `-sources`, `-javadoc` and `-test`/`-tests` jars are skipped, and
among what remains the shortest file name wins — a plugin jar is
`Plugin-1.2.3.jar` while anything beside it carries an extra classifier and is
therefore longer.

If your release carries several plugin jars — one per platform, say — name the
right one explicitly instead of relying on the heuristic:

```java
new CodebergProvider("https://codeberg.org", "me", "myrepo", userAgent,
        false, Pattern.compile("MyPlugin-Paper-\\d.*\\.jar"))
```

With a pattern set, only assets matching it qualify and the default skip-list is
not applied. No match means no result, which is the safe failure.

## MavenProvider

```java
new MavenProvider(repoBaseUrl, "de.example", "myplugin", userAgent)
new MavenProvider(repoBaseUrl, "de.example", "myplugin", "shaded", userAgent)
```

Reads `maven-metadata.xml`, takes `<release>` (falling back to `<latest>`, then
the last listed `<version>`), and builds the artifact URL from it. The optional
fourth argument is a classifier.

Maven has no notion of release channels, so this provider **ignores
`acceptedTypes`** and returns whatever the metadata says is newest. If you
deploy snapshots to the same repository, this will find them.

The file size comes from a `HEAD` request; a failure there is not fatal and
simply leaves the size unknown.

## SpigotProvider

```java
new SpigotProvider("6245", userAgent)
```

Tells the user that a newer version of a SpigotMC resource exists, nothing more. SpigotMC does not
allow automatic downloads, many resources are external or paid, and there is no checksum. The version
it returns has no file: `UpdateVersion.isDownloadable()` is `false`, and `AutoUpdater` answers it with
the status `NOTIFY_ONLY` and the URL of the resource page instead of downloading.

It asks `https://api.spigotmc.org/legacy/update.php?resource=<id>` first, which answers with the
bare version name, and Spiget (`api.spiget.org/v2/resources/<id>/versions/latest`) when that fails.
SpigotMC has no release channels, so the version counts as a release and the provider returns nothing
when `release` is not among the accepted types.

Combine it with a provider that has a file. When both report the same version, the one with a file
wins, so `AutoUpdater` still works. With `PluginUpdates` it is one more line: `.spigot("6245")`.
