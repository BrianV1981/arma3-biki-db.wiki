From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   [![objectParent.jpg](/wikidata/images/thumb/4/49/objectParent.jpg/500px-objectParent.jpg)](offline_stub)

    Returns the parent of an object if said object is a proxy.

    ⚠

    Use objectParent instead of [vehicle](vehicle "vehicle") to get a soldier's vehicle.
    Apart from being faster it is also more reliable, as when used on dead [crew](crew "crew"), [vehicle](vehicle "vehicle") command may surprisingly return the unit itself.

    ⓘ

    Since Arma 3 v2.18 objectParent can return the creator of a weaponholder if the weaponholder was created through some user action.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   objectParent object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   _isOnFoot [=](a___b) <isNull> objectParent <player>; // check if the player is on foot
    _isCommander [=](a___b) <player> <isEqualTo> <commander> objectParent <player>; // check if the player is in a vehicle and is its commander
    _holder [=](a___b) objectParent _myBackpack; // return:
    // - the weapon holder of a dropped backpack
    // - the cargo space of a vehicle holding this backpack
    // - the dead unit holding the backpack
    // works for a backpack, a vest or a uniform
    _isDeployed [=](a___b) <isNull> objectParent _deployableStaticMG; // true if deployed, false if in a backpack
    _ropeParent [=](a___b) objectParent _ropeSegment; // since Arma 3 v2.12
    _creatorUnit [=](a___b) objectParent _weaponholder; // since Arma 3 v2.18

Example 2:
:   Create and place a created backpack in front of player:

    _backpackContainer [=](a___b) "B_TacticalPack_rgr" <createVehicle> [0, 0, 0];
    _weaponHolder [=](a___b) objectParent _backpackContainer;
    _weaponHolder <setPosWorld> (<player> <modelToWorldWorld> [0, 5, 0]);

### Additional Information

See also:
:   [backpackContainer](backpackContainer "backpackContainer") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpack](addBackpack "addBackpack") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [everyBackpack](everyBackpack "everyBackpack") [vehicle](vehicle "vehicle") [getCorpse](getCorpse "getCorpse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=objectParent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=objectParent&oldid=363381>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")