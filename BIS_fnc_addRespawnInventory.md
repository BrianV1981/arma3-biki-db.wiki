From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Add a respawn inventory for [respawn menu](Arma_3__Respawn#MenuInventory "Arma 3: Respawn").  
    Available loadouts are defined in [CfgRespawnInventory](Description.ext#CfgRespawnInventory "Description.ext"). Or you may use an existing CfgVehicles soldier class as reference.

Execution:
:   [call](call "call")

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [target, inventoryParams] call BIS_fnc_addRespawnInventory

Parameters:
:   target: Receiver of the respawn loadout

    * [Namespace](Namespace "Namespace") - use [missionNamespace](missionNamespace "missionNamespace") to add the loadout to everyone
    * [Side](Side "Side")
    * [Group](Group "Group")
    * [Object](Object "Object")
:   inventoryParams: [Array](Array "Array") or [String](String "String")

    * [String](String "String") - [CfgRespawnInventory](Description.ext#CfgRespawnInventory "Description.ext") class or [CfgVehicles](CfgVehicles "CfgVehicles") soldier class
    * [Array](Array "Array") - format [class, number, limit]
      + class: [String](String "String") - [CfgRespawnInventory](Description.ext#CfgRespawnInventory "Description.ext") class or [CfgVehicles](CfgVehicles "CfgVehicles") soldier class
      + number: [Number](Number "Number") - Number of players who can use this inventory (-1 = no limit, default)
      + limit: [Number](Number "Number") - Limit for role assigned to given loadout (-1 = no limit, default)
        - Only role or only loadout can be limited at one moment, if there is limit for both, then only role uses limit.
        - If the limit definition for role is called multiple times with different numbers, then the highest number is used.

Return Value:
:   [Array](Array "Array") - format [target, id] used in [BIS_fnc_removeRespawnInventory](BIS_fnc_removeRespawnInventory "BIS fnc removeRespawnInventory")

### Examples

Example 1:
:   [<west>, "WEST1"] <call> BIS_fnc_addRespawnInventory;

Example 2:
:   <private> _myRespawnInventory [=](a___b) [<missionNamespace>, "ATSniper"] <call> BIS_fnc_addRespawnInventory;

### Additional Information

See also:
:   [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn") [BIS_fnc_removeRespawnInventory](BIS_fnc_removeRespawnInventory "BIS fnc removeRespawnInventory") [BIS_fnc_getRespawnInventories](BIS_fnc_getRespawnInventories "BIS fnc getRespawnInventories") [BIS_fnc_setRespawnInventory](BIS_fnc_setRespawnInventory "BIS fnc setRespawnInventory")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addRespawnInventory&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addRespawnInventory&oldid=369448>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")