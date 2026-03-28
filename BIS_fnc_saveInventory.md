From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Save unit's loadout.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [unit,input,params,delete] call BIS_fnc_saveInventory

Parameters:
:   unit: [Object](Object "Object") - unit whose inventory should be saved
:   input: [Array](Array "Array") in format:

    * 1: [Namespace](Namespace "Namespace"), [Group](Group "Group") or [Object](Object "Object") - Target where the loadout is stored
    * 2: [String](String "String") - Loadout name
:   params: [Array](Array "Array") - (Optional, default []) custom parameters stored with the loadout
:   delete: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) whether or not to delete the loadout

Return Value:
:   [Array](Array "Array") - saved value

### Examples

Example 1:
:   [<player>, [<missionNamespace>, "BIS_inv"], [], <true>] <call> BIS_fnc_saveInventory;

### Additional Information

See also:
:   [BIS_fnc_loadInventory](BIS_fnc_loadInventory "BIS fnc loadInventory")[BIS_fnc_exportInventory](BIS_fnc_exportInventory "BIS fnc exportInventory")[BIS_fnc_deleteInventory](BIS_fnc_deleteInventory "BIS fnc deleteInventory") [getUnitLoadout](getUnitLoadout "getUnitLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_saveInventory&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2020-08-02 - 15:22 (UTC)

[Ilias38rus](offline_stub "User:Ilias38rus")
:   Doesn't work for backpacks in backpack, unlike [getUnitLoadout](getUnitLoadout "getUnitLoadout").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_saveInventory&oldid=349456>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")