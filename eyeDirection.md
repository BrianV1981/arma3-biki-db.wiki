From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the direction object is watching (eyes, or a vehicle's primary observer).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   eyeDirection unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   Keep a can in front of the player's *face*:

    Can [=](a___b) "Land_Can_V3_F" <createVehicle> <getPosATL> <player>;
    <onEachFrame> {
    _eyePos [=](a___b) <eyePos> <player>;
    _eyeDir [=](a___b) eyeDirection <player>;
    Can <setPosASL> [
    _eyePos <select> 0 [+](_) (_eyeDir <select> 0),
    _eyePos <select> 1 [+](_) (_eyeDir <select> 1),
    _eyePos <select> 2 [+](_) (_eyeDir <select> 2)
    ]
    };

Example 2:
:   Draw AI eye direction (green) and weapon direction (red) in 3D:

    Bob [=](a___b) <createGroup> <east> <createUnit> ["O_Soldier_F", [0,0,0], [], 0, "NONE"];
    Bob <setVehiclePosition> [<player> <modelToWorld> [0,100,0], [], 0, "NONE"];
    <onEachFrame> {
    _beg [=](a___b) <ASLToAGL> <eyePos> Bob;
    _endE [=](a___b) _beg <vectorAdd> (eyeDirection Bob <vectorMultiply> 100);
    <drawLine3D> [_beg, _endE, [0,1,0,1]];
    _endW [=](a___b) _beg <vectorAdd> (Bob <weaponDirection> <currentWeapon> Bob <vectorMultiply> 100);
    <drawLine3D> [_beg, _endW, [1,0,0,1]];
    };

### Additional Information

See also:
:   [positionCameraToWorld](positionCameraToWorld "positionCameraToWorld") [weaponDirection](weaponDirection "weaponDirection") [getCameraViewDirection](getCameraViewDirection "getCameraViewDirection") [vectorDir](vectorDir "vectorDir") [vectorDirVisual](vectorDirVisual "vectorDirVisual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=eyeDirection&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on May 26, 2014 - 19:10 (UTC)
:   This command should have really been named *headDirection* instead of eyeDirection as one could mistakenly think that eyes direction of your avatar correspond to the direction of the centre of your screen.
    Play with the script in [Example 1](#Example_1) to find out limitations. If you need centre of screen direction, use [positionCameraToWorld](positionCameraToWorld "positionCameraToWorld") instead.

Retrieved from "<https://community.bistudio.com/wiki?title=eyeDirection&oldid=377870>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")