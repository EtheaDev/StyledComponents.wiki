# Interposer Unit (Vcl.StyledComponentsHooks)
Using the Vcl.StyledComponentsHooks.pas unit you can replace all the standard Delphi buttons (TButton, TBitBtn and TSpeedButton) with the more flexible "StyledButtons" available in this library.

Add the Vcl.StyledComponentsHooks.pas as the last unit in the list in the uses units of your units, in order to "trick" the compiler, to compile the "Styled" classes instead of the standard ones.

In this way, with a few lines of code, it is possible to use the new buttons without modifying all the application's dfm.

## Demo Windows10CRMDemo.dpr

In this example you can see how to change the buttons inside CRM Demo provided by Embarcadero.

1) Open the Project in: Example applied to {Embarcadero}\Studio\22.0\Samples\Object Pascal\VCL\Windows 10 CRM Demo\Windows10CRMDemo.dpr

2) Add a Search path to StyledComponents\Source folder

3) Change the project (dpr), adding those units:
```Delphi
  Vcl.StyledButton,
  Vcl.ButtonStylesAttributes,
  Vcl.StyledDbNavigator,
```
and add those lines after Application.MainFormOnTaskbar := True;

```Delphi
  //Examples to define a default Rendering Style for Styled Buttons
  TStyledButton.RegisterDefaultRenderingStyle(btRounded);
  TStyledGraphicButton.RegisterDefaultRenderingStyle(btRounded);
  //Examples to define a default Rendering Style for Navigators
  TCustomStyledDBNavigator.RegisterDefaultRenderingStyle(btRounded);
```
Then add Vcl.StyledComponentsHooks in any uses sections of every forms of the projects.

Build and run the project: you can see the new styled buttons replacing the default Buttons, Speedbutton, BitBtns.

The Main form with Styled Buttons:
![CRM_Demo_Main.jpg](./Images/CRM_Demo_Main.jpg)

The Lead form with Styled Buttons:
![CRM_Demo_Lead.jpg](./Images/CRM_Demo_Lead.jpg)




