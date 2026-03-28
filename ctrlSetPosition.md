From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets wanted position and size for 2D control animation. Width and height are optional. [ctrlCommit](ctrlCommit "ctrlCommit") is required to complete the operation.
    For 3D control, param is relative [x, z, y] and no [ctrlCommit](ctrlCommit "ctrlCommit") is required as it cannot be animated. If target control is inside a [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP"), the position needs to be relative to it.

    ⚠

    This command doesn't work well with [CT_MAP](CT_MAP "CT MAP") control. Use [ctrlMapSetPosition](ctrlMapSetPosition "ctrlMapSetPosition") instead.

Groups:
:   [GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

### Syntax 1

Syntax:
:   controlName ctrlSetPosition [x, y]

Parameters:
:   controlName: [Control](Control "Control") - 2D control
:   x: [Number](Number "Number") - position in x
:   y: [Number](Number "Number") - position in y

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 2

Syntax:
:   controlName ctrlSetPosition [x, y, w, h]

Parameters:
:   controlName: [Control](Control "Control") - 2D control
:   x: [Number](Number "Number") - position in x
:   y: [Number](Number "Number") - position in y
:   w: [Number](Number "Number") - width of the control
:   h: [Number](Number "Number") - height of the control

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 3

Syntax:
:   controlName ctrlSetPosition [x, z, y]

Parameters:
:   controlName: [Control](Control "Control") - 3D control
:   x: [Number](Number "Number") - screen x
:   z: [Number](Number "Number") - distance from the screen (depth). If object is too far, it cannot be dragged by the mouse.
:   y: [Number](Number "Number") - screen y

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Move control:

    _control2D ctrlSetPosition [0, 0];
    _control2D <ctrlCommit> 0;

Example 2:
:   Move control and resize:

    _control2D ctrlSetPosition [0, 0, 1, 1];
    _control2D <ctrlCommit> 0;

Example 3:
:   _control3D ctrlSetPosition [0.5, 1, 0.5]; //centered and 1m away from screen

Example 4:
:   Typewriter effect:

    <with> <uiNamespace> <do>
    {
    0 <spawn>
    {
    _text1 [=](a___b) "This is a simple demo of typewriter text effect with various speed.";
    _text2 [=](a___b) "This took 10 seconds.";
    _text3 [=](a___b) "This is a fast one, set for 2 seconds.";
    ctrl [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscStructuredText", -1];
    ctrl ctrlSetPosition [0, 0, 0, 0.1];
    ctrl <ctrlCommit> 0;
    ctrl <ctrlSetStructuredText> <parseText> <format> ["<t color='#ff0000' size='2.1'>%1</t>", _text1 <splitString> " " <joinString> "&#160;"];
    ctrl ctrlSetPosition [0, 0, <ctrlTextWidth> ctrl, 0.1];
    ctrl <ctrlCommit> 8;
    <waitUntil> { <ctrlCommitted> ctrl };
    <sleep> 0.5;
    ctrl ctrlSetPosition [0,0,0,0.1];
    ctrl <ctrlCommit> 0;
    ctrl <ctrlSetStructuredText> <parseText> <format> ["<t color='#ff0000' size='2.1'>%1</t>", _text2 <splitString> " " <joinString> "&#160;"];
    ctrl ctrlSetPosition [0, 0, <ctrlTextWidth> ctrl, 0.1];
    ctrl <ctrlCommit> 2;
    <waitUntil> { <ctrlCommitted> ctrl };
    <sleep> 2;
    ctrl ctrlSetPosition [0,0,0,0.1];
    ctrl <ctrlCommit> 0;
    ctrl <ctrlSetStructuredText> <parseText> <format> ["<t color='#00ff00' size='2.1'>%1</t>", _text3 <splitString> " " <joinString> "&#160;"];
    ctrl ctrlSetPosition [0,0,<ctrlTextWidth> ctrl,0.1];
    ctrl <ctrlCommit> 2;
    <waitUntil> { <ctrlCommitted> ctrl };
    <sleep> 2;
    <ctrlDelete> ctrl;
    };
    };

### Additional Information

See also:
:   [ctrlMapSetPosition](ctrlMapSetPosition "ctrlMapSetPosition") [ctrlCommit](ctrlCommit "ctrlCommit") [ctrlCreate](ctrlCreate "ctrlCreate") [ctrlDelete](ctrlDelete "ctrlDelete") [ctrlModel](ctrlModel "ctrlModel") [ctrlSetModel](ctrlSetModel "ctrlSetModel") [ctrlPosition](ctrlPosition "ctrlPosition") [ctrlClassName](ctrlClassName "ctrlClassName") [displayCtrl](displayCtrl "displayCtrl") [ctrlModelScale](ctrlModelScale "ctrlModelScale") [ctrlSetModelScale](ctrlSetModelScale "ctrlSetModelScale") [ctrlModelDirAndUp](ctrlModelDirAndUp "ctrlModelDirAndUp") [ctrlSetModelDirAndUp](ctrlSetModelDirAndUp "ctrlSetModelDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlSetPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Yuval](offline_stub "User:Yuval (page does not exist)") - [c](offline_stub "Special:Contributions/Yuval")
:   Posted on Jun 20, 2017 - 11:56 (UTC)
:   If the target control is a controls' group, all the child controls of that group will be moved automatically (as their position is relative to the control group rather than the display).

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlSetPosition&oldid=373619>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")