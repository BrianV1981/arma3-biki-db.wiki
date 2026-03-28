From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns road piece information.

    ⓘ

    * Bridges are special case. Only large bridges are part of Road Net. Small pedestrian bridges are not recognized as roads. Bridge "mapType" is "ROAD" so the best way to detect bridges is to check "isBridge" value. Bridges are not part of new roads and don't have the same info as other new roads, so only "mapType", "texture" (maybe "textureEnd"), "begPos", "endPos" and "isBridge" are updated.
    * Pedestrian roads "mapType" is usually "TRAIL". They are part of Road Net but excluded from path finding. Use [roadsConnectedTo](roadsConnectedTo "roadsConnectedTo") with alternative flag to find the connections between pedestrian roads.

Groups:
:   [Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

### Syntax

Syntax:
:   getRoadInfo road

Parameters:
:   road: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [mapType, width, isPedestrian, texture, textureEnd, material, begPos, endPos, isBridge, AIpathOffset]

    * mapType: [String](String "String") - road segment type, could be "HIDE", "ROAD", "MAIN ROAD", "TRACK", "TRAIL" (see [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects"))
    * width: [Number](Number "Number") - road segment width
    * isPedestrian: [Boolean](Boolean "Boolean") - when [true](true "true") road is for pedestrian use only
    * texture: [String](String "String") - road segment surface texture
    * textureEnd: [String](String "String") - road segment surface texture
    * material: [String](String "String") - road segment surface material
    * begPos: [PositionASL](Position#PositionASL "Position") - start of the road segment
    * endPos: [PositionASL](Position#PositionASL "Position") - finish of the road segment
    * isBridge: [Boolean](Boolean "Boolean") - when [true](true "true") road segment is a bridge
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") AIpathOffset: [Number](Number "Number") - config value of `AIpathOffset`

### Examples

Example 1:
:   <private> _info [=](a___b) getRoadInfo _road;
    _info <params> ["_mapType", "_width", "_isPedestrian", "_texture", "_textureEnd", "_material", "_begPos", "_endPos", "_isBridge"];
    <private> _roadDirection [=](a___b) _begPos <getDir> _endPos;

### Additional Information

See also:
:   [nearRoads](nearRoads "nearRoads") [roadsConnectedTo](roadsConnectedTo "roadsConnectedTo") [isOnRoad](isOnRoad "isOnRoad") [roadAt](roadAt "roadAt") [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getRoadInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getRoadInfo&oldid=377688>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")