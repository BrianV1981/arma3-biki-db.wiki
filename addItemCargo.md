From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates new items and stores them in given container.
    Works with [items](Arma_3__CfgWeapons_Items "Arma 3: CfgWeapons Items"), [weapons](Arma_3__CfgWeapons_Weapons "Arma 3: CfgWeapons Weapons"), [magazines](Arma_3__CfgMagazines "Arma 3: CfgMagazines"), [equipment](Arma_3__CfgWeapons_Equipment "Arma 3: CfgWeapons Equipment") and [glasses](Arma_3__Characters_And_Gear_Encoding_Guide#Facewear_configuration "Arma 3: Characters And Gear Encoding Guide") but not backpacks.
    In the latter case use [addBackpackCargo](addBackpackCargo "addBackpackCargo") instead. For the global variant, see [addItemCargoGlobal](addItemCargoGlobal "addItemCargoGlobal").

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   box addItemCargo [item, count]

Parameters:
:   box: [Object](Object "Object")
:   item: [String](String "String")
:   count: [Number](Number "Number") - number of items to add; [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") a negative value removes items

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   supplyBox addItemCargo ["optic_ARCO", 10];

### Additional Information

See also:
:   [addItemCargoGlobal](addItemCargoGlobal "addItemCargoGlobal") [clearItemCargo](clearItemCargo "clearItemCargo") [addMagazineCargo](addMagazineCargo "addMagazineCargo") [addMagazineCargoGlobal](addMagazineCargoGlobal "addMagazineCargoGlobal") [addWeaponCargo](addWeaponCargo "addWeaponCargo") [addWeaponCargoGlobal](addWeaponCargoGlobal "addWeaponCargoGlobal") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addItemCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Nov 20, 2021 - 12:27 (UTC)
:   Make sure that you are using the classname from CfgWeapons, CfgMagazines or CfgGlasses! Placing an item in Eden Editor places the container of the item, not the item itself.
    To get the item classname you can open the config of the placed container in the Config Viewer and look for a subclass called "TransportItems".
    The correct classname is stored under <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _containerClass [>>](config_greater_greater_name) "TransportItems" [>>](config_greater_greater_name) "some_classname" [>>](config_greater_greater_name) "name".

Retrieved from "<https://community.bistudio.com/wiki?title=addItemCargo&oldid=341379>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")