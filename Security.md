# Security

This library downloads executable code and puts it where a server will load it.
That deserves stating plainly: what is guaranteed, and what is not.

## Guarantees

**HTTPS only.** Both the API calls and the file download refuse any other
scheme. A provider that hands back an `http://` URL gets rejected at download
time, not quietly followed.

**Size ceiling.** Downloads stop at 100 MB, checked both against the declared
`Content-Length` and again while streaming — a server that lies about the length
does not get to fill the disk.

**Hash verification where available.** Modrinth publishes SHA-512, Hangar
SHA-256, CurseForge SHA-1; all three are computed during the download and
compared before the file is moved into place. The algorithm travels with the
version rather than being hard-coded, so a platform changing its choice is a
one-line change.

**Hash from a checksum asset.** GitHub and Codeberg releases carry no hash of their own.
If a file named `<jar>.sha256` or `<jar>.sha512` sits next to the jar in the release, its
first token is used as the expected digest, so plain `sha256sum` output works.

**Size verification otherwise.** Without such an asset, and for Maven, the received byte count is compared against the declared one. This catches a
truncated or swapped-size file. It does not catch a deliberately altered one of
the same length — see below.

**No XML entity expansion.** `MavenProvider` parses `maven-metadata.xml` from a
remote server with doctype declarations, external entities and external DTDs all
disabled. Without that, a hostile or compromised repository could use the
metadata to read local files off the server or wedge the parser.

**The running jar is never touched.** Everything goes through Bukkit's update
folder and is applied on the next start. If `settings.update-folder` resolves to
the plugins folder itself, staging is refused rather than performed.

**One file, one name.** The only file ever written carries the name of your own
plugin jar. Nothing the remote serves can cause another plugin's file to be
replaced or a stray jar to be left staged.

**Release assets are chosen deliberately.** `-sources`, `-javadoc` and
`-test`/`-tests` jars are excluded from GitHub and Codeberg releases, so a
release that publishes them alongside the plugin cannot get the wrong file
installed. This was a real defect in 1.0.0; see [Providers](Providers).

**Concurrent downloads are serialised.** A startup check and a manual command
firing at once cannot interleave into the same partial file.

## What this does not protect against

**A compromised platform account.** If someone can publish a release to your
Modrinth or Codeberg project, they can publish a hash to go with it. Every check
here confirms *the file you were served is the file the platform described* — it
cannot confirm the platform was told the truth. Protect the publishing accounts;
that is where the trust actually sits.

**Undetected tampering on hashless platforms.** For Maven, and for GitHub and Codeberg
releases without a checksum asset, a substituted file of exactly the right length passes. If that matters for your
threat model, publish somewhere that serves hashes and register that provider
too — `UpdaterAPI` will prefer whichever has the highest version, and both are
checked.

**Anything after staging.** Once the file is in the update folder, it belongs to
Bukkit. The library does not re-verify at startup.

## Advice

Give admins a switch. Some will want checks with no downloads at all, and
"phones home and installs things" is a reasonable thing to want off by default
on a server you do not own. Running only `checkForUpdates()` and logging the
result is fully supported — `AutoUpdater` is optional.

Pin the Modrinth **project ID**, never the slug. Slugs can change hands.
