# Getting Started

## Adding the dependency

The artifact is on Maven Central, no extra repository is needed.

**Maven**

```xml
<dependency>
  <groupId>dev.paperstream</groupId>
  <artifactId>updater-api</artifactId>
  <version>1.9.0</version>
</dependency>
```

**Gradle (Kotlin DSL)**

```kotlin
dependencies {
    implementation("dev.paperstream:updater-api:1.9.0")
}
```

Versions up to 1.8.0 were published as `de.empireblocks:updater-api` in Codeberg's package registry
(`https://codeberg.org/api/packages/LucasTHCR/maven`) and on GitHub Packages. The code is the same and
the packages are still `de.empireblocks.updaterapi`. From 1.9.0 on, the old coordinates point to the new ones.

The library is not a plugin — there is nothing to install on the server. Shade
it into your own jar, or copy the sources; Apache-2.0 permits both.

### Shading

If you shade, **relocate it**. Two plugins shading the same unrelocated classes
into their jars is how classloader arguments start.

```xml
<relocation>
  <pattern>de.empireblocks.updaterapi</pattern>
  <shadedPattern>com.yourplugin.libs.updaterapi</shadedPattern>
</relocation>
```

### Gson

Gson is declared `provided` — Bukkit/Paper already have it on the server
classpath, so it is neither bundled nor pulled in transitively. Do not shade a
second copy.

## The user agent

Every provider takes a user agent, and every platform expects a real one.
Modrinth's API documentation asks for a way to contact you; Hangar sits behind
Cloudflare, which rejects generic agents outright.

```java
String userAgent = "MyAuthor/" + getDescription().getVersion() + " (contact@example.com)";
```

Build it once and pass the same string everywhere.

## A working integration

```java
public final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        String userAgent = "MyAuthor/" + getDescription().getVersion() + " (contact@example.com)";

        UpdaterAPI updater = UpdaterAPI.builder(getDescription().getVersion(), userAgent)
                .addProvider(new ModrinthProvider("AANobbMI", userAgent))
                .addProvider(new HangarProvider("MyAuthor", "MyPlugin", userAgent))
                .addProvider(new CodebergProvider("myuser", "myrepo", userAgent))
                .minecraftVersion(serverMinecraftVersion())
                .acceptedTypes(Set.of("release"))
                .logger(getLogger())
                .build();

        AutoUpdater autoUpdater = new AutoUpdater(updater, userAgent);

        Bukkit.getScheduler().runTaskAsynchronously(this, () -> {
            AutoUpdater.Result result = autoUpdater.checkAndStage(
                    getFile(), Bukkit.getUpdateFolderFile());
            autoUpdater.logResult(result, getLogger(), getDescription().getName());
        });
    }
}
```

`getFile()` is `JavaPlugin`'s protected accessor for your own jar, and
`Bukkit.getUpdateFolderFile()` is the folder Bukkit installs from on the next
start. The library needs both and takes them as arguments rather than reaching
for Bukkit itself — that is what keeps the core free of any server dependency.

## Run it asynchronously

Every network call blocks. `checkForUpdates()`, `stage()` and `checkAndStage()`
must never run on the server main thread; a slow platform would freeze the
server for the length of the timeout.

`checkForUpdatesAsync(Executor, Consumer)` exists if you would rather hand in an
executor than wrap the call yourself.

## Only checking, not downloading

Plenty of admins want to be told, not updated. Skip `AutoUpdater` entirely:

```java
UpdaterAPI.UpdateCheckResult check = updater.checkForUpdates();
if (check.updateAvailable()) {
    getLogger().info("Version " + check.best().versionNumber()
            + " is available on " + check.best().sourceName());
}
```

Gate the download behind a config option, and use `Status.DISABLED` in your own
result handling to say so.
