From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the direction unit is looking in render time scope. While for AI the origin for the view direction vector can be taken from <eyePos> unit, for human player the origin should be taken from player camera position <positionCameraToWorld> [0,0,0]

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getCameraViewDirection unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - 3D Vector

### Examples

Example 1:
:   Draw AI eye direction (green), weapon direction (red) and camera direction (blue) in 3D:

    Bob [=](a___b) <createGroup> <east> <createUnit> ["O_Soldier_F", [0,0,0], [], 0, "NONE"];
    Bob <setVehiclePosition> [<player> <modelToWorld> [0,100,0], [], 0, "NONE"];
    <onEachFrame> {
    _beg [=](a___b) <ASLToAGL> <eyePos> Bob;
    _endE [=](a___b) (_beg <vectorAdd> (<eyeDirection> Bob <vectorMultiply> 100));
    <drawLine3D> [_beg, _endE, [0,1,0,1]];
    _endW [=](a___b) (_beg <vectorAdd> (Bob <weaponDirection> <currentWeapon> Bob <vectorMultiply> 100));
    <drawLine3D> [_beg, _endW, [1,0,0,1]];
    _endV [=](a___b) (_beg <vectorAdd> (getCameraViewDirection Bob <vectorMultiply> 100));
    <drawLine3D> [_beg, _endV, [0,0,1,1]];
    };

### Additional Information

See also:
:   [positionCameraToWorld](positionCameraToWorld "positionCameraToWorld") [weaponDirection](weaponDirection "weaponDirection") [eyeDirection](eyeDirection "eyeDirection") [vectorDir](vectorDir "vectorDir") [vectorDirVisual](vectorDirVisual "vectorDirVisual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getCameraViewDirection&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getCameraViewDirection&oldid=349460>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")