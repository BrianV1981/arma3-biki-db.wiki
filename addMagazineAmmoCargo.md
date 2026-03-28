From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds magazines with specified ammo count to the cargo space of a vehicle or a container.

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   cargospace addMagazineAmmoCargo [magazine, quantity, ammocount]

Parameters:
:   cargospace: [Object](Object "Object") - vehicle or container or weaponholder
:   magazine: [String](String "String") - magazine class name
:   quantity: [Number](Number "Number") - number of magazines to add. [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") a negative value remove magazines
:   ammocount: [Number](Number "Number") - ammo count in each magazine

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _ammobox addMagazineAmmoCargo ["30Rnd_65x39_caseless_mag", 2, 5];

### Additional Information

See also:
:   [magazinesAmmoCargo](magazinesAmmoCargo "magazinesAmmoCargo") [addMagazineCargo](addMagazineCargo "addMagazineCargo") [addMagazineGlobal](addMagazineGlobal "addMagazineGlobal") [addMagazine](addMagazine "addMagazine") [addMagazines](addMagazines "addMagazines") [addMagazinePool](addMagazinePool "addMagazinePool") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [clearMagazineCargo](clearMagazineCargo "clearMagazineCargo") [addWeaponCargo](addWeaponCargo "addWeaponCargo") [clearWeaponCargo](clearWeaponCargo "clearWeaponCargo") [clearWeaponCargo](clearWeaponCargo "clearWeaponCargo") [addWeaponCargoGlobal](addWeaponCargoGlobal "addWeaponCargoGlobal") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [addItemCargo](addItemCargo "addItemCargo") [addItemCargoGlobal](addItemCargoGlobal "addItemCargoGlobal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMagazineAmmoCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addMagazineAmmoCargo&oldid=364935>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")