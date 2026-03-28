From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")

Hover & click on the images for description

### Description

Description:
:   Returns a cargo container of a unit's backpack.

Groups:
:   [Containers](offline_stub "Category:Command Group: Containers")

### Syntax

Syntax:
:   backpackContainer unit

Parameters:
:   unit: [Object](Object "Object") - a soldier

Return Value:
:   [Object](Object "Object") - cargo container or [objNull](objNull "objNull")

### Examples

Example 1:
:   <hint> <str> backpackContainer <player>; // 1a5f7900# 163944: backpack_fast.p3d

Example 2:
:   <hint> <str> <getMagazineCargo> backpackContainer <player>;
    /*
    returns e.g
    [
    [
    "APERSBoundingMine_Range_Mag",
    "ClaymoreDirectionalMine_Remote_Mag",
    "SLAMDirectionalMine_Wire_Mag",
    "DemoCharge_Remote_Mag"
    ],[
    3,
    2,
    2,
    1
    ]
    ]
    */

Example 3:
:   (backpackContainer <player>) <addWeaponCargoGlobal> [<weapons> <player> <select> 0, 1];

### Additional Information

See also:
:   [firstBackpack](firstBackpack "firstBackpack") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpack](addBackpack "addBackpack") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [everyBackpack](everyBackpack "everyBackpack") [uniformContainer](uniformContainer "uniformContainer") [vestContainer](vestContainer "vestContainer") [everyContainer](everyContainer "everyContainer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=backpackContainer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 29, 2014 - 15:19 (UTC)
:   In Arma 3 ver 1.16, we can use either backpackContainer or [unitBackpack](unitBackpack "unitBackpack") at present since both of them enjoy same operand type and return value.

Retrieved from "<https://community.bistudio.com/wiki?title=backpackContainer&oldid=321069>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Containers](offline_stub "Category:Command Group: Containers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")