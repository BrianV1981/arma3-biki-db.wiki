From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns a list of [player ids](getPlayerID "getPlayerID") of all the users on an MP server.

    ⓘ

    This also lists [Headless Clients](Arma_3__Headless_Client "Arma 3: Headless Client").

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   allUsers

Return Value:
:   [Array](Array "Array") of user network ID [Strings](String "String") (see [getPlayerID](getPlayerID "getPlayerID"), [getUserInfo](getUserInfo "getUserInfo"))

### Examples

Example 1:
:   <if> (<isServer>) <then>
    {
    <private> _allUserIDs [=](a___b) allUsers;
    <for> "_i" <from> 0 <to> (<count> _allUserIds <-> 1) <do>
    {
    <diag_log> <format> ["User #%1 ID: %2", _i [+](_) 1, _allUserIds <select> _i];
    };
    };

### Additional Information

See also:
:   [getUserInfo](getUserInfo "getUserInfo") [getPlayerID](getPlayerID "getPlayerID") [allPlayers](allPlayers "allPlayers") [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [allUnits](allUnits "allUnits") [switchableUnits](switchableUnits "switchableUnits") [playableUnits](playableUnits "playableUnits") [vehicles](vehicles "vehicles") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allDeadMen](allDeadMen "allDeadMen") [isPlayer](isPlayer "isPlayer") [playersNumber](playersNumber "playersNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allUsers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allUsers&oldid=336219>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")