From Bohemia Interactive Community

(Redirected from [BIS fnc wpLand TKOH](index "BIS fnc wpLand TKOH"))

![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   "LAND" [custom waypoint](Custom_Waypoints "Custom Waypoints"). Land on specific spot.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Waypoints](offline_stub "Category:Function Group: Waypoints")

### Syntax

Syntax:
:   [arguments](Custom_Waypoints#Function "Custom Waypoints"): [dirParam, visualize]

Parameters:
:   dirParam: [Array](Array "Array") - in format [dir, dirDiff]:

    * dir: [Number](Number "Number") - required landing direction in degrees
    * dirDiff: [Number](Number "Number") - direction tolerance (to both sides)
:   visualize: [Boolean](Boolean "Boolean") - true to show hint (default: false)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [<player>, <position> dude, 10, [42, 20], <true>] <spawn> BIS_fnc_wpLand;

### Additional Information

See also:
:   [BIS_fnc_scriptedWaypointType](BIS_fnc_scriptedWaypointType "BIS fnc scriptedWaypointType") [BIS_fnc_wpTransport](BIS_fnc_wpTransport "BIS fnc wpTransport")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_wpLand&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Let group members land at the waypoint position.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Waypoints](offline_stub "Category:Function Group: Waypoints")

### Syntax

Syntax:
:   [group, position, target] spawn BIS_fnc_wpLand

Parameters:
:   group: [Group](Group "Group") - group which is supposed to land
:   position: [Position](Position "Position") - waypoint position
:   target: [Object](Object "Object") - object the waypoint is attached to

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [<group> <player>, [0,0,0], BIS_vehicle] <spawn> BIS_fnc_wpLand;

### Additional Information

See also:
:   [BIS_fnc_scriptedWaypointType](BIS_fnc_scriptedWaypointType "BIS fnc scriptedWaypointType") [BIS_fnc_wpTransport](BIS_fnc_wpTransport "BIS fnc wpTransport")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_wpLand&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_wpLand&oldid=328354>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: Waypoints](offline_stub "Category:Function Group: Waypoints")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")