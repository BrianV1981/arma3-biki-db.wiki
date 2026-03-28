From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns extended information about given server user.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   getUserInfo playerID

Parameters:
:   playerID: [String](String "String") - user DirectPlay ID (see [getPlayerID](getPlayerID "getPlayerID"), [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers"))

Return Value:
:   [Array](Array "Array") with [playerID, owner, playerUID, soldierName, displayName, steamProfileName, clientStateNumber, isHeadless, adminState, networkInfo, playerObject]

    * 0 - playerID: [String](String "String") - user DirectPlay ID (see [getPlayerID](getPlayerID "getPlayerID"), [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers"))
    * 1 - owner: [Number](Number "Number") - user owner (see [owner](owner "owner"))
    * 2 - playerUID: [String](String "String") - player UID (see [getPlayerUID](getPlayerUID "getPlayerUID"))
    * 3 - soldierName: [String](String "String") - player name (see [profileName](profileName "profileName"))
    * 4 - displayName: [String](String "String") - player name including squad (see [name](name "name"), [squadParams](squadParams "squadParams"))
    * 5 - steamProfileName: [String](String "String") - returns the *current machine's* Steam profile name (see [profileNameSteam](profileNameSteam "profileNameSteam")), **not** the targeted player's Steam profile name
    * 6 - clientStateNumber: [String](String "String") user client state (see [getClientStateNumber](getClientStateNumber "getClientStateNumber"))
    * 7 - isHeadless: [Boolean](Boolean "Boolean") - whether or not this is a headless client (see [hasInterface](hasInterface "hasInterface"), [isServer](isServer "isServer"))
    * 8 - adminState: [Number](Number "Number") - admin status of the user (see [admin](admin "admin"))
    * 9 - networkInfo: [Array](Array "Array") of [Numbers](Number "Number") - format [ping, bandwidth, desync]
    * 10 - playerObject: [Object](Object "Object") - user player entity (see [player](player "player"), [selectPlayer](selectPlayer "selectPlayer"))

    ⓘ

    Returns an empty array if said player is not found.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   playerID getUserInfo infoIndex

Parameters:
:   playerID: [String](String "String") - user DirectPlay ID (see [getPlayerID](getPlayerID "getPlayerID"), [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers"))
:   infoIndex: [Number](Number "Number") - the index of the data in the return array (see main syntax)

Return Value:
:   [Anything](Anything "Anything") - depends on the requested index (see main syntax) or [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _randomUserInfo [=](a___b) getUserInfo <selectRandom> <allUsers>;

Example 2:
:   _userInfo <params> ["_playerID", "_ownerId", "_playerUID", "_profileName", "_displayName", "_steamName", "_clientState", "_isHC", "_adminState", "_networkInfo", "_unit"];
    _networkInfo <params> ["_avgPing", "_avgBandwidth", "_desync"];

Example 3:
:   <private> _myInfo [=](a___b) getUserInfo <getPlayerID> <player>; // this particular example only works if player is server host

### Additional Information

See also:
:   [allUsers](allUsers "allUsers") [getPlayerID](getPlayerID "getPlayerID") [getUnitFreefallInfo](getUnitFreefallInfo "getUnitFreefallInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getUserInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getUserInfo&oldid=378191>"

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