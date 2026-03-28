From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")

Hover & click on the images for description

### Description

Description:
:   Checks if given object can be stored into soldier's backpack.

    ⚠

    Avoid passing an empty string "" to this command as it will create a warning dialog:

    [![Warning Message: Bad vehicle type](/wikidata/images/a/a5/a3_warning_badvehicletype.jpg)](offline_stub "Warning Message: Bad vehicle type")

    This message will show once per mission restart.

Groups:
:   [Containers](offline_stub "Category:Command Group: Containers")

### Syntax

Syntax:
:   unit canAddItemToBackpack item

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Alternative Syntax

Syntax:
:   unit canAddItemToBackpack [item, count, ignoreSoldierMaxLoad]

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")
:   count: [Number](Number "Number")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   ignoreSoldierMaxLoad: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to ignore 'soldierMaxLoad' param, container [maxLoad](maxLoad "maxLoad") is still counted.

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (<player> canAddItemToBackpack "HandGrenade") <then> { <player> <addItemToBackpack> _item } <else> { <hint> "no room!" };

### Additional Information

See also:
:   [canAdd](canAdd "canAdd") [canAddItemToUniform](canAddItemToUniform "canAddItemToUniform") [canAddItemToVest](canAddItemToVest "canAddItemToVest") [backpackContainer](backpackContainer "backpackContainer") [firstBackpack](firstBackpack "firstBackpack") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpack](addBackpack "addBackpack") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [everyBackpack](everyBackpack "everyBackpack")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=canAddItemToBackpack&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Mar 29, 2022 - 04:56 (UTC)
:   This command is very unreliable, along with all other [canAdd](canAdd "canAdd") commands. For example, in the inventory screen, an empty "B_Bergen_dgtl_F" backpack can fit a total of 30 "5Rnd_127x108_APDS_Mag" mags. However, <player> canAddItemToBackpack "5Rnd_127x108_APDS_Mag" starts returning [false](false "false") once there are 17 in the backpack. Furthermore, if the player has equipped an empty PCML launcher (without any missile in his inventory), the command starts returning [false](false "false") once there are only 11, despite the fact that the launcher has no effect on backpack space...  
    I wrote a function almost 9 years ago to bypass this (surprisingly still existing) bug. You can check it [here](https://github.com/A3Wasteland/ArmA3_Wasteland.Altis/blob/dev/client/functions/fn_fitsInventory.sqf), with a usage example [here](https://github.com/A3Wasteland/ArmA3_Wasteland.Altis/blob/dc41623f154d6c5be683374784aba201a0628e60/client/functions/addWeaponInventory.sqf#L18-L20).

Retrieved from "<https://community.bistudio.com/wiki?title=canAddItemToBackpack&oldid=369124>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Containers](offline_stub "Category:Command Group: Containers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")