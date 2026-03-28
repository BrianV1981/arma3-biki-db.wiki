From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays a fake UAV observational sequence which serves as an establishing shot.  

    [![BIS fnc establishingShot.gif](/wikidata/images/thumb/2/2c/BIS_fnc_establishingShot.gif/400px-BIS_fnc_establishingShot.gif)](offline_stub)

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [target, text, altitude, radius, angle, rotation, iconOptions, mode, fadeIn, waitTime] spawn BIS_fnc_establishingShot

Parameters:
:   target: [Object](Object "Object") or [Array](Array "Array") - target or target's position
:   text: [String](String "String") - (Optional, default "") text to display
:   altitude: [Number](Number "Number") - (Optional, default 500) altitude in meters
:   radius: [Number](Number "Number") - (Optional, default 200) radius of the circular movement in meters
:   angle: [Number](Number "Number") - (Optional, default random) viewing angle in degrees
:   rotation: [Number](Number "Number") - (Optional, default random) direction of camera movement

    * 0: anti-clockwise
    * 1: clockwise
:   iconOptions: [Array](Array "Array") of [Arrays](Array "Array") - (Optional, default []) each array in format [icon, color, target, sizeX, sizeY, angle, text, shadow]:

    * icon: [String](String "String") - path to icon texture
    * color: [Array](Array "Array") format [Color (RGBA)](Color "Color")
    * target: [Object](Object "Object"), [Position](Position "Position") or [Group](Group "Group") - where the texture should be drawn
    * sizeX: [Number](Number "Number") - (Optional, default 1) icon width
    * sizeY: [Number](Number "Number") - (Optional, default 1) icon height
    * angle: [Number](Number "Number") - (Optional, default [random](random "random") 360) icon angle
    * text: [String](String "String") - (Optional, default "") text displayed underneath the icon
    * shadow: [Number](Number "Number") - (Optional, default 0)
      + 0 to draw a flat icon
      + 1 to draw a shadowed icon
:   mode: [Number](Number "Number") - (Optional, default 0)

    * 0: normal (disables saving and sets BIS_missionStarted to [nil](nil "nil"))
    * 1: world scenes (i.e. for main menu background, doesn't display text and does not end)
:   fadeIn: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) fade in after completion

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
:   waitTime: [Number](Number "Number") - (Optional, default 2) wait time in seconds after the shot has been completed

Return Value:
:   [Boolean](Boolean "Boolean") - true when done

### Examples

Example 1:
:   [<player>, "I can see my house from here", 500, 250, 75, 1, [], 0, <true>] <spawn> BIS_fnc_establishingShot;

Example 2:
:   [
    [5229.97, 5233.07, 0],
    "BLUFOR and OPFOR firefight",
    500,
    250,
    75,
    1,
    [
    ["\A3\ui_f\data\map\markers\nato\b_inf.paa", [0, 0.3, 0.6, 1], group_1, 1, 1, 0, "BLUFOR"],
    ["\A3\ui_f\data\map\markers\nato\o_inf.paa", [0.5, 0, 0, 1], group_2, 1, 1, 0, "OPFOR"]
    ],
    0,
    <true>,
    15
    ] <spawn> BIS_fnc_establishingShot;

### Additional Information

See also:
:   [BIS_fnc_dynamicText](BIS_fnc_dynamicText "BIS fnc dynamicText") [Arma 3: Mission Presentation](Arma_3__Mission_Presentation "Arma 3: Mission Presentation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_establishingShot&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jan 28, 2018 - 02:01 (UTC)
:   Be aware that [spawning](spawn "spawn") this function will set [enableSaving](enableSaving "enableSaving") to true. Quick workaround:

    <private> _savingEnabled [=](a___b) <savingEnabled>;
    _handle [=](a___b) [<player>, "myText"] <spawn> BIS_fnc_establishingShot;
    <waitUntil> { <scriptDone> _handle };
    <enableSaving> [_savingEnabled, <false>];

    Or, if you can't wait the end of the establishing shot:

    <private> _savingEnabled [=](a___b) <savingEnabled>;
    _handle [=](a___b) [<player>, "myText"] <spawn> BIS_fnc_establishingShot;
    _handle <spawn> { <waitUntil> { <scriptDone> [_this](Magic_Variables#this) }; <enableSaving> [_savingEnabled, <false>]; };

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jul 30, 2019 - 12:01 (UTC)
:   In order to change the camera to TI or NVG mode execute the following right after BIS_fnc_establishingShot was spawned.

    <true> <setCamUseTI> 1;

    The effect will automatically be terminated once the establishing shot ended.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_establishingShot&oldid=370443>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")