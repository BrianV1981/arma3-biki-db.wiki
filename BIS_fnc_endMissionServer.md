From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Ends the mission properly for all players in a multiplayer environment.

    ⓘ

    This function is somewhat deprecated for custom endings since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") as [remote-executing](remoteExec "remoteExec") [BIS_fnc_endMission](BIS_fnc_endMission "BIS fnc endMission") allows for more options:

    ["MyEnding", <true>, 3] <remoteExec> ["BIS_fnc_endMission", 0, <true>];

Execution:
:   [call](call "call")

Groups:
:   [Multiplayer](offline_stub "Category:Function Group: Multiplayer")

### Syntax

Syntax:
:   endType call BIS_fnc_endMissionServer

Parameters:
:   endType: [String](String "String") - class name of ending defined in [CfgDebriefing](Description.ext#CfgDebriefing "Description.ext").  
    Can be **custom** or one of dynamically calculated ones:

    * "EveryoneWon" - Show "MISSION COMPLETED" to everyone
    * "EveryoneLost" - Show "MISSION FAILED" to everyone
    * "SideTickets" - Show "YOUR SIDE WON" to side/s with most tickets and "YOUR SIDE LOST" to everyone else
    * "SideScore" - Show "YOUR SIDE WON" to side with largest score
    * "GroupScore" - Show "YOUR GROUP WON" to group with largest score
    * "PlayerScore" - Show "YOU WON" to player with largest score

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   "SideScore" <call> BIS_fnc_endMissionServer;

### Additional Information

See also:
:   [BIS_fnc_endMission](BIS_fnc_endMission "BIS fnc endMission") [failMission](failMission "failMission") [forceEnd](forceEnd "forceEnd") [endMission](endMission "endMission")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_endMissionServer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_endMissionServer&oldid=363361>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Multiplayer](offline_stub "Category:Function Group: Multiplayer")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")