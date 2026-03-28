From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves marker to a new position

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [marker, newPosition, duration, interpolationType] call BIS_fnc_moveMarker

Parameters:
:   marker: [String](String "String") - marker
:   newPosition: [Array](Array "Array") - new position
:   duration: [Number](Number "Number") - (Optional, default 5) how long it takes to move the marker in seconds
:   interpolationType: [Number](Number "Number") - (Optional, default 4) can be one of:

    * 0: LINEAR
    * 1: CUBIC
    * 2: EASEIN
    * 3: EASEOUT
    * 4: EASEINOUT
    * 5: HERMITE
    * 6: BERP
    * 7: BOUNCEIN
    * 8: BOUNCEOUT
    * 9: BOUNCEINOUT
    * 10: QUINTICIN
    * 11: QUINTICOUT
    * 12: QUINTICINOUT

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["BIS_marker", [1111,2222,0]] <call> BIS_fnc_moveMarker;

Example 2:
:   ["BIS_marker", <getMarkerPos> "BIS_marker2", 2, 9] <call> BIS_fnc_moveMarker;

### Additional Information

See also:
:   [BIS_fnc_cancelMarker](BIS_fnc_cancelMarker "BIS fnc cancelMarker") [BIS_fnc_blinkMarker](BIS_fnc_blinkMarker "BIS fnc blinkMarker") [BIS_fnc_getMarkers](BIS_fnc_getMarkers "BIS fnc getMarkers") [BIS_fnc_rotateMarker](BIS_fnc_rotateMarker "BIS fnc rotateMarker") [BIS_fnc_resizeMarker](BIS_fnc_resizeMarker "BIS fnc resizeMarker")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_moveMarker&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_moveMarker&oldid=351272>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")