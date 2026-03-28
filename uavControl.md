From Bohemia Interactive Community

(Redirected from [uavControl](index "uavControl"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns array with current operator of UAV and his vehicle role in UAV.
    If nobody is controlling the UAV, the command tries to find if [player](player "player") has terminal connected to this UAV.
    If nobody is connected, [objNull](objNull "objNull") is used as returned operator (see [Example 2](#Example_2)).
    The possible outputs are:

    * [objNull, ""] - nobody is controlling UAV but there maybe an abandoned terminal connected to the UAV, which will auto-disconnect when a new connection to the UAV is made
    * [somePlayer1, "DRIVER"] - some player (could be remote) is a pilot, the gunner seat is empty
    * [somePlayer2, "GUNNER"] - some player (could be remote) is a gunner, the pilot seat is empty
    * [somePlayer1, "DRIVER", somePlayer2, "GUNNER"] - some players (could be remote) control both the pilot and the gunner seats
    * [player, ""] - [local](local "local") [player](player "player") has terminal connected to this UAV

    The UAV terminals are [local](local "local") to the [players](player "player") so only [local](local "local") terminal connections are returned.

    ⓘ

    This command works only for vehicles, to get a unit remote-controlling a unit, see [remoteControlled](remoteControlled "remoteControlled") and [remoteControl - Example 4](remoteControl#Example_4 "remoteControl").
      
    While main syntax can only return remote players when they are controlling either pilot or gunner, the alternative syntax can also return all remote players connected with terminals to given UAV.

Groups:
:   [Remote Control](offline_stub "Category:Command Group: Remote Control")

### Syntax

Syntax:
:   UAVControl uav

Parameters:
:   uav: [Object](Object "Object")

Return Value:
:   * [Array](Array "Array") with [unit, vehicleRole]
      + unit: [Object](Object "Object") - UAV operator
      + vehicleRole: [String](String "String") - vehicle role of the operator in UAV. Can be "DRIVER", "GUNNER" or "" (not in control)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") [Array](Array "Array") with [unit, vehicleRole, unit2, vehicleRole2] (see [Example 2](#Example_2))
      + unit: [Object](Object "Object") - UAV operator
      + vehicleRole: [String](String "String") - vehicle role of the operator in UAV. Can be "DRIVER", "GUNNER" or "" (not in control)
      + unit2: [Object](Object "Object") - see [Example 2](#Example_2)
      + vehicleRole2: Can be "DRIVER", "GUNNER", or "". (see [Example 2](#Example_2))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   UAVControl [uav, option]

Parameters:
:   uav: [Object](Object "Object") - uav vehicle
:   option: [String](String "String") - output option, could be one of the following:

    * "driver" - player controlling UAV pilot
    * "gunner" - player controlling UAV gunner
    * "crew" - both driver and gunner in that order
    * "all" - all the players currently connected to the UAV with their terminals (dead players will show up until they are completely braindead (respawned for example))
    * "allbutcrew" - same as "all" but excluding driver and pilot
    * "allbutdead" - same as "all" but excluding dead players

Return Value:
:   [Array](Array "Array") - [player1], [player1, player2] or [player1, player2,...playerN]

### Examples

Example 1:
:   <private> _result [=](a___b) UAVControl _myUAV;

Example 2:
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") this command returns both driver and gunner units if the UAV is controlled by 2 players. Here is the list of all expected outputs:

    [player1, "DRIVER"]; // player1 is controlling the UAV and is the pilot
    [player2, "GUNNER"]; // player2 is controlling the UAV and is the gunner
    [player1, "DRIVER", player2, "GUNNER"]; // player1 is controlling the UAV as the pilot, player2 is controlling the UAV as the gunner
    [player3, ""]; // no one is controlling the UAV, player3 is connected to the UAV via terminal, but not controlling it yet
    [<objNull>, ""]; // nobody is controlling but there maybe an abandoned terminal connected to the UAV,
    // which will auto-disconnect when a new connection to the UAV is made

### Additional Information

See also:
:   [showUAVFeed](showUAVFeed "showUAVFeed") [shownUAVFeed](shownUAVFeed "shownUAVFeed") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [getConnectedUAV](getConnectedUAV "getConnectedUAV") [connectTerminalToUAV](connectTerminalToUAV "connectTerminalToUAV") [isUAVConnected](isUAVConnected "isUAVConnected") [remoteControl](remoteControl "remoteControl") [currentPilot](currentPilot "currentPilot") [isRemoteControlling](isRemoteControlling "isRemoteControlling") [remoteControlled](remoteControlled "remoteControlled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=UAVControl&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=UAVControl&oldid=378036>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Remote Control](offline_stub "Category:Command Group: Remote Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")