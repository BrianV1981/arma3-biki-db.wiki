From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Virtual fire support - cluster shell.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Supports](offline_stub "Category:Function Group: Supports")

### Syntax

Syntax:
:   [position,ammo,radius,rounds,delay,conditionEnd,safezone,altitude,velocity,sounds] spawn BIS_fnc_fireSupportCluster

Parameters:
:   position: [Position](Position "Position"), [Object](Object "Object") or [String](String "String") - can be position, an object, or a marker
:   ammo: [String](String "String") - (Optional, default "G_40mm_HEDP") ammunition class, [nil](nil "nil") or empty string to use 40mm HEDP shells
:   radius: [Number](Number "Number") - (Optional, default 100) radius of the area in metres
:   rounds: [Array](Array "Array") - (Optional, default [1,20]) number of rounds to be fired, can be:

    * 0: Number of shells
    * 1: Number of submunition
:   delay: [Array](Array "Array") or [Number](Number "Number") - (Optional, default 10) delay between rounds in seconds, can be [Number](Number "Number") for precise delay or [Array](Array "Array") to set min and max delay
:   conditionEnd: [Code](Code "Code") - (Optional, default {}) condition to end fire support
:   safeZone: [Number](Number "Number") - (Optional, default 0) safezone radius in metres
:   altitude: [Number](Number "Number") - (Optional, default 100) altitude in metres where the submunition will be spawned
:   velocity: [Number](Number "Number") - (Optional, default 100) descending velocity, in m/s
:   sounds: [Array](Array "Array") - (Optional, default [""]) strings of sounds to be played on the incoming submunition

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [BIS_Player, "G_40mm_HEDP", 100, [4,10], 10] <spawn> BIS_fnc_fireSupportCluster;

Example 2:
:   [BIS_Victim,"G_40mm_HEDP", 100, [5,25], 10, { <dayTime> [>](a_greater_b) 20 }, 75, 500, 150, ["shell1", "shell2"]] <spawn> BIS_fnc_fireSupportCluster;

Example 3:
:   ["BIS_mrkTargetArea", "", 100, [4,10], 10, { BIS_Player <distance> BIS_EscapeZone [<](a_less_b) 100 }] <spawn> BIS_fnc_fireSupportCluster;

### Additional Information

See also:
:   [BIS_fnc_fireSupport](BIS_fnc_fireSupport "BIS fnc fireSupport") [BIS_fnc_fireSupportVirtual](BIS_fnc_fireSupportVirtual "BIS fnc fireSupportVirtual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_fireSupportCluster&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_fireSupportCluster&oldid=348400>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Supports](offline_stub "Category:Function Group: Supports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")