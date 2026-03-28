From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   FLY STEADY [custom waypoint](Custom_Waypoints "Custom Waypoints").
    Keep helicopter's pitch, bank, relative velocity a relative vector in given limits

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Waypoints](offline_stub "Category:Function Group: Waypoints")

### Syntax

Syntax:
:   [Custom Waypoint arguments](Custom_Waypoints#Function "Custom Waypoints"): [limitArray, failLimit, failCode, warningCode, positiveCode]

Parameters:
:   limitArray: [Array](Array "Array") - in format [deltaVelocity, deltaVector, vector]:

    * deltaVelocity: [Number](Number "Number") - how much can [velocity](velocity "velocity") change (default: 20)
    * deltaVector: [Number](Number "Number") - how much can vector direction change (default: 1.5)
    * vector: [Number](Number "Number") - absolute vector limits for pitch and bank in degrees (default: 45)
:   failLimit: [Number](Number "Number") - what time in seconds spent outside of limits will lead to fail (default: -1)
:   failCode: [Code](Code "Code") - code executed when waypoint fails - time spent outside of limits reached failLimit (default: {})
:   warningCode: [Code](Code "Code") - code [spawned](spawn "spawn") every time vehicle is outside of limits (default: {})
:   positiveCode: [Code](Code "Code") - code [spawned](spawn "spawn") every time vehicle is inside of limits (default: {})

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [
    <player>,
    <position> dude,
    <nil>,
    [15,1.3,30], 10, { <hintC> "You failed"; }, { <hint> "Watch out!"; }, { <hint> "Good"; }
    ] <spawn> BIS_fnc_wpSteady;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_wpSteady&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_wpSteady&oldid=327160>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: Waypoints](offline_stub "Category:Function Group: Waypoints")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")