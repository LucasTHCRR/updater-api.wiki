# Troubleshooting

## Nothing is ever found

`found()` returns false, or the log shows every provider failing.

**Check the user agent first.** Hangar sits behind Cloudflare and rejects
generic or default agents with a 403 that reads like an authentication problem
but is not. Modrinth asks for a contact address. Use
`"MyPlugin/1.2.3 (contact@example.com)"`, not `"Java/21"`.

**Check the Modrinth identifier.** A 404 from
`api.modrinth.com/v2/project/<id>/version` means the project does not exist
under that identifier, is not public yet, or was withdrawn. A project awaiting
review is not visible to the API.

**Check the Hangar channel.** `acceptedTypes` defaults to `{"release"}`. If your
Hangar versions live in a `Snapshot` channel, they are all skipped, silently and
correctly. Pass the channel names you actually use, lowercased.

## An update exists but is not offered

**Minecraft version filtering.** `ModrinthProvider` requires the version to list
the server's Minecraft version by default, and `CurseForgeProvider` does the
same. A release that supports your server but does not say so is invisible. Pass
`new ModrinthProvider(id, userAgent, false)` to stop filtering, or fix the
metadata on the platform.

**Loader tags.** Modrinth versions must declare one of `paper`, `bukkit`,
`spigot`, `folia` or `purpur`. A version tagged only for other loaders is
skipped.

**Pre-releases.** GitHub and Codeberg skip pre-releases unless
`includePrereleases` is set. Drafts are always skipped.

## The version comparison behaves oddly

Version numbers are compared by their leading numeric part, dot-separated, with
a leading `v` ignored and missing components treated as zero. So `2.7` equals
`2.7.0`, `v2.7.1-RELEASE` equals `2.7.1`, and `2.10.0` is correctly newer than
`2.9.0`.

If a version string does **not** start with digits, there is nothing numeric to
compare and the code falls back to lexicographic order. That is a deliberate
"do not guess", but it is rarely what you want. The usual culprit is
CurseForge's `displayName` — an author writing `MyPlugin v1.2.3 for 1.21` gets
compared as text. Keep display names version-shaped.

## "a download is already in progress"

Two `stage()` calls overlapped — commonly the startup check and an admin running
the update command at the same moment. The second one refuses rather than
corrupting the first. Retry after the first finishes; nothing is broken.

## "the update folder resolves to the plugins folder itself"

`settings.update-folder` in `bukkit.yml` is empty or set to `.`, which resolves
to the plugins folder. Staging there would overwrite the running jar. Set it
back to `update`.

## "SHA-… mismatch - the download was corrupted or tampered with"

The file received does not match the hash the platform published. Nothing was
staged and the partial file was deleted.

Before assuming an attack, consider the ordinary causes: a proxy or filter
rewriting the response, a CDN serving a stale file mid-publish, or a release
that was replaced on the platform without the metadata catching up. Retry; if it
persists, download the file by hand and compare its hash to what the platform's
API reports.

## "expected N bytes but received M"

Same idea on a hashless platform. Usually a truncated download or a release
whose asset was replaced without the size being refreshed.

## "refusing a non-HTTPS download URL"

A provider returned an `http://` URL. For built-in providers this should not
happen; for a custom one, fix the provider. The library will not downgrade.

## An updated jar is not applied on restart

The staged file must be named exactly like the installed jar — that is how
Bukkit pairs them, and it is why `AutoUpdater` takes your jar as an argument.
If the plugin jar was renamed on disk after being staged, the names no longer
agree. Check what actually sits in `plugins/update/`.

Also confirm the server was fully restarted. `/reload` does not run the update
folder logic.

## Everything works locally but not on the server

Check outbound HTTPS. Plenty of hosts block or proxy it, and the failure surfaces
as a connect timeout logged per provider. The timeouts are 5 s to connect, 10 s
to read for API calls and 60 s for downloads.
