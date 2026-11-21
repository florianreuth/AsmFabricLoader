# AsmFabricLoader

A series of cursed Fabric hacks and utilities that break everything.

<!-- TOC -->
* [AsmFabricLoader](#asmfabricloader)
  * [Why?](#why)
  * [Use in Gradle](#use-in-gradle)
  * [How to use](#how-to-use)
    * [PreLaunch Entry Points](#prelaunch-entry-points)
    * [Get a Java instrumentation (Requires Java 9+)](#get-a-java-instrumentation-requires-java-9)
    * [Unmixer](#unmixer)
    * [Jar Booter](#jar-booter)
    * [Early riser](#early-riser)
    * [Class Transform (Requires Java 9+)](#class-transform-requires-java-9)
      * [Setting up mappings](#setting-up-mappings)
      * [Transformer config](#transformer-config)
      * [Example transformer](#example-transformer)
      * [Registering transformers](#registering-transformers)
    * [Environments](#environments)
    * [Debug options](#debug-options)
    * [Testing](#testing)
  * [Contact](#contact)
<!-- TOC -->

## Why?

There are many use cases for direct ASM injections and the power to re-transform every loaded class.

This is basically a cleanup rewrite of [GrossFabricHacks](https://github.com/Devan-Kerman/GrossFabricHacks/tree/master)
using the [ClassTransform](https://www.github.com/Lenni0451/ClassTransform)
and [Reflect](https://www.github.com/Lenni0451/Reflect) libraries.

It also provides the same functionality as [MixinSquared](https://github.com/Bawnorton/MixinSquared).

## Use in Gradle

If you want to depend on AsmFabricLoader in your own project, use the Maven repository here:

https://mvnrepository.com/artifact/de.florianreuth/asmfabricloader

or

https://maven.florianreuth.de/#/snapshots/de/florianreuth/asmfabricloader (for snapshots)

The repository page includes the latest coordinates and setup instructions.

Jar builds can be downloaded from my build server: https://build.florianreuth.de/job/AsmFabricLoader/

## How to use

AsmFabricLoader allows you to access a series of utilities and hacks to make your life easier.

### PreLaunch Entry Points

AsmFabricLoader adds an even more early entry point than FabricMC's `PreLaunchEntrypoint`.

You can use the `PrePreLaunchEntrypoint`, which will be called when Fabric bootstraps the mixin service. The name of the
entry point is `afl:prePreLaunch`.

The `PrePrePreLaunchEntrypoint` is the earliest entry point possible. It is getting bootstrapped before the loader even
starts. The name of the entry point is `afl:prePrePreLaunch`.

You can use both just like the `PreLaunchEntrypoint` from FabricMC.

### Get a Java instrumentation (Requires Java 9+)

AsmFabricLoader allows you to get a Java instrumentation instance which you can use to transform classes directly.

You can use the `InstrumentationEntrypoint` to get the instrumentation instance. The name of the entry point is
`afl:instrumentation`.

### Unmixer

AsmFabricLoader adds a new API which allows you to unload Mixin classes meaning they aren't injected anymore. This is
useful if another mod is breaking your Mixins or if you want to unload Mixins after they have been applied.

```java
final Unmixer unmixer = AsmFabricLoader.getLoader().getUnmixer();

// This method accepts the mixin classes of all loaded mods including the Fabric internals
unmixer.unloadMixinClass("net/fabricmc/api/mixin/v1/MixinEnvironment");
```

You can also use the Unmixer via the `fabric.mod.json` file:

```json
{
    "custom": {
        "afl:unmixer": [
            "net.fabricmc.api.mixin.v1.MixinEnvironment"
        ]
    }
}
```

You can also group the packages together:

```json
{
    "custom": {
        "afl:unmixer": {
            "net.fabricmc.api.mixin.v1": [
                "MixinEnvironment"
            ]
        }
    }
}
```

### Jar Booter

AsmFabricLoader allows you to define a list of folders where it will load all jar files from to the front of the
classpath. This can be useful if you want to allow the user to replace a library jar file you are using with a different
version.

```json
{
    "custom": {
        "afl:jarbooter": [
            "libs"
        ]
    }
}
```

This will load all jar files from the run directory/libs folder to the front of the classpath.

### Early riser

Utility to create and invoke mod entrypoints before Fabric has finished loading entrypoints. See the `EarlyRiser` class

### Class Transform (Requires Java 9+)

AsmFabricLoader bootstraps the [ClassTransform](https://www.github.com/Lenni0451/ClassTransform) library which allows
you to transform classes directly without using Mixins.

#### Setting up mappings

AsmFabricLoader uses tiny mappings internally to remap Minecraft classes for transformers.

Mappings are only needed for Minecraft versions below 26.1. Since 26.1 the game is no longer obfuscated, so mappings
are neither loaded nor required there. They are also not loaded in development environments.

AsmFabricLoader itself **does not** ship these mappings. Your mod has to provide the Tiny mappings file so that AFL can
load it at runtime.

AsmFabricLoader looks for a resource named:

- `/afl_mappings.tiny`

You can override this path per mod via `fabric.mod.json` using `afl:mappings_path`. The value must be a string and is
resolved as a resource path inside the mod jar (a leading / is added automatically if missing), for example:

```json
{
    "custom": {
        "afl:mappings_path": "custom/afl_mappings.tiny"
    }
}
```

Example for **Gradle Kotlin DSL** (`build.gradle.kts`) in your mod project:

```kotlin
tasks {
    jar {
        dependsOn(configurations["mappings"])
        val mappingsJar = configurations["mappings"].resolvedConfiguration.resolvedArtifacts.firstOrNull {
            it.name.contains("mappings") || it.name.contains("yarn")
        }?.file

        if (mappingsJar != null && mappingsJar.exists()) {
            val mappingsFile = zipTree(mappingsJar).matching {
                include("mappings/mappings.tiny")
            }.singleFile

            from(mappingsFile) {
                rename { "afl_mappings.tiny" }
            }
        }
    }
}
```

Example for **Gradle Groovy DSL** (`build.gradle`) in your mod project:

```groovy
tasks {
    jar {
        dependsOn(configurations.mappings)
        def mappingsJar = configurations.mappings
            .resolvedConfiguration
            .resolvedArtifacts
            .find { it.name.contains("mappings") || it.name.contains("yarn") }
            ?.file

        if (mappingsJar != null && mappingsJar.exists()) {
            def mappingsFile = zipTree(mappingsJar).matching {
                include "mappings/mappings.tiny"
            }.singleFile

            from(mappingsFile) {
                rename { "afl_mappings.tiny" }
            }
        }
    }
}
```

#### Transformer config

You just have to create a json file called `<modid>.classtransform.json` in your resources folder and add the following

```json
{
    "package": "net.example.injection.transformer",
    "java": [
    ],
    "mixins": [
    ]
}
```

The `package` field is the package where your transformers are located.

Now AsmFabricLoader provides two ways to add transformers to the ClassTransform library:

The `java` field will apply all the transformers using a runtime injected java agent after Mixins and the loader has
been initialized. Meaning you can transform all classes in your runtime, even Java standard library classes.

The `mixins` field will apply all the transformers before Mixins are getting applied, therefore you can only add
transformers targeting other mods mixin classes. These transformers will be applied before those Mixins are getting
applied to the game code, this is basically a replacement for [MixinSquared](https://github.com/Bawnorton/MixinSquared).

#### Example transformer

```java
@CTransformer(String.class)
public class Test {

    @CInline
    @CInject(method = "equals", target = @CTarget("HEAD"))
    public void printInput(Object anObject, InjectionCallback callback) {
        System.out.println("Input: " + anObject);
    }

}
```

#### Registering transformers

To register your json file, you have to add the following to your `fabric.mod.json` file:

```json
{
    "custom": {
        "afl:classtransform": "<modid>.classtransform.json"
    }
}
```

You can also register multiple config files using an array:

```json
{
    "custom": {
        "afl:classtransform": [
            "<modid>.classtransform.json",
            "<modid>.other.classtransform.json"
        ]
    }
}
```

### Environments

AsmFabricLoader allows you to limit the execution of all the features to specific environments. This can be useful if
you want to use the same mod jar file for multiple environments.

This snippet will only apply the unmixer if the mod is loaded on the client:

```json
{
    "custom": {
        "afl:client:unmixer": [
        ]
    }
}
```

### Debug options

There are a few system properties you can enable to debug AsmFabricLoader:

```-Dasmfabricloader.debug=true``` will print a lot of useful debug information including loading states

```-Dclasstransform.dumpClasses=``` will dump all classes transformed by ClassTransform to `run directory` /
`classtransform`

### Testing

The `asmfabricloader-test-mod` submodule contains a Fabric mod to test various features of AsmFabricLoader. You can run the tests by
building both root project and the test mod project and then running them in a production environment.

A test running successfully will be indicated by the following message in the console:

```
[TestMod] <NameOfTheTest> passed!
```

All tests have been passed if you see the following message in the console:

```
[TestMod] All tests passed!
```

## Contact

- Issues: https://github.com/florianreuth/AsmFabricLoader/issues
- Discord: https://florianreuth.de/discord
