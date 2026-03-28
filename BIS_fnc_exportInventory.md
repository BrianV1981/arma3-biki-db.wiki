From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Exports unit's loadout as a [String](String "String"), also [copies](copyToClipboard "copyToClipboard") it to clipboard.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [unit, type, includeIdentity] call BIS_fnc_exportInventory

Parameters:
:   unit: [Object](Object "Object") - (Optional, default [player](player "player")) unit whose loadout should be saved
:   type: [String](String "String") - (Optional, default "script") export type, can be:

    * "script" - scripting commands, target is referred to as _unit
    * "init" - scripting commands, target is referred to as this
    * "config" - config attributes
:   includeIdentity: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to also export face, voice and insignia (applicable to "script" and "init" only)

Return Value:
:   [String](String "String") - [SQF](SQF_Syntax "SQF Syntax") code or [Config](Config "Config") text when "config" option is chosen

### Examples

Example 1:
:   [<player>, "init", <true>] <call> BIS_fnc_exportInventory;

### Additional Information

See also:
:   [BIS_fnc_loadInventory](BIS_fnc_loadInventory "BIS fnc loadInventory") [BIS_fnc_deleteInventory](BIS_fnc_deleteInventory "BIS fnc deleteInventory") [BIS_fnc_saveInventory](BIS_fnc_saveInventory "BIS fnc saveInventory") [getUnitLoadout](getUnitLoadout "getUnitLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportInventory&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportInventory&oldid=378118>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")