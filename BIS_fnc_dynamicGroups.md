From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

Hover & click on the images for description

### Description

Description:
:   Function that adds dynamic groups to the mission as seen in End Game. Function needs to be initialized on server and client. Clients can then use action TeamSwitch ("U" by default) to access the Dynamic Groups interface.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [mode, params] call BIS_fnc_dynamicGroups

Parameters:
:   mode: [String](String "String") - mode, can be:

    * "Initialize" - Initializes dynamic groups on the server
    * "Terminate" - Terminates dynamic groups on the server
    * "InitializePlayer" - Does client side initialization
    * "TerminatePlayer" - Does client side termination
    * "IsInitialized" - Checks whether dynamic groups was initialized
    * "RegisterGroup" - Registers a group
    * "UnregisterGroup" - Unregisters a group
    * "IsGroupRegistered" - Whether a group was already registered or not
    * "SetName" - Sets the name of the group, in future, will also update GroupId of the group
    * "SetPrivateState" - Set the private state of a group
    * "SwitchLeader" - Switches the leader of given group to the given player
    * "AddGroupMember" - Add a group member to group
    * "RemoveGroupMember" - Switches a player from one group to another
    * "KickPlayer" - Kicks a player from group, player wont be able to join the group unless invited or is unkicked using UnKickPlayer
    * "UnKickPlayer" - Unkicks a player from a group
    * "WasPlayerKickedFrom" - Whether given player was kicked from given group
    * "GetAllGroups" - Returns all registered and valid groups
:   params: [Array](Array "Array") - parameter changes according to mode. Check the function in the Functions Viewer for detailed information

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["Initialize"] <call> BIS_fnc_dynamicGroups; // exec on Server

Example 2:
:   ["InitializePlayer", [<player>]] <call> BIS_fnc_dynamicGroups; // exec on client

### Additional Information

See also:
:   [Dynamic Groups](Dynamic_Groups "Dynamic Groups")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_dynamicGroups&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_dynamicGroups&oldid=327978>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")