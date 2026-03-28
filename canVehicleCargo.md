From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Returns bool array if it is possible to load cargo inside vehicle and if possible to load cargo into empty vehicle

Groups:
:   [Vehicle in Vehicle Transport](offline_stub "Category:Command Group: Vehicle in Vehicle Transport")

### Syntax

Syntax:
:   vehicle canVehicleCargo cargo

Parameters:
:   vehicle: [Object](Object "Object") - vehicle carrying cargo
:   cargo: [Object](Object "Object") - cargo to put in vehicle

Return Value:
:   [Array](Array "Array") of [Booleans](Boolean "Boolean") - [willFitIntoCurrentVehicle, willFitIntoEmptyVehicle]

### Examples

Example 1:
:   Blackfish with no vehicle cargo loaded

    <private> _result [=](a___b) blackfish canVehicleCargo offroad; // [true, true]

Example 2:
:   Blackfish with one vehicle cargo called offroad already loaded

    <private> _result [=](a___b) blackfish canVehicleCargo offroad; // [false, false]

    Even if the Blackfish were empty, the offroad could not be loaded because it is already in a cargo space

Example 3:
:   Blackfish with one vehicle cargo called offroad already loaded

    <private> _result [=](a___b) blackfish canVehicleCargo offroad2; // [false, true]

    offroad2 can't be loaded because there isn't enough space in the Blackfish, but if there were space offroad2 could be loaded into the Blackfish

### Additional Information

See also:
:   [setVehicleCargo](setVehicleCargo "setVehicleCargo") [enableVehicleCargo](enableVehicleCargo "enableVehicleCargo") [getVehicleCargo](getVehicleCargo "getVehicleCargo") [isVehicleCargo](isVehicleCargo "isVehicleCargo") [vehicleCargoEnabled](vehicleCargoEnabled "vehicleCargoEnabled") [canSlingLoad](canSlingLoad "canSlingLoad") [Vehicle in Vehicle Transport](Arma_3__Vehicle_in_Vehicle_Transport "Arma 3: Vehicle in Vehicle Transport")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=canVehicleCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=canVehicleCargo&oldid=336373>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle in Vehicle Transport](offline_stub "Category:Command Group: Vehicle in Vehicle Transport")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")