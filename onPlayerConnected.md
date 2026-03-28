From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   This command will execute the provided code on the server whenever a player connects to a multiplayer session.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.58 a stackable MissionEventHandler is available and should be used: [PlayerConnected](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers").  
    Before that, the functions [BIS_fnc_addStackedEventHandler](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler") and [BIS_fnc_removeStackedEventHandler](BIS_fnc_removeStackedEventHandler "BIS fnc removeStackedEventHandler") should be used instead in order to keep compatibility between official and community content.

Multiplayer:
:   ⚠

    A player with the **_name** __SERVER__ will also connect to a multiplayer game, executing *code*.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   onPlayerConnected code

Parameters:
:   code: [String](String "String") or [Code](Code "Code") - has access to the following variables:

    * **_id**: [Number](Number "Number") - is the unique DirectPlay ID. Quite useless as the number is too big for in-built string representation and gets rounded. It is also the same id used for user placed markers.
    * **_uid**: [String](String "String") - is [getPlayerUID](getPlayerUID "getPlayerUID") of the joining player. In Arma 3 it is also the same as Steam ID.
    * **_name**: [String](String "String") - is [profileName](profileName "profileName") of the joining player.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") **_jip**: [Boolean](Boolean "Boolean") - is a flag that indicates whether or not the player joined after the mission has started (**J**oined **I**n **P**rogress). [true](true "true") when the player is [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting"), otherwise [false](false "false").
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") **_owner**: [Number](Number "Number") - is [owner](owner "owner") id of the joining player. Can be used for kick or ban purposes or just for [publicVariableClient](publicVariableClient "publicVariableClient").
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") **_idstr**: [String](String "String") - same as _id but in string format, so could be exactly compared to  [user marker](allMapMarkers "allMapMarkers") ids.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   onPlayerConnected "[_id, _name] execVM 'PlayerConnected.sqf';";

Example 2:
:   onPlayerConnected { <diag_log> [_id, _uid, _name] };

Example 3:
:   From Arma 3 v1.49:

    onPlayerConnected {
    somevar [=](a___b) <random> 123;
    _owner <publicVariableClient> "somevar";
    // this will define "somevar" to a random value on the joining machine
    };

### Additional Information

See also:
:   [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected") [didJIP](didJIP "didJIP") [didJIPOwner](didJIPOwner "didJIPOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=onPlayerConnected&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=onPlayerConnected&oldid=369528>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")