Material-UI-Swing supported the following components:

- [Button]()
  - [Contained button]()
  - [Outline button]()
  - [Text button]()
- [Text Field]()
- [Selection controls]()
  - [CheckBox]()
  - [RadioButton]()
  - [ToggleButton]()
     - [Switches]()
     - []()
- [Sliders]()
- [Progress indicators]()
- [Dialogs]()
- [Menus]()
- [Lists]()
- [Data tables]()
- [Tree]()

# Button

Material-ui-swing support all material buttons style (except the animation on click), by default the material used the following styles:

- Normal Button: _Outline button_
- Default Button: _Contained button_
- Button with an icon: _Contained button_

In addition, the mouse hover effect on the component is enabled by default, but if you want to modify the personal style of the component, you can use three different way:

- MaterialButtonUI class;
- UIManager directly;
- MaterialTheming.

## MaterialButtonUI class

## Implement Contained button with MaterialButtonUI

The class MaterialButtonUI have all propriety protected and you can manage the behavior with inside the method `installUI`.

For example, with the following code, you can have the same effect of the Contained button.

```java
public class ContainedButtonUI extends MaterialButtonUI {

    //The propriety order inside the method installUI is important
    //because some propriety should be override
    @Override
    public void installUI(JComponent c) {
        super.mouseHoverEnabled = false;
        super.installUI(c);
        super.mouseHoverEnabled = true;
        super.colorMouseHoverNormalButton = MaterialColors.PURPLE_500;
        super.background = MaterialColors.PURPLE_700;
        c.setBackground(super.background);

        if(super.mouseHoverEnabled){
            c.addMouseListener(
                    MaterialUIMovement.getMovement(c, this.colorMouseHoverNormalButton)
            );
        }
        //If you want use this style also for Default button
       // super.defaultBackground = MaterialColors.PURPLE_700;
        //super.colorMouseHoverDefaultButton = MaterialColors.PURPLE_500;
        super.borderEnabled = false;
    }
```