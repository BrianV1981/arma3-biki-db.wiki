From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns a road segment containing given position, [objNull](objNull "objNull") otherwise. Same as [isOnRoad](isOnRoad "isOnRoad") only returns the actual road object instead of boolean.

Groups:
:   [Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

### Syntax

Syntax:
:   roadAt position

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") (especially on bridges) or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") [Position2D](Position#Introduction "Position") - array, in which case Z will be automatically deduced as the height of the road surface

Return Value:
:   [Object](Object "Object") - road segment or [objNull](objNull "objNull")

### Examples

Example 1:
:   _road [=](a___b) roadAt <ASLToAGL> <getPosASL> <player>;

Example 2:
:   _isOnRoad [=](a___b) [!](__a)<isNull> roadAt <player>;

Example 3:
:   For detecting bridges, for example:

    <getModelInfo> (roadAt <ASLToAGL> <getPosASL> <player>); // ["bridgesea_01_f.p3d", "a3\structures_f_exp\infrastructure\bridges\bridgesea_01_f.p3d", true]

### Additional Information

See also:
:   [nearRoads](nearRoads "nearRoads") [roadsConnectedTo](roadsConnectedTo "roadsConnectedTo") [isOnRoad](isOnRoad "isOnRoad") [surfaceIsWater](surfaceIsWater "surfaceIsWater") [getRoadInfo](getRoadInfo "getRoadInfo") [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=roadAt&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[OOKexOo](offline_stub "User:OOKexOo") - [c](offline_stub "Special:Contributions/OOKexOo")
:   Posted on Dec 30, 2016 - 21:40 (UTC)
:   This command does not necessarily return the segment which center is the closest to the given position.  
    In order to get such segment use [nearRoads](nearRoads "nearRoads").

    _closest_road [=](a___b) (_pos <nearRoads> 0.1) <select> 0;

Retrieved from "<https://community.bistudio.com/wiki?title=roadAt&oldid=377838>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")