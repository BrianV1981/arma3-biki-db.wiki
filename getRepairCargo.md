From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the amount (1 is full) of repair resources in the cargo space of a repair vehicle.

    ⓘ

    Since Arma 3 v1.96 the return value for vehicles that are not configured to have ability to repair other vehicles is -1. (Prior to that the value was negative infinity)

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   getRepairCargo vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Number](Number "Number") - repair cargo value, -1 if repair cargo is not supported, 0 if the vehicle is ![alive](alive "alive") or [isNull](isNull "isNull")

### Examples

Example 1:
:   value [=](a___b) getRepairCargo vehicleName;

### Additional Information

See also:
:   [setRepairCargo](setRepairCargo "setRepairCargo") [getAmmoCargo](getAmmoCargo "getAmmoCargo") [getFuelCargo](getFuelCargo "getFuelCargo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getRepairCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-12-22 - 17:17 (UTC)

[AgentRev](offline_stub "User:AgentRev")
:   **Prior to Arma 3 v1.94** If the vehicle is not [alive](alive "alive"), it always returns [Nothing](Nothing "Nothing"), which you should check for using [isNil](isNil "isNil").  
    If the vehicle is unable to carry that type of cargo, it returns [-1.#IND](Number#Number_Type "Number"), which you should check for using [finite](finite "finite") or  [<](a_less_b "a less b") 0.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Apr 24, 2022 - 06:13 (UTC)
:   The repair cargo does actually reduce when a repair truck repairs something, however, the default cargo amount of 1 is so high it is functionally infinite. It's inconceivable that you would drain the pool. You would need to [set the cargo](setVehicleCargo "setVehicleCargo") to 10^-5 or 10^-6 (0.000001 or 0.0000001) before it is low enough to "realistically" run out given how physically large the storage pods on the trucks are

Retrieved from "<https://community.bistudio.com/wiki?title=getRepairCargo&oldid=364120>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")