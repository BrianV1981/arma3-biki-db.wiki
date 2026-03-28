From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")

Hover & click on the images for description

### Description

Description:
:   Returns array of backpacks stored in given crate or vehicle. Used for accessing backpack content of a backpack on ground.

Groups:
:   [Containers](offline_stub "Category:Command Group: Containers")

### Syntax

Syntax:
:   everyBackpack box

Parameters:
:   box: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   everyBackpack <cursorTarget>;

Example 2:
:   _vehicleBackpacks [=](a___b) everyBackpack <vehicle> <player>;

### Additional Information

See also:
:   [firstBackpack](firstBackpack "firstBackpack") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpack](addBackpack "addBackpack") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [backpackContainer](backpackContainer "backpackContainer") [everyContainer](everyContainer "everyContainer") [backpacks](backpacks "backpacks")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=everyBackpack&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 29, 2014 - 17:09 (UTC)
:   (Arma 3 ver 1.16), here's a quick reference to backpack command family.

    | Command | Operand type | Return | Example |
    | --- | --- | --- | --- |
    | [firstBackpack](firstBackpack "firstBackpack") | [Object](Object "Object") (WeaponHolder, AmmoCrate, VehicleCrate) | [Object](Object "Object") (e.g 2bba9d00# 163957: backpack_compact.p3d) | <firstBackpack> (<getPos> <player> <nearestObject> "weaponholder"); |
    | [backpackContainer](backpackContainer "backpackContainer") | Unit([Object](Object "Object")) | [Object](Object "Object") (e.g 2bba9d00# 163957: backpack_compact.p3d) | <backpackContainer> <player> // currently same as [unitBackpack](unitBackpack "unitBackpack") |
    | [unitBackpack](unitBackpack "unitBackpack") | Unit([Object](Object "Object")) | [Object](Object "Object") (e.g 2bba9d00# 163957: backpack_compact.p3d) | <unitBackpack> <player> // currently same as [backpackContainer](backpackContainer "backpackContainer") |
    | [backpack](backpack "backpack") | Unit([Object](Object "Object")) | [String](String "String") (e.g 2bba9d00# 163957: backpack_compact.p3d) | <backpack> <player> // see also ([typeOf](typeOf "typeOf") [backpackContainer](backpackContainer "backpackContainer") [player](player "player")) or ([typeOf](typeOf "typeOf") [unitBackpack](unitBackpack "unitBackpack") [player](player "player")) |
    | [backpackCargo](backpackCargo "backpackCargo") | [Object](Object "Object") (WeaponHolder, AmmoCrate, VehicleCrate) | [Array](Array "Array") of [String](String "String") (e.g ["Backpack0", "Backpack1"]) | <backpackCargo> _ammoCrate |
    | [getBackpackCargo](getBackpackCargo "getBackpackCargo") | [Object](Object "Object") (WeaponHolder, AmmoCrate, VehicleCrate) | [Array](Array "Array") of [Array](Array "Array") (e.g [["Backpack0", "Backpack1"], [1, 1]]) | <getBackpackCargo> _ammoCrate |
    | everyBackpack | [Object](Object "Object") (WeaponHolder, AmmoCrate, VehicleCrate) | [Array](Array "Array") of [Object](Object "Object") (e.g [22504f00# 163960: backpack_fast.p3d...]) | everyBackpack _ammoCrate |

Retrieved from "<https://community.bistudio.com/wiki?title=everyBackpack&oldid=376077>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Containers](offline_stub "Category:Command Group: Containers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")