From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Similar to [mapAnimAdd](mapAnimAdd "mapAnimAdd"), yet it provides additional parameters to allow for a non-linear zoom and various position interpolation modes.

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [duration, toZoom, toPosition, interpModeZoom, interpModePosition, fromZoom, fromPosition] call BIS_fnc_mapAnimAdd

Parameters:
:   duration: [Number](Number "Number") - (Optional, default 1.0) the animation duration in seconds
:   toZoom: [Number](Number "Number") - (Optional, default 0.05) the zoom at the end of the animation, ranging from 0.01 (max. zoom) to 1 (zoomed out)
:   toPosition: [Position](Position "Position") - (Optional, default [0, 0, 0]) the position vector
:   interpModeZoom: [Number](Number "Number") - (Optional, default 12) the interpolation mode for the zoom
:   interpModePosition: [Number](Number "Number") - (Optional, default 12) the interpolation mode for the position
:   fromZoom: [Number](Number "Number") - (Optional, default current map zoom) the zoom at the begnning of the animation, ranging from 0.01 (max. zoom) to 1 (zoomed out)
:   fromPosition: [Array](Array "Array") format [Position](Position "Position") - (Optional, default current map position) the position vector from which to start the animation

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <openMap> <true>; // the function will not work if the map is not open
    [2.0, 0.05, <getPosASL> <player>] <call> BIS_fnc_mapAnimAdd;

### Additional Information

See also:
:   [BIS_fnc_mapAnimClear](BIS_fnc_mapAnimClear "BIS fnc mapAnimClear") [BIS_fnc_mapAnimDone](BIS_fnc_mapAnimDone "BIS fnc mapAnimDone") [mapAnimAdd](mapAnimAdd "mapAnimAdd") [mapAnimClear](mapAnimClear "mapAnimClear") [mapAnimCommit](mapAnimCommit "mapAnimCommit") [mapAnimDone](mapAnimDone "mapAnimDone") [ctrlMapAnimAdd](ctrlMapAnimAdd "ctrlMapAnimAdd") [ctrlMapAnimClear](ctrlMapAnimClear "ctrlMapAnimClear") [ctrlMapAnimCommit](ctrlMapAnimCommit "ctrlMapAnimCommit") [ctrlMapAnimDone](ctrlMapAnimDone "ctrlMapAnimDone")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_mapAnimAdd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_mapAnimAdd&oldid=323161>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")