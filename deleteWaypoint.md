From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Removes the specified waypoint.

    ⓘ

    * When a waypoint is deleted, all other [group](group "group") [waypoints](waypoints "waypoints") are immediately re-indexed. See [Example 2](#Example_2) for a deletion of all group's waypoints.
    * Deleting a group's [current waypoint](currentWaypoint "currentWaypoint") will *not* stop the group on its tracks.

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   deleteWaypoint [group, index]

Parameters:
:   group: [Group](Group "Group")
:   index: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   deleteWaypoint [_grp, 2];

Example 2:
:   Because waypoints get immediately re-indexed when one gets deleted, delete them from last to first:

    <private> _group [=](a___b) <group> _unit;
    <for> "_i" <from> (<count> <waypoints> _group <-> 1) <to> 0 <step> -1 <do>
    {
    deleteWaypoint [_group, _i];
    };

    or always delete the first one (if you want to delete them all)

    <private> _group [=](a___b) <group> _unit;
    <for> "_i" <from> 0 <to> (<count> <waypoints> _group <-> 1) <do>
    {
    deleteWaypoint [_group, 0];
    };

    or use [forEachReversed](forEachReversed "forEachReversed"):

    { deleteWaypoint [_x](Magic_Variables#x) } <forEachReversed> <waypoints> _group; // Arma 3 v2.14+ only

### Additional Information

See also:
:   [waypoints](waypoints "waypoints") [setCurrentWaypoint](setCurrentWaypoint "setCurrentWaypoint") [setWaypointPosition](setWaypointPosition "setWaypointPosition") [setWaypointScript](setWaypointScript "setWaypointScript") [setWaypointStatements](setWaypointStatements "setWaypointStatements") [setWaypointType](setWaypointType "setWaypointType") [addWaypoint](addWaypoint "addWaypoint")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=deleteWaypoint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Saintolaf](offline_stub "User:Saintolaf (page does not exist)") - [c](offline_stub "Special:Contributions/Saintolaf")
:   Posted on Jan 01, 2008 - 07:48 (UTC)
:   In order to change the behavior of a unit currently following some waypoints, it is not enough to use deleteWaypoint.
    To achieve the wanted effect, you should rather use [setWPPos](setWPPos "setWPPos") to the unit's current position (thereby stopping the unit), and (after a small delay) use deleteWaypoint to remove the next [waypoints](waypoints "waypoints").

[VictorFarbau](offline_stub "User:VictorFarbau (page does not exist)") - [c](offline_stub "Special:Contributions/VictorFarbau")
:   Posted on Nov 15, 2008 - 13:37 (UTC)
:   Another (more foolproof) method to avoid the problem of non-deleteable waypoints is to introduce another group ([createGroup](createGroup "createGroup")) and [join](join "join") all units of the present group. A new group will start without any preset waypoints so you can start setting new WPs all over again.
    Old group is "_combatGroup", new group is "_combatGroup2"

    _combatGroup2 [=](a___b) <createGroup> <east>;
    { [[_x](Magic_Variables#x)] <joinSilent> _combatGroup2 } <forEach> (<units> _combatGroup);
    _combatGroup2 <addWaypoint> [<getPos> <player>, 25];

[Mr H.](offline_stub "User:Mr H. (page does not exist)") - [c](offline_stub "Special:Contributions/Mr H.")
:   Posted on Nov 17, 2019 - 16:52 (UTC)
:   To have the unit stop on the spot you need to set its current waypoint where it is and add a little delay, as stated above by [Saintolaf](offline_stub "User (page does not exist)") so:

    <group> _unit <spawn>
    {
    [[_this](Magic_Variables#this), <currentWaypoint> [_this](Magic_Variables#this)] <setWaypointPosition> [<getPosASL> ((<units> [_this](Magic_Variables#this)) <select> 0), -1];
    <sleep> 0.1;
    <for> "_i" <from> <count> <waypoints> [_this](Magic_Variables#this) <-> 1 <to> 0 <step> -1 <do>
    {
    deleteWaypoint [[_this](Magic_Variables#this), _i];
    };
    };

    Will stop the group where it is and delete its waypoints.

Retrieved from "<https://community.bistudio.com/wiki?title=deleteWaypoint&oldid=339202>"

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
* [Command Group: Waypoints](offline_stub "Category:Command Group: Waypoints")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")