From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Copies [CfgVehicles](offline_stub "Category:CfgVehicles") information to clipboard in wiki format.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [side, category] call BIS_fnc_exportCfgVehiclesAssetDB

Parameters:
:   side: [Array](Array "Array") or [Numbers](Number "Number") - (Optional, default [4,5,6,7,8,9]) [side](side "side") selection, can be:

    * 0: OPFOR / CSAT
    * 1: BLUFOR / NATO
    * 2: Independent / Guerrilla
    * 3: Civilian
    * 4: Unknown
    * 5: Enemy
    * 6: Friendly
    * 7: Logic
    * 8: Empty
    * 9: AmbientLife
:   category: [Number](Number "Number") - (Optional, default 0 if *side* is a number, always reverts to 1 if *side* an array) only used when *side* is set to **3**.  
    Can be one of the following:

    * 0: civilian units
    * 1: structures
    * 2: ruins and wrecks
    * 3: equipment
    * 4: objects
    * 5: VR
    * 6: animals

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [0] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles EAST](Arma_3__CfgVehicles_EAST "Arma 3: CfgVehicles EAST")
    [1] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles WEST](Arma_3__CfgVehicles_WEST "Arma 3: CfgVehicles WEST")
    [2] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles GUER](Arma_3__CfgVehicles_GUER "Arma 3: CfgVehicles GUER")
    [3,0] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles CIV](Arma_3__CfgVehicles_CIV "Arma 3: CfgVehicles CIV")
    [3,1] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles Structures](Arma_3__CfgVehicles_Structures "Arma 3: CfgVehicles Structures")
    [3,2] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles Ruins & Wrecks](Arma_3__CfgVehicles_Ruins___Wrecks "Arma 3: CfgVehicles Ruins & Wrecks")
    [3,3] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles Equipment](Arma_3__CfgVehicles_Equipment "Arma 3: CfgVehicles Equipment")
    [3,4] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles EMPTY](Arma_3__CfgVehicles_EMPTY "Arma 3: CfgVehicles EMPTY")
    [3,5] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles VR Objects](Arma_3__CfgVehicles_VR_Objects "Arma 3: CfgVehicles VR Objects")
    [3,6] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles Animals](Arma_3__CfgVehicles_Animals "Arma 3: CfgVehicles Animals")
    [] <spawn> BIS_fnc_exportCfgVehiclesAssetDB; // exports [Arma 3: CfgVehicles Other](Arma_3__CfgVehicles_Other "Arma 3: CfgVehicles Other")
    // Unknown, Enemy, Friendly, Modules, Empty, Ambient Life

### Additional Information

See also:
:   [side](side "side") [CfgVehicles config side value](CfgVehicles_Config_Reference#side "CfgVehicles Config Reference") [BIS_fnc_exportCfgGroups](BIS_fnc_exportCfgGroups "BIS fnc exportCfgGroups") [BIS_fnc_exportCfgHints](BIS_fnc_exportCfgHints "BIS fnc exportCfgHints") [BIS_fnc_exportCfgMagazines](BIS_fnc_exportCfgMagazines "BIS fnc exportCfgMagazines") [BIS_fnc_exportCfgPatches](BIS_fnc_exportCfgPatches "BIS fnc exportCfgPatches") [BIS_fnc_exportCfgVehicles](BIS_fnc_exportCfgVehicles "BIS fnc exportCfgVehicles") [BIS_fnc_exportCfgWeapons](BIS_fnc_exportCfgWeapons "BIS fnc exportCfgWeapons")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgVehiclesAssetDB&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgVehiclesAssetDB&oldid=353262>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")