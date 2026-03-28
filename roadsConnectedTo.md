From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Find the road segments connected to the given road segment.

    ⚠

    * Pedestrian roads such as "TRAIL"s are missing connection information by design, therefore the primary syntax will return empty array for those - use the alternative syntax to return pedestrian roads.
    * Road connection is not bidirectional; e.g road segment Y can be connected to road segment Z, but road segment Z can lack a connection with road segment Y.

Groups:
:   [Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

### Syntax

Syntax:
:   roadsConnectedTo roadSegment

Parameters:
:   roadSegment: [Object](Object "Object") - road segment

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - connected road segments

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Alternative Syntax

Syntax:
:   roadsConnectedTo [roadSegment, extended]

Parameters:
:   roadSegment: [Object](Object "Object") - road segment
:   extended: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) when [true](true "true"), performs a more thorough search on top of base behaviour, slower but returns pedestrian and other missing road segments

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - connected road segments

### Examples

Example 1:
:   _road [=](a___b) (<player> <nearRoads> 50) <select> 0;
    _connectedRoads [=](a___b) roadsConnectedTo _road;

Example 2:
:   _road [=](a___b) (<player> <nearRoads> 50) <select> 0;
    _connectedRoadsIncPedestrian [=](a___b) roadsConnectedTo [_road, <true>];

### Additional Information

See also:
:   [nearRoads](nearRoads "nearRoads") [isOnRoad](isOnRoad "isOnRoad") [roadAt](roadAt "roadAt") [surfaceIsWater](surfaceIsWater "surfaceIsWater") [getRoadInfo](getRoadInfo "getRoadInfo") [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=roadsConnectedTo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=roadsConnectedTo&oldid=369200>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")