From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Draws an icon at the given position in the game world. This command has to be executed every frame. Use the [Draw3D](Arma_3__Mission_Event_Handlers#Draw3D "Arma 3: Mission Event Handlers") Mission Event Handler (which is executed every frame if the user can see the icon).  
    In order for the results of this command to be visible through a [custom camera](camCreate "camCreate"), enable HUD with [cameraEffectEnableHUD](cameraEffectEnableHUD "cameraEffectEnableHUD").  
    <showHUD> <false> will hide the icon drawn by this command.  
    In order for arrows to appear, the icon texture should exist. The arrow size is proportionate to the icon size.

    ⓘ

    * To avoid flickering and ensure visual fidelity, always use the [visual](Position#Formats "Position") (render time scope) variant of position commands, such as [getPosASLVisual](getPosASLVisual "getPosASLVisual").
    * The *width* and *height* parameters are multipliers for activeWidth and activeHeight set in config. So for example, if one needs to create an icon half the screen wide (<safeZoneW> [/](a___b) 2) and half the screen tall (<safeZoneH> [/](a___b) 2), divide these by the according config values:

      <private> _iconWidth [=](a___b) (<safeZoneW> [/](a___b) 2) [/](a___b) <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgInGameUI" [>>](config_greater_greater_name) "Cursor" [>>](config_greater_greater_name) "activeWidth");
      <private> _iconHeight [=](a___b) (<safeZoneH> [/](a___b) 2) [/](a___b) <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgInGameUI" [>>](config_greater_greater_name) "Cursor" [>>](config_greater_greater_name) "activeHeight");

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   drawIcon3D [texture, color, position, width, height, angle, text, shadow, textSize, font, textAlign, drawSideArrows, offsetX, offsetY]

Parameters:
:   texture: [String](String "String") - icon texture
:   color:

    * [Color (RGBA)](Color "Color") - icon color
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") [Array](Array "Array") of two [Arrays](Array "Array") format [Color (RGBA)](Color "Color") - Icon and text color
:   position: [PositionAGL](Position#PositionAGL "Position") - icon position
:   width: [Number](Number "Number") - icon width
:   height: [Number](Number "Number") - icon height
:   angle: [Number](Number "Number") - icon rotation angle
:   text: [String](String "String") - (Optional, default "") text label to display next to the icon
:   shadow: (Optional, default 0)

    * [Number](Number "Number"):
      + **0:** no shadow
      + **1:** shadow (not used in this context, used in UI context)
      + **2:** outline
    * [Boolean](Boolean "Boolean"):
      + [true](true "true") - outline
      + [false](false "false") - no shadow
:   textSize: [Number](Number "Number") - (Optional, default size of system) text size
:   font: [String](String "String") - (Optional, default "RobotoCondensedBold") font class name from CfgFontFamilies (see [FXY File Format - Available Fonts](FXY_File_Format#Available_Fonts "FXY File Format"))
:   textAlign: [String](String "String") - (Optional, default "center") text alignment, can be one of:

    * "left" - aligns the end of text line with the given position (text appears to the left of the position)
    * "right" - aligns the beginning of text line with the given position (text appears to the right of the position)
    * "center" - aligns the middle of text line with the given position (text appears central to the position)
:   drawSideArrows: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to draw arrows and the text label at edge of screen when the icon moves off the screen

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
:   offsetX: [Number](Number "Number") - (Optional, default 0) X offset for the icon text

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
:   offsetY: [Number](Number "Number") - (Optional, default 0) Y offset for the icon text

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   drawIcon3D icon

Parameters:
:   icon: [HashMap](HashMap "HashMap") - hashmap structure in the following **case-sensitive**, @-prefixed format:

    * @position: [Array](Array "Array") - the only mandatory parameter, can be one of the following formats:
      + [x, y, (z:0)] - [Position2D](Position#Position2D "Position") or [PositionAGL](Position#PositionAGL "Position")
      + [object, offsetZ]
        - object: [Object](Object "Object")
        - offsetZ: [Number](Number "Number") vertical offset
      + [object, selection, offsetZ, lodIndex]
        - object: [Object](Object "Object")
        - selection: [String](String "String") - model selection, see [animationNames](animationNames "animationNames"), [selectionNames](selectionNames "selectionNames")
        - offsetZ: [Number](Number "Number") - (Optional, default 0) vertical offset
        - lodIndex: [Number](Number "Number") - (Optional, default Memory LOD index, see [allLODs](allLODs "allLODs"))
    * @texture: [String](String "String") - (Optional, default "") icon image
    * @size: [Number](Number "Number") - (Optional) texture sizeH, the sizeW is automatic, based on original texture dimensions (To find texture width use [getTextureInfo](getTextureInfo "getTextureInfo"))
    * @font: [String](String "String") - (Optional) global font name. Default current system font.
    * @color: [Color](Color "Color") - (Optional, default White) icon color
    * @shadow: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to outline, [false](false "false") no shadow
    * @fade: [Array](Array "Array") - (Optional, default [-1, -1]) in format [distMin, distMax] start and end distance of icon fade
    * @dynamic: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to change icon size dynamically with percieved view distance [false](false "false") static size
    * @offsetX: [Number](Number "Number") - (Optional, default 0) x offset in screen units. > 0 offset right, < 0 offset left (always 0 if @drawArrows [true](true "true"))
    * @offsetY: [Number](Number "Number") - (Optional, default 0) y offset in screen units. > 0 offset down, < 0 offset up (always 0 if @drawArrows [true](true "true"))
    * @hardAlpha: [Number](Number "Number") - (Optional, default -1) 0..1 global alpha override for entire icon
    * @checkVisibility: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") the icon will be obstructed by objects, smoke and vegetation
    * @drawArrows: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to draw side out of view arrows and text for static icons only. Always [false](false "false") if @dynamic [true](true "true")
    * @arrowTexture: [String](String "String") - (Optional, default "\a3\Ui_f\data\IGUI\Cfg\Cursors\outArrow_ca.paa") arrow texture
    * @arrowSize: [Number](Number "Number") - (Optional, default @size) arrow size, capped if smaller than @arrowText size
    * @arrowColor: [Color](Color "Color") - (Optional, default @color) arrow color
    * @arrowText: [Array](Array "Array") - (Optional, default []) text to draw next to side arrows for static icons only in format [text, size, offsetXCoef, offsetYCoef, color, shadow]:
      + text: [String](String "String") - text to show next to arrow
      + size: [Number](Number "Number") - (Optional, default current system font size) text height in screen units (To find text width use [getTextWidth](getTextWidth "getTextWidth"))
      + offsetXCoef: [Number](Number "Number") - (Optional, default 1) X-spacing coefficient between arrows and text
      + offsetYCoef: [Number](Number "Number") - (Optional, default 1) Y-spacing coefficient between arrows and text
      + color: [Color](Color "Color") (Optional, default White) text color
      + shadow: [Boolean](Boolean "Boolean") (Optional, default [false](false "false")) [true](true "true") to outline, [false](false "false") no shadow
    * @texts: [Array](Array "Array") of [Arrays](Array "Array") - (Optional, default []) multiple visible texts in format [[text, size, offsetX, offsetY, color, shadow], ...]:
      + text: [String](String "String") - text to show
      + size: [Number](Number "Number") - (Optional, default current system font size) text height in screen units (To find text width use [getTextWidth](getTextWidth "getTextWidth"))
      + offsetX: [Number](Number "Number") - (Optional, default 0) x offset in screen units. > 0 offset right, < 0 offset left
      + offsetY: [Number](Number "Number") - (Optional, default 0) y offset in screen units. > 0 offset down, < 0 offset up
      + color: [Color](Color "Color") (Optional, default White) text color
      + shadow: [Boolean](Boolean "Boolean") (Optional, default [false](false "false")) [true](true "true") to outline, [false](false "false") no shadow
    * @progress: [Array](Array "Array") - (Optional, default []) progress bar in format [width, height, offsetX, offsetY, colorFG, colorBG]:
      + width: [Number](Number "Number") - width of the progress bar in screen units (width < height - vertical bar)
      + height: [Number](Number "Number") - height of the progress bar in screen units (height <= width - horizontal bar)
      + offsetX: [Number](Number "Number") - (Optional, default 0) x offset
      + offsetY: [Number](Number "Number") - (Optional, default 0) y offset
      + colorFG: [Color](Color "Color") - (Optional, default White) forground color
      + colorBG: [Color](Color "Color") - (Optional, default Grey) background color
    * @progressValue: [Number](Number "Number") - (Optional, default -1) progress bar progress in 0...1 range. -1 - progress bar is not drawn

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Icon and text:

    <addMissionEventHandler> ["Draw3D", {
    drawIcon3D ["targetIcon.paa", [1, 1, 1, 1], <ASLToAGL> <getPosASLVisual> <cursorTarget>, 1, 1, 45, "Target", 1, 0.05, "TahomaB"];
    }];

Example 2:
:   Just text:

    <addMissionEventHandler> ["Draw3D", {
    drawIcon3D ["", [1, 0, 0, 1], <ASLToAGL> <getPosASLVisual> <cursorTarget>, 0, 0, 0, "Target", 1, 0.05, "PuristaMedium"];
    }];

Example 3:
:   iconPos [=](a___b) <player> <getPos> [10, 0] <vectorAdd> [0,0,2];
    <addMissionEventHandler> ["draw3D",
    {
    drawIcon3D
    [
    "\a3\ui_f\data\IGUI\Cfg\Radar\radar_ca.paa",
    [0, 0, 1, 1],
    iconPos,
    5,
    5,
    <getDirVisual> <player>,
    "COMPASS",
    0,
    0.3,
    "PuristaMedium",
    "center",
    <true>
    ];
    }];

Example 4:
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

    pos [=](a___b) <player> <getPos> [10, 0] <vectorAdd> [0,0,2];
    <addMissionEventHandler> ["draw3D",
    {
    _k [=](a___b) 10 [/](a___b) (<player> <distance> pos);
    drawIcon3D
    [
    "\a3\ui_f\data\IGUI\Cfg\Radar\radar_ca.paa",
    [1, 0, 0, 1],
    pos,
    1 [*](a___b) _k,
    1 [*](a___b) _k,
    0,
    <name> <player>,
    0,
    0.04 [*](a___b) _k,
    "RobotoCondensed",
    "right",
    <true>,
    0.005 [*](a___b) _k,
    -0.035 [*](a___b) _k
    ];
    }];

Example 5:
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

    <removeAllMissionEventHandlers> "Draw3D";
    <deleteVehicle> flagA;
    flagA [=](a___b) <createVehicle> ["Flag_AAF_F", <position> <player>, [], 0, "NONE"];
    icon [=](a___b) <createHashMapFromArray>
    [
    ["@position", [flagA, 5]],
    ["@texture", "\A3\Data_F\Flags\Flag_AAF_CO.paa"],
    ["@texts", [["Sector Alpha", 0.025, 0, 0.05, [1,1,0,1]]]],
    ["@size", 0.05],
    ["@drawArrows", <true>],
    ["@arrowText", ["A", 0.04, 0.5, 0.3, [1,1,0,1]]],
    ["@arrowSize", 0.06],
    ["@fade", [10, 100]],
    ["@arrowColor", [0,1,0,1]],
    ["@progress", [0.005, 0.05, -0.01, 0, [0.8,0.8,0,1], [0,0.6,0,0.6]]],
    ["@progressValue", 0.67]
    ];
    <addMissionEventHandler> ["Draw3D", {drawIcon3D icon}];

### Additional Information

See also:
:   [drawLine3D](drawLine3D "drawLine3D") [getMissionPath](getMissionPath "getMissionPath") [showHUD](showHUD "showHUD") [cameraEffectEnableHUD](cameraEffectEnableHUD "cameraEffectEnableHUD")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawIcon3D&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 31, 2013 - 09:51 (UTC)
:   As command syntax indicates, this command expects icon position in format [PositionAGL](Position#PositionAGL "Position") meaning that over the land it expects [PositionATL](Position#PositionATL "Position") and over the sea [PositionASLW](Position#PositionASLW "Position").  
    This command works well with addon textures, however getting it to display mission textures is a bit tricky. Follow [this guide](http://killzonekid.com/arma-scripting-tutorials-mission-root/).

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Apr 19, 2014 - 22:35 (UTC)
:   You should rely exclusively on [modelToWorldVisual](modelToWorldVisual "modelToWorldVisual") for a moving object's icon position if you want it to accurately stay at the correct height over the sea. It computes faster than [ASLToAGL](ASLToAGL "ASLToAGL").  
    Width, height, and textSize are proportional to the user's interface size, which can optionally be compensated against via size / ([getResolution](getResolution "getResolution") select 5)  
    Additionally, width and height are inversely proportional to the fovLeft and fovTop parameters from the user's [ArmaProfile](Profile "Profile"), and AFAIK those parameters are not retrievable via scripting.
    For example, a fovTop higher than the default value of 0.75 will make all 3D icons smaller vertically. I'm not sure if this is a bug or by design, however it is definitely annoying to take into account.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Oct 23, 2014 - 02:42 (UTC)
:   Show text

    drawIcon3D and [BIS_fnc_addStackedEventHandler](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler") work well together.  
    Using formatting commands with drawIcon3D will not work, instead, they will be added to the string.

    ["uniqueID", "onEachFrame",
    {
    drawIcon3D ["myIcon.jpg", [1,1,1,0.5], <getPos> <player>, 1, 1, 0, <format> ["%1\n%2", "Dreaded", "Entity"]];
    }] <call> <BIS_fnc_addStackedEventHandler>;

    Shown text will be **Dreaded\nEntity**. **(A3 1.32.127785)**

    The "text" parameter must be a string. You cannot use [Structured_Text](Structured_Text "Structured Text").

    ["uniqueID", "onEachFrame",
    {
    drawIcon3D
    [
    "myIcon.jpg",
    [1,1,1,0.5],
    <getPos> <player>,
    1,
    1,
    0,
    <parseText> <format> ["<t size='1.25' font='PuristaLight' color='#ff0000'>%1%2</t>", Dreaded, Entity]
    ];
    }] <call> <BIS_fnc_addStackedEventHandler>;

    **(A3 1.32.127785)**

    🕖

    This information is **obsolete**.

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Mar 22, 2016 - 20:38 (UTC)
:   If you want to use this command, on each frame, with plenty of objects or entities to mark, you can manage conditions in order to reduce the number of CPU operations.
    One of the most demanding CPU resource is probably a DrawIcon3D treatment for these objects/entities because even if not displayed (like for objects behind player), the CPU calculates the icons in the defined radius of your nearEntities / nearestObjects command.
    Don't stay with a simple radius condition (disk selecting entities or nearestObjects) which calculates all, then useless (not displayed), icons!
    Here is a way to restrict this command to your screen display:
    in a onEachFramed context:

    unitsToDisplay [=](a___b) <allUnits>;
    <addMissionEventHandler> ["EachFrame", {
    <private> _offset [=](a___b) [0,0,0];
    {
    <private> _screenPosition [=](a___b) <worldToScreen> ([_x](Magic_Variables#x) <modelToWorldVisual> _offset);
    <if> (_screenPosition <isEqualTo> []) <then> { <continue> };
    // < your drawIcon3D treatment here >
    } foreach unitsToDisplay
    }];

    Tested with +100 units, equally spread on a disk. (Note: FPS depend also on environment in map. Choose a "desert" for that).

Retrieved from "<https://community.bistudio.com/wiki?title=drawIcon3D&oldid=377398>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")