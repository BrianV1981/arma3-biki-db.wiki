[![ofpe logo.png](_wikidata_images_thumb_b_b3_ofpe_logo.png_30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](_wikidata_images_thumb_e_ef_Logo_A1_black.png_30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](_wikidata_images_thumb_9_97_Logo_A2.png_30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](_wikidata_images_thumb_5_5b_A2_OA_Logo.png_30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](_wikidata_images_thumb_d_db_tkoh_logo_small.png_30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](_wikidata_images_thumb_8_80_Arma_3_logo_black.png_30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Attempts to move given waypoint to a random position inside a circle with the given center and radius.
    The waypoint will be placed similar to "NONE" attribute in [setVehiclePosition](setVehiclePosition "setVehiclePosition"), even if the radius is 0, which means it could still be off center. In order to force waypoint to the exact position, similar to "CAN_COLLIDE" attribute, use a negative radius (see [Example 2](#example-2)).

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   waypoint setWaypointPosition [center, radius]

Parameters:
:   waypoint: [Waypoint](Waypoint "Waypoint")
:   center: [Object](Object "Object") or [PositionAGL](Position#positionagl-position) or [PositionASL](Position#positionasl-position) if *radius* is negative
:   radius: [Number](Number "Number") - random placement radius in meters. Set it to -1 and convert center to [PositionASL](Position#positionasl-position) for the exact center placement

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_grp, 2] setWaypointPosition [<position> <player>, 0];

Example 2:
:   Exact placement using a negative *radius* and [PositionASL](Position#positionasl-position):

    _wp setWaypointPosition [<getPosASL> <player>, -1];

### Additional Information

See also:
:   [waypointPosition](waypointPosition "waypointPosition") [setWPPos](setWPPos "setWPPos") [waypoints](waypoints "waypoints") [deleteWaypoint](deleteWaypoint "deleteWaypoint") [copyWaypoints](copyWaypoints "copyWaypoints") [setCurrentWaypoint](setCurrentWaypoint "setCurrentWaypoint") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [setWaypointCombatMode](setWaypointCombatMode "setWaypointCombatMode") [setWaypointCompletionRadius](setWaypointCompletionRadius "setWaypointCompletionRadius") [setWaypointDescription](setWaypointDescription "setWaypointDescription") [setWaypointFormation](setWaypointFormation "setWaypointFormation") [setWaypointHousePosition](setWaypointHousePosition "setWaypointHousePosition") [setWaypointScript](setWaypointScript "setWaypointScript") [setWaypointSpeed](setWaypointSpeed "setWaypointSpeed") [setWaypointStatements](setWaypointStatements "setWaypointStatements") [setWaypointTimeout](setWaypointTimeout "setWaypointTimeout") [setWaypointType](setWaypointType "setWaypointType") [setWaypointVisible](setWaypointVisible "setWaypointVisible") [waypointAttachVehicle](waypointAttachVehicle "waypointAttachVehicle") [waypointAttachedVehicle](waypointAttachedVehicle "waypointAttachedVehicle") [setWaypointLoiterRadius](setWaypointLoiterRadius "setWaypointLoiterRadius") [waypointLoiterRadius](waypointLoiterRadius "waypointLoiterRadius") [addWaypoint](addWaypoint "addWaypoint") [setWaypointLoiterType](setWaypointLoiterType "setWaypointLoiterType") [waypointSpeed](waypointSpeed "waypointSpeed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWaypointPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 14, 2018 - 22:52 (UTC)
:   If you want AI to understand height of the waypoint, for example set waypoint at the top of Military Cargo Tower, use [Example 2](#example-2) with position in ASL format and -1 radius.

Retrieved from "<https://community.bistudio.com/wiki?title=setWaypointPosition&oldid=377573>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")