> [!IMPORTANT]
> ### The Minecraft Cursor Wiki has moved to:<br> https://fishstiz.github.io/minecraft-cursor-wiki/.<br><br> This page will no longer be updated.
---
<br>

Creating new cursor types is the same as creating a [resource pack](https://github.com/fishstiz/minecraft-cursor/wiki/Resource-Pack), except you can create new keys for your custom cursor types.

Once you have prepared the assets, you can use the `CursorType#of(String)` method to create a `CursorType` object. A `CursorType` object is only a representation of your cursor type used for identification.

### The Cursor Type's `key`
Used to identify the cursor type's assets. Following the resource pack structure:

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

### Creating static `CursorType` objects
You should create final static variables or an enum for cursor types so they are easily reusable and maintainable.

```java
// Create static cursor types
public class CustomCursor {
    public static final CursorType CELL = CursorType.of("cell");
    public static final CursorType PROGRESS = CursorType.of("progress");
    public static final CursorType ZOOM = CursorType.of("zoom");
}
```
```java
// Create static custom cursor types using enum
public enum CustomCursorEnum implements CursorType {
    MOVE,
    RESIZE,
    CROSSHAIR;

    @Override
    public String getKey() {
        return this.name().toLowerCase();
    }
}
```

**After creating your cursor types**, they must be registered from [`MinecraftCursorInitializer`](https://github.com/fishstiz/minecraft-cursor/wiki/Initialization) so that Minecraft Cursor can retrieve its assets.

---

<table border="0">
    <tbody>
        <tr>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Java-API">
                    <p>
                        <strong>Previous: Getting Started</strong>
                        <br>Add Minecraft Cursor to your project.
                    </p>
                </a>
            </td>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Initialization">
                    <p>
                        <strong>Next: Initialization</strong>
                        <br>Register Cursor Types and Elements.
                    </p>
                </a>
            </td>
        </tr>
    </tbody>
</table>