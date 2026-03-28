From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.21") [1.21](offline_stub "Category:Introduced with Operation Flashpoint version 1.21")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets waypoint position.

    ⓘ

    This command is identical to <setWaypointPosition> [pos, -1] (see [setWaypointPosition](setWaypointPosition "setWaypointPosition") description for more information).

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   waypoint setWPPos pos

Parameters:
:   waypoint: [Waypoint](Waypoint "Waypoint")
:   pos: [PositionAGL](Position#PositionAGL "Position")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_groupOne, 1] setWPPos <markerPos> "MarkerOne";

### Additional Information

See also:
:   [deleteWaypoint](deleteWaypoint "deleteWaypoint") [copyWaypoints](copyWaypoints "copyWaypoints") [setCurrentWaypoint](setCurrentWaypoint "setCurrentWaypoint") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [setWaypointCombatMode](setWaypointCombatMode "setWaypointCombatMode") [setWaypointCompletionRadius](setWaypointCompletionRadius "setWaypointCompletionRadius") [setWaypointDescription](setWaypointDescription "setWaypointDescription") [setWaypointFormation](setWaypointFormation "setWaypointFormation") [setWaypointHousePosition](setWaypointHousePosition "setWaypointHousePosition") [setWaypointPosition](setWaypointPosition "setWaypointPosition") [setWaypointScript](setWaypointScript "setWaypointScript") [setWaypointSpeed](setWaypointSpeed "setWaypointSpeed") [setWaypointStatements](setWaypointStatements "setWaypointStatements") [setWaypointTimeout](setWaypointTimeout "setWaypointTimeout") [setWaypointType](setWaypointType "setWaypointType") [setWaypointVisible](setWaypointVisible "setWaypointVisible") [waypointAttachVehicle](waypointAttachVehicle "waypointAttachVehicle") [waypointAttachedVehicle](waypointAttachedVehicle "waypointAttachedVehicle") [setWaypointLoiterRadius](setWaypointLoiterRadius "setWaypointLoiterRadius") [waypointLoiterRadius](waypointLoiterRadius "waypointLoiterRadius") [addWaypoint](addWaypoint "addWaypoint") [setWaypointLoiterType](setWaypointLoiterType "setWaypointLoiterType") [waypoints](waypoints "waypoints") [waypointSpeed](waypointSpeed "waypointSpeed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWPPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 15, 2018 - 14:27 (UTC)
:   Even though this command can accept [Position2D](Position#Introduction "Position"), it is better to always explicitly state the elevation of waypoint by providing [PositionAGL](Position#PositionAGL "Position").

Retrieved from "<https://community.bistudio.com/wiki?title=setWPPos&oldid=377575>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.21](offline_stub "Category:Introduced with Operation Flashpoint version 1.21")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Waypoints](offline_stub "Category:Command Group: Waypoints")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")