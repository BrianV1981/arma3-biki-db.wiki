From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![BIS fnc moduleCoverMap.jpg](/wikidata/images/thumb/6/6f/BIS_fnc_moduleCoverMap.jpg/500px-BIS_fnc_moduleCoverMap.jpg)](offline_stub)

    Covers the map except for a defined area. This function was designed to be used by the [Modules framework](Modules "Modules"), but it can also be used without the module. The effect does not move with the centerObject.

    ⚠

    It is essential for the function to work that **centerObject** has the **objectArea** variable defined.

    centerObject <setVariable> ["objectArea", [sizeX, sizeY, rotation]]

    * centerObject: [Object](Object "Object") - object which is used as center
    * sizeX: [Number](Number "Number") - length in x in meters
    * sizeY: [Number](Number "Number") - length in y in meters
    * rotation: [Number](Number "Number") - shape's rotation in degree

Execution:
:   [call](call "call")

Groups:
:   [Modules](offline_stub "Category:Function Group: Modules")[Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [centerUnit, units, init] call BIS_fnc_moduleCoverMap

Parameters:
:   centerUnit: [Object](Object "Object") - object which is used as center
:   units: [Array](Array "Array") - **Not used inside the function**
:   init: [Boolean](Boolean "Boolean") - [true](true "true") to create cover map effect, [false](false "false") to remove all markers and destroy the effect

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // covers the whole map except an area of 1000m by 1000m
    // can be used to dynamically change size of the area during mission
    centerObject <setVariable> ["objectArea",[1000, 1000, 0]]; // same format with [triggerArea](triggerArea "triggerArea"), except the function only needs first three
    [centerObject, [], <true>] <call> BIS_fnc_moduleCoverMap;

### Additional Information

See also:
:   [showMap](showMap "showMap")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_moduleCoverMap&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_moduleCoverMap&oldid=351893>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Modules](offline_stub "Category:Function Group: Modules")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")