From Bohemia Interactive Community

(Redirected from [BIS fnc ObjectsGrabber](index "BIS fnc ObjectsGrabber"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts a set of placed objects to an object array (**as a [String](String "String")**) for the [DynO mapper](BIS_fnc_objectsMapper "BIS fnc objectsMapper").  
    Format is the following. First, the header:

    /*
    Grab data:
    Mission: TheMissionName
    World: Stratis
    Anchor position: [3781.59, 3289.67]
    Area size: 50
    Using orientation of objects: yes/no
    */

    Then, data:

    [
    ["B_UAV_01_F",[-5.23706,-0.183594,-0.00126648],167.39,1,0,[0.605018,-0.575293],"","",<true>,<false>],
    ["C_Offroad_01_F",[-4.25903,4.62158,0.0630951],224.14,1,0,[0.812812,0.190543],"","",<true>,<false>]
    ]

    or, if object orientation is not used:

    [
    ["B_UAV_01_F",[-5.23706,-0.183594,-0.00126648],167.39,1,0,[],"","",<true>,<false>],
    ["C_Offroad_01_F",[-4.25903,4.62158,0.0630951],224.14,1,0,[],"","",<true>,<false>]
    ]

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [position, size, objectOrientation] call BIS_fnc_objectsGrabber

Parameters:
:   position: [Position](Position "Position") - (Optional, default [0,0]) 2D or 3D position, center of the "grabbing" area
:   size: [Number](Number "Number") - (Optional, default 50) size (radius) of the "grabbing" area
:   objectOrientation: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) capture object orientation or not. Format [BIS_fnc_getPitchBank](BIS_fnc_getPitchBank "BIS fnc getPitchBank")

Return Value:
:   [String](String "String") - arrays are in format [classname, relPos, azimuth, fuel, damage, pitchBankResult, vehicleVarName, initCommands, simulationEnabled, isASL]:

    * classname: [String](String "String")
    * relPos: [Array](Array "Array")
    * azimuth: [Number](Number "Number")
    * fuel: [Number](Number "Number")
    * damage: [Number](Number "Number")
    * pitchBankResult: [Array](Array "Array") - return from [BIS_fnc_getPitchBank](BIS_fnc_getPitchBank "BIS fnc getPitchBank") (only if *objectOrientation* is true)
    * vehicleVarName: [String](String "String")
    * initCommands: [String](String "String")
    * simulationEnabled: [Boolean](Boolean "Boolean")
    * isASL: [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [<getPos> <player>, 20, <true>] <call> BIS_fnc_objectsGrabber;

### Additional Information

See also:
:   [BIS_fnc_objectsMapper](BIS_fnc_objectsMapper "BIS fnc objectsMapper") [BIS_fnc_getPitchBank](BIS_fnc_getPitchBank "BIS fnc getPitchBank") [BIS_fnc_setPitchBank](BIS_fnc_setPitchBank "BIS fnc setPitchBank")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_objectsGrabber&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_objectsGrabber&oldid=330763>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")