From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   The completion radius allows units to call the waypoint completed once they are inside of the given circle. If the given radius is less than unit’s or vehicle’s configured 'precision' then the latter is used. For example tank precision is 10m, if the given radius is 5m, the final radius will be 10m. For units in [player](player "player")’s group there is an additional multiplier x5 to the configured precision. Units that are [fleeing](fleeing "fleeing") and are not in [player](player "player")'s [Group](Group "Group") will ignore the completion radius and would not be able to complete by proximity until they stop fleeing.

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   waypoint setWaypointCompletionRadius radius

Parameters:
:   waypoint: [Waypoint](Waypoint "Waypoint")
:   radius: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [grp, 2] setWaypointCompletionRadius 30;

### Additional Information

See also:
:   [waypoints](waypoints "waypoints") [deleteWaypoint](deleteWaypoint "deleteWaypoint") [copyWaypoints](copyWaypoints "copyWaypoints") [setCurrentWaypoint](setCurrentWaypoint "setCurrentWaypoint") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [setWaypointCombatMode](setWaypointCombatMode "setWaypointCombatMode") [setWaypointDescription](setWaypointDescription "setWaypointDescription") [setWaypointFormation](setWaypointFormation "setWaypointFormation") [setWaypointHousePosition](setWaypointHousePosition "setWaypointHousePosition") [setWaypointPosition](setWaypointPosition "setWaypointPosition") [setWaypointScript](setWaypointScript "setWaypointScript") [setWaypointSpeed](setWaypointSpeed "setWaypointSpeed") [setWaypointStatements](setWaypointStatements "setWaypointStatements") [setWaypointTimeout](setWaypointTimeout "setWaypointTimeout") [setWaypointType](setWaypointType "setWaypointType") [setWaypointVisible](setWaypointVisible "setWaypointVisible") [waypointAttachVehicle](waypointAttachVehicle "waypointAttachVehicle") [waypointAttachedVehicle](waypointAttachedVehicle "waypointAttachedVehicle") [setWaypointLoiterRadius](setWaypointLoiterRadius "setWaypointLoiterRadius") [waypointLoiterRadius](waypointLoiterRadius "waypointLoiterRadius") [addWaypoint](addWaypoint "addWaypoint") [setWaypointLoiterType](setWaypointLoiterType "setWaypointLoiterType") [waypointSpeed](waypointSpeed "waypointSpeed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWaypointCompletionRadius&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 29 January 2010, 14:12

[Laking](offline_stub "User:Laking")
:   * The completion radius is currently important for units moving in the Combat mode.
    * With default completion radius = 0 the leader always finishes in the exact location of the waypoint.
    * By providing a completion radius you allow him to plan his road to a cover nearby instead.
    * This does not necessarily mean the waypoint is complete once they are inside of the circle.
    * The way it works now it is complete once unit is inside and does not think it would be reasonable to move any closer.

Retrieved from "<https://community.bistudio.com/wiki?title=setWaypointCompletionRadius&oldid=377571>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Waypoints](offline_stub "Category:Command Group: Waypoints")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")