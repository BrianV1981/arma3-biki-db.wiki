From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Mirrors settings from one curator to another.

Execution:
:   [call](call "call")

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

### Syntax

Syntax:
:   [from, to, modes, shareType] call BIS_fnc_mirrorCuratorSettings

Parameters:
:   from: [Object](Object "Object") or [Array](Array "Array") of objects - curators(s) from which settings are taken
:   to: [Object](Object "Object") or [Array](Array "Array") of objects - curators(s) to which settings are applied to
:   modes: [Array](Array "Array") of [Strings](String "String") - copy modes, can be:

    * "addons"
    * "objects"
    * "coefs"

    All three modes can be combined.
:   shareType: [Boolean](Boolean "Boolean") - [true](true "true") to share settings both ways, [false](false "false") to make second curator slave to the first one

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [
    [curator_1, curator_2],
    [curator_3, curator_4],
    ["addons", "objects", "coefs"]
    ] <call> BIS_fnc_mirrorCuratorSettings;

### Additional Information

See also:
:   [Arma 3: Curator](Arma_3__Curator "Arma 3: Curator")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_mirrorCuratorSettings&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_mirrorCuratorSettings&oldid=352620>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")