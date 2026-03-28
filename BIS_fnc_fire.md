From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Makes a unit or a vehicle fire given muzzle. Make sure that there is some ammo to fire, and, in case of a unit, the weapon with given muzzle is already selected. It can be used to fire pretty much any muzzle on unit or vehicle from anywhere. Available weapons could usually be found with [weapons](weapons "weapons"), [weaponsTurret](weaponsTurret "weaponsTurret") and [allTurrets](allTurrets "allTurrets") commands.

Execution:
:   [call](call "call")

Multiplayer:
:   The function is global, it is not to be used in unit fields.

Problems:
:   unit will not fire its weapon from FFV position. This is due to [forceWeaponFire](forceWeaponFire "forceWeaponFire") command ignoring units in FFV.

Groups:
:   [Weapons](offline_stub "Category:Function Group: Weapons")[Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")[Combat](offline_stub "Category:Function Group: Combat")

### Syntax

Syntax:
:   [entity, muzzle, turret] call BIS_fnc_fire

Parameters:
:   entity: [Object](Object "Object") - unit or vehicle
:   muzzle: [String](String "String") - muzzle name of the muzzle to fire
:   turret: [Array](Array "Array") - (Optional) turret path of the turret with given muzzle (vehicles only)

Return Value:
:   [Boolean](Boolean "Boolean") - in SP and on hosted server in MP or [Nothing](Nothing "Nothing") on client in MP. When boolean, [true](true "true") if all checks have passed and muzzle should have fired, [false](false "false") if there was a problem, like:

    * no ammo
    * non-existing muzzle
    * the muzzle is on a weapon that is not selected
    * the weapon has no unit operating it

### Examples

Example 1:
:   marshall [=](a___b) "B_APC_Wheeled_01_cannon_F" <createVehicle> <position> <player>;
    <createVehicleCrew> marshall;
    [marshall, "HE"] <call> BIS_fnc_fire; // fires HE muzzle of the main cannon
    [marshall, "AP"] <call> BIS_fnc_fire; // fires AP muzzle of the main cannon
    [marshall, "autocannon_40mm_CTWS"] <call> BIS_fnc_fire; // fires HE muzzle, because it is default
    [marshall, "LMG_M200_body"] <call> BIS_fnc_fire; // fires machine gun
    [marshall, "SmokeLauncher"] <call> BIS_fnc_fire; // fires smoke launcher
    [marshall, "TruckHorn"] <call> BIS_fnc_fire; // beeps the horn

Example 2:
:   [bob, "SmokeShellMuzzle"] <call> BIS_fnc_fire; // bob throws smoke grenade, if he has one
    [bob, "HandGrenadeMuzzle"] <call> BIS_fnc_fire; // bob throws hand grenade, if he has one

Example 3:
:   blackfoot [=](a___b) "B_Heli_Attack_01_dynamicLoadout_F" <createVehicle> <position> <player>;
    <createVehicleCrew> blackfoot;
    [blackfoot, "missiles_DAGR"] <call> BIS_fnc_fire; // fires missiles
    [blackfoot, "missiles_ASRAAM"] <call> BIS_fnc_fire; // fires missiles
    [blackfoot, "gatling_20mm"] <call> BIS_fnc_fire; // fires machine gun
    [blackfoot, "CMFlareLauncher"] <call> BIS_fnc_fire; // fires chaff

Example 4:
:   [<vehicle> mortargunner, "mortar_82mm"] <call> BIS_fnc_fire; // mortargunner fires mortar

### Additional Information

See also:
:   [fire](fire "fire") [fireAtTarget](fireAtTarget "fireAtTarget") [forceWeaponFire](forceWeaponFire "forceWeaponFire")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_fire&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_fire&oldid=347331>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Weapons](offline_stub "Category:Function Group: Weapons")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Function Group: Combat](offline_stub "Category:Function Group: Combat")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")