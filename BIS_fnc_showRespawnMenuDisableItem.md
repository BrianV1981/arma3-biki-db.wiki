From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Disables respawn loadout, role or position for [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn").

    * Only role or only loadout can be limited at one moment, if there is limit for both, then only role uses limit.
    * If the limit definition for role is called multiple times with different numbers, then the highest number is used.
    * If disabling a position then respawnReference must be supplied

Execution:
:   [call](call "call")

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [mode, uiControl, listboxItem, message, respawnReference] call BIS_fnc_showRespawnMenuDisableItem

Parameters:
:   **mode**: [String](String "String") - available options are *disable*, *enable* and *state*
:   **uiControl**: [Control](Control "Control") - list in which item should be disabled/enabled

    * BIS_RscRespawnControlsMap_ctrlLocList
    * BIS_RscRespawnControlsMap_ctrlRoleList
    * BIS_RscRespawnControlsMap_ctrlComboLoadout
:   **listboxItem**: [Number](Number "Number") or [String](String "String") - index or name of item in the respawn loadout/role/position listbox
:   **message**: [String](String "String") - message shown when disabled item is selected, use "" for default message
:   **respawnReference**: [String](String "String") - reference to respawn position either Marker name or [Object var name](vehicleVarName "vehicleVarName")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [
    "disable",
    <uiNamespace> <getVariable> "BIS_RscRespawnControlsMap_ctrlLocList",
    2,
    "Restricted for this part of mission!",
    myRespawnModule <call> <BIS_fnc_objectVar>
    ] <call> BIS_fnc_showRespawnMenuDisableItem;

### Additional Information

See also:
:   [BIS_fnc_addRespawnInventory](BIS_fnc_addRespawnInventory "BIS fnc addRespawnInventory") [BIS_fnc_addRespawnPosition](BIS_fnc_addRespawnPosition "BIS fnc addRespawnPosition") [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_showRespawnMenuDisableItem&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_showRespawnMenuDisableItem&oldid=349083>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")