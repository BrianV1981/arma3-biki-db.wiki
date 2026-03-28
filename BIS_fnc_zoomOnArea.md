From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Map will zoom on the given area. Function always takes the longer side of the area to zoom on.

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [area, center, time, handler, forceCam] call BIS_fnc_zoomOnArea

Parameters:
:   area: [Array](Array "Array") - area to zoom on
:   center: [Array](Array "Array") - coordinates of the center
:   time: [Number](Number "Number") - (Optional, default 1) time of the zoom operation
:   handler: [Control](Control "Control") - (Optional, default [nil](nil "nil")) handler to the map display control (you can pass one if already exists, if not, handler is created)
:   forceCam: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) whether to force the camera in position after the zoom.

Return Value:
:   [Number](Number "Number") - zoom level

### Examples

Example 1:
:   <openMap> <true>;
    [<markerSize> "BIS_areaMarker", <markerPos> "BIS_areaMarker", 5] <call> BIS_fnc_zoomOnArea;

### Additional Information

See also:
:   [BIS_fnc_zoomLock](BIS_fnc_zoomLock "BIS fnc zoomLock") [BIS_fnc_zoomUnlock](BIS_fnc_zoomUnlock "BIS fnc zoomUnlock")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_zoomOnArea&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_zoomOnArea&oldid=322348>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")