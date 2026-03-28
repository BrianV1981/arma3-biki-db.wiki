From Bohemia Interactive Community

Category: [Spearhead 1944](offline_stub "Category:Spearhead 1944")

[Spearhead 1944](Spearhead_1944 "Spearhead 1944") adds some custom waypoints that help with controlling AI movement.

# Infantry Rush

Makes AI group charge enemy positions while randomly shooting. While the waypoint is active, certain AI features might be disabled.

**Script File:** WW2\SPE_Core_f\System_Curator_f\waypoints\fn_wprush.sqf

# Vehicle Path

Sets vehicle to drive exact path without stopping. Usually used for short distances between point A to point B. Multiple path waypoints can be added to a vehicle. Only group leader vehicle follows the path.

**Script File:** WW2\SPE_Core_f\System_Curator_f\waypoints\fn_wptankpath.sqf

⚠

The waypoint has no effect if a [player](player "player") is [effective](effectiveCommander "effectiveCommander") commander.

# Vehicle Path Calculated

Sets vehicle to drive calculated path without stopping. Behaviour and speed setting affects the path.
Vehicle path is first calculated, see  [PathCalculated Event Handler](Arma_3__Event_Handlers#PathCalculated "Arma 3: Event Handlers") for more information.
Only group leader vehicle follows the path.

**Script File:** WW2\SPE_Core_f\System_Curator_f\waypoints\fn_wptankpathcalculated.sqf

⚠

The waypoint has no effect if a [player](player "player") is [effective](effectiveCommander "effectiveCommander") commander.

Retrieved from "<https://community.bistudio.com/wiki?title=Spearhead_1944_Custom_Waypoints&oldid=363965>"

[Category](offline_stub "Special:Categories"):

* [Spearhead 1944](offline_stub "Category:Spearhead 1944")