# kmp-logger

A small, dependency-free multiplatform logger for Kotlin/Multiplatform projects.
Used across Asamm projects (Locus Map, Locus GIS, Locus API).

**Targets:** Android · JVM · iOS (arm64 + simulator arm64 + x64) · JS (browser)

**Package:** `com.asamm.kmp.logger`

## Install

### JitPack (public, anonymous) — Android / JVM / JS only

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://jitpack.io")
    }
}
```

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.github.asamm:kmp-logger:1.0.4")
}
```

> ⚠️ **iOS is not published via JitPack.** The iOS klib publish step pushes the JitPack
> build past its container status-check timeout, making releases flaky. JitPack therefore
> only ships Android, JVM, JS, and the Kotlin Multiplatform metadata. **Kotlin/Multiplatform
> projects targeting iOS must consume `kmp-logger` from [GitHub Packages](#github-packages-asamm-team)
> instead** — that channel includes all platforms.

### GitHub Packages (Asamm team)

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://maven.pkg.github.com/asamm/kmp-logger") {
            credentials {
                username = System.getenv("GPR_USERNAME")
                password = System.getenv("GPR_TOKEN")
            }
        }
    }
}
```

```kotlin
dependencies {
    implementation("com.asamm.kmp:kmp-logger:1.0.4")
}
```

Kotlin/Multiplatform consumers resolve the correct platform variant automatically via Gradle
module metadata. Android-only or JVM-only (non-KMP) consumers can also depend on a specific
platform artifact directly: `com.asamm.kmp:kmp-logger-android:1.0.4`,
`com.asamm.kmp:kmp-logger-jvm:1.0.4`, `com.asamm.kmp:kmp-logger-js:1.0.4`.

## Usage

```kotlin
import com.asamm.kmp.logger.logD
import com.asamm.kmp.logger.logE
import com.asamm.kmp.logger.LogCategory
import com.asamm.kmp.logger.LogPriority

// Define a category (once, somewhere central).
val MY_CATEGORY = LogCategory(
    tagPrefix = "MAP-",
    minPriority = LogPriority.DEBUG,
    public = false, // set true if the user may change minPriority at runtime
    title = "Map rendering",
    desc = "Logs from the map rendering pipeline"
)

// Log.
logD(MY_CATEGORY) { "tile loaded: $tileId" }
logE(MY_CATEGORY, ex = throwable) { "failed to render tile $tileId" }
```

The `msg` parameter is a lambda — it is only evaluated when the category's minimum
priority allows the call, so disabled categories have zero allocation cost.

### Custom backends

Register a custom `ILogger` implementation to route log calls elsewhere (file sink, crash
reporter, etc.):

```kotlin
Logger.registerLogger(object : ILogger {
    override fun v(tag: String, msg: String) { /* ... */ }
    override fun i(tag: String, msg: String) { /* ... */ }
    override fun d(tag: String, msg: String, ex: Throwable?) { /* ... */ }
    override fun w(tag: String, msg: String, ex: Throwable?) { /* ... */ }
    override fun e(tag: String, msg: String, ex: Throwable?) { /* ... */ }
})
```

If no custom logger is registered, the module falls back to a platform-appropriate default:

| Platform | Backend                                          |
|---|--------------------------------------------------|
| Android | `android.util.Log` (Logcat)                      |
| JVM | `java.util.logging.Logger` + `ConsoleHandler`    |
| iOS | `NSLog()`                                        |
| JS | `console.log` / `console.warn` / `console.error` |

## Migrating from `logger-asamm`

The API is a straight descendant of `com.asamm.loggerV2.*`. Migration is a single rename:

```
com.asamm.loggerV2  →  com.asamm.kmp.logger
```

All DSL names (`logV`, `logD`, `logI`, `logW`, `logE`), `LogCategory`, `LogPriority`, and
`ILogger` are preserved.

## Releasing

Every pushed `v*` tag publishes immediately (`.github/workflows/release.yml`), so tag only
commits that are already on `main`.

1. In the PR, bump `version` in `gradle/libs.versions.toml` and add a `CHANGELOG.md` entry.
2. Merge the PR into `main`.
3. Tag the merge commit on `main` and push the tag:
   ```
   git checkout main && git pull
   git tag v1.2.3 && git push origin v1.2.3
   ```

Never tag a feature branch: a published version can't be overwritten, so a premature tag burns
that version number.

## License

[Apache 2.0](LICENSE)
