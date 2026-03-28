From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Remotely forces a unit to fire the given weapon. See also [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire").

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   sourceVehicle fireAtTarget [targetVehicle, weaponMuzzleName]

Parameters:
:   sourceVehicle: [Object](Object "Object") - source vehicle to fire from
:   targetVehicle: [Object](Object "Object") - target vehicle to fire at
:   weaponMuzzleName: [String](String "String") - (Optional) weapon muzzle classname, optional parameter

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if fired, [false](false "false") if not

### Examples

Example 1:
:   _handle [=](a___b) [this](Magic_Variables#this_2) fireAtTarget [groundtarget1, "HellfireLauncher"];

Example 2:
:   _handle [=](a___b) Igla_AA_pod_TK_EP1 fireAtTarget [_helicopter, <currentWeapon> Igla_AA_pod_TK_EP1];

Example 3:
:   _handle [=](a___b) Igla_AA_pod_TK_EP1 fireAtTarget [helicopter];

### Additional Information

See also:
:   [fire](fire "fire") [doFire](doFire "doFire") [commandFire](commandFire "commandFire") [canFire](canFire "canFire") [forceWeaponFire](forceWeaponFire "forceWeaponFire") [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") [doArtilleryFire](doArtilleryFire "doArtilleryFire") [doSuppressiveFire](doSuppressiveFire "doSuppressiveFire") [isManualFire](isManualFire "isManualFire") [aimedAtTarget](aimedAtTarget "aimedAtTarget") [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fireAtTarget&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dwarden](offline_stub "User:Dwarden") - [c](offline_stub "Special:Contributions/Dwarden")
:   Posted on Sep 16, 2010 - 08:17 (UTC)
:   Most likely only for missiles and for interaction with player only.

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 08, 2014 - 16:50 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.14") [1.14](offline_stub "Category:Introduced with Arma 3 version 1.14")

    (Arma 3 1.14) Source vehicle is only limited to manned vehicle while any other types won’t be able to active fireAtTarget handle, e.g.

    _handle [=](a___b) _infantryUnit fireAtTarget [_infantryTarget, <weapons> _infantryUnit <select> 0];
    // false & no bullet shoot

    Target has no limitation and can be any object:

    _handle [=](a___b) (<vehicle> _veh) fireAtTarget [<objNull>, <weapons> (<vehicle> _veh) <select> 0];
    // true & a bullet shoot

    Handle returns false if weapon class name is inaccurate, e.g.

    _handle [=](a___b) (<vehicle> _veh) fireAtTarget [ObjNull, "UnknownWeapon"];
    // false & no bullet shoot

    Handle still returns true even though the vehicle is unavailable to shoot any bullet:

    _weapon [=](a___b) <weapons> (<vehicle> _veh) <select> 0;
    (<vehicle> _veh) <setAmmo> [_weapon, 0];
    _handle [=](a___b) (<vehicle> _veh) fireAtTarget [<objNull>, _weapon];
    // true & no bullet shoot

    ### Difference

    | command | Source | Target | Behavior | Workaround templets |
    | --- | --- | --- | --- | --- |
    | [fire](fire "fire") | Either unit or manned vehicle | N/A | Fired aiming at air for infantry rifle | Together with [selectWeapon](selectWeapon "selectWeapon"), suggested to work with "throw","put" weapon type for infantry, or vehicle entity indeed. |
    | fireAtTarget | Manned vehicle only | Any object | Normal shoot, won’t aim at target automatically | _veh <doWatch> _target; <waitUntil> { _veh <aimedAtTarget> [_target] [>](a_greater_b) 0 }; _veh fireAtTarget [_target]; |
    | [forceWeaponFire](forceWeaponFire "forceWeaponFire") | Either unit or manned aircraft (weapon operator) | N/A | Normal shoot, can change fire mode | // e.g. unit won't shoot until he is facing the target _unit <doWatch> _tar; <waitUntil> { _dir [=](a___b) <direction> _unit; _relative [=](a___b) [_unit,_tar] <call> <BIS_fnc_relativeDirTo>; <if> (_dir [==](a____b) _relative) <exitWith> { _unit <forceWeaponFire> [<currentWeapon> _unit, "single"]; }; <false> }; |
    | [doFire](doFire "doFire") | Unit only | Either unit or vehicle | automatic aiming and shooting | No special example. |
    | [commandFire](commandFire "commandFire") | Unit only | Either unit or vehicle | automatic aiming and shooting | No special example. |
    | [action ["UseWeapon"]](Arma_3__Actions#USEWEAPON "Arma 3: Actions") | Either unit or manned vehicle | N/A | unexpected behavior | N/A |

Retrieved from "<https://community.bistudio.com/wiki?title=fireAtTarget&oldid=369417>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")