From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Converts existing marker to [String](String "String"), for example: "|marker_0|[3799.0110,2781.9880,0.0000]|mil_pickup|ICON|[1,1]|0|Solid|Default|1|You are here"

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [markerName, delimiter] call BIS_fnc_markerToString

Parameters:
:   markerName: [String](String "String") - existing marker
:   delimiter: [String](String "String") - (Optional, default |) a single data delimiter character

Return Value:
:   [String](String "String") - serialized marker to be used with [BIS_fnc_stringToMarker](BIS_fnc_stringToMarker "BIS fnc stringToMarker") or [BIS_fnc_stringToMarkerLocal](BIS_fnc_stringToMarkerLocal "BIS fnc stringToMarkerLocal")

### Examples

Example 1:
:   "marker1" <call> BIS_fnc_markerToString;

Example 2:
:   ["marker1", ":"] <call> BIS_fnc_markerToString;

### Additional Information

See also:
:   [BIS_fnc_stringToMarker](BIS_fnc_stringToMarker "BIS fnc stringToMarker") [BIS_fnc_stringToMarkerLocal](BIS_fnc_stringToMarkerLocal "BIS fnc stringToMarkerLocal") [BIS_fnc_markerToTrigger](BIS_fnc_markerToTrigger "BIS fnc markerToTrigger") [createMarker](createMarker "createMarker") [createMarkerLocal](createMarkerLocal "createMarkerLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_markerToString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on May 03, 2019 - 12:17 (UTC)
:   The format is the following:   
    `"|MARKERNAME|markerPos|markerType|markerShape|markerSize|markerDir|markerBrush|markerColor|markerAlpha|markerText"`
    The delimiter for [BIS_fnc_stringToMarker](BIS_fnc_stringToMarker "BIS fnc stringToMarker") is the first character of the string.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_markerToString&oldid=337081>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")