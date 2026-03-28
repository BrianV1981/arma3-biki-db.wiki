From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.58") [0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")

Hover & click on the images for description

### Description

Description:
:   Adds a predefined loadout (either via CfgVehicles, CfgRespawnInventory, or a custom inventory saved via [BIS_fnc_saveInventory](BIS_fnc_saveInventory "BIS fnc saveInventory")) to a specified unit.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   param call BIS_fnc_loadInventory

Parameters:
:   [Object](Object "Object") - unit to receive the loadout
:   [Config](Config "Config") or [Array](Array "Array") - can be one of:

    * [Config](Config "Config"): config entry of loadout found in either CfgVehicles or CfgRespawnInventory
    * [Array](Array "Array") in format [[Namespace](Namespace "Namespace"), [Group](Group "Group") or [Object](Object "Object"), [String](String "String")] or [BIS_fnc_saveInventory](BIS_fnc_saveInventory "BIS fnc saveInventory")'s output
:   [Array](Array "Array") - (Optional, default []) array of [Strings](String "String") that define what part of the loadout to ignore, e.g ["weapons", "uniform"]

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _loadout [=](a___b) [<player>, <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "B_Soldier_SL_F"] <call> BIS_fnc_loadInventory; // gives BLUFOR Squad Leader's loadout to player unit

Example 2:
:   to save and load the inventory:

    [<player>, [<missionNamespace>, "TAG_SavedInventory"]] <call> <BIS_fnc_saveInventory>; // save it
    [<player>, [<missionNamespace>, "TAG_SavedInventory"]] <call> BIS_fnc_loadInventory; // load it

### Additional Information

See also:
:   [BIS_fnc_saveInventory](BIS_fnc_saveInventory "BIS fnc saveInventory") [BIS_fnc_exportInventory](BIS_fnc_exportInventory "BIS fnc exportInventory") [BIS_fnc_deleteInventory](BIS_fnc_deleteInventory "BIS fnc deleteInventory") [setUnitLoadout](setUnitLoadout "setUnitLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_loadInventory&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ilias38rus](offline_stub "User:Ilias38rus") - [c](offline_stub "Special:Contributions/Ilias38rus")
:   Posted on Aug 02, 2020 - 15:21 (UTC)
:   Doesn't work for backpacks in backpack, unlike [setUnitLoadout](setUnitLoadout "setUnitLoadout").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_loadInventory&oldid=349482>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")