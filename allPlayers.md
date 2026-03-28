From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Returns a list of all units controlled by connected clients. This includes:

    * Normal human players (including dead players)
    * [Virtual Entities](Eden_Editor__System#Virtual_Entities "Eden Editor: System") (see *Systems* → *Logic Entities* → *Virtual Entities* in the [Eden Editor](offline_stub "Category:Eden Editor"))
      + [Headless Clients](Arma_3__Headless_Client "Arma 3: Headless Client") (HeadlessClient_F)
      + Virtual Curators (VirtualCurator_F, *_VirtualCurator_F)
      + Virtual Spectators (VirtualSpectator_F)

    Use [BIS_fnc_listPlayers](BIS_fnc_listPlayers "BIS fnc listPlayers") or see [Example 1](#Example_1) to only get human players.

Multiplayer:
:   * The complete array of allPlayers may get delayed on mission start in multiplayer. Use [BIS_fnc_listPlayers](BIS_fnc_listPlayers "BIS fnc listPlayers") to obtain it earlier.
    * The order of the returned array may differ from server to clients.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   allPlayers

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   Get human players (i.e. all players excluding Headless Clients):

    <private> _players [=](a___b) allPlayers <-> <entities> "HeadlessClient_F";

Example 2:
:   Get non-virtual players (i.e. all players excluding Virtual Entities):

    <private> _players [=](a___b) allPlayers <select> {[!](__a)([_x](Magic_Variables#x) <isKindOf> "VirtualMan_F")};

Example 3:
:   {
    <systemChat> <format> [
    "Player %1 is %2",
    <name> [_x](Magic_Variables#x),
    ["dead", "alive"] <select> <alive> [_x](Magic_Variables#x)
    ];
    } <forEach> allPlayers;

Example 4:
:   <private> _bluforPlayers [=](a___b) <blufor> <countSide> allPlayers;

### Additional Information

See also:
:   [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [allUnits](allUnits "allUnits") [switchableUnits](switchableUnits "switchableUnits") [playableUnits](playableUnits "playableUnits") [vehicles](vehicles "vehicles") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allDeadMen](allDeadMen "allDeadMen") [isPlayer](isPlayer "isPlayer") [playersNumber](playersNumber "playersNumber") [allUsers](allUsers "allUsers") [getUserInfo](getUserInfo "getUserInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allPlayers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allPlayers&oldid=370218>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")