> [!IMPORTANT]
> ### The Minecraft Cursor Wiki has moved to:<br> https://fishstiz.github.io/minecraft-cursor-wiki/.<br><br> This page will no longer be updated.
---
<br>

The size of the texture is _strictly_ **32x32 pixels** and must be in **`.png`** format. 

The file name of the texture must be the [key](https://github.com/fishstiz/minecraft-cursor/wiki/All-Cursors) of the cursor you want to customize.

**Example Customizing the Default cursor**:

<img src="https://github.com/user-attachments/assets/cbbda777-48ed-403c-b6c7-4f59eead5245" width="512" alt="example">
<br><br>
<img src="https://github.com/user-attachments/assets/f380110b-da59-49ac-9acd-1df8237afc9f" width="512" alt="example">

## Animated Textures

1. To create animated textures, start with the standard 32x32 cursor texture. This will be the start of the sprite sheet.
   - This also serves as the fallback cursor when the user disables the animation of the cursor or if the animation data does not load.

    <br>
    <img src="https://github.com/user-attachments/assets/f380110b-da59-49ac-9acd-1df8237afc9f" width="512" alt="example">

2. Add frames by expanding the image downwards. Each frame is just another 32x32 cursor texture. 
   - The entire image height must be divisible by 32 pixels, while the width must remain 32 pixels.
   - Frames are identified by their index starting at 0, meaning the first frame is identified as frame `0`, the next frame as frame `1`, and so on.
   - There is no hard limit to how many frames you can add besides your allocated memory. 

    <br>
    <img src="https://github.com/user-attachments/assets/1af77df4-dc54-4ba0-ba5b-0210515b3281" width="512" alt="example"> 

3. Register the texture as an animated texture by adding a `<key>.png.mcmeta` file. Here is where you can also add [animation data](#animation-data).

   <img src="https://github.com/user-attachments/assets/5eb7b484-f29c-4816-8672-4896fa045f02" width="512" alt="example"> 
   <br><br><strong><code>default.png.mcmeta</code></strong>:
   <img src="https://github.com/user-attachments/assets/2f3ea94d-0f4e-44e2-a66c-334681d7f988" width="" alt="example">

### Animation Data
The existence of the `<key>.png.mcmeta` file tells Minecraft Cursor that `<key>.png` is an animated texture. It also specifies the animation data. 

It is in JSON format and can be opened with any text editor, preferably code editors like Notepad++ to aid with formatting.

<table>
  <thead>
    <th>Key</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </thead>
  <tbody>
    <tr>
      <td><code>mode</code>&nbsp;<sup>optional</sup></td>
      <td><code>String</code></td>
      <td><code>loop</code></td>
      <td>
        <p>Determines the animation mode.</p>          
        <table>
          <thead>
            <tr><th colspan="2" align="left">Animation Modes</th></tr>
            <tr>
              <th>Name</th>
              <th>Description</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><code>loop</code></td>
              <td>Repeats in a continuous loop. The default mode.</td>
            </tr>
            <tr>
              <td><code>loop_reverse</code></td>
              <td>Repeats in a continuous loop but in reverse.</td>
            </tr>
            <tr>
              <td><code>forwards</code></td>
              <td>Plays the animation and stops at the last frame.</td>
            </tr>
            <tr>
              <td><code>reverse</code></td>
              <td>Plays the animation in reverse and stops at the first frame.</td>
            </tr>
            <tr>
              <td><code>oscillate</code></td>
              <td>Loops back and forth continuously.</td>
            </tr>
            <tr>
              <td><code>random</code></td>
              <td>Randomly selects frames in a loop. Does not repeat the same frame twice.</td>
            </tr>
            <tr>
              <td><code>random_cycle</code></td>
              <td>Randomly selects frames in a loop, cycling through all frames before repeating.</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td><code>frametime</code>&nbsp;<sup>optional</sup></td>
      <td><code>int</code></td>
      <td><code>1</code></td>
      <td>The amount of ticks per frame. Minimum value: <code>1</code>.</td>
    </tr>
    <tr>
      <td><code>frames</code>&nbsp;<sup>optional</sup></td>
      <td><code>Array</code></td>
      <td><code>null</code></td>
      <td>
        <p>Determines the order and/or time of the frames to be played.</p>
        <ul>
          <li>If this is <code>null</code>, then the frames will be auto-generated based on the sprite sheet and the given <code>frametime</code>.</li>
          <li>Array elements can either be an <strong><code>int</code></strong> or a <strong><code>Frame</code></strong> object.</li>
        </ul>
        <table>
          <thead><th><code>int</code></th></thead>
          <tbody><tr><td>Specifies the index of the frame on the sprite sheet starting at <code>0</code></td></tr></tbody>
        </table>
        <table>
          <thead>
            <tr><th colspan="3" align="left">Frame</th><tr>
            <tr>            
              <th>Key</th>
              <th>Type</th>
              <th>Description</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><code>index</code>&nbsp;<sup>required</sup></td>
              <td><code>int</code></td>
              <td>The index of the frame on the sprite sheet starting at <code>0</code>.</td>
            </tr>
            <tr>
              <td><code>time</code>&nbsp;<sup>required</sup></td>
              <td><code>int</code></td>
              <td>The <code>frametime</code> of the frame. Minimum value: <code>1</code>.</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

**Example `<key>.png.mcmeta` file**:
```json
{
  "mode": "loop",
  "frametime": 1,
  "frames": [{ "index": 0, "time": 2 }, 1, 2, 3, 2]
}
```

### Limitations

- Interpolation is not feasible as the cursors are not being custom rendered. Minecraft Cursor simply changes the look of the native cursor, with each frame essentially being its own cursor. This is to maximize mod compatibility.
- Minecraft Cursor relies on Minecraft's render loop which is based on the user's frame rate. If this is paused or slowed down, the animation will also pause or slow down.

## Practical Examples

For more examples, you can take a look at the built-in textures of Minecraft Cursor in the source files: https://github.com/fishstiz/minecraft-cursor/tree/release/1.21.4/common/src/main/resources/assets/minecraft-cursor/textures/cursors.

---

<table border="0">
    <tbody>
        <tr>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/All-Cursors">
                    <p>
                        <strong>Previous: All Cursors</strong>
                        <br>View all Cursors, their keys, and their uses.
                    </p>
                </a>
            </td>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Resource-Pack-Settings">
                    <p>
                        <strong>Next: Custom Settings</strong>
                        <br>Specify custom settings for each cursor.
                    </p>
                </a>
            </td>
        </tr>
    </tbody>
</table>