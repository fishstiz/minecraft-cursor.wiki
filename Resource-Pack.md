> [!IMPORTANT]
> ### The Minecraft Cursor Wiki has moved to:<br> https://fishstiz.github.io/minecraft-cursor-wiki/.<br><br> This page will no longer be updated.
---
<br>

## Resource Pack Template
You can choose to start with this resource pack template which is just the built-in resource pack for Minecraft Cursor:

https://github.com/user-attachments/files/18857805/Minecraft.Cursor.v3.3.0.zip

## The File Structure
```xml
assets/
├── minecraft-cursor/   <!-- This is the namespace for Minecraft Cursor -->
│   ├── atlases/
│   │   └── cursors.json    <!-- (Optional) Settings for each Cursor --> 
│   └── textures/
│       └── cursors/
│           ├── <cursor-key>.png        <!-- The Cursor Texture -->
│           └── <cursor-key>.png.mcmeta <!-- (Optional) Animation Data -->
├── pack.mcmeta <!-- https://minecraft.wiki/w/Pack.mcmeta -->
└── pack.png    <!-- The Resource Pack Icon -->
```

### The Cursor `key`
Each cursor has an associated `key`. This is used as the file name of the texture and (optional) animation data, and the key for custom configuration in `cursors.json`.

---

<table border="0">
    <tbody>
        <tr>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/All-Cursors">
                    <p>
                        <strong>Next: All Cursors</strong>
                        <br>View all Cursors, their keys, and their uses.
                    </p>
                </a>
            </td>
        </tr>
    </tbody>
</table>
