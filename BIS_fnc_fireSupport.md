From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Mortar/artillery fire support.

Execution:
:   [call](call "call")

Groups:
:   [Supports](offline_stub "Category:Function Group: Supports")[Combat](offline_stub "Category:Function Group: Combat")

### Syntax

Syntax:
:   [arty,target,mag,radius,rounds,delay,conditionEnd,safezone] spawn BIS_fnc_fireSupport

Parameters:
:   arty: [Object](Object "Object") - artillery unit.
:   target: [Position](Position "Position") or [Object](Object "Object") or [String](String "String") - target position, can be object/position 3D or marker name
:   mag: [String](String "String") - magazine (if left empy, first magazine available will be used)
:   radius: [Number](Number "Number") - radius of target area in meters
:   rounds: [Number](Number "Number") - number of rounds to be fired
:   delay: [Array](Array "Array") or [Number](Number "Number") - delay between rounds:

    * [Array](Array "Array")
      + 1: Min delay
      + 2: Max delay
    * [Number](Number "Number") - Precise delay
:   conditionEnd: [Code](Code "Code") - condition to end bombardment before all rounds are fired
:   safezone: [Number](Number "Number") - safezone radius - minimal distance from the target position where shells may be directed at

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful

### Examples

Example 1:
:   [BIS_Mortar, [3600,3600,0], "", 100, 24, 10] <spawn> BIS_fnc_fireSupport;

Example 2:
:   [BIS_Mortar, BIS_Player, "8Rnd_82mm_Mo_shells", 100, 24, 10] <spawn> BIS_fnc_fireSupport;

Example 3:
:   [BIS_Mortar, "BIS_mrkTargetArea", "8Rnd_82mm_Mo_shells", 100, 24, 10, { BIS_Player <distance> BIS_EscapeZone [<](a_less_b) 100 }] <spawn> BIS_fnc_fireSupport;

### Additional Information

See also:
:   [BIS_fnc_fireSupportCluster](BIS_fnc_fireSupportCluster "BIS fnc fireSupportCluster") [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire") [BIS_fnc_fireSupportVirtual](BIS_fnc_fireSupportVirtual "BIS fnc fireSupportVirtual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_fireSupport&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_fireSupport&oldid=349210>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Supports](offline_stub "Category:Function Group: Supports")
* [Function Group: Combat](offline_stub "Category:Function Group: Combat")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")