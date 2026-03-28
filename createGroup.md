From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a new [Group](Group "Group") for the given [Side](Side "Side"). Using this command if the group limit is reached will return [grpNull](grpNull "grpNull"). The new [Group](Group "Group") exists globally, but it's locality is where this command was executed.

    |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Game | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") | [ofpe logo.png](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") | [tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") |
    | Group auto-deletion | Unchecked | | | | | | Checked | |
    | Group limit per side | 63 | 144 | | | | | | 288 |

    ⚠

    * Groups can only be created for the [west](west "west")/[blufor](blufor "blufor"), [opfor](opfor "opfor")/[east](east "east"), [independent](independent "independent")/[resistance](resistance "resistance"), [civilian](civilian "civilian") and [sideLogic](sideLogic "sideLogic") sides - any other side will return [grpNull](grpNull "grpNull")
    * Before Arma 3, a [Side](Side "Side") [center](createCenter "createCenter") must exist before group creation (either by having editor-placed units or [createCenter](createCenter "createCenter") usage)

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    * [createCenter](createCenter "createCenter") usage is not needed anymore as all centers are automatically created.
    * When the last unit leaves its group, the group usually gets immediately auto-deleted, regardless of its auto-deletion setting.

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   createGroup side

Parameters:
:   side: [Side](Side "Side")

Return Value:
:   [Group](Group "Group") - [grpNull](grpNull "grpNull") if the group limit is reached

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Alternative Syntax

Syntax:
:   createGroup [side, deleteWhenEmpty]

Parameters:
:   side: [Side](Side "Side")
:   deleteWhenEmpty: [Boolean](Boolean "Boolean") - [true](true "true") to [delete the group when empty](deleteGroupWhenEmpty "deleteGroupWhenEmpty").

    * If set to [true](true "true"), forces a group to get deleted when empty - it does **not** prevent its deletion by other commands when set to [false](false "false").
    * Deletion may take up to a minute after the last unit is removed.

Return Value:
:   [Group](Group "Group") - [grpNull](grpNull "grpNull") if the group limit is reached

### Examples

Example 1:
:   <private> _group [=](a___b) createGroup <east>;

Example 2:
:   <private> _group [=](a___b) createGroup [<east>, <true>];

### Additional Information

See also:
:   [deleteGroup](deleteGroup "deleteGroup") [deleteGroupWhenEmpty](deleteGroupWhenEmpty "deleteGroupWhenEmpty") [isGroupDeletedWhenEmpty](isGroupDeletedWhenEmpty "isGroupDeletedWhenEmpty") [group](group "group") [setGroupId](setGroupId "setGroupId") [groupID](groupID "groupID") [units](units "units") [groupFromNetId](groupFromNetId "groupFromNetId") [netId](netId "netId") [leader](leader "leader") [selectLeader](selectLeader "selectLeader") [join](join "join") [createCenter](createCenter "createCenter") [createUnit](createUnit "createUnit") [createVehicle](createVehicle "createVehicle") [Side](Side "Side")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createGroup&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 04, 2011 - 10:19 (UTC)
:   A group created with createGroup will get a waypoint at [0,0,0]. When you use [createUnit](createUnit "createUnit") to fill it with units, it will get an additional waypoint at the position the first unit is created. This new waypoint will also be set as [currentWaypoint](currentWaypoint "currentWaypoint"). However keep these two waypoints in mind when you do some scripting involving this groups' waypoints.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on May 04, 2022 - 14:20 (UTC)
:   New group is local to the machine that executed the command (**A3 2.08.149102**):

    <player> <addAction> ["Group Test (Dedicated Server)", {
    [[], {
    _test [=](a___b) createGroup [<west>, <true>];
    [<str> (<local> _test)] <remoteExec> ["hint", -2]; //tell all clients group locality; true
    <missionNamespace> <setVariable> ["Group_Reference", _test, <true>]; //broadcast group reference to all players
    }] <remoteExec> ["call", 2]; //create group on dedicated server only
    <sleep> 1;
    _newGroup [=](a___b) <missionNamespace> <getVariable> "Group_Reference"; //receive group reference from server
    <systemChat> <format> ["Group local to player: %1", <local> _newGroup]; //false
    }];

Retrieved from "<https://community.bistudio.com/wiki?title=createGroup&oldid=364085>"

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
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")