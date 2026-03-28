From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   This function is a central part of how BI handles UIs. For a full explanation see [this page](GUI_Tutorial#BIS_fnc_initDisplay "GUI Tutorial").

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   parameters call BIS_fnc_initDisplay

Parameters:
:   parameters: [Array](Array "Array")

    * [] - Init displays during preStart
    * [mode, params, displayClass, scriptPath, register]
      + mode: [String](String "String") - Mode, can be "onLoad" or "onUnload"
      + params: [Array](Array "Array") - Parameters passed from [onLoad](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") or [onUnload](User_Interface_Event_Handlers#onUnload "User Interface Event Handlers") UI event handler
      + displayClass: [String](String "String") - [Display](Display "Display") class, usually to format "RscDisplayXXX"
      + scriptPath: [String](String "String") - Script path from CfgScriptPaths
      + register: [Number](Number "Number") or [Boolean](Boolean "Boolean") - Save variables associated with the display to the uiNamespace. Usually this is false when the function is called from a control.

Return Value:
:   Nothing

### Examples

Example 1:
:   ["onLoad", [_this](Magic_Variables#this), "RscDisplayAAR", "GUI", <true>] <call> (<uiNamespace> <getVariable> "BIS_fnc_initDisplay");

### Additional Information

See also:
:   [GUI Tutorial](GUI_Tutorial "GUI Tutorial") [Arma: GUI Configuration](Arma__GUI_Configuration "Arma: GUI Configuration")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initDisplay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initDisplay&oldid=349445>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")