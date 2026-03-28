From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Searches for an empty area around the specified position, starting from the *center* looking for an empty *areaRadius* and looks as far away as *areaRadius* + *maxDistance*.
    This command ignores moving objects present within the search area. The search area can be preloaded with [findEmptyPositionReady](findEmptyPositionReady "findEmptyPositionReady") command.

    ⓘ

    This command does not work outside of [world dimensions](worldSize "worldSize") and will always return the provided *center*.
    Objects outside the world dimensions will not be considered in the detection either.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   center findEmptyPosition [areaRadius, maxDistance, vehicleType]

Parameters:
:   center: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - search area center position in format [x,y] or [x,y,z] in which case z is ignored
:   areaRadius: [Number](Number "Number") - wanted area radius
:   maxDistance: [Number](Number "Number") - stop searching no further than areaRadius + maxDistance from the center
:   vehicleType: [String](String "String") - (Optional) classname of a vehicle to accommodate

Return Value:
:   [Position3D](Position#Introduction "Position") - a suitable empty position or empty array [] if not found

### Examples

Example 1:
:   _position [=](a___b) <getPosASL> <player> findEmptyPosition [0, 100];

Example 2:
:   _position [=](a___b) _center findEmptyPosition [10,100,"UH60M_EP1"];

Example 3:
:   Check if exact position is empty:

    _position [=](a___b) _center findEmptyPosition [0, 0, "B_Boat_Armed_01_minigun_F"];

### Additional Information

See also:
:   [findEmptyPositionReady](findEmptyPositionReady "findEmptyPositionReady") [selectBestPlaces](selectBestPlaces "selectBestPlaces") [isFlatEmpty](isFlatEmpty "isFlatEmpty") [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=findEmptyPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 06, 2013 - 18:10 (UTC)
:   Keep search radius short and sweet, under 50 metres maybe. Searching big area takes long time and will result in your game stop responding until the search is over. [isFlatEmpty](isFlatEmpty "isFlatEmpty") is probably more suitable for a larger area search.

[old_man_auz](offline_stub "User:Old man auz (page does not exist)") - [c](offline_stub "Special:Contributions/old man auz")
:   Posted on Mar 06, 2012 - 00:50 (UTC)
:   I think the **radius** parameter should be treated as a 'minimum distance' from the **centre** position. I found that the parameter name **radius** was not very clear. Also, if **radius** is greater than **max distance** then the function will always return an empty array.
    Here is an snippet of code I use to find a safe landing zone for an extraction helicopter. It may be useful for someone.

    _centre [=](a___b) [<getMarkerPos> "marker", <random> 150, <random> 360] <call> <BIS_fnc_relPos>;
    _extraction_point [=](a___b) [];
    _max_distance [=](a___b) 100;
    <while> { <count> _extraction_point [<](a_less_b) 1 } <do>
    {
    _extraction_point [=](a___b) _centre findEmptyPosition [30, _max_distance, "UH60M_EP1"];
    _max_distance [=](a___b) _max_distance [+](_) 50;
    };

    In the above example, make sure that "_max_distance" is greater than 30, otherwise the while loop will go forever.

Retrieved from "<https://community.bistudio.com/wiki?title=findEmptyPosition&oldid=377837>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")