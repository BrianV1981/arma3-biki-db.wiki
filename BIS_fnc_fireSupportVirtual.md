From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Fires virtual mortar/artillery fire support.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Supports](offline_stub "Category:Function Group: Supports")

### Syntax

Syntax:
:   [target, ammo, radius, rounds, delay, conditionEnd, safezone, alt, speed, sounds] spawn BIS_fnc_fireSupportVirtual

Parameters:
:   target: [Position](Position "Position"), [Object](Object "Object") or [String](String "String") - target position, can be object, position or marker name
:   ammo: [String](String "String") - (Optional, default "Sh_82mm_AMOS") ammunition to be used (if left empty, Sh_82mm_AMOS ammunition will be used)
:   radius: [Number](Number "Number") - (Optional, default 100) radius of target area in meters
:   rounds: [Number](Number "Number") - (Optional, default 10) number of rounds to be fired
:   delay: [Array](Array "Array") or [Number](Number "Number") - (Optional, default 10) delay between rounds

    * [Array](Array "Array") [min, max]:
      + min: [Number](Number "Number") - min delay
      + max: [Number](Number "Number") - max delay
    * [Number](Number "Number") - Precise delay
:   conditionEnd: [Code](Code "Code") - (Optional, default { <false> }) condition to end bombardment before all rounds are fired
:   safezone: [Number](Number "Number") - (Optional, default 0) safezone radius - minimal distance from the target position where shells may be directed at
:   alt: [Number](Number "Number") - (Optional, default 250) altitude where the shell will be created
:   speed: [Number](Number "Number") - (Optional, default 150) descending velocity, in m/s. Default is 150, if you use flare as ammo, set it to lower value (1-5) to let it fall down slowly
:   sounds: [Array](Array "Array") of [Strings](String "String") - (Optional, default [""]) sounds to be played on the incoming shell

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful

### Examples

Example 1:
:   [BIS_Player, "Sh_82mm_AMOS", 100, 24, 10] <spawn> BIS_fnc_fireSupportVirtual;

Example 2:
:   [[3600, 3600, 0], <nil>, 100, 24, 10] <spawn> BIS_fnc_fireSupportVirtual;

Example 3:
:   [BIS_Player, <nil>, 100, 24, 10, {<dayTime> [>](a_greater_b) 20}, 50] <spawn> BIS_fnc_fireSupportVirtual;

### Additional Information

See also:
:   [BIS_fnc_fireSupport](BIS_fnc_fireSupport "BIS fnc fireSupport") [BIS_fnc_fireSupportCluster](BIS_fnc_fireSupportCluster "BIS fnc fireSupportCluster") [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire") [BIS_fnc_fireSupport](BIS_fnc_fireSupport "BIS fnc fireSupport")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_fireSupportVirtual&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_fireSupportVirtual&oldid=349184>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Supports](offline_stub "Category:Function Group: Supports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")