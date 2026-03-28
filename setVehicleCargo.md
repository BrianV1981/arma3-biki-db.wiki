From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Load cargo vehicle inside vehicle if possible, returns bool based on whether the vehicle was able to be loaded. Can also be used to unload a specific loaded vehicle or all loaded vehicles.

Groups:
:   [Vehicle in Vehicle Transport](offline_stub "Category:Command Group: Vehicle in Vehicle Transport")

### Syntax

Syntax:
:   vehicle setVehicleCargo cargo

Parameters:
:   vehicle: [Object](Object "Object") - vehicle for carrying cargo, [objNull](objNull "objNull") to unload specific loaded cargo
:   cargo: [Object](Object "Object") - cargo to put/loaded in vehicle, [objNull](objNull "objNull") to unload all loaded cargo

Return Value:
:   [Boolean](Boolean "Boolean") - whether or not operation was a success

### Examples

Example 1:
:   Blackfish with no vehicle cargo loaded

    <private> _success [=](a___b) blackfish setVehicleCargo offroad; // true

Example 2:
:   Blackfish with full cargo already loaded

    <private> _success [=](a___b) blackfish setVehicleCargo offroad; // false

Example 3:
:   Unload specific loaded vehicle (will paradrop if dropped from high altitude)

    <private> _success [=](a___b) <objNull> setVehicleCargo offroad;

Example 4:
:   Unload all vehicles (will paradrop if dropped from high altitude)

    <private> _success [=](a___b) blackfish setVehicleCargo <objNull>;

### Additional Information

See also:
:   [Vehicle in Vehicle Transport](Arma_3__Vehicle_in_Vehicle_Transport "Arma 3: Vehicle in Vehicle Transport") [canVehicleCargo](canVehicleCargo "canVehicleCargo") [enableVehicleCargo](enableVehicleCargo "enableVehicleCargo") [getVehicleCargo](getVehicleCargo "getVehicleCargo") [isVehicleCargo](isVehicleCargo "isVehicleCargo") [vehicleCargoEnabled](vehicleCargoEnabled "vehicleCargoEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVehicleCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ImperialAlex](offline_stub "User:ImperialAlex (page does not exist)") - [c](offline_stub "Special:Contributions/ImperialAlex")
:   Posted on Jul 04, 2016 - 18:46 (UTC)
:   <objNull> setVehicleCargo _cargoVehicle - will unload specific loaded vehicle, and _trasportVehicle setVehicleCargo <objNull> will unload all vehicles. The unloaded vehicles will be paradropped if the altitude is high enough. See: [BIforums](https://forums.bistudio.com/topic/191678-vehicle-in-vehicle-transport-feedback/page-5#entry3056397)

Retrieved from "<https://community.bistudio.com/wiki?title=setVehicleCargo&oldid=349523>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle in Vehicle Transport](offline_stub "Category:Command Group: Vehicle in Vehicle Transport")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")