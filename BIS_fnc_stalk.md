From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Continuously set WP of one group to a different group to hunt it. It does not change the group's behaviour.  
    Script terminates if one of the groups is eliminated or if the optional condition is activated.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")[Combat](offline_stub "Category:Function Group: Combat")

### Syntax

Syntax:
:   [stalker, stalked, refresh, radius, endCondition, endDestination] spawn BIS_fnc_stalk

Parameters:
:   stalker: [Group](Group "Group") - the group that will move towards the other
:   stalked: [Group](Group "Group") - the group that will be followed
:   refresh: [Number](Number "Number") - (Optional, default 10, minimum 5) time between waypoint updates
:   radius: [Number](Number "Number") - (Optional, default 0, minimum 0) waypoint "precision"
:   endCondition: [Code](Code "Code") - (Optional, default {[false](false "false")}) condition that if true stops *stalker* to follow *stalked*
:   endDestination: [String](String "String") or [Position](Position "Position") or [Object](Object "Object") or [Number](Number "Number") - (Optional, default 0) destination *stalker* will go after *endCondition* is met (or *stalked* is killed)

    * [String](String "String") - destination marker name
    * [Position](Position "Position") - destination
    * [Object](Object "Object") - destination
    * [Number](Number "Number")
      + 0: return to original group waypoints
      + 1: search around their current stalking position, in a 50m radius
      + 2: return to the original position before stalking

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   <private> _stalking [=](a___b) [BIS_grpStalkers, BIS_grpPlayer] <spawn> BIS_fnc_stalk;

Example 2:
:   <private> _stalking [=](a___b) [grp1, <group> <player>, <nil>, <nil>, { <player> <distance> BIS_Heli [<](a_less_b) 100 }, "BIS_mrkRetreatMarker"] <spawn> BIS_fnc_stalk;

Example 3:
:   <private> _stalking [=](a___b) [BIS_grpStalkers, BIS_grpPlayer, 20, 10, { BIS_Return }, 1] <spawn> BIS_fnc_stalk;

Example 4:
:   <private> _stalking [=](a___b) [BIS_grpStalkers, BIS_grpPlayer, 5, 0, { <dayTime> [>](a_greater_b) 20 }, [3600,600,0]] <spawn> BIS_fnc_stalk;

### Additional Information

See also:
:   [BIS_fnc_spawnGroup](BIS_fnc_spawnGroup "BIS fnc spawnGroup")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_stalk&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_stalk&oldid=327438>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Function Group: Combat](offline_stub "Category:Function Group: Combat")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")