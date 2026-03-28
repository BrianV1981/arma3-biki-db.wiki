From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")

Hover & click on the images for description

### Description

Description:
:   Add virtual items to an object (e.g., ammo box). Virtual items can be selected in the [Arsenal](Arsenal "Arsenal").
    If parameters 4 and 5 are used this function can replace [BIS_fnc_addVirtualWeaponCargo](BIS_fnc_addVirtualWeaponCargo "BIS fnc addVirtualWeaponCargo"), [BIS_fnc_addVirtualMagazineCargo](BIS_fnc_addVirtualMagazineCargo "BIS fnc addVirtualMagazineCargo") and [BIS_fnc_addVirtualBackpackCargo](BIS_fnc_addVirtualBackpackCargo "BIS fnc addVirtualBackpackCargo").

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [object, itemClasses, addItemsGlobal, arsenal, mode, itemType] call BIS_fnc_addVirtualItemCargo

Parameters:
:   object: [Object](Object "Object") - object to which items will be added
:   itemClasses: [Boolean](Boolean "Boolean"), [String](String "String") or [Array](Array "Array") of [Strings](String "String") - item classes
:   addItemsGlobal: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to add items globally
:   arsenal: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to add [Arsenal](Arsenal "Arsenal") action
:   mode: [Number](Number "Number") - (Optional, default 1) defines what the function will do, can be:

    * -1 - remove given items
    * 0 - return current content
    * 1 - add given items
:   itemType: [Number](Number "Number") - (Optional, default 0) define the item type, can be:

    * 0 - items
    * 1 - weapons
    * 2 - magazines
    * 3 - backpacks

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - all virtual items

### Examples

Example 1:
:   [BIS_ammoBox, ["class_1", "class_2"], <false>, <true>] <call> BIS_fnc_addVirtualItemCargo;

### Additional Information

See also:
:   [Arsenal](Arsenal "Arsenal") [BIS_fnc_addVirtualBackpackCargo](BIS_fnc_addVirtualBackpackCargo "BIS fnc addVirtualBackpackCargo") [BIS_fnc_addVirtualMagazineCargo](BIS_fnc_addVirtualMagazineCargo "BIS fnc addVirtualMagazineCargo") [BIS_fnc_addVirtualWeaponCargo](BIS_fnc_addVirtualWeaponCargo "BIS fnc addVirtualWeaponCargo") [BIS_fnc_arsenal](BIS_fnc_arsenal "BIS fnc arsenal") [BIS_fnc_getVirtualBackpackCargo](BIS_fnc_getVirtualBackpackCargo "BIS fnc getVirtualBackpackCargo") [BIS_fnc_getVirtualItemCargo](BIS_fnc_getVirtualItemCargo "BIS fnc getVirtualItemCargo") [BIS_fnc_getVirtualMagazineCargo](BIS_fnc_getVirtualMagazineCargo "BIS fnc getVirtualMagazineCargo") [BIS_fnc_getVirtualWeaponCargo](BIS_fnc_getVirtualWeaponCargo "BIS fnc getVirtualWeaponCargo") [BIS_fnc_removeVirtualBackpackCargo](BIS_fnc_removeVirtualBackpackCargo "BIS fnc removeVirtualBackpackCargo") [BIS_fnc_removeVirtualItemCargo](BIS_fnc_removeVirtualItemCargo "BIS fnc removeVirtualItemCargo") [BIS_fnc_removeVirtualMagazineCargo](BIS_fnc_removeVirtualMagazineCargo "BIS fnc removeVirtualMagazineCargo") [BIS_fnc_removeVirtualWeaponCargo](BIS_fnc_removeVirtualWeaponCargo "BIS fnc removeVirtualWeaponCargo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addVirtualItemCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kamaradski](offline_stub "User:Kamaradski") - [c](offline_stub "Special:Contributions/Kamaradski")
:   Posted on Oct 16, 2014 - 23:55 (UTC)
:   In AmmoboxInit mode, for the ammobox to ONLY contain your white-listed items in the ammobox, you should first issue the [BIS_fnc_removeVirtualItemCargo](BIS_fnc_removeVirtualItemCargo "BIS fnc removeVirtualItemCargo") command. Otherwise the box will contain non whitelisted clutter.
      
      
    **Example:**

    ["AmmoboxInit", [_myBox, <true>]] <call> <BIS_fnc_arsenal>;
    [_myBox, [<true>], <true>] <call> <BIS_fnc_removeVirtualItemCargo>;
    [_myBox, ["U_B_CombatUniform_mcam", "U_B_CombatUniform_mcam_tshirt"], <true>] <call> BIS_fnc_addVirtualItemCargo;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addVirtualItemCargo&oldid=325299>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")