From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the given or currently selected weapon state for unit or vehicle.
    With [Syntax 2](#Syntax_2), if no optional arguments are present, currently selected weapon is queried.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.70 this command has been improved and extended:

    * A vehicle's weapon query doesn't need a weapon operator provided the weapon or muzzle is specified in optional param.  
      (keep in mind that by default a vehicle has no weapons selected)
    * Driver turret can now be accessed as well with turret path [-1].
    * Muzzle name is supported as well as weapon name. The command searches for weapon first, then if not found, muzzle is searched for.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax 1

Syntax:
:   weaponState unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [weapon, muzzle, firemode, magazine, ammoCount, roundReloadPhase, magazineReloadPhase]

    * weapon: [String](String "String")
    * muzzle: [String](String "String")
    * firemode: [String](String "String")
    * magazine: [String](String "String")
    * ammoCount: [Number](Number "Number")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") roundReloadPhase: [Number](Number "Number") in range 0..1 - current ammo round reload phase (see [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime"))
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") magazineReloadPhase: [Number](Number "Number") in range 0..1 - current magazine reload phase, 0 - reload complete. > 0 - reload in progress

### Syntax 2

Syntax:
:   weaponState [vehicle, turretPath, weapon, muzzle, firemode]

Parameters:
:   vehicle: [Object](Object "Object")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
:   weapon: [String](String "String") - (Optional, default "") weapon or muzzle name

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   muzzle: [String](String "String") - (Optional, default "") muzzle name

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   firemode: [String](String "String") - (Optional, default "") firemode name

Return Value:
:   [Array](Array "Array") with [weapon, muzzle, firemode, magazine, ammoCount, roundReloadPhase, magazineReloadPhase]

    * weapon: [String](String "String")
    * muzzle: [String](String "String")
    * firemode: [String](String "String")
    * magazine: [String](String "String")
    * ammoCount: [Number](Number "Number")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") roundReloadPhase: [Number](Number "Number") - current ammo round reload phase (see [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime"))
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") magazineReloadPhase: [Number](Number "Number") - current magazine reload phase from 1 to 0, 0 - reload complete. > 0 - reload in progress

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Syntax 3

Syntax:
:   unit weaponState weaponOrMuzzle

Parameters:
:   unit: [Object](Object "Object")
:   weaponOrMuzzle: [String](String "String")

Return Value:
:   [Array](Array "Array") with [weapon, muzzle, firemode, magazine, ammoCount, roundReloadPhase, magazineReloadPhase]

    * weapon: [String](String "String")
    * muzzle: [String](String "String")
    * firemode: [String](String "String")
    * magazine: [String](String "String")
    * ammoCount: [Number](Number "Number")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") roundReloadPhase: [Number](Number "Number") - current ammo round reload phase (see [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime"))
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") magazineReloadPhase: [Number](Number "Number") - current magazine reload phase from 1 to 0, 0 - reload complete. > 0 - reload in progress

### Examples

Example 1:
:   _wsPlayer [=](a___b) weaponState <player>; // ["arifle_MXC_ACO_F","arifle_MXC_ACO_F","Single","30Rnd_65x39_caseless_mag",30,0,0]

Example 2:
:   Query currently selected gunner weapon:

    _wsVehicle [=](a___b) weaponState [_apc, [0]]; // ["autocannon_40mm_CTWS","HE","player","60Rnd_40mm_GPR_Tracer_Red_shells",60,0,0]

Example 3:
:   _wsVehicle [=](a___b) weaponState [_apc, [0], "AP"]; // ["autocannon_40mm_CTWS","AP","player","40Rnd_40mm_APFSDS_Tracer_Red_shells",40,0,0]

Example 4:
:   _wsPlayer [=](a___b) <player> weaponState "GL_3GL_F"; // ["arifle_MX_GL_ACO_F","GL_3GL_F","Single","1Rnd_HE_Grenade_shell",1,0,0]

### Additional Information

See also:
:   [weapons](weapons "weapons") [selectWeaponTurret](selectWeaponTurret "selectWeaponTurret") [loadMagazine](loadMagazine "loadMagazine") [magazinesTurret](magazinesTurret "magazinesTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime").

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponState&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Mar 31, 2022 - 04:08 (UTC)
:   In the case of a GL rifle, if the rifle is currently in GL mode, syntax 3 will return the same result for either muzzle:

    <player> <selectWeapon> "GL_3GL_F";
    _state [=](a___b) <player> weaponState "arifle_MX_GL_ACO_F"; // ["arifle_MX_GL_ACO_F","GL_3GL_F","Single","1Rnd_HE_Grenade_shell",1,0,0]
    _state [=](a___b) <player> weaponState "GL_3GL_F"; // ["arifle_MX_GL_ACO_F","GL_3GL_F","Single","1Rnd_HE_Grenade_shell",1,0,0]

    In rifle mode, the result is different:

    <player> <selectWeapon> "arifle_MX_GL_ACO_F";
    _state [=](a___b) <player> weaponState "arifle_MX_GL_ACO_F"; // ["arifle_MX_GL_ACO_F","arifle_MX_GL_ACO_F","Single","30Rnd_65x39_caseless_mag",30,0,0]
    _state [=](a___b) <player> weaponState "GL_3GL_F"; // ["arifle_MX_GL_ACO_F","GL_3GL_F","Single","1Rnd_HE_Grenade_shell",1,0,0]

    Therefore, in order to gather all states of one multi-muzzle weapon, we have to do some masochistic stuff:

    fn_getWeaponStates [=](a___b)
    {
    <params> ["_unit", "_weapon"];
    <private> _origState [=](a___b) weaponState _unit <select> [0,3];
    <private> _muzzles [=](a___b) [_weapon] [+](_) (<getArray> (<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) _weapon [>>](config_greater_greater_name) "muzzles") <select> { [_x](Magic_Variables#x) [!=](a____b) "this" });
    <private> _states [=](a___b) [];
    {
    _unit <selectWeapon> [_x](Magic_Variables#x);
    _states <pushBack> weaponState _unit;
    } <forEach> _muzzles;
    _unit <selectWeapon> _origState;
    _states;
    };
    <private> _result [=](a___b) [<player>, <primaryWeapon> <player>] <call> fn_getWeaponStates;
    /*
    [
    ["arifle_MX_GL_ACO_F", "arifle_MX_GL_ACO_F", "Single", "30Rnd_65x39_caseless_mag", 30, 0, 0],
    ["arifle_MX_GL_ACO_F", "GL_3GL_F", "Single", "1Rnd_HE_Grenade_shell", 1, 0, 0]
    ]
    */

Retrieved from "<https://community.bistudio.com/wiki?title=weaponState&oldid=377661>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")