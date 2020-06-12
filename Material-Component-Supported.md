Material-UI-Swing supported the following components:

- [Button](https://github.com/vincenzopalazzo/material-ui-swing/wiki/Material-Component-Supported#button)
  - [Contained button]()
  - [Outline button]()
  - [Text button]()
- [Text Field]()
- [Selection controls]()
  - [CheckBox]()
  - [RadioButton]()
  - [Toggle]()
     - [Switches]()
     - [Toggle button]()
- [Sliders]()
- [Progress indicators]()
- [Dialogs]()
- [Divider]()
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

## Using UIManager directly

Swing L&F used a UIManager to configure all L&F propriety, material-ui-swing doesn't support all native constant at this time but we will want to improve the library to use the major native constant used inside this Swing API.

```java
   UIManager.put("Button[border].enable", false);
   UIManager.put("Button[border].toAll", false); 
   // Othes UIManager proprieties
```
All propriety supported inside the material-ui-swing.

https://github.com/vincenzopalazzo/material-ui-swing/blob/b6332f7471f5157247b98d4d02bc9dd65e48c436/src/main/java/mdlaf/MaterialLookAndFeel.java#L244-L269


## Using MaterialTheming System

We speak more about MaterialTheming system in the next chapter ["Introducing to MaterialTheming System"](), but the library implement a personal theming system to configure the UIManager without use directly the UIManager.
You can configure UIManager with the following propriety to have the "Material button contained style".

You can create a personal theme with the following steps and inside it you can set the personal setting to have the "Contained material button" style.

1. Create new class and this class should extend the [AbstractMaterialTheming](https://github.com/vincenzopalazzo/material-ui-swing/blob/master/src/main/java/mdlaf/themes/AbstractMaterialTheme.java)
2. Implement your change inside the methods installColors().
3. Override the get method to disable the border in buttons.
4. Override your theme name.
5. Change the theme inside the L&F.

Explain previous passage with the code:

1.

```
TODO code
```

2.

```
TODO CODE
``

3.

```
TODO CODE
```

4.

```
TODO CODE
```

5. 

```
TODO code
```

This list of examples explains the method of support from the library to change the style at the default style.

For the rest of the session, we will post the actual component effect with the actual UIManager propriety.

## Buttons

UIManager buttons configurations, the

```
CODE
```

