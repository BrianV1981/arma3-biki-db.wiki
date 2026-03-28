From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.70") [0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")

Hover & click on the images for description

### Description

Description:
:   Checks if given object can be stored in inventory of given object or any inventory container ([uniform](uniform "uniform"), [vest](vest "vest"), [backpack](backpack "backpack")) of given unit.  
    Before Arma 3 v2.10 this comment verified only the biggest container when multiple items were queried; now it checks all containers.

    ⚠

    Avoid passing an empty string "" to this command as it will create a warning dialog:

    [![Warning Message: Bad vehicle type](/wikidata/images/a/a5/a3_warning_badvehicletype.jpg)](offline_stub "Warning Message: Bad vehicle type")

    This message will show once per mission restart.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax 1

Syntax:
:   object canAdd item

Parameters:
:   object: [Object](Object "Object") - unit or container
:   item: [String](String "String") - config class

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Syntax 2

Syntax:
:   object canAdd [item, count, ignoreSoldierMaxLoad]

Parameters:
:   object: [Object](Object "Object") - unit or container
:   item: [String](String "String") - config class
:   count: [Number](Number "Number") - desired quantity

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   ignoreSoldierMaxLoad: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to ignore 'soldierMaxLoad' param, container's [maxLoad](maxLoad "maxLoad") is still counted

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### Syntax 3

Syntax:
:   weapon canAdd item

Parameters:
:   weapon: [String](String "String") - weapon class name
:   item: [String](String "String") - config class of magazine or attachment

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### Syntax 4

Syntax:
:   weapon canAdd [attachment, slot]

Parameters:
:   weapon: [String](String "String") - weapon class name
:   attachment: [String](String "String") - attachment class name
:   slot: [String](String "String") - slot class name (defined under **WeaponSlotsInfo** class in weapon config), for example:

    * "CowsSlot" for optics
    * "MuzzleSlot" for silencers
    * "PointerSlot" for laser pointers and flashlights
    * "UnderBarrelSlot" for bipods

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### Syntax 5

Syntax:
:   weapon canAdd [magazine, muzzle]

Parameters:
:   weapon: [String](String "String") - weapon class name
:   magazine: [String](String "String") - magazine class name
:   muzzle: [String](String "String") - muzzle class name

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (<player> canAdd "FirstAidKit") <then>
    {
    <player> <addItem> "FirstAidKit";
    }
    <else>
    {
    <hint> "Not enough space";
    };

Example 2:
:   <if> (_box canAdd "FirstAidKit") <then>
    {
    _box <addWeaponCargo> ["FirstAidKit", 1];
    }
    <else>
    {
    <hint> "Not enough space";
    };

Example 3:
:   car canAdd [<currentWeapon> <player>, 50];

Example 4:
:   // check if attachment can be loaded
    "arifle_Katiba_GL_F" canAdd "acc_pointer_IR";
    "arifle_Katiba_GL_F" canAdd ["acc_pointer_IR", "PointerSlot"];

Example 5:
:   // check if magazine can be loaded
    "arifle_Katiba_GL_F" canAdd "30Rnd_65x39_caseless_green";
    "arifle_Katiba_GL_F" canAdd ["30Rnd_65x39_caseless_green", "this"];
    "arifle_Katiba_GL_F" canAdd ["1Rnd_SmokeRed_Grenade_shell", "EGLM"];

### Additional Information

See also:
:   [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [canAddItemToUniform](canAddItemToUniform "canAddItemToUniform") [canAddItemToVest](canAddItemToVest "canAddItemToVest") [compatibleMagazines](compatibleMagazines "compatibleMagazines") [compatibleItems](compatibleItems "compatibleItems") [compatibleWeapons](compatibleWeapons "compatibleWeapons")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=canAdd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Jonpas](offline_stub "User:Jonpas") - [c](offline_stub "Special:Contributions/Jonpas")
:   Posted on Nov 29, 2015 - 00:02 (UTC)
:   Can also be used on any object that has inventory, not only player inventory containers.  
      
    Where **_box** is **B_supplyCrate_F**:

    // empty
    _box canAdd "FirstAidKit"; // returns true
    // full
    _box canAdd "FirstAidKit"; // returns false

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Feb 11, 2017 - 18:40 (UTC)
:   This can also be used as alternative to [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack"), [canAddItemToUniform](canAddItemToUniform "canAddItemToUniform"), [canAddItemToVest](canAddItemToVest "canAddItemToVest") where container might not be strictly defined. In some cases it might be a good optimisation for your code, where you also don't need to perform checks on which type of player container this is. Example:  

    <private> _container [=](a___b) <selectRandom> [<uniformContainer> <player>, <vestContainer> <player>, <backpackContainer> <player>];
    <if> (_container canAdd "Rangefinder") <then>
    {
    _container <addItemCargoGlobal> ["Rangefinder", 1];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=canAdd&oldid=376862>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")