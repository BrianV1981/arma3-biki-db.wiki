From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the direction that the vehicle weapon is aiming in. For addons the weapon name must be an entry in [CfgWeapons](offline_stub "Category:CfgWeapons").

    ⓘ

    Turret and gun angle in degrees can also be obtained using [animationSourcePhase](animationSourcePhase "animationSourcePhase") or [animationPhase](animationPhase "animationPhase") commands.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")[Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   vehicleName weaponDirection weaponName

Parameters:
:   vehicleName: [Object](Object "Object")
:   weaponName: [String](String "String")

Return Value:
:   [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   _weaponVectorDir [=](a___b) <player> weaponDirection <currentWeapon> <player>;

Example 2:
:   Draw AI eye direction (green) and weapon direction (red) in 3D:

    bob [=](a___b) <createGroup> <east> <createUnit> ["O_Soldier_F", [0,0,0], [], 0, "NONE"];
    bob <setVehiclePosition> [<player> <modelToWorld> [0,100,0], [], 0, "NONE"];
    <onEachFrame>
    {
    _beg [=](a___b) <ASLToAGL> <eyePos> bob;
    _endE [=](a___b) _beg <vectorAdd> (<eyeDirection> bob <vectorMultiply> 100);
    <drawLine3D> [_beg, _endE, [0,1,0,1]];
    _endW [=](a___b) _beg <vectorAdd> (bob weaponDirection <currentWeapon> bob <vectorMultiply> 100);
    <drawLine3D> [_beg, _endW, [1,0,0,1]];
    };

### Additional Information

See also:
:   [positionCameraToWorld](positionCameraToWorld "positionCameraToWorld") [getCameraViewDirection](getCameraViewDirection "getCameraViewDirection") [eyeDirection](eyeDirection "eyeDirection") [vectorDir](vectorDir "vectorDir") [vectorDirVisual](vectorDirVisual "vectorDirVisual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponDirection&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2007-08-18 - 12:18

[HWM mainframe](offline_stub "User:HAC mainframe")
:   Works great in multiplayer.
    The numbers are representing offset as follows : [X axis,Y axis,Z axis]
    The return array can be processed-converted into degrees as follows:

    _array [=](a___b) [_this](Magic_Variables#this) weaponDirection "weapon class";
    _dir_degrees [=](a___b) (_array <select> 0) <atan2> (_array <select> 1);

:   Posted on 2007-11-11 - 01:41

[MessiahUA](offline_stub "User:Messiah2")
:   WeaponClass can only be the primary turret of the vehicle. For example it is not possible to get direction of commander's M2 on M1Abrams.

:   Posted on 2007-11-13 - 15:54

[UNN](offline_stub "User:UNN")
:   For an alternative to the weaponDirection command, see the following post on the official forums. On how to obtain the direction of multiple turrets on vehicles.
    *Turret Animations* (dead link) - [new forum](http://forums.bistudio.com/showthread.php?t=63918)

:   Posted on 2014-12-09 - 18:25 (UTC)

[Mechariuswh](offline_stub "User:Mechariuswh (page does not exist)")
:   The suggestion above using [atan2](atan2 "atan2") and weaponDirection get the direction the barrel of a weapon is pointing, but this is not the same as the direction a shell will be fired (verify this by getting in an M4 Scorcher, parking it on a slope, elevating the barrel "across" the slope and watching the shell come out in third person).

Retrieved from "<https://community.bistudio.com/wiki?title=weaponDirection&oldid=377763>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")