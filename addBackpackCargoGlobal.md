From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Add backpack(s) to the cargo space of vehicle.

    ⓘ

    Classname list of available backpacks:

    * [Arma 2:OA backpacks](Arma_2__Operation_Arrowhead__Backpacks "Arma 2: Operation Arrowhead: Backpacks")
    * [Arma 3 backpacks](Arma_3__CfgVehicles_Equipment "Arma 3: CfgVehicles Equipment") - objects starting with "B_", starts near ["B_AssaultPack_khk"](Arma_3__CfgVehicles_Equipment#Bag_Base "Arma 3: CfgVehicles Equipment")

Groups:
:   [Containers](offline_stub "Category:Command Group: Containers")

### Syntax

Syntax:
:   vehicle addBackpackCargoGlobal [packClassName, count]

Parameters:
:   vehicle: [Object](Object "Object") - object to add the Backpack to
:   packClassName: [String](String "String") - see the topic [Category:Weapons](offline_stub "Category:Weapons") for reference about possible values.
:   count: [Number](Number "Number") - number of backpacks to add; [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") a negative value will remove backpacks.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [this](Magic_Variables#this_2) addBackpackCargoGlobal ["TK_RPG_Backpack_EP1", 2];

Example 2:
:   _apc addBackpackCargoGlobal ["US_Patrol_Pack_EP1", 4];

### Additional Information

See also:
:   [backpackContainer](backpackContainer "backpackContainer") [firstBackpack](firstBackpack "firstBackpack") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpack](addBackpack "addBackpack") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [everyBackpack](everyBackpack "everyBackpack") [addMagazineCargo](addMagazineCargo "addMagazineCargo") [clearMagazineCargo](clearMagazineCargo "clearMagazineCargo") [clearWeaponCargo](clearWeaponCargo "clearWeaponCargo") [addMagazineCargoGlobal](addMagazineCargoGlobal "addMagazineCargoGlobal") [addWeaponCargo](addWeaponCargo "addWeaponCargo") [addWeaponCargoGlobal](addWeaponCargoGlobal "addWeaponCargoGlobal") [addItemCargo](addItemCargo "addItemCargo") [addItemCargoGlobal](addItemCargoGlobal "addItemCargoGlobal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addBackpackCargoGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addBackpackCargoGlobal&oldid=341861>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Containers](offline_stub "Category:Command Group: Containers")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")