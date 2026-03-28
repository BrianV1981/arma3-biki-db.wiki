From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Draws an icon on the map.
    As this command needs to be called every frame, it is preferable using the [onDraw](User_Interface_Event_Handlers#onDraw "User Interface Event Handlers") UI Event Handler.

    ⓘ

    Some useful icons can be found in <configFile> [>>](config_greater_greater_name) "CfgVehicleIcons".

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   map drawIcon [texture, color, position, width, height, angle, text, shadow, textSize, font, align]

Parameters:
:   map: [Control](Control "Control")
:   texture: [String](String "String") - icon texture
:   color: [Color(RGBA)](Color "Color") - text and icon color
:   position: [Object](Object "Object"), [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position")
:   width: [Number](Number "Number") - width of the icon (but not the text)
:   height: [Number](Number "Number") - height of the icon (but not the text)
:   angle: [Number](Number "Number") - rotation angle of the icon not the text (add to it [ctrlMapDir](ctrlMapDir "ctrlMapDir") to show correctly on rotating minimap)
:   text: [String](String "String") - (Optional, default "")
:   shadow: [Number](Number "Number") or [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) can be one of:

    * 0 ([false](false "false")): no shadow
    * 1: shadow (for text)
    * 2 ([true](true "true")): outline (works for text and for icon only if icon angle is 0)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.72") [0.72](offline_stub "Category:Introduced with Arma 3 version 0.72 (page does not exist)")
:   textSize: [Number](Number "Number") - (Optional, default -1) size of the text in UI units

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.72") [0.72](offline_stub "Category:Introduced with Arma 3 version 0.72 (page does not exist)")
:   font: [String](String "String") - (Optional, default "") text's font

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.72") [0.72](offline_stub "Category:Introduced with Arma 3 version 0.72 (page does not exist)")
:   align: [String](String "String") - (Optional, default "right") text alignment. Can be:

    * "left"
    * "right"
    * "center"

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Red icon with text:

    <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler> ["Draw", {
    [_this](Magic_Variables#this) <select> 0 drawIcon [
    "iconStaticMG", // custom images can also be used: getMissionPath "\myFolder\myIcon.paa"
    [1,0,0,1],
    <getPosASLVisual> <player>,
    24,
    24,
    <getDirVisual> <player>,
    "Player Vehicle",
    1,
    0.03,
    "TahomaB",
    "right"
    ]
    }];

Example 2:
:   Green text only:

    <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler> ["Draw", {
    [_this](Magic_Variables#this) <select> 0 drawIcon [
    "#(rgb,1,1,1)color(1,1,1,1)",
    [0,1,0,1],
    <player>,
    0,
    0,
    0,
    <name> <player>
    ]
    }];

### Additional Information

See also:
:   [drawArrow](drawArrow "drawArrow") [drawEllipse](drawEllipse "drawEllipse") [drawLine](drawLine "drawLine") [drawRectangle](drawRectangle "drawRectangle") [drawPolygon](drawPolygon "drawPolygon") [drawTriangle](drawTriangle "drawTriangle") [drawXPolygon](drawXPolygon "drawXPolygon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawIcon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Jan 04, 2016 - 05:41 (UTC)
:   Arma 3 1.54  
    This command does not seem to play nice with [onEachFrame](onEachFrame "onEachFrame"). It seems to draw on the main screen while maintaing position relative to the map position  
    Example:

    <onEachFrame> {
    <findDisplay> 12 <displayCtrl> 51 drawIcon ['iconStaticMG', [1,0,0,1], <getPosASL> <player>, 24, 24, <getDir> <player>, 'Player Vehicle', 1, 0.03, 'TahomaB', 'right'];
    };

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on May 09, 2022 - 19:34 (UTC)
:   The icon size always stays the same, even after zooming in/out. To make the icon get bigger with map zoom, use this for width and height size:

    <private> _scale [=](a___b) 6.4 [*](a___b) <worldSize> [/](a___b) 8192 [*](a___b) <ctrlMapScale> _map;
    <private> _size [=](a___b) _sizeInMeters [/](a___b) _scale;

    For example, the following icon has an exact size of 50 meters on the map, even after zooming in/out:

    <private> _scale [=](a___b) 6.4 [*](a___b) <worldSize> [/](a___b) 8192 [*](a___b) <ctrlMapScale> _map;
    <private> _size [=](a___b) 50 [/](a___b) _scale;
    _map drawIcon ["iconStaticMG", [1,0,0,1], <getPosASLVisual> <player>, _size, _size, 0]

Retrieved from "<https://community.bistudio.com/wiki?title=drawIcon&oldid=377839>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")