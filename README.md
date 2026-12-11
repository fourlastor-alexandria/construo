# construo

[![Download](https://img.shields.io/gradle-plugin-portal/v/io.github.fourlastor.construo)](https://plugins.gradle.org/plugin/io.github.fourlastor.construo)

Construo is a gradle plugin to cross compile JVM apps.

## Setup

Add the plugin to your project, replacing `<version>` with the latest version shown in the badge above

Kotlin DSL

```kotlin
plugins {
  id("io.github.fourlastor.construo") version "<version>"
}
```

Groovy DSL

```groovy
plugins {
  id "io.github.fourlastor.construo" version "<version>"
}
```

## Configuration

A typical configuration, with one target per operating system. Every option is described in the tables below.

<details open>
<summary>Kotlin DSL</summary>

```kotlin
import io.github.fourlastor.construo.Target

construo {
    name.set("game")
    humanName.set("Game")
    jlink {
        modules.addAll("jdk.zipfs")
    }
    roast {
        vmArgs.addAll("-Xmx1G")
    }
    targets {
        create<Target.Linux>("linuxX64") {
            architecture.set(Target.Architecture.X86_64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_x64_linux_hotspot_17.0.11_9.tar.gz")
        }
        create<Target.MacOs>("macM1") {
            architecture.set(Target.Architecture.AARCH64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_aarch64_mac_hotspot_17.0.11_9.tar.gz")
            identifier.set("io.github.fourlastor.Game")
            buildNumber.set("1.0.0")
            versionNumber.set("1.0")
            macIcon.set(project.file("path/to/mac-icon.icns"))
        }
        create<Target.Windows>("winX64") {
            architecture.set(Target.Architecture.X86_64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_x64_windows_hotspot_17.0.11_9.zip")
            icon.set(project.file("path/to/icon.png"))
        }
    }
}
```
</details>

<details>
<summary>Groovy DSL</summary>

```groovy
import io.github.fourlastor.construo.Target

construo {
    name.set("game")
    humanName.set("Game")
    jlink {
        modules.addAll("jdk.zipfs")
    }
    roast {
        vmArgs.addAll("-Xmx1G")
    }
    targets.configure {
        create("linuxX64", Target.Linux) {
            architecture.set(Target.Architecture.X86_64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_x64_linux_hotspot_17.0.11_9.tar.gz")
        }
        create("macM1", Target.MacOs) {
            architecture.set(Target.Architecture.AARCH64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_aarch64_mac_hotspot_17.0.11_9.tar.gz")
            identifier.set("io.github.fourlastor.Game")
            def projectVersionNumber = project.properties.getOrDefault("version", "1.0.0").toString()
            buildNumber.set(projectVersionNumber)
            versionNumber.set(projectVersionNumber)
            macIcon.set(project.file("path/to/mac-icon.icns"))
        }
        create("winX64", Target.Windows) {
            architecture.set(Target.Architecture.X86_64)
            jdkUrl.set("https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jdk_x64_windows_hotspot_17.0.11_9.zip")
            icon.set(project.file("path/to/icon.png"))
        }
    }
}
```
</details>

### Global and per-target options

Some options can be set both in the `construo` block and on a target. A target's value takes precedence:

- `jarTask`: the target's value, then the global one, then `shadowJar` if it exists, then `jar`.
- `mainClass`: the target's value, then the global one, which defaults to `application.mainClass` when the `application` plugin is applied, then the `Main-Class` attribute of the jar's manifest.
- `prePackageTasks` and `packageFiles`: the global and target values are combined. If both map the same path in `packageFiles`, the target's file is used.
- `roastUrl`: the target's value, then a URL built from `roast.baseUrl` and `roast.version`.

### General options

Set directly in the `construo` block.

| Option | Type | Default | Description |
|---|---|---|---|
| `name` | `String` | required | Name of the executable. |
| `humanName` | `String` | required for macOS | Human-readable name, used for the `.app` bundle and its `Info.plist`. |
| `mainClass` | `String` | see [precedence](#global-and-per-target-options) | Main class of the app. Also settable per target. |
| `jarTask` | `String` | see [precedence](#global-and-per-target-options) | Name of the task producing the app jar, see [custom jar tasks](#custom-jar-tasks). Also settable per target. |
| `outputDir` | `Directory` | `build/construo/dist` | Where the packaged ZIPs are written. |
| `zipFolder` | `String` | none | A folder to use as the root inside the ZIPs. |
| `prePackageTasks` | `List<String>` | empty | Tasks which must run before every package task. Combined with the target's. |
| `packageFiles` | `Map<String, RegularFile>` | empty | Local files to include, keyed by their path inside the package. Combined with the target's. |
| `info` | `String` | `humanName` | macOS only, the `CFBundleGetInfoString` value in `Info.plist`. |
| `jdkRoot` | `Directory` | the JDK running Gradle | Host JDK whose `jlink` and `jdeps` package the targets. |

### JLink options

Set in the `jlink` block, they control how the minimized runtime is generated.

| Option | Type | Default | Description |
|---|---|---|---|
| `modules` | `List<String>` | empty | Extra modules to include. |
| `guessModulesFromJar` | `Boolean` | `true` | Find the modules the jar needs with `jdeps`. |
| `includeDefaultCryptoModules` | `Boolean` | `true` | Include the default crypto modules. |
| `multiReleaseVersion` | `String` | the packaging JDK's version | Version passed to `jdeps --multi-release` when guessing modules. |

### Roast options

Construo uses [roast](https://github.com/fourlastor-alexandria/roast/) to run the application. These options are set in the `roast` block and end up in its config.json.

| Option | Type | Default | Description |
|---|---|---|---|
| `version` | `String` | `v1.8.0` | Roast release to download. |
| `baseUrl` | `String` | `https://github.com/fourlastor-alexandria/roast/releases/download` | Where roast releases are downloaded from. |
| `runOnFirstThread` | `Boolean` | `true` | macOS only, run the JVM on the main thread. |
| `useZgc` | `Boolean` | `true` | Use the ZGC garbage collector where the OS supports it. |
| `useMainAsContextClassLoader` | `Boolean` | `false` | Use the main class's class loader as the context class loader, useful for Compose apps. |
| `vmArgs` | `List<String>` | empty | JVM startup options. |

### Target options

Targets define the output bundles Construo will generate, and are created in the `targets` block as `Target.Linux`, `Target.MacOs` or `Target.Windows`. These options apply to every target.

| Option | Type | Default | Description |
|---|---|---|---|
| `architecture` | `Target.Architecture` | required | `X86_64` or `AARCH64`. |
| `jdkUrl` | `String` | required | URL of the target JDK archive. It must be a full JDK with a `jmods` folder, a JRE is not enough. |
| `jdkSha256` | `String` | none | SHA-256 the JDK archive must match before it's extracted. |
| `roastUrl` | `String` | see [precedence](#global-and-per-target-options) | Overrides the URL roast is downloaded from. |
| `roastSha256` | `String` | none | SHA-256 the roast archive must match before it's extracted. |
| `jarTask` | `String` | the global `jarTask` | Jar task for this target, see [precedence](#global-and-per-target-options). |
| `mainClass` | `String` | the global `mainClass` | Main class for this target, see [precedence](#global-and-per-target-options). |
| `packagingToolJdk` | `Target.PackagingToolJdk` | `HOST_JDK` | Where `jlink` and `jdeps` come from. `TARGET_JDK` runs them from the downloaded target JDK, when its OS and architecture can run on the build host. |
| `archiveFile` | `RegularFile` | `<outputDir>/<name>-<target>.zip` | Complete path of this target's output ZIP. |
| `prePackageTasks` | `List<String>` | empty | Tasks which must run before this target's package task. |
| `packageFiles` | `Map<String, RegularFile>` | empty | Files to include only in this target's package. |

#### Windows

| Option | Type | Default | Description |
|---|---|---|---|
| `icon` | `RegularFile` | none | Icon for the executable, a PNG image. |
| `useGpuHint` | `Boolean` | `true` | Ask hybrid systems to run the app on the discrete GPU. |
| `useConsole` | `Boolean` | `false` | Use a console executable, so the app prints output to a terminal. Overrides `useGpuHint`. |

The executable uses UTF-8 as its code page on Windows 10 1903 and later, so the app also starts from a folder with characters outside the system code page, such as Cyrillic on a Western European Windows. This needs a target JDK of at least 11.0.17, 17.0.5 or 19, as older updates garble any non-ASCII path.

#### macOS

Most of these options become key-value pairs in the [Info.plist file](https://developer.apple.com/documentation/bundleresources/information-property-list).

| Option | Type | Default | Description |
|---|---|---|---|
| `identifier` | `String` | required for app bundles | The bundle identifier. |
| `appBundle` | `Boolean` | `true` | Generate a `.app` bundle. With `false`, the archive holds a raw command-line executable and its runtime at its root. |
| `versionNumber` | `String` | none, recommended | `CFBundleShortVersionString`. |
| `buildNumber` | `String` | none, recommended | `CFBundleVersion`. |
| `macIcon` | `RegularFile` | none | Icon for the app bundle, an `.icns` file. |
| `copyright` | `String` | none | Human-readable copyright notice. |
| `categoryName` | `String` | none | The [app category](https://developer.apple.com/documentation/bundleresources/information-property-list/lsapplicationcategorytype). |
| `entitlementsFile` | `RegularFile` | none | [Entitlements](https://developer.apple.com/documentation/bundleresources/entitlements) file, copied into the bundle as `<humanName>.entitlements`. |
| `additionalInfoFile` | `RegularFile` | none | XML file with extra key-value pairs for `Info.plist`, formatted as they are in that file. |

### Custom jar tasks

`jarTask` can name a `Jar` task, or any other task that declares exactly one `.jar` file among its outputs, such as a ProGuard or [gr8](https://github.com/GradleUp/gr8) task. Other outputs, like mapping files, are ignored. For a task that isn't a `Jar` task you also have to set `mainClass`, globally or on the target, since it can't be read from the jar's manifest.

Construo supports the [configuration cache](https://docs.gradle.org/current/userguide/configuration_cache.html). To use it with a custom jar task, two things in the task's own configuration matter:

- Give its output jar a fixed path, or one built from another task's settings, such as `archiveFileName`. The configuration cache can't store a task that consumes an output whose path is mapped from another task's output file, such as `archiveFile`. This is a Gradle limitation: Gradle's own `Copy` and `Zip` tasks fail the same way.
- For ProGuard, pass the input jar as a file, `injars(tasks.jar.flatMap { it.archiveFile })`, not as the task, `injars(tasks.jar)`. `ProGuardTask` keeps whatever it's given, and the configuration cache can't store a task object.

```kotlin
val proguard = tasks.register<ProGuardTask>("proguard") {
    injars(tasks.jar.flatMap { it.archiveFile })
    outjars(layout.buildDirectory.file("proguard/game.jar"))
    // ...
}

construo {
    mainClass.set(application.mainClass)
    jarTask.set(proguard.name)
}
```

### Packaging the targets

Each defined target will generate a `packageXXX` task, where `XXX` is the capitalized name of the target (for example: `packageLinuxX64`). Running the task will produce a ZIP inside the `outputDir` folder containing the fully packaged app, unless that target sets an explicit `archiveFile`.
