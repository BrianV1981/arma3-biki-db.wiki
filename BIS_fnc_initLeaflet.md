From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Initialise interactive leaflet.

Execution:
:   [call](call "call")

Groups:
:   [Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [mode, parameters] call BIS_fnc_initLeaflet

Parameters:
:   mode: [String](String "String") - "init" for scripted initialisation, other mode ("fired") is used when leaflets are fired as a weapon
:   parameters: [Array](Array "Array") in format:

    * [leaflet, texture, text]:
      + leaflet: [Object](Object "Object") - the leaflet object itself
      + texture: [String](String "String") - texture path
      + text: [String](String "String") - localized text, shown when previewing the leaflet in full screen
    * [leaflet, cfgLeafletsClass]:
      + leaflet: [Object](Object "Object") - the leaflet object itself
      + cfgLeafletsClass: [String](String "String") - class name
    * [position, cfgLeafletsClass]:
      + position: [Array](Array "Array") format [Position](Position "Position") - desired placement position (see [createVehicle](createVehicle "createVehicle"))
      + cfgLeafletsClass: [String](String "String") - class name

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["init", [myLeaflet, "#(argb,8,8,3)color(1,1,0,1)", "Yellow pages"]] <call> BIS_fnc_initLeaflet;

Example 2:
:   ["init", [myLeaflet, "Custom_02"]] <call> BIS_fnc_initLeaflet;

Example 3:
:   ["init", [myLeaflet, "West"]] <call> BIS_fnc_initLeaflet;

Example 4:
:   ["init", [<getPosATL> <player>, "Custom_02"]] <call> BIS_fnc_initLeaflet;

### Additional Information

See also:
:   [Arma 3: Leaflets](Arma_3__Leaflets "Arma 3: Leaflets") [BIS_fnc_initInspectable](BIS_fnc_initInspectable "BIS fnc initInspectable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initLeaflet&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initLeaflet&oldid=376288>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")