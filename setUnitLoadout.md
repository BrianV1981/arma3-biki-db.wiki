From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a loadout from given inventory structure and applies it to a unit.
    When [String](String "String") for class name is supplied, the command will search CfgVehicles for the given class in order to extract the loadout from config.
    If [Config](Config "Config") is given, it will search given config (including [mission config](missionConfigFile "missionConfigFile")) for the loadout information.
    In either case, the config should contain the following entries, which is standard for any unit class, for example:

    ```
    class MyLoadout
    {
    	uniformClass = "U_B_CombatUniform_mcam";
    	backpack = "B_AssaultPack_mcamo";
    	linkedItems[] = { "V_PlateCarrier1_rgr", "H_HelmetB", "ItemCompass", "ItemWatch", "ItemRadio", "NVGoggles" };
    	weapons[] = { "arifle_MX_ACO_pointer_F", "hgun_P07_F" };
    	items[] = { "FirstAidKit", "FirstAidKit", "FirstAidKit" };
    	magazines[] = {
    		"30Rnd_65x39_caseless_mag", "16Rnd_9x21_Mag", "SmokeShell",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade"
    	};
    };
    ```

    ⚠

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") if the command is executed while the unit is in the process of switching weapon, the command will be aborted. To check if unit is switching weapon use [isSwitchingWeapon](isSwitchingWeapon "isSwitchingWeapon").

Problems:
:   ⚠

    If this command is used on the player, it makes the inventory window bug (if opened) - vest and backpack tabs disappear. Closing and re-opening the inventory solves the issue.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax 1

Syntax:
:   unit setUnitLoadout loadout

Parameters:
:   unit: [Object](Object "Object")
:   loadout: [Array](Array "Array") - [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 2

Syntax:
:   unit setUnitLoadout [loadout, fullMagazines]

Parameters:
:   unit: [Object](Object "Object")
:   loadout: [Array](Array "Array") - [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")
:   fullMagazines: [Boolean](Boolean "Boolean") - partially emptied magazines will be refilled when the loadout is applied

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 3

Syntax:
:   unit setUnitLoadout name

Parameters:
:   unit: [Object](Object "Object")
:   name: [String](String "String") - class name (see description)

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 4

Syntax:
:   unit setUnitLoadout config

Parameters:
:   unit: [Object](Object "Object")
:   config: [Config](Config "Config") - config class (see description)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _unit setUnitLoadout "B_Soldier_F"; // by class name
    _unit setUnitLoadout (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "B_Soldier_F"); // by config entry
    _unit setUnitLoadout (<missionConfigFile> [>>](config_greater_greater_name) "MyLoadout"); // (also works for mission config)
    _unit setUnitLoadout <getUnitLoadout> _otherUnit; // by loadout array

Example 2:
:   player_2 setUnitLoadout (<getUnitLoadout> player_1); // Copies loadout from player_1 and applies it to player_2
    player_2 setUnitLoadout [<getUnitLoadout> player_1, <true>]; // Copies loadout from player_1 and applies it to player_2 while topping up all magazines

Example 3:
:   Strip unit of everything:

    _unit setUnitLoadout (<configFile> [>>](config_greater_greater_name) "EmptyLoadout");

Example 4:
:   Make sure the unit is not switching weapon:

    <player> <spawn>
    {
    <waitUntil> {[!](__a)<isSwitchingWeapon> [_this](Magic_Variables#this)};
    [_this](Magic_Variables#this) setUnitLoadout (<configFile> [>>](config_greater_greater_name) "EmptyLoadout");
    };

### Additional Information

See also:
:   [getUnitLoadout](getUnitLoadout "getUnitLoadout") [isSwitchingWeapon](isSwitchingWeapon "isSwitchingWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setUnitLoadout&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Dec 17, 2019 - 23:08 (UTC)
:   Empty or used magazines in loadouts will be refilled under specific circumstance, even if the refill argument is [false](false "false"). This seems to happen if amount of used magazines is 2 or more.

    <player> setUnitLoadout [
    ["arifle_MX_ACO_pointer_F", "", "acc_pointer_IR", "optic_Aco", [], [], ""],
    [],
    ["hgun_P07_F", "", "", "", ["16Rnd_9x21_Mag", 16], [], ""],
    ["U_B_CombatUniform_mcam", [["30Rnd_65x39_caseless_mag", 1, 1]]],
    ["V_PlateCarrier1_rgr", []],
    ["B_AssaultPack_mcamo_Ammo", []],
    "H_HelmetB_grass", "", [], ["ItemMap", "", "ItemRadio", "ItemCompass", "ItemWatch", "NVGoggles"]
    ];

    Will result in 30Rnd magazine with one bullet in it.

    <player> setUnitLoadout [
    ["arifle_MX_ACO_pointer_F", "", "acc_pointer_IR", "optic_Aco", [], [], ""],
    [],
    ["hgun_P07_F", "", "", "", ["16Rnd_9x21_Mag", 16], [], ""],
    ["U_B_CombatUniform_mcam", [["30Rnd_65x39_caseless_mag", 2, 1]]],
    ["V_PlateCarrier1_rgr", []],
    ["B_AssaultPack_mcamo_Ammo", []],
    "H_HelmetB_grass", "", [], ["ItemMap", "", "ItemRadio", "ItemCompass", "ItemWatch", "NVGoggles"]
    ];

    Will result in 2 magazines but full, 30 rounds in it. This applies to any magazines count >2. They will never be with specified amount of rounds, even if you force the refill argument to [false](false "false").

[Andrew_S90](offline_stub "User:Andrew S90 (page does not exist)") - [c](offline_stub "Special:Contributions/Andrew S90")
:   Posted on Oct 23, 2020 - 21:16 (UTC)
:   Here is a command I wrote up that provides a fix for the ammo bug described by Demellion above.
    <https://pastebin.com/SHX41Jkk>
    Pass a loadout to your compiled command and it will provide one back that will not refill ammo.

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Aug 23, 2022 - 08:27 (UTC)
:   <player> setUnitLoadout [
    <nil>, <nil>, <nil>, <nil>, <nil>,
    ["B_Bergen_sgg", <nil>],
    <nil>, <nil>, <nil>, <nil>
    ];

    You can use [nil](nil "nil") to skip some desired parameter. The skipped part will be ignored and remain the same with old loadout.  
    This method is *very slightly* faster than the latter method:

    <private> _loadout [=](a___b) <getUnitLoadout> <player>;
    _loadout[#](a_hash_b)5 <set> [0, "B_Bergen_mcamo_F"];
    <player> setUnitLoadout _loadout;

Retrieved from "<https://community.bistudio.com/wiki?title=setUnitLoadout&oldid=370162>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")