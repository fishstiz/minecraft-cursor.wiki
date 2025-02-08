Add Minecraft Cursor to your project using the Modrinth Maven.

Check this <a target="_blank" href="https://support.modrinth.com/en/articles/8801191-modrinth-maven">article</a> for more info on how to use the Modrinth Maven.

## Add Modrinth Maven to the Repositories
`build.gradle`:
```gradle
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
    }
}
```

## Add Minecraft Cursor to your Dependencies
The Developer API was introduced in Minecraft Cursor version **3.1.0**

Check the <a target="_blank" href="https://modrinth.com/mod/minecraft-cursor/versions">available versions</a> from the Modrinth page. 

`gradle.properties`:
```properties
minecraftcursor_version=version starting from 3.1.0
```
`build.gradle`:
```gradle
dependencies {
    modImplementation "maven.modrinth:minecraft-cursor:${project.minecraftcursor_version}"
}
```

## (Optional) Make Minecraft Cursor a Required Dependency
You should declare Minecraft Cursor as a required dependency if need to use it directly in your mod's code. You do not need to do this if you are only using Minecraft Cursor code within [`MinecraftCursorInitializer`](https://github.com/fishstiz/minecraft-cursor/wiki/Initialization) or, outside that, check if the Minecraft Cursor mod is loaded before using any of its code.

`fabric.mod.json`:
```json
"depends" {
    "minecraft-cursor": "version starting from 3.1.0"
}
```
