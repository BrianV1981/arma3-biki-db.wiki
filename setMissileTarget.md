From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Sets a guided missile target. Does not work for all types of missiles. If the target is dead, it is ignored. The target has to be inside the missile's configured targeting cone for the command to work.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   munition setMissileTarget target

Parameters:
:   munition: [Object](Object "Object") - missile
:   target: [Object](Object "Object") - valid missile target or [objNull](objNull "objNull") to cancel targeting

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   munition setMissileTarget [target, force]

Parameters:
:   munition: [Object](Object "Object") - missile
:   target: [Object](Object "Object") - valid missile target or [objNull](objNull "objNull") to cancel targeting
:   force: [Boolean](Boolean "Boolean") - [true](true "true") to force target (for example to target countermeasure flare object)

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful

### Examples

Example 1:
:   missile1 setMissileTarget tank1;

Example 2:
:   <private> _missile [=](a___b) <createVehicle> ["Missile_AGM_01_F", <player> <modelToWorld> [0,0,50], [], 0, "CAN_COLLIDE"];
    _missile <setDir> <getDir> <player>;
    <private> _target [=](a___b) <createVehicle> ["O_APC_Wheeled_02_rcws_v2_F", <player> <modelToWorld> [0,300,0], [], 0, "CAN_COLLIDE"];
    _target setVehicleTiPars [1, 1, 1];
    [_missile, _target] <spawn> {
    <params> ["_missile", "_target"];
    <sleep> 0.1;
    _missile setMissileTarget _target;
    };

Example 3:
:   _missile setMissileTarget <objNull>; // cancels targeting

Example 4:
:   _missile setMissileTarget [flare1, <true>];

### Additional Information

See also:
:   [missileTargetPos](missileTargetPos "missileTargetPos") [setMissileTargetPos](setMissileTargetPos "setMissileTargetPos") [missileTarget](missileTarget "missileTarget") [missileState](missileState "missileState")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMissileTarget&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMissileTarget&oldid=373564>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")