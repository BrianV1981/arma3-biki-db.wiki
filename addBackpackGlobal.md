From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a backpack to a unit - global variant of [addBackpack](addBackpack "addBackpack").

    ⚠

    The backpack added with this command will be created on the PC [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") to the unit you are adding it to, even if executed on the server.

    Because of this, if non-local unit is the target and one tries to immediately access added backpack, the backpack returned will be [null](objNull "objNull").

    When adding backpack dynamically to a remote unit, [wait until](waitUntil "waitUntil") the backpack is added (See [Example 2](#Example_2)).

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unit addBackpackGlobal backpack

Parameters:
:   unit: [Object](Object "Object") - soldier
:   backpack: [String](String "String") - backpack class name

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> addBackpackGlobal "B_AssaultPack_khk";

Example 2:
:   _unit <spawn>
    {
    <if> (<not> <isNull> <backpackContainer> [_this](Magic_Variables#this)) <then>
    {
    <removeBackpackGlobal> [_this](Magic_Variables#this);
    <waitUntil> { <sleep> 0.01; <isNull> <backpackContainer> [_this](Magic_Variables#this) };
    };
    [_this](Magic_Variables#this) addBackpackGlobal "B_AssaultPack_khk";
    <waitUntil> { <sleep> 0.01; <not> <isNull> <backpackContainer> [_this](Magic_Variables#this) };
    <backpackContainer> [_this](Magic_Variables#this) <addMagazineCargoGlobal> ["30Rnd_556x45_Stanag", 5];
    };

### Additional Information

See also:
:   [addBackpack](addBackpack "addBackpack") [backpackContainer](backpackContainer "backpackContainer") [firstBackpack](firstBackpack "firstBackpack") [unitBackpack](unitBackpack "unitBackpack") [backpack](backpack "backpack") [backpackCargo](backpackCargo "backpackCargo") [getBackpackCargo](getBackpackCargo "getBackpackCargo") [backpackItems](backpackItems "backpackItems") [addBackpackCargo](addBackpackCargo "addBackpackCargo") [addBackpackCargoGlobal](addBackpackCargoGlobal "addBackpackCargoGlobal") [removeBackpack](removeBackpack "removeBackpack") [clearBackpackCargo](clearBackpackCargo "clearBackpackCargo") [clearBackpackCargoGlobal](clearBackpackCargoGlobal "clearBackpackCargoGlobal") [clearAllItemsFromBackpack](clearAllItemsFromBackpack "clearAllItemsFromBackpack") [loadBackpack](loadBackpack "loadBackpack") [backpackSpaceFor](backpackSpaceFor "backpackSpaceFor") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [addItemToBackpack](addItemToBackpack "addItemToBackpack") [removeItemFromBackpack](removeItemFromBackpack "removeItemFromBackpack") [everyBackpack](everyBackpack "everyBackpack")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addBackpackGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addBackpackGlobal&oldid=369079>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")