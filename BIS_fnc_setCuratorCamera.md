From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Move curator camera to a position and direction. Finished when animation ends.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

### Syntax

Syntax:
:   [camPos, targetPos, time] spawn BIS_fnc_setCuratorCamera

Parameters:
:   camPos: [Position](Position "Position") - (Optional, default [getPosATL](getPosATL "getPosATL") [curatorCamera](curatorCamera "curatorCamera")) position, for supported types see [BIS_fnc_position](BIS_fnc_position "BIS fnc position")
:   targetPos: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D"), [Position](Position "Position") or [Object](Object "Object") - (Optional, default [vectorDir](vectorDir "vectorDir") [curatorCamera](curatorCamera "curatorCamera")) vector dir or target object/position
:   time: [Number](Number "Number") or [Boolean](Boolean "Boolean") - (Optional, default 0) commit time or [true](true "true") to calculate time automatically

Return Value:
:   [Boolean](Boolean "Boolean") [true](true "true") when done

### Examples

Example 1:
:   [<nil>, <player>, 5] <spawn> BIS_fnc_setCuratorCamera;

### Additional Information

See also:
:   [Arma 3: Curator](Arma_3__Curator "Arma 3: Curator") [curatorCamera](curatorCamera "curatorCamera")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setCuratorCamera&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setCuratorCamera&oldid=348106>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")