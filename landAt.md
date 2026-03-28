From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Order an AI airplane to land at a given airport. **ID** is the number to identify which map airport you want the airplane to land at. See [Arma: Airport IDs](Arma__Airport_IDs "Arma: Airport IDs") for more information. See also [land](land "land").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") it is possible to also make the airplane land at a [dynamic airport](Arma_3__Dynamic_Airport_Configuration "Arma 3: Dynamic Airport Configuration") [object](object "object") (e.g. aircraft carrier, makeshift runway...) – see [Example 2](#Example_2)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") it is also possible to make a helicopter land at a specific helipad.

    ⓘ

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") landAt command has been extended. Helicopter can now be landed not only on a helipad but also at arbitrary position, provided that it is empty and can accomodate the helicopter. In "Land" landing mode the helicopter lands permanently, while in "GetIn" and "GetOut" landing mode the helicopter performs a short touch down before going to the next waypoint. In order to make helicopter wait, the 'waitTime' param can be used. Landing mode "None" cancels both, the landing in progress and waiting in progress.   
     Waiting time is available with landAt getter variant. When helicopter is landing, the time shown is the set time for wating, however when helicopter is landed, this time start counting down to 0, after which helicopter will take off if it has a waypoint to go to. The AI pilot state can be monitored with [getUnitState](getUnitState "getUnitState") command. The helicopter has to be [local](local "local") to the machine executing the command. VTOL waiting time is not supported

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

### Syntax 1

Syntax:
:   plane landAt ID

Parameters:
:   plane: [Object](Object "Object") - a plane
:   ID: [Number](Number "Number") - [Airport ID](Arma__Airport_IDs "Arma: Airport IDs")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Syntax 2

Syntax:
:   plane landAt airportObject

Parameters:
:   plane: [Object](Object "Object")
:   airportObject: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   heli landAt [position, mode, waitTime, putOnSurface]

Parameters:
:   heli: [Object](Object "Object") - Helicopter/VTOL aircraft
:   position: [Object](Object "Object") or [Array](Array "Array") - a helipad object of helipad type (can be an invisible helipad) or since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") [Array](Array "Array") - [PositionWorld](PositionWorld "PositionWorld") to land at.
:   mode: [String](String "String") - one of "None", "Get In", "Get Out", "Land" and since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") also "GetIn", "GetOut".

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   waitTime: [Number](Number "Number") - (Optional) (Helicopter type only) time to wait after touch down in "GetIn"/"GetOut" mode before taking off to the next waypoint. Default: -1.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   putOnSurface: [Boolean](Boolean "Boolean") - (Optional) when true, the given land position will be adjusted to the nearest surface underneath. Default: [false](false "false").

Return Value:
:   [Boolean](Boolean "Boolean") - Returns [true](true "true") if landing command was processed successfully, [false](false "false") if failed.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Syntax 4

Syntax:
:   landAt heli

Parameters:
:   heli: [Object](Object "Object") - Helicopter/VTOL aircraft

Return Value:
:   [Array](Array "Array") - in format [landMode, landResult, landPosition, waitTimem, autopilotState] where

    * landMode: [String](String "String") - one of the following: "None", "Land", "GetIn", "GetOut" or "".
    * landResult: [String](String "String") - one of the following: "Found", "NotFound", "NotReady" or "".
    * landPosition: [Array](Array "Array") - in format [PositionWorld](PositionWorld "PositionWorld") - land position or [0,0,0].
    * waitTime: [Number](Number "Number") - (Helicopter type only) before heli is landed - wait time set for "GetIn"/"GetOut" mode, after heli is landed - remaining time before take off to the next waypoint or -1.
    * autopilotState: [String](String "String") - one of the following: "FAR", "BRAKE", "NEAR", "ALIGN", "REACHED", "LOITER", "FOLLOW" or "".

### Examples

Example 1:
:   _plane1 landAt 1;

Example 2:
:   _dynamicAirport1 [=](a___b) "DynamicAirport_01_F" <createVehicle> <position> <player>;
    _plane1 landAt _dynamicAirport1;

Example 3:
:   _hpad [=](a___b) "Land_HelipadEmpty_F" <createVehicle> [0,0,0];
    _hpad <setPosASL> _pos;
    heli landAt [_hpad, "LAND"];

Example 4:
:   heli landAt [<getPosWorld> <player> <vectorAdd> [10,10,0], "GetIn", 30];

### Additional Information

See also:
:   [Arma: Airport IDs](Arma__Airport_IDs "Arma: Airport IDs") [land](land "land") [setAirportSide](setAirportSide "setAirportSide") [assignToAirport](assignToAirport "assignToAirport") [allAirports](allAirports "allAirports")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=landAt&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=landAt&oldid=376414>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")