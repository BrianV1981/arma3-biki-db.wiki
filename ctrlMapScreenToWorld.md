From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.05") [1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts map screen coordinates into world coordinates. Unlike [posScreenToWorld](posScreenToWorld "posScreenToWorld"), this command returns world position is format [x, y], otherwise it is identical to [posScreenToWorld](posScreenToWorld "posScreenToWorld").

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   control ctrlMapScreenToWorld [x, y]

Parameters:
:   control: [Control](Control "Control") - map control
:   x: [Number](Number "Number") - screen X
:   y: [Number](Number "Number") - screen Y

Return Value:
:   [Position2D](Position#Introduction "Position") - world coordinates

### Examples

Example 1:
:   _worldCoord [=](a___b) _control ctrlMapScreenToWorld _ScreenCoord;

Example 2:
:   _worldCoord [=](a___b) _control ctrlMapScreenToWorld [[_x](Magic_Variables#x), [_y](Magic_Variables#y)];

Example 3:
:   _worldCoord [=](a___b) <findDisplay> 12 <displayCtrl> 51 ctrlMapScreenToWorld [0.5, 0.5];

### Additional Information

See also:
:   [ctrlMapWorldToScreen](ctrlMapWorldToScreen "ctrlMapWorldToScreen") [posScreenToWorld](posScreenToWorld "posScreenToWorld") [posWorldToScreen](posWorldToScreen "posWorldToScreen") [findDisplay](findDisplay "findDisplay") [displayCtrl](displayCtrl "displayCtrl")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlMapScreenToWorld&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2007-04-06 - 23:41

[LowFly](offline_stub "User:LowFly")
:   You can get the screen coordinates by the [UI Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") onMouseButtonDown, onMouseButtonUp, onMouseButtonClick, onMouseButtonDblClick.
    The return Array is in 2D, you can use it with all set-position commands.

    [_x](Magic_Variables#x) [=](a___b) returnArray <select> 0;
    [_y](Magic_Variables#y) [=](a___b) returnArray <select> 1;




[Ceeeb](offline_stub "User:Ceeeb")
:   The command parameters are screen position coordinates, which may not equate to the map control's coordinates. A map control's screen coordinates and size can be found use the [ctrlPosition](ctrlPosition "ctrlPosition") command. This is an issue when using the Arma 3 in-game map, which is not fullscreen (all previous titles used full screen map controls, so map control coords did equate to screen coords).

:   Posted on 2017-08-28 - 0:05

[Icaruk](offline_stub "User:Icaruk")
:   This example creates a RscMapControl and hints you the [x,y] position where you clicked.

    0 <spawn> {
    <disableSerialization>;
    _map [=](a___b) <findDisplay> 46 <createDisplay> "RscCredits" <ctrlCreate> ["RscMapControl", -1];
    _map <ctrlSetPosition> [0,0,1,1];
    _map <ctrlCommit> 0;
    _map <ctrlAddEventHandler> ["mouseButtonDown", {
    _ctrl [=](a___b) [_this](Magic_Variables#this) <select> 0;
    [_x](Magic_Variables#x) [=](a___b) [_this](Magic_Variables#this) <select> 2;
    [_y](Magic_Variables#y) [=](a___b) [_this](Magic_Variables#this) <select> 3;
    _pos [=](a___b) _ctrl ctrlMapScreenToWorld [[_x](Magic_Variables#x), [_y](Magic_Variables#y)];
    <hint> <format> ["pos: %1", _pos];
    }];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlMapScreenToWorld&oldid=377831>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")