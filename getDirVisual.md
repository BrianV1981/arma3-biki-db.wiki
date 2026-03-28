From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns object's heading in the range from 0 to 360 in render time scope.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    The alternative syntax gets heading from one object or position to another object or position in render time scope, and should be used instead of [BIS_fnc_dirTo](BIS_fnc_dirTo "BIS fnc dirTo").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

### Syntax

Syntax:
:   getDirVisual object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Number](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

### Alternative Syntax

Syntax:
:   pos1 getDirVisual pos2

Parameters:
:   pos1: [Object](Object "Object"), [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - from where
:   pos2: [Object](Object "Object"), [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - to where

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _dir [=](a___b) getDirVisual <player>;

Example 2:
:   _azimuth [=](a___b) <player> getDirVisual tank;

### Additional Information

See also:
:   [getDir](getDir "getDir") [direction](direction "direction")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getDirVisual&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getDirVisual&oldid=330392>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Render Time Scope](offline_stub "Category:Command Group: Render Time Scope")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")