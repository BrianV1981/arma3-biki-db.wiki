From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a location of the specified class and dimensions at the specified position.
    Classes are defined in CfgLocationTypes; for possible location types see [Location Types](Location#Location_Types "Location").  
    The alternative syntax allows to convert a non-editable (built-in) terrain location into an editable one, with the following restrictions:

    * it cannot be deleted (but can be [setType](setType "setType") to "Invisible" to hide it)
    * it cannot be moved

Groups:
:   [Locations](offline_stub "Category:Command Group: Locations")

### Syntax

Syntax:
:   createLocation [className, position, sizeX, sizeY]

Parameters:
:   className: [String](String "String")
:   position: [Position2D](Position#Introduction "Position"), [Position3D](Position#Introduction "Position") or [Object](Object "Object")
:   sizeX: [Number](Number "Number") - in meters
:   sizeY: [Number](Number "Number") - in meters

Return Value:
:   [Location](Location "Location")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### Alternative Syntax

Syntax:
:   createLocation [location]

Parameters:
:   location: [Location](Location "Location") - a terrain's location. If a scripted location is provided, it is simply returned

Return Value:
:   [Location](Location "Location") - a script-editable location

### Examples

Example 1:
:   _location [=](a___b) createLocation ["NameVillage", [4035,2151,10], 100, 100];

Example 2:
:   _location [=](a___b) createLocation ["NameVillage", [4035,2151,10], 30, 30];
    _location <setText> "Player town";

Example 3:
:   <private> _terrainLocation [=](a___b) <nearestLocation> [<player>, "nameCity"]; // assuming it returns a built-in location
    _terrainLocation <setType> "Invisible"; // does not do anything
    <private> _editableLocation [=](a___b) createLocation [_terrainLocation]; // does the conversion
    _editableLocation <setType> "Invisible"; // hides the location

### Additional Information

See also:
:   [setText](setText "setText") [nearestLocation](nearestLocation "nearestLocation") [nearestLocations](nearestLocations "nearestLocations") [locationPosition](locationPosition "locationPosition") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [setRectangular](setRectangular "setRectangular") [rectangular](rectangular "rectangular") [size](size "size")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createLocation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=createLocation&oldid=322768>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")