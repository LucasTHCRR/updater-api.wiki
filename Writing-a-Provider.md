# Writing a Provider

Six platforms are built in. If yours is not — a private repository, an
in-house artifact server, a plain HTTPS directory — implement `UpdateProvider`.
It has one method that matters.

```java
public final class MyHostProvider implements UpdateProvider {

    private final String userAgent;

    public MyHostProvider(String userAgent) {
        this.userAgent = userAgent;
    }

    @Override
    public String name() {
        return "MyHost";
    }

    @Override
    public UpdateVersion fetchLatest(String minecraftVersion, Set<String> acceptedTypes) throws Exception {
        JsonObject json = Http.getJson("https://myhost.example/api/latest", userAgent, null)
                .getAsJsonObject();

        return new UpdateVersion(
                json.get("version").getAsString(),
                json.get("filename").getAsString(),
                json.get("url").getAsString(),
                json.get("sha256").getAsString(),
                "SHA-256",
                json.get("size").getAsLong(),
                name());
    }
}
```

Register it like any other:

```java
.addProvider(new MyHostProvider(userAgent))
```

## The contract

**Return `null` when there is nothing suitable.** Not an exception — an empty
result is a normal outcome, and the caller treats it as "this platform had
nothing for me".

**Throwing is fine too.** `UpdaterAPI` catches it, logs it against your
`name()`, and carries on with the other providers. A platform being down should
not stop an update that another platform can serve. Do not swallow exceptions
just to be polite; a logged failure is more useful than a silent one.

**Honour `acceptedTypes` if the concept applies.** It carries strings like
`release`, `beta`, `alpha` — the stability level the plugin is willing to
accept. If your platform has no such notion, ignore the argument, and say so in
your javadoc the way `MavenProvider` does.

**Honour `minecraftVersion` if you can.** It is the running server's version, or
`null` when the plugin did not configure one. Filtering on it is optional; being
wrong about it is not — never claim a version supports the server when the
platform did not say so.

**Report unusable configuration through `isEnabled()`.** If your provider needs
a token that may be absent, override it:

```java
@Override
public boolean isEnabled() {
    return token != null && !token.isBlank();
}
```

A disabled provider is skipped before `fetchLatest` is ever called, so calling
code never needs a special case for it. Throwing from a constructor, or from
`fetchLatest`, to signal "not configured" would push that burden back onto every
caller.

**Blocking is expected.** Providers run on whatever thread the caller supplies,
and the caller has been told to make it an async one. Do not spawn threads of
your own.

## Filling in UpdateVersion

```java
new UpdateVersion(versionNumber, fileName, downloadUrl, hash, hashAlgorithm, fileSize, sourceName)
new UpdateVersion(versionNumber, fileName, downloadUrl, fileSize, sourceName)   // no hash
```

- `versionNumber` — what gets compared. Leading `v` and trailing suffixes are
  handled, but it must *start* with digits to compare numerically. See
  [Troubleshooting](Troubleshooting) for what happens when it does not.
- `fileName` — informational. The staged file is named after your jar, not this.
- `downloadUrl` — must be HTTPS or the download is refused.
- `hash` / `hashAlgorithm` — hex-encoded, plus any name
  `MessageDigest.getInstance` accepts (`SHA-512`, `SHA-256`, `SHA-1`). Pass both
  or neither; a half-filled pair counts as no hash.
- `fileSize` — bytes, or `-1` if unknown. When set, it is enforced.
- `sourceName` — shown to admins as where the update came from. Use `name()`.

## Http

`de.empireblocks.updaterapi.internal.Http` is public so providers outside the
library can use it: `getJson(url, userAgent, headers)` performs a GET, refuses
anything that is not HTTPS, throws on a non-200, and returns parsed JSON.
`optString(obj, key, fallback)` reads a field that may be absent or null.

It is *internal* by name for a reason — it exists to serve providers, not as a
general HTTP client, and it may grow whatever the providers need.
