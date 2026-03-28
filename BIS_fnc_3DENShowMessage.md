From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Shows a pop-up message.
    In order to skip any optional parameter in between other parameters, send [nil](nil "nil") as parameter.

    ⓘ

    The following [stringtable](Stringtable.xml "Stringtable.xml") entries are useful to add custom [Code](Code "Code") but keep the default button texts:

    * "STR_DISP_OK"
    * "STR_DISP_CLOSE"
    * "STR_DISP_CANCEL"

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   [text, title, buttonOK, buttonCancel, icon, parentDisplay] call BIS_fnc_3DENShowMessage

Parameters:
:   text: [String](String "String") - text to display. Text is [parsed](parseText "parseText") and therefore supports [Structured Text](Structured_Text "Structured Text") tags
:   title: [String](String "String") - (Optional, default "") title header
:   buttonOK: [String](String "String"), [Boolean](Boolean "Boolean") or [Array](Array "Array") - (Optional, default "") can be one of:

    * [String](String "String") - button's text
    * [Boolean](Boolean "Boolean") - show button or not
    * [Array](Array "Array") - in format [[String](String "String") or [Boolean](Boolean "Boolean"), [Code](Code "Code")]:
      + [String](String "String") or [Boolean](Boolean "Boolean") - same as above
      + [Code](Code "Code") - code executed when button is pressed
:   buttonCancel: [String](String "String"), [Boolean](Boolean "Boolean") or [Array](Array "Array") - (Optional, default "") can be one of:

    * [String](String "String") - button's text
    * [Boolean](Boolean "Boolean") - show button or not
    * [Array](Array "Array") - in format [[String](String "String") or [Boolean](Boolean "Boolean"), [Code](Code "Code")]:
      + [String](String "String") or [Boolean](Boolean "Boolean") - same as above
      + [Code](Code "Code") - code executed when button is pressed
:   icon: [String](String "String") - (Optional, default "") path to an icon which will be shown on the left side of the message
:   parentDisplay: [Display](Display "Display") - (Optional, default <findDisplay> 313 (Eden Display)) display from which the window is opened

Return Value:
:   [Display](Display "Display")

### Examples

Example 1:
:   ["Message","Title of the Message"] <call> BIS_fnc_3DENShowMessage;

Example 2:
:   [
    "Are you sure you want to delete / modify the selected variables?",
    "Delete / Modify",
    [
    "Yes",
    { BIS_Message_Confirmed [=](a___b) <true> }
    ],
    [
    "No",
    { BIS_Message_Confirmed [=](a___b) <false> }
    ],
    "\A3\ui_f\data\map\markers\handdrawn\warning_CA.paa",
    <findDisplay> 313
    ] <call> BIS_fnc_3DENShowMessage;

Example 3:
:   // Only change the OK button's code
    [
    "Are you sure you want to delete / modify the selected variables?",
    "Delete / Modify",
    [
    <nil>,
    { BIS_Message_Confirmed [=](a___b) <true> }
    ],
    <nil>,
    "\A3\ui_f\data\map\markers\handdrawn\warning_CA.paa",
    <findDisplay> 313
    ] <call> BIS_fnc_3DENShowMessage;

### Additional Information

See also:
:   [BIS_fnc_guiMessage](BIS_fnc_guiMessage "BIS fnc guiMessage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_3DENShowMessage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_3DENShowMessage&oldid=376078>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")