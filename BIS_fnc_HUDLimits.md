From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Set helicopter advanced flight model HUD limits and prevents overwriting existing values. See also [setHUDMovementLevels](setHUDMovementLevels "setHUDMovementLevels").

    ⓘ

    * default value is 0, which means no limits were assigned
    * using 0 in min or max value will hide the corresponding limit
    * same or higher priority will replace currently set priority
    * using a negative priority will reset the values if absolute value is same or higher than current level

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [speedLimit, altLimit, dirLimit] call BIS_fnc_HUDLimits

Parameters:
:   speedLimit: [Array](Array "Array") in format [priority, min, max]:

    * priority: [Number](Number "Number")
    * min: [Number](Number "Number")
    * max: [Number](Number "Number")
:   altLimit: [Array](Array "Array") in format [priority, min, max]:

    * priority: [Number](Number "Number")
    * min: [Number](Number "Number")
    * max: [Number](Number "Number")
:   dirLimit: [Array](Array "Array") in format [priority, min, max, target]:

    * priority: [Number](Number "Number")
    * min: [Number](Number "Number") - you can set a "negative" value by adding 360 (e.g using 270 instead of -90)
    * max: [Number](Number "Number")
    * target: [Position](Position "Position") or [Object](Object "Object") - (Optional, default [0,0,0]) the direction relative target

Return Value:
:   [Array](Array "Array") - current value of [HUDMovementLevels](HUDMovementLevels "HUDMovementLevels")

### Examples

Example 1:
:   [[0,0,0], [1, 0, 50], [0,0,0]] <call> BIS_fnc_HUDLimits; // limits altitude on HUD to 50m max

Example 2:
:   [[0,0,0], [0, 0, 0], [1,330,30, myTarget]] <call> BIS_fnc_HUDLimits; // limits orientation towards myTarget by ±30°

### Additional Information

See also:
:   [HUDMovementLevels](HUDMovementLevels "HUDMovementLevels") [setHUDMovementLevels](setHUDMovementLevels "setHUDMovementLevels")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_HUDLimits&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_HUDLimits&oldid=327970>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")