From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.74") [0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Manage respawn tickets used by [Tickets](Arma_3__Respawn#Respawn_Templates "Arma 3: Respawn") respawn template.  
    When player dies, number of tickets is decreased by 1. The most local tickets are always used. Example: When you first add tickets to player's side, they will be affected. If you later define tickets also to player's group, they will completely replace the side tickets.
    When player runs out of the tickets, his respawn is disabled. If you use also *EndMission* respawn template, the mission will automatically end once tickets in all name spaces are exhausted.

Execution:
:   [call](call "call")

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [target, tickets, dynamicTarget] call BIS_fnc_respawnTickets

Parameters:
:   **target**: Receiver of the respawn tickets. Can be of type:

    * [Namespace](Namespace "Namespace") - use [missionNamespace](missionNamespace "missionNamespace") to set/get global tickets available for everyone
    * [Side](Side "Side")
    * [Group](Group "Group")
    * [Object](Object "Object")
:   **tickets**: [Number](Number "Number") - added respawn tickets. When missing or set to 0, number of tickets won't be affected, which means you can use the function to simply get amount of tickets.
:   **dynamicTarget**: [Boolean](Boolean "Boolean") - when [true](true "true"), set/get tickets based on the target. **target** must be an [Object](Object "Object").

Return Value:
:   [Number](Number "Number") - remaining tickets after adjustment

### Alternative Syntax

Syntax:
:   [] call BIS_fnc_respawnTickets

Return Value:
:   [Number](Number "Number") - remaining tickets in all name spaces

### Examples

Example 1:
:   Add 5 tickets for BLUFOR:

    [<west>, 5] <call> BIS_fnc_respawnTickets;

Example 2:
:   Return number of global tickets:

    _globalTickets [=](a___b) [<missionNamespace>] <call> BIS_fnc_respawnTickets;

Example 3:
:   Return number of player's tickets:

    _playerTickets [=](a___b) [<player>, <nil>, <true>] <call> BIS_fnc_respawnTickets;

### Additional Information

See also:
:   [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn") [BIS_fnc_addRespawnPosition](BIS_fnc_addRespawnPosition "BIS fnc addRespawnPosition") [BIS_fnc_removeRespawnPosition](BIS_fnc_removeRespawnPosition "BIS fnc removeRespawnPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_respawnTickets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_respawnTickets&oldid=364273>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")