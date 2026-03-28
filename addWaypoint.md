From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds (or inserts when index is given) a new waypoint to a group.
    The waypoint is placed randomly within a circle with the given center and radius.

    ⓘ

    For older titles and prior to Arma 3 v1.90, use [setWaypointPosition](setWaypointPosition "setWaypointPosition") if you need exact waypoint placement.

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   groupName addWaypoint [center, radius, index, name]

Parameters:
:   groupName: [Group](Group "Group")
:   center: [PositionAGL](Position#PositionAGL "Position") ([PositionASL](Position#PositionASL "Position") if *radius* is negative!) or [Object](Object "Object")
:   radius: [Number](Number "Number") - random waypoint placement within *radius* from *center*; [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.90") [1.90](offline_stub "Category:Introduced with Arma 3 version 1.90") -1 can be used for exact waypoint placement
:   index: [Number](Number "Number") - (Optional, default -1) can be used to insert a waypoint in between existing waypoints; if it is invalid, the waypoint will be added at the end
:   name: [String](String "String") - (Optional, default "") [waypointName](waypointName "waypointName")

Return Value:
:   [Waypoint](Waypoint "Waypoint")

### Examples

Example 1:
:   _wp [=](a___b) _grp addWaypoint [<position> <player>, 0];

Example 2:
:   _wp [=](a___b) _grp addWaypoint [<position> <player>, 0]; // imprecise, placed like [setVehiclePosition](setVehiclePosition "setVehiclePosition")'s "NONE" placement
    _wp <setWaypointPosition> [<getPosASL> <player>, -1]; // from Operation Flashpoint: Elite to Arma 3 v1.88
    <private> _wp [=](a___b) _grp addWaypoint [<getPosASL> <player>, -1]; // Arma 3 v1.90+: precise placement

### Additional Information

See also:
:   [waypoints](waypoints "waypoints") [createGuardedPoint](createGuardedPoint "createGuardedPoint") [deleteWaypoint](deleteWaypoint "deleteWaypoint") [copyWaypoints](copyWaypoints "copyWaypoints") [move](move "move") [setCurrentWaypoint](setCurrentWaypoint "setCurrentWaypoint") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [setWaypointCombatMode](setWaypointCombatMode "setWaypointCombatMode") [setWaypointCompletionRadius](setWaypointCompletionRadius "setWaypointCompletionRadius") [setWaypointDescription](setWaypointDescription "setWaypointDescription") [setWaypointHousePosition](setWaypointHousePosition "setWaypointHousePosition") [setWaypointPosition](setWaypointPosition "setWaypointPosition") [currentWaypoint](currentWaypoint "currentWaypoint") [waypointName](waypointName "waypointName") [waypointSpeed](waypointSpeed "waypointSpeed") [setWPPos](setWPPos "setWPPos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addWaypoint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tijmenjoppe](offline_stub "User:Tijmenjoppe") - [c](offline_stub "Special:Contributions/Tijmenjoppe")
:   Posted on Nov 26, 2009 - 18:07 (UTC)
:   In game versions prior to Arma 3 v1.22:
    If you add a waypoint to your group and then want them to start moving to that waypoint, make sure to call [setWaypointType](setWaypointType "setWaypointType") "MOVE" on your waypoint.

[Giova](offline_stub "User:Giova") - [c](offline_stub "Special:Contributions/Giova")
:   Posted on Jun 21, 2014 - 22:38 (UTC)
:   if you want to create a waypoint of type "MOVE" and set it as actual waypoint, you can use the [move](move "move") command that does everything for you with only one line of code !  
    Be aware that [move](move "move") command intercepts multiple waypoints and it will not line up in waypoints queue.
    In other word it is a quick solution if you want your group to get only one waypoint, but for several waypoints you'll have to use addwaypoint and all setwaypointXXXXXX commands around.  
    see [move](move "move") command.

[OdinViking](offline_stub "User:OdinViking (page does not exist)") - [c](offline_stub "Special:Contributions/OdinViking")
:   Posted on Aug 05, 2014 - 01:49 (UTC)
:   The waypoint may not be created exactly at the center position even if radius is zero. The position will be moved away if there are e.g. rocks at the center position or if it is placed at the edge of water on a shore.

Retrieved from "<https://community.bistudio.com/wiki?title=addWaypoint&oldid=377574>"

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