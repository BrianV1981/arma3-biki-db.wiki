From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Same as [surfaceType](surfaceType "surfaceType"), but returns texture path to ground texture as string.

    ⓘ

    The texture returned is of the ground, even if there is a road at that position. To get road texture use [getRoadInfo](getRoadInfo "getRoadInfo") command.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   surfaceTexture [x, y, z or useLayerMask]

Parameters:
:   x: [Number](Number "Number") - world x coordinate of the position
:   y: [Number](Number "Number") - world y coordinate of the position

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   z or useLayerMask: [Number](Number "Number") or [Boolean](Boolean "Boolean") - When a number is provided (Z in 3D positions), it is ignored. When a boolean is provided, it defines whether the layer mask should be used. Using the layer mask is more accurate but slightly slower.

    [![](/wikidata/images/thumb/8/8a/Capture.png/256px-Capture.png)](offline_stub)

    The patches of "dirt" are defined using a layer mask. The "concrete" is the primary surface texture.

Return Value:
:   [String](String "String") - Surface texture

### Examples

Example 1:
:   <private> _groundTexture [=](a___b) surfaceTexture <getPosATL> <player>;

Example 2:
:   <private> _pos [=](a___b) <getPosATL> <player>;
    _pos <set> [2, <true>]; // use layer mask
    <private> _groundTexture [=](a___b) surfaceTexture _pos;

### Additional Information

See also:
:   [surfaceType](surfaceType "surfaceType") [getRoadInfo](getRoadInfo "getRoadInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=surfaceTexture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=surfaceTexture&oldid=369420>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")