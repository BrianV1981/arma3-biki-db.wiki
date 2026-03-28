From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the rotation of a control set as ST_PICTURE. Rotation will be done within the control boundaries, so if the X and Y are given off center, the picture may get clipped by the control boundaries.
    Only requires [ctrlCommit](ctrlCommit "ctrlCommit") when fourth parameter is set to [false](false "false"). Procedural textures filled controls do not rotate. Supported control types:

    * [CT_STATIC](CT_STATIC "CT STATIC")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT")

    ⚠

    Images that touch borders may "bleed" during rotation transformation, to avoid this, make sure the image has a 1px transparent padding.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   control ctrlSetAngle [angle, centerX, centerY, now]

Parameters:
:   control: [Control](Control "Control") - picture control
:   angle: [Number](Number "Number") - rotation angle (clockwise)
:   centerX: [Number](Number "Number") in range 0..1 - rotation center X. Control center is 0.5
:   centerY: [Number](Number "Number") in range 0..1 - rotation center Y. Control center is 0.5

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
:   now: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if [false](false "false"), control will wait for [ctrlCommit](ctrlCommit "ctrlCommit") input for result to apply

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control ctrlSetAngle [25, 0.5, 0.5];

Example 2:
:   <with> <uiNamespace> <do>
    {
    ctrl [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscPictureKeepAspect", -1];
    ctrl <ctrlSetPosition> [0,0,1,1];
    ctrl <ctrlSetText> "A3\Missions_F_Exp\data\Img\lobby\ui_campaign_lobby_background_tablet_radial_left_ca.paa";
    ctrl <ctrlCommit> 0;
    angle [=](a___b) 0;
    <onEachFrame>
    {
    <with> <uiNamespace> <do>
    {
    <if> (angle [>](a_greater_b) 359) <then> { angle [=](a___b) 0 };
    ctrl ctrlSetAngle [angle, 0.5, 0.5];
    angle [=](a___b) angle [+](_) 1;
    };
    };
    };

Example 3:
:   _control ctrlSetAngle [25, 0.5, 0.5, <false>];
    _control <ctrlCommit> 1; // Rotation applies smoothly for 1 second.

### Additional Information

See also:
:   [ctrlAngle](ctrlAngle "ctrlAngle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlSetAngle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlSetAngle&oldid=376965>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")