Welcome to the StyledComponents guide: Delphi VCL Buttons and Toolbar with Custom Graphic Styles, and an advanced, full-customizable TaskDialog, also with animations!

### Actual official version: 3.2.1

| Component | Description |
| - | - |
| ![OK_BUTTON_GRAPH_128.png](./Images/OK_GRAPH_BUTTON_128.png) | **TStyledGraphicButton** is a "pure" Graphic Button with Styles (eg. Classic, Bootstrap, Angular, Basic-Color, SVG-Color) with support of ImageList, Action and full configuration of five states: Normal, Pressed, Selected, Hot and Disabled. You can use it also into a TVirtualList component.|
| ![OK_BUTTON_128.png](./Images/OK_BUTTON_128.png) | **TStyledButton** is classic "button control" with Styles (eg. Classic, Bootstrap, Angular, Basic-Color, SVG-Color) with support of ImageList, Action and full configuration of five states: Normal, Pressed, Selected, Hot and Disabled, plus Focus and TabStop support. You can easily replace all of your TButton and TBitBtn components.|
| ![TOOL_BAR_128.png](./Images/TOOL_BAR_128.png) | **TStyledToolbar** is a Toolbar that uses StyledToolButton, with full customizable of every button style and full control over the size of the buttons, also when Captions are visible. The width and height of the StyledToolButtons inside, do not depends on Caption size, as in classic TToolBar.|
| ![StyledDbNavigator_128.png](./Images/StyledDbNavigator_128.png) | **TStyledDbNavigator** is a special "DbNavigator" component, with Styles (eg. Classic, Bootstrap, Angular, Basic-Color, SVG-Color), plus Button captions and better "move" icons in vertical mode. |
| ![StyledTaskDialog_128.png](./Images/StyledTaskDialog_128.png) | **TStyledTaskDialog** is a special "TaskDialog" component (to replace MessageDlg and TaskDlg) with custom Button Captions and Icons. Using a special Form you can show a full customizable Dialog. Using Skia4Delpghi you can show animated dialogs!|

---

## Installation of Packages for Delphi (from XE6 to Delphi 12) ##

Open the package group **Vcl.StyledComponents.groupproj** from the correct folder of your Delphi version (eg. \StyledComponents\Packages\D12).

Then build the run-time package: **StyledComponentsDXX** and install the design-time package: **dclStyledComponentsDXX**.

Remember to add the **"{Folder}\StyledComponents\source"** path to use the components in your application or the library path **"{Folder}\StyledComponents\Lib\DXX\WinXX\Release"**

*if you need package for other Delphi version not included (newer than XE6) please add a new [Issue](https://github.com/EtheaDev/StyledComponents/issues)*

## Components ##

- [TStyledGraphicButton and TStyledButton](TStyledButton)
- [TStyledToolbar](TStyledToolbar)
- [TStyledDbNavigator](TStyledDbNavigator)
- [TStyledTaskDialog](TStyledTaskDialog)

***List of available StyleFamily***
- **Classic**: a collection of Styles similar to [VCLStyled TButton](https://docwiki.embarcadero.com/RADStudio/Athens/en/Tutorial:_Using_TControl.StyleElements_in_VCL_Applications)
- **Bootstrap**: a collection of Styles similar to [Bootstrap buttons](https://getbootstrap.com/docs/4.0/components/buttons/)
- **Angular-Light**: a collection of styles similar to [Angular buttons](https://material.angular.io/components/button/overview)
- **Angular-Dark**: a collection of styles similar to [Angular buttons](https://material.angular.io/components/button/overview)
- **Basic-Color**: a collection of styles based to Delphi "normal" and "System" [Color collection](https://docwiki.embarcadero.com/RADStudio/Alexandria/en/Color_Constants)
- **SVG-Color**: a collection of styles based to Delphi "AlphaColors" [Color collection](https://johndecember.com/html/spec/colorsvghex.html)

***New Rounded Button Style***

NOTICE: from Version 3.2 the new **StyleDrawType: btRoundRect** (the new default) has been added.

The "old default" btRounded is now used to show "full-rounded" button (as in new Chrome Refresh 2023 UI), but is not the default.

_Before 3.2 version_

StyleDrawType<br>`btRounded (default)`|StyleDrawType<br>`btRect`|StyleDrawType<br>`btEllipse`|
| :-- | :-- | :-- |
|![RoundRect](./Images/Examples/Classic_Normal_Windows_btRoundRect.png)|![btRect](./Images/Examples/Classic_Normal_Windows_btRect.png)|![Ellipse](./Images/Examples/Classic_Normal_Windows_btEllipse.png)|

_From 3.2 version_

StyleDrawType<br>`btRoundRect (default)`|StyleDrawType<br>`btRect`|StyleDrawType<br>`btRounded`|StyleDrawType<br>`btEllipse`|
| :-- | :-- | :-- | :-- |
|![RoundRect](./Images/Examples/Classic_Normal_Windows_btRoundRect.png)|![Classic_Normal_Windows_btRect](./Images/Examples/Classic_Normal_Windows_btRect.png)|![Rounded](./Images/Examples/Classic_Normal_Windows_btRounded.png)|![Ellipse](./Images/Examples/Classic_Normal_Windows_btEllipse.png)|

_Be careful with your existing dfm and code files: if you have stored StyleDrawType = btRounded you must change it with btRoundRect, or remove it, because is the default value._

---

_In this picture the new "full-rounded" Style introduced in 3.2 version, in "VCL-Styled" Style Demo_

![RoundedButtons.jpg](./Images/RoundedButtons.jpg)

---

***Control the default rendering styles for any Styled Buttons, Toolbars and Dbnavigator***

It's possible to redefine at global application level the default Drawing styles for any Components, adding some line in your project file. For Example:

Add those units in uses of dpr:
```Pascal
  Vcl.StyledButton,
  Vcl.ButtonStylesAttributes,
  Vcl.StyledDbNavigator,
  Vcl.StyledToolbar,
```
Add those lines in After Application.Initialize in dpr code:
```Pascal
  TStyledButton.RegisterDefaultRenderingStyle(btRounded);
  TStyledDbNavigator.RegisterDefaultRenderingStyle(btRounded);
  TStyledToolbar.RegisterDefaultRenderingStyle(btRect);
```
You can also use a Family/Class/Appearance of any type, for example:

```Pascal
TStyledButton.RegisterDefaultRenderingStyle(btRoundRect, BOOTSTRAP_FAMILY, btn_primary, BOOTSTRAP_NORMAL);
```
---

## Examples ##
- [Style Button Examples](StyledButton-Examples)
- [Styled Toolbar Examples](StyledToolbar-Examples)
- [Styled DbNavigator Examples](StyledDbNavigator-Examples)
- [Styled TaskDialog Examples](StyledTaskDialog-Examples)

## License

Licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0), (the "License")
