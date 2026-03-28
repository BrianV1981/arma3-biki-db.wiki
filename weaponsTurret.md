From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52") [1.52](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns all weapons of a given turret. Use turret path [-1] for driver's turret.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle weaponsTurret turretPath

Parameters:
:   vehicle: [Object](Object "Object")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _weapons [=](a___b) <vehicle> <player> weaponsTurret [0,0];

Example 2:
:   _weapons [=](a___b) _tank weaponsTurret [0];

Example 3:
:   _driverWeapon [=](a___b) _ka50pilot weaponsTurret [-1];

Example 4:
:   _weaponsForAnyTurrentPosition [=](a___b) (<vehicle> <player>) weaponsTurret ((<assignedVehicleRole> <player>) <select> 1);

### Additional Information

See also:
:   [addMagazineTurret](addMagazineTurret "addMagazineTurret") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weapons](weapons "weapons") [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") [addWeaponTurret](addWeaponTurret "addWeaponTurret") [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [turretLocal](turretLocal "turretLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponsTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Mar 11, 2011 - 07:49 (UTC)
:   Use [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") in combination to easily determine the weapons for any vehicle position. You need to check for -1 if the unit is in the driver/pilot position. See example 3 and 4.

[DenV](offline_stub "User:DenV") - [c](offline_stub "Special:Contributions/DenV")
:   Posted on May 30, 2012 - 16:26 (UTC)
:   Returns information (including the turrets paths) about all weapons on turrets

    funcGetTurretsWeapons [=](a___b) {
    <private> ["_result", "_getAnyMagazines", "_findRecurse", "_class"];
    _result [=](a___b) [];
    _getAnyMagazines [=](a___b) {
    <private> ["_weapon", "_mags"];
    _weapon [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) [_this](Magic_Variables#this);
    _mags [=](a___b) [];
    {
    _mags [=](a___b) _mags [+](_) <getArray> (
    (<if> ([_x](Magic_Variables#x) [==](a____b) "this") <then> { _weapon } <else> { _weapon [>>](config_greater_greater_name) [_x](Magic_Variables#x) }) [>>](config_greater_greater_name) "magazines"
    )
    } <forEach> <getArray> (_weapon [>>](config_greater_greater_name) "muzzles");
    _mags
    };
    _findRecurse [=](a___b) {
    <private> ["_root", "_class", "_path", "_currentPath"];
    _root [=](a___b) ([_this](Magic_Variables#this) <select> 0);
    _path [=](a___b) [+](_)([_this](Magic_Variables#this) <select> 1);
    <for> "_i" <from> 0 <to> <count> _root -1 <do> {
    _class [=](a___b) _root <select> _i;
    <if> (<isClass> _class) <then> {
    _currentPath [=](a___b) _path [+](_) [_i];
    {
    _result <set> [<count> _result, [[_x](Magic_Variables#x), [_x](Magic_Variables#x) <call> _getAnyMagazines, _currentPath, <str> _class]];
    } <forEach> <getArray> (_class [>>](config_greater_greater_name) "weapons");
    _class [=](a___b) _class [>>](config_greater_greater_name) "turrets";
    <if> (<isClass> _class) <then> {
    [_class, _currentPath] <call> _findRecurse;
    };
    };
    };
    };
    _class [=](a___b) (
    <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) (
    <switch> (<typeName> [_this](Magic_Variables#this)) <do> {
    <case> "STRING" [:](a___b) {[_this](Magic_Variables#this)};
    <case> "OBJECT" [:](a___b) {<typeOf> [_this](Magic_Variables#this)};
    <default> {<nil>}
    }
    ) [>>](config_greater_greater_name) "turrets"
    );
    [_class, []] <call> _findRecurse;
    _result;
    };

    This call:

    "M1A2_US_TUSK_MG_EP1" <call> funcGetTurretsWeapons;

    will return all turrets weapons, their magazines and their paths:

    ```
    [
    	["M256", ["20Rnd_120mmSABOT_M1A2", "20Rnd_120mmHE_M1A2"], [0], "bin\config.bin/CfgVehicles/M1A2_US_TUSK_MG_EP1/Turrets/MainTurret"],
    	["M240_veh", ["100Rnd_762x51_M240", "1200Rnd_762x51_M240"], [0], "bin\config.bin/CfgVehicles/M1A2_US_TUSK_MG_EP1/Turrets/MainTurret"],
    	["M2BC", ["100Rnd_127x99_M2"], [0, 0], "bin\config.bin/CfgVehicles/M1A2_US_TUSK_MG_EP1/Turrets/MainTurret/Turrets/CommanderOptics"],
    	["SmokeLauncher", ["SmokeLauncherMag"], [0, 0], "bin\config.bin/CfgVehicles/M1A2_US_TUSK_MG_EP1/Turrets/MainTurret/Turrets/CommanderOptics"],
    	["M240_veh_2", ["100Rnd_762x51_M240", "1200Rnd_762x51_M240"], [0, 1], "bin\config.bin/CfgVehicles/M1A2_US_TUSK_MG_EP1/Turrets/MainTurret/Turrets/LoaderTurret"]
    ]
    ```

Retrieved from "<https://community.bistudio.com/wiki?title=weaponsTurret&oldid=377486>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.52](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")