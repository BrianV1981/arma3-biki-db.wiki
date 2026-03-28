From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Returns the engine calculated size (terrain side length) of the current world in meters. In Arma, terrains are always square. ([BIS_fnc_mapSize](BIS_fnc_mapSize "BIS fnc mapSize") may return the same value, but is just a simple look up in  [config](configFile "configFile")).

Groups:
:   [Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   worldSize

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <private> _size [=](a___b) worldSize; // VR and Stratis: 8192; Altis: 30720

Example 2:
:   // A round marker that should cover the whole map, placed in the center of the map, should have the following radius (a, b)
    <private> _radius [=](a___b) <sqrt> 2 [/](a___b) 2 [*](a___b) worldSize;

Example 3:
:   <private> _axis [=](a___b) worldSize [/](a___b) 2;
    <private> _center [=](a___b) [_axis, _axis , 0];
    <private> _radius [=](a___b) <sqrt> 2 [*](a___b) _axis;

### Additional Information

See also:
:   [BIS_fnc_mapSize](BIS_fnc_mapSize "BIS fnc mapSize") [getTerrainInfo](getTerrainInfo "getTerrainInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=worldSize&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=worldSize&oldid=373463>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")