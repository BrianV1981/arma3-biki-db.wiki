From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates or registers location logics (used in various modules, like [Ambient Civilians](Ambient_Civilians "Ambient Civilians"), [Ambient Civilian Vehicles](Ambient_Civilian_Vehicles "Ambient Civilian Vehicles") or Warfare 2).
    Upon registering, function will set following variables into location logic's variable space:

    * "class" - unique class of location (either BIS_loc_<configname> or BIS_loc_custom_<ID>)
    * "name" - name of location from config or [setName](setName "setName") command. If none is defined, class is used
    * "type" - config type
    * "neighbors" - config defined neighbor locations

    If you are registering currently existing object and some of variables above is already stored in it, it will **not** be replaced.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [types, area, debug] call BIS_fnc_locations

Parameters:
:   types: [String](String "String") or [Array](Array "Array") of [Strings](String "String")
:   area: [Array](Array "Array") in format [center, distance]
:   debug: [Boolean](Boolean "Boolean") (Optional)

Return Value:
:   [Array](Array "Array") - list of registered locations

### Alternative Syntax

Syntax:
:   [objects] call BIS_fnc_locations

Parameters:
:   objects: Array of [Objects](Object "Object") or [Locations](Location "Location") - list of specific locations to be registered

Return Value:
:   [Array](Array "Array") - list of registered locations

### Examples

Example 1:
:   ["CityCenter", [<getPosATL> <player>, 1000]] <call> BIS_fnc_locations;

Example 2:
:   [["acityc_dolina"]] <call> BIS_fnc_locations;

Example 3:
:   [[myLocation1, myLocation2], [], <true>] <call> BIS_fnc_locations;

### Additional Information

See also:
:   [Functions Library](Functions_Library "Functions Library")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_locations&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on May 31, 2009 - 15:15 (UTC)
:   You can also use "" <call> BIS_fnc_locations for quick debug of all locations on landscape

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_locations&oldid=348808>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")