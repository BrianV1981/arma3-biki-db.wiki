From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds/overrides loadout to a vehicle pylon. TransportPylonsComponent in vehicle config and pylonWeapon in the magazine config are required to run.

    ⓘ

    This command also adds the corresponding weapon if the vehicle does not have one, but will not remove one that is no longer used.

Multiplayer:
:   ⚠

    This command should run locally to the vehicle itself or it will cause desync issue! (especially upon the locality change, e.g getting in the vehicle).
    See [Example 4](#Example_4) for an MP-compatible usage.

Groups:
:   [Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   vehicle setPylonLoadout [pylon, magazine, forced, turret]

Parameters:
:   vehicle: [Object](Object "Object")
:   pylon: [Number](Number "Number") or [String](String "String") - pylon index (index starts from 1) or pylon name (see [Example 1](#Example_1))
:   magazine: [String](String "String") - magazine name
:   forced: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to force an incompatible magazine
:   turret: [Array](Array "Array") - (Optional, default []) turret path

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success

### Examples

Example 1:
:   <vehicle> <player> setPylonLoadout ["pylon1", ""];

Example 2:
:   Make all of your pylon weapons Twin Cannon 30 mm:

    <private> _vehicle [=](a___b) <vehicle> <player>;
    <private> _pylonsIndices [=](a___b) <getAllPylonsInfo> _vehicle <select> { [_x](Magic_Variables#x) <select> 0 };
    {
    _vehicle setPylonLoadout [[_x](Magic_Variables#x), "PylonWeapon_300Rnd_20mm_shells", <true>];
    } <forEach> _pylonsIndices;

Example 3:
:   Showcase all possible magazines:

    0 <spawn> {
    <private> _allPylonMagazines [=](a___b) "getText (_x >> 'pylonWeapon') != ''" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgMagazines");
    <private> _vehicle [=](a___b) <vehicle> <player>;
    <private> _pylonsIndices [=](a___b) <getAllPylonsInfo> _vehicle <select> { [_x](Magic_Variables#x) <select> 0 };
    {
    <private> _configName [=](a___b) <configName> [_x](Magic_Variables#x);
    {
    _vehicle setPylonLoadout [[_x](Magic_Variables#x), _configName, <true>];
    } <forEach> _pylonsIndices;
    <hint> _configName;
    <sleep> 1.5;
    } <forEach> _allPylonMagazines;
    };

Example 4:
:   MP compatible usage:

    [myPlane, [1, "PylonWeapon_300Rnd_20mm_shells", <true>]] <remoteExec> ["setPylonLoadout", myPlane];

### Additional Information

See also:
:   [Arma 3: Vehicle Loadouts](Arma_3__Vehicle_Loadouts "Arma 3: Vehicle Loadouts") [getCompatiblePylonMagazines](getCompatiblePylonMagazines "getCompatiblePylonMagazines") [getPylonMagazines](getPylonMagazines "getPylonMagazines") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [ammoOnPylon](ammoOnPylon "ammoOnPylon") [animatePylon](animatePylon "animatePylon") [animateBay](animateBay "animateBay") [setPylonsPriority](setPylonsPriority "setPylonsPriority")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setPylonLoadout&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Apr 30, 2020 - 13:01 (UTC)
:   **Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02"):** *turret* must be [] if you wanted to equip the magazine to the pilot. [-1] returns false and fails unlike other turret-related commands.

Retrieved from "<https://community.bistudio.com/wiki?title=setPylonLoadout&oldid=378136>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")