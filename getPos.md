From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns object or location position. If the argument is an object, the return value is in format [PositionAGLS](Position#PositionAGLS "Position").  
    The alternative syntax gets the position given distance and heading away from provided object or position - the command equivalent of [BIS_fnc_relPos](BIS_fnc_relPos "BIS fnc relPos").

    ⚠

    Do **not** use this command's first syntax to get an object's position in 3D format:

    * the Z value from this command is **relative** to the surface underneath, and there is no compatible setter command to use it with;  
      the commonly misused code: _obj1 <setPos> getPos _obj2 is **absolutely wrong**
    * this command is significantly **slower** than other [position commands](offline_stub "Category:Command Group: Positions") because it has to calculate the surface below a position from objects in the (2D) area; its performance therefore suffers from areas with a high density of objects such as cities, and can easily be ~20x slower than other, simpler position commands - see [this benchmark](Code_Optimisation#getPos.2A_and_setPos.2A "Code Optimisation").

    The **only** correct usage of this command is to determine the altitude of an object **from the surface below it** (see [Example 4](#Example_4)).

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax 1

Syntax:
:   getPos object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [PositionAGLS](Position#PositionAGLS "Position") - where Z is the height over the surface underneath

### Syntax 2

Syntax:
:   getPos location

Parameters:
:   location: [Location](Location "Location")

Return Value:
:   [PositionAGL](Position#PositionAGL "Position") - see [locationPosition](locationPosition "locationPosition")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Syntax 3

Syntax:
:   origin getPos [distance, heading]

Parameters:
:   origin: [Object](Object "Object"), [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position")
:   distance: [Number](Number "Number") - distance from position
:   heading: [Number](Number "Number") - in which compass direction

Return Value:
:   [PositionAGLS](Position#PositionAGLS "Position") - the Z value is **terrain level [Above Ground Level](Position#PositionAGL "Position")**, either 0 over land or [getTerrainHeightASL](getTerrainHeightASL "getTerrainHeightASL") (negative value) over water

### Examples

Example 1:
:   <hintSilent> <str> getPos <player>;

Example 2:
:   getPos vs. other methods (over sea). Pay attention to Z values:

    getPos ship; // [2412.01, 6036.33, -0.839965]
    <getPosATL> ship; // [2412.01, 6036.33, 19.4266]
    <getPosASL> ship; // [2412.01, 6036.33, -0.920066]
    <getPosASLW> ship; // [2412.01, 6036.33, -0.865981]
    <visiblePosition> ship; // [2412.02, 6036.33, -0.837952]
    <visiblePositionASL> ship; // [2412.02, 6036.33, -0.91798]
    <position> ship; // [2412.01, 6036.33, -0.839965]

Example 3:
:   getPos vs. other methods (over land, on top of a 100m high building). Pay attention to Z values:

    getPos car; // [2508.64, 5681.47, 0.0609589]
    <getPosATL> car; // [2508.64, 5681.47, 100.0356369]
    <getPosASL> car; // [2508.64, 5681.47, 171.718]
    <getPosASLW> car; // [2508.64, 5681.47, 171.718]
    <visiblePosition> car; // [2508.64, 5681.47, 0.0609512]
    <visiblePositionASL> car; // [2508.64, 5681.47, 171.718]
    <position> car; // [2508.64, 5681.47, 0.0609589]

Example 4:
:   Determine if a free-falling unit is close enough to the surface (including buildings, aircraft carriers etc) below to deploy the parachute:

    <waitUntil> { <sleep> 1; getPos <player> <select> 2 [<](a_less_b) 200 };
    <hint> "Deploying a parachute might be a good idea";

Example 5:
:   Find position 100 metres and 45 degrees from player position:

    <player> getPos [100, 45]; // e.g [1834, 2230, 0] if resulting pos is over land
    // or [120, 256, -271] if resulting pos is over water

### Additional Information

See also:
:   [getPosVisual](getPosVisual "getPosVisual") [getRelPos](getRelPos "getRelPos") [setPos](setPos "setPos") [setPosAGLS](Position#setPosAGLS "Position") [position](position "position") [getPosATL](getPosATL "getPosATL") [getPosASL](getPosASL "getPosASL") [getPosASLW](getPosASLW "getPosASLW") [visiblePosition](visiblePosition "visiblePosition") [visiblePositionASL](visiblePositionASL "visiblePositionASL") [getMarkerPos](getMarkerPos "getMarkerPos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Feb 17, 2007 - 13:43 (UTC)
:   getPos obj <select> 2 might return the vertical position above ground level, but for a stacked object, it returns the vertical position above the object beneath it. The same problem existed for [getPosASL](getPosASL "getPosASL") (**pre-Arma 2 games only**). There was a *discussion* (dead link) thread in the BIS forums which suggested the use of the command [modelToWorld](modelToWorld "modelToWorld") instead to get around this issue where an absolute vertical position is required. ArmA Ver **1.02**.

Retrieved from "<https://community.bistudio.com/wiki?title=getPos&oldid=377527>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")