The <code>CursorProvider</code> interface provides a more declarative alternative to the element registration system. Elements that implement `CursorProvider` can directly declare which cursor type to be applied when it is being hovered by the mouse using 
<code>CursorProvider#getCursorType(mouseX, mouseY)</code>.

> **Note**: The element must be an instance of `net.minecraft.gui.Element`. It must either be the current screen itself or be accessible from the current screen or from its parent element using the `ParentElement#children()` method. 
>
> Any container or nested container must be an instance of `net.minecraft.gui.ParentElement` and accessible via the `ParentElement#children()` method. This accessibility must be maintained through the entire element hierarchy, starting from the current screen down to the deepest nested parent element.  

## Implementing `CursorProvider`
- **For Required Dependencies**: Implement `CursorProvider` directly in your element class.
    ```java
    public class MyButton extends ClickableWidget implements CursorProvider {
        // ... your other methods

        @Override
        public CursorType getCursorType(double mouseX, double mouseY) {
            return CursorType.POINTER;
        }
    }
    ```
- **For Optional Dependencies**: You may create a subclass of your element that implements `CursorProvider`. In your element factory method, check if `minecraft-cursor` is loaded before using the subclass.
  
    `MyButton`:
    ```java
    public class MyButton extends ClickableWidget {
        // ... your methods
    }
    ```
    `MyButtonCursorProvider`:
    ```java
    public class MyButtonCursorProvider extends MyButton implements CursorProvider {
        @Override 
        public CursorType getCursorType(double mouseX, double mouseY) {
            return CursorType.POINTER;
        }
    }
    ```
    `MyButton` factory method:
    ```java 
    public MyButton createButton() {
        Supplier<MyButton> buttonSupplier = MyButton::new;
        if (FabricLoader.getInstance().isModLoaded("minecraft-cursor")) {
            buttonSupplier = MyButtonCursorProvider::new;
        }
        return buttonSupplier.get();
    }
    ```

## Implement `CursorProvider` to your custom `Screen`
`CursorProvider` can also be implemented in custom screens because `Screen` is an `Element`. The method 
`CursorProvider#getCursorType(mouseX, mouseY)` will be invoked after each render call—assuming your custom `Screen` 
behaves like a typical `Screen` (it is still only invoked when `Element#isMouseOver(mouseX, mouseY)` returns `true`).

This approach offers greater control over the cursor type at the screen level, allowing you to manage cursor behavior based on the state of your elements or other custom conditions. 

It also helps you avoid the complexity of dealing with the element/parent element hierarchy, making it easier to handle the cursor type of nested elements.
```java
public class MyScreen extends Screen implements CursorProvider {
    // ...

    private CustomTableWidget tableWidget;
    private boolean isLoading;
    private boolean isSelecting;

    @Override
    public CursorType getCursorType(double mouseX, double mouseY) {
        if (isLoading) {
            return CustomCursor.WAIT; 
        }
        if (isSelecting) {
            return CustomCursor.CROSSHAIR;
        }
        if (tableWidget.isMouseOver(mouseX, mouseY)) {
            return CustomCursor.CELL;
        }
        return CursorType.DEFAULT;
    }
}
```

## Practical Examples

For more examples, you can take a look at the source code of Minecraft Cursor: 

> **Disclaimer**: The actual screens and widgets may not be representative of practical examples, but you can still refer to the `CursorProvider` implementation.

- https://github.com/fishstiz/minecraft-cursor/blob/master/src/main/java/io/github/fishstiz/minecraftcursor/gui/widget/SelectedCursorHotspotWidget.java

- https://github.com/fishstiz/minecraft-cursor/blob/master/src/main/java/io/github/fishstiz/minecraftcursor/gui/widget/SelectedCursorTestWidget.java

- https://github.com/fishstiz/minecraft-cursor/blob/master/src/main/java/io/github/fishstiz/minecraftcursor/gui/screen/MoreOptionsScreen.java

---

<table border="0">
    <tbody>
        <tr>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/Initialization">
                    <p>
                        <strong>Previous: Initialization</strong>
                        <br>Register Cursor Types and Elements.
                    </p>
                </a>
            </td>
            <td>
                <a style="text-decoration: none" href="https://github.com/fishstiz/minecraft-cursor/wiki/CursorController">
                    <p>
                        <strong>Next: CursorController Instance</strong>
                        <br>Directly control the current cursor type.
                    </p>
                </a>
            </td>
        </tr>
    </tbody>
</table>