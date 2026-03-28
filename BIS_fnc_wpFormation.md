From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   FORMATION [custom waypoint](Custom_Waypoints "Custom Waypoints").
    Player must stay within certain radius and angle towards followed vehicle.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Waypoints](offline_stub "Category:Function Group: Waypoints")

### Syntax

Syntax:
:   [Custom Waypoint arguments](Custom_Waypoints#Function "Custom Waypoints"): [failCode, maxTime, relPos, diffAlt, visualize]

Parameters:
:   failCode: [Number](Number "Number") - code executed if unit spends too long outside formation
:   maxTime: [Number](Number "Number") - time required to be spent in formation (default: 0)

    * when > 0, waypoint is completed once maxTime was reached
    * when <= 0, waypoint is completed only when waypoint condition was met (always [false](false "false") in Function execution), and *failCode* is executed once *maxTime* is reached
:   relPos: [Array](Array "Array") - in format [relDist, relAngle]:

    * relDist: [Number](Number "Number") - required distance in meters from followed target (default: 100m)
    * relAngle [Number](Number "Number") - required relative angle in degrees from followed target (default: 180)
:   diffAlt: [Number](Number "Number") - altitude tolerance in meters (default: -1)
:   visualize: [Boolean](Boolean "Boolean") - true to show hint (default: false)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [<player>, dude, 80, { HSim_keptFormation [=](a___b) <false> }, -60, [80,160], 20, <true>] <spawn> BIS_fnc_wpFormation;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_wpFormation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_wpFormation&oldid=349178>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: Waypoints](offline_stub "Category:Function Group: Waypoints")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")