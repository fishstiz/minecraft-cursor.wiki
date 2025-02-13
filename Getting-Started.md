Add Minecraft Cursor to your project.

Starting from 3.2.0, Minecraft Cursor artifacts will be hosted on GitHub (no authentication required). Check page history for versions below 3.2.0

## Add to the Repositories
`build.gradle`:
```gradle
repositories {
    maven {
        url = "https://github.com/fishstiz/maven/raw/m2"
    }
}
```

## Add Minecraft Cursor to your Dependencies

`gradle.properties`:
```properties
minecraftcursor_version=<version>
```
`build.gradle`:
```gradle
dependencies {
    modCompileOnly "io.github.fishstiz:minecraft-cursor-api:${project.minecraftcursor_version}"
    modRuntimeOnly "io.github.fishstiz:minecraft-cursor:${project.minecraftcursor_version}"
}
```

## (Optional) Make Minecraft Cursor a Required Dependency
You should declare Minecraft Cursor as a required dependency if need to use it directly in your mod's code. You do not need to do this if you are only using Minecraft Cursor code within [`MinecraftCursorInitializer`](https://github.com/fishstiz/minecraft-cursor/wiki/Initialization) entrypoint or, outside that, properly check if the Minecraft Cursor mod is loaded before using any of its code.

`fabric.mod.json`:
```json
"depends" {
    "minecraft-cursor": "<version>"
}
```
