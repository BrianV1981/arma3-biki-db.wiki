From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Camera script used by the "group respawn" template - when the player dies and gets transferred to the new group member.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [oldUnit, newUnit] call BIS_fnc_respawnGroup

Parameters:
:   oldUnit: [Object](Object "Object")
:   newUnit: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // in onPlayerRespawn.sqf
    <params> ["_newUnit", "_oldUnit", "_respawn", "_respawnDelay"];
    [_oldUnit, _newUnit] <spawn> BIS_fnc_respawnGroup;

### Additional Information

See also:
:   [BIS_fnc_respawnMenuInventory](BIS_fnc_respawnMenuInventory "BIS fnc respawnMenuInventory") [BIS_fnc_respawnMenuPosition](BIS_fnc_respawnMenuPosition "BIS fnc respawnMenuPosition") [BIS_fnc_respawnMenuSpectator](BIS_fnc_respawnMenuSpectator "BIS fnc respawnMenuSpectator") [BIS_fnc_respawnSeagull](BIS_fnc_respawnSeagull "BIS fnc respawnSeagull") [BIS_fnc_respawnSide](BIS_fnc_respawnSide "BIS fnc respawnSide") [BIS_fnc_respawnSpectator](BIS_fnc_respawnSpectator "BIS fnc respawnSpectator") [BIS_fnc_respawnWave](BIS_fnc_respawnWave "BIS fnc respawnWave")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_respawnGroup&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_respawnGroup&oldid=328614>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")