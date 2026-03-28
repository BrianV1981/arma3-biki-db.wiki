From Bohemia Interactive Community

(Redirected from [BIS fnc AircraftFoldingWings](index "BIS fnc AircraftFoldingWings"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Handles foldable wings of aircrafts. Is supposed to be used from within class Eventhandlers of the vehicle. See [Arma 3: Aircraft Systems](Arma_3__Aircraft_Systems "Arma 3: Aircraft Systems") for information about needed config changes.

    ```
    class Eventhandlers : Eventhandlers
    {
    	engine = "_this call BIS_fnc_aircraftFoldingWings";
    	gear = "_this call BIS_fnc_aircraftFoldingWings";
    };
    ```

Execution:
:   [call](call "call")

Groups:
:   [Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

### Syntax

Syntax:
:   [aircraft, animationState] call BIS_fnc_aircraftFoldingWings

Parameters:
:   aircraft: [Object](Object "Object")
:   animationState: [Boolean](Boolean "Boolean") - (optional, default [false](false "false")) if [false](false "false"), the function will just terminate

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_aircraft, 1] <call> BIS_fnc_aircraftFoldingWings;

### Additional Information

See also:
:   -

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_aircraftFoldingWings&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_aircraftFoldingWings&oldid=351488>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")