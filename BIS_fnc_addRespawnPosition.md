From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Add a respawn position for the [Arma 3 Respawn Menu](Arma_3__Respawn "Arma 3: Respawn").

Execution:
:   [call](call "call")

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [target, position, name] call BIS_fnc_addRespawnPosition

Parameters:
:   **target**: [Namespace](Namespace "Namespace"), [Side](Side "Side"), [Group](Group "Group") or [Object](Object "Object") - receiver of the respawn position. Use [missionNamespace](missionNamespace "missionNamespace") to add the position to everyone
:   **position**: [Array](Array "Array"), [Object](Object "Object") or [String](String "String")

    * [Array](Array "Array") - format [PositionATL](Position#PositionATL "Position")
    * [Object](Object "Object") - specific object. When some crew positions are available and unlocked, players will be respawned on them, otherwise they will appear around the object.
    * [String](String "String") - marker name
:   **name**: [String](String "String") - (Optional) respawn name, can be text or link to localization key

Return Value:
:   [Array](Array "Array") - format [target,id] (used in [BIS_fnc_removeRespawnPosition](BIS_fnc_removeRespawnPosition "BIS fnc removeRespawnPosition"))

### Examples

Example 1:
:   [<west>, myRespawnAPC] <call> BIS_fnc_addRespawnPosition;

Example 2:
:   myRespawn [=](a___b) [<missionNamespace>,"arena","Battle Arena"] <call> BIS_fnc_addRespawnPosition;

### Additional Information

See also:
:   [BIS_fnc_removeRespawnPosition](BIS_fnc_removeRespawnPosition "BIS fnc removeRespawnPosition") [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn") [BIS_fnc_respawnTickets](BIS_fnc_respawnTickets "BIS fnc respawnTickets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addRespawnPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Krzmbrzl00](offline_stub "User:Krzmbrzl00") - [c](offline_stub "Special:Contributions/Krzmbrzl00")
:   Posted on Jun 01, 2016 - 11:22 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

    Make sure the used [Position](Position "Position") is in format [Position3D](Position#Introduction "Position") (i.e. it contains a third coordinate (z-coordinate)) because otherwise you will get an error as soon as you open the respawn screen and you will be respawned at position [0,0,0] (lower left corner of the map), although the map marker for the spawn position is placed as intended

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Jul 08, 2022 - 17:38 (UTC)
:   As of Arma 3 [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10"), when you use an object as the respawn position on water (e.g. on a carrier), the respawn position is incorrect. Instead, just pass the [ATL position](Position#PositionATL "Position"). For example, if you intend to add a respawn position in [Eden Editor](offline_stub "Category:Eden Editor"), instead of the respawn position module, place a dummy object such as **User Texture (1m)** (class UserTexture1m_F) and paste this in its init:

    <if> (<isServer>) <then> {
    [BLUFOR, <getPosATL> [this](Magic_Variables#this_2), "My West Respawn"] <call> BIS_fnc_addRespawnPosition;
    <deleteVehicle> [this](Magic_Variables#this_2);
    }

    This code adds a respawn position at the position of the dummy object, and deletes the dummy object afterwards.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addRespawnPosition&oldid=342243>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")