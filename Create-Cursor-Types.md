Follow the Resource Pack Support section in [`README.md`](https://github.com/fishstiz/minecraft-cursor/blob/master/README.md) for more info on the asset creation of your custom cursor. You do not have to recreate the standard available cursors if not needed. You can simply create the assets with new names following the same resource pack structure.

Once you have prepared the assets, you can use the `CursorType#of(String)` method to create a `CursorType` object. A `CursorType` object is only a representation of your cursor type used for identification.

Cursor types must be registered in [`MinecraftCursorInitializer`](https://github.com/fishstiz/minecraft-cursor/wiki/Initialization) so that Minecraft Cursor can retrieve its assets.

### The Cursor Type's `key`
Used to identify the cursor type's assets.

- This should be the filename of the cursor type:
    ```
    assets/
    └── minecraft-cursor/
        └── textures/
            └── cursors/
                └── <key>.png
    ```
- This is the key for custom settings in `cursors.json`:
    ```json
    {
      "settings": {
        "<key>": {
          "xhot": 3,
          "yhot": 3
        }
      }
    }
    ```
- Add the translation entry for your cursor type:
    ```json
    {
      "minecraft-cursor.options.cursor-type.<key>": "Custom"
    }
    ```
### Creating a `CursorType` object
Using `CursorType#of(String)`:
```java
CursorType customCursor = CursorType.of("custom-cursor");
```
You can also create a `CursorType` using `CursorTypeRegistrar#register(String)` to immediately register it. You will have to access the `CursorTypeRegistrar` instance from [`MinecraftCursorInitializer`](https://github.com/fishstiz/minecraft-cursor/wiki/Initializatio) 
```java
CursorType customCursor = cursorRegistrar.register("custom-cursor");
```

### Creating static `CursorType` objects
You should create final static variables or an enum for cursor types so they are easily reusable and maintainable.

```java
// Create custom cursor types using enum
public enum CustomCursor implements CursorType {
    MOVE("move"),
    RESIZE("resize"),
    CROSSHAIR("crosshair");

    private final String key;

    CustomCursor(String key) {
        this.key = key;
    }

    @Override
    public String getKey() {
        return this.key;
    }
}
```
```java
// Register all cursor types from the CustomCursor enum
cursorRegistrar.register(CustomCursor.values());
```