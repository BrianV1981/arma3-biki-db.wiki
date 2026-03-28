From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Export list of weapons for Community Wiki [Arma 3 Assets Category](offline_stub "Category:Arma 3: Assets").

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [mode, patches, types] spawn BIS_fnc_exportCfgWeapons

Parameters:
:   mode: [String](String "String") - can be one of:

    * "Equipment"
    * "Item"
    * "VehicleWeapon"
    * "Weapon" - specific item type, based on [BIS_fnc_itemType](BIS_fnc_itemType "BIS fnc itemType")
    * internal use only: "screenshots" - create items one by one and take their screenshot. Works only on "Render" terrain.
    * internal use only: "screenshotsTest" - create items one by one without taking screen (to verify everything is ok)
:   patches: [Array](Array "Array") of [Strings](String "String") - (Optional, default []) list of [CfgPatches](CfgPatches "CfgPatches") classes. Only weapons belonging to these addons will be used
:   types: [Array](Array "Array") of [Strings](String "String") - (Optional, default [])

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   ["Weapon"] <spawn> BIS_fnc_exportCfgWeapons; // exports [Arma 3: CfgWeapons Weapons](Arma_3__CfgWeapons_Weapons "Arma 3: CfgWeapons Weapons")
    ["VehicleWeapon"] <spawn> BIS_fnc_exportCfgWeapons; // exports [Arma 3: CfgWeapons Vehicle Weapons](Arma_3__CfgWeapons_Vehicle_Weapons "Arma 3: CfgWeapons Vehicle Weapons")
    ["Item"] <spawn> BIS_fnc_exportCfgWeapons; // exports [Arma 3: CfgWeapons Items](Arma_3__CfgWeapons_Items "Arma 3: CfgWeapons Items")
    ["Equipment"] <spawn> BIS_fnc_exportCfgWeapons; // exports [Arma 3: CfgWeapons Equipment](Arma_3__CfgWeapons_Equipment "Arma 3: CfgWeapons Equipment")
    ["screenshots"] <spawn> BIS_fnc_exportCfgWeapons; // screenshots
    ["screenshotsTest"] <spawn> BIS_fnc_exportCfgWeapons; // screenshots test mode, does nothing

### Additional Information

See also:
:   [Diagnostic Function Group](offline_stub "Category:Function Group: Diagnostic")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgWeapons&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgWeapons&oldid=353282>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")