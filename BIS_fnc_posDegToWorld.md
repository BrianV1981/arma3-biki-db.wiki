From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Convert latitude/longtitude coordinates into game world position.  
    World config **must** contain following settings to convert the position correctly:

    ```
    // Required for scripting
    mapSize = 61440;	// Can differ from mapArea size, as ingame world can be resized
    mapZone = 10;		// UTM zone
    mapArea[] = {		// lon/lat coordinates (not in UTM to assure .kml precision)
    	-122.754367782585,47.3272454065969,	// Bottom Left
    	-121.930117859276,47.8753494907418	// Top Right
    };
    ```

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [longitude, latitude, world] call BIS_fnc_posDegToWorld

Parameters:
:   longitude: [Number](Number "Number")
:   latitude: [Number](Number "Number")
:   world: [String](String "String") - (Optional, default [worldName](worldName "worldName"))

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - format [easting, northing, zone]

### Examples

Example 1:
:   [47.63959,-122.127249] <call> BIS_fnc_posDegToWorld;

### Additional Information

See also:
:   [BIS_fnc_posDegToUTM](BIS_fnc_posDegToUTM "BIS fnc posDegToUTM") [BIS_fnc_posUTMToDeg](BIS_fnc_posUTMToDeg "BIS fnc posUTMToDeg")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_posDegToWorld&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_posDegToWorld&oldid=328506>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")