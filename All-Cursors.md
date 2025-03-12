> [!IMPORTANT]
> ### The Minecraft Cursor Wiki has moved to:<br> https://fishstiz.github.io/minecraft-cursor-wiki/.<br><br> This page will no longer be updated.
---
<br>

> **Note**: Mods can register new cursors using the Java API.

<table>
  <thead>
    <tr>
      <th>Cursor Name</th>
      <th>Key</th>
      <th>Image</th>
      <th>When it is used</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Default</td>
      <td><code>default</code></td>
      <td><img src="https://github.com/user-attachments/assets/6c632b54-e284-47a0-8634-f4ba1ef03f29" width="32" alt="default"/></td>
      <td>
        <ul>
          <li>The default cursor.</li>
          <li>If another cursor is disabled.</li>
        </ul>
        <p>Replaces <code>GLFW_ARROW_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Pointer</td>
      <td><code>pointer</code></td>
      <td><img src="https://github.com/user-attachments/assets/83a41d81-5a0b-4399-8d70-61ca421117c0" width="32" alt="pointer"/></td>
      <td>
        <span>Hovered over:</span>
        <ul>
          <li>Discoverable <code>PressableWidget</code> elements.</li>
          <li>Inventory slots with item/s.</li>
          <li>Creative inventory tabs.</li>
          <li>Recipe book tabs and recipes.</li>
          <li>Available enchantments in the enchanting table.</li>
          <li>Available stonecutter recipes.</li>
          <li>Available loom patterns.</li>
          <li>Crafter slots.</li>
        </ul>
        <p>Replaces <code>GLFW_POINTING_HAND_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Text</td>
      <td><code>text</code></td>
      <td><img src="https://github.com/user-attachments/assets/049fc447-6f3f-4c7a-a0a2-b87d0348c593" width="32" alt="text"/></td>
      <td>
        <ul>
          <li>Hovered over discoverable <code>TextFieldWidget</code> elements.</li>
          <li>Hovered inside Book and Quill book.</li>
        </ul>
        <p>Replaces <code>GLFW_IBEAM_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Grabbing</td>
      <td><code>grabbing</code></td>
      <td><img src="https://github.com/user-attachments/assets/bdcd6392-a8bb-40af-b2fa-10a465363545" width="32" alt="grabbing"/></td>
      <td>
        <ul>
          <li>Grabbing items.</li>
          <li>Dragging the slider in discoverable <code>SliderWidget</code> elements.</li>
        </ul>
        <p>Replaces <code>GLFW_RESIZE_ALL_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Shift</td>
      <td><code>shift</code></td>
      <td><img src="https://github.com/user-attachments/assets/27f97a5c-be91-45c9-ad5d-91a5e162fb50" width="32" alt="shift"/></td>
      <td>
        <span>Shift is pressed and mouse is hovered over:</span>
        <ul>
          <li>Inventory slots with item/s.</li>
          <li>Creative inventory destroy item slot.</li>
          <li>Recipe book recipes.</li>
          <li>Villager trade offers.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Busy</td>
      <td><code>busy</code></td>
      <td><img src="https://github.com/user-attachments/assets/2b4e338a-7068-4998-8f79-e7ccfc3a97fa" width="32" alt="busy"/></td>
      <td>
        <span>In loading screens: </span>
        <ul>
          <li><code>MessageScreen</code></li>
          <li><code>DownloadingTerrainScreen</code></li>
          <li><code>ProgressScreen</code></li>
          <li><code>LevelLoadingScreen</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Crosshair</td>
      <td><code>crosshair</code></td>
      <td><img src="https://github.com/user-attachments/assets/523bb588-a839-4e82-b09a-6b00d1564362" width="32" alt="crosshair"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_CROSSHAIR_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Resize EW</td>
      <td><code>resize_ew</code></td>
      <td><img src="https://github.com/user-attachments/assets/c83f1b8c-c50a-46ba-b9ee-5b30aec64dba" width="32" alt="resize_ew"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_RESIZE_EW_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Resize NS</td>
      <td><code>resize_ns</code></td>
      <td><img src="https://github.com/user-attachments/assets/f02bef60-8cdc-4bc1-b193-84cbd8dd3522" width="32" alt="resize_ns"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_RESIZE_NS_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Resize NWSE</td>
      <td><code>resize_nwse</code></td>
      <td><img src="https://github.com/user-attachments/assets/8cdad669-3294-496e-8168-680f10052db7" width="32" alt="resize_nwse"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_RESIZE_NWSE_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Resize NESW</td>
      <td><code>resize_nesw</code></td>
      <td><img src="https://github.com/user-attachments/assets/843b09e1-a4cc-47a9-97ad-b619a252bc4f" width="32" alt="resize_nesw"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_RESIZE_NESW_CURSOR</code>.</p>
      </td>
    </tr>
    <tr>
      <td>Not Allowed</td>
      <td><code>not_allowed</code></td>
      <td><img src="https://github.com/user-attachments/assets/5c4628ab-67dc-42d2-a25e-ca66014e1a9c" width="32" alt="not_allowed"/></td>
      <td>
        <p>Unused and replaces <code>GLFW_NOT_ALLOWED_CURSOR</code>.</p>
      </td>
    </tr>
  </tbody>
</table>

---

<table border="0">
    <tbody>
        <tr>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Resource-Pack">
                    <p>
                        <strong>Previous: Getting Started</strong>
                        <br>Understand the resource pack's file structure.
                    </p>
                </a>
            </td>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Create-Cursor-Textures">
                    <p>
                        <strong>Next: Create Cursor Textures</strong>
                        <br>Image specifications and animations.
                    </p>
                </a>
            </td>
        </tr>
    </tbody>
</table>
