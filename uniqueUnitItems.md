From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns hashmap of all items in units inventory as [classname, count] pairs.

    ⓘ

    * *weaponItems*, *uniformItems*, *vestItems*, *backpackItems* arguments use the following [Number](Number "Number") values:
      + 0: do not return value
      + 1: returns container only (weapon or container)
      + 2: returns container and its content
    * weapons/containers that are stored inside containers (e.g weapon in backpack) always return all contents if contents for the parent container are enabled.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   uniqueUnitItems unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [HashMap](HashMap "HashMap") in format itemClassname ([String](String "String")) → amount ([Number](Number "Number"))

### Alternative Syntax

Syntax:
:   uniqueUnitItems [unit, weaponsItems, uniformItems, vestItems, backpackItems, assignedItems]

Parameters:
:   unit: [Object](Object "Object")
:   weaponsItems: [Number](Number "Number") - (Optional, default 2) weapons (including binoculars) and their accessories (flashlight etc), loaded magazines
:   uniformItems: [Number](Number "Number") - (Optional, default 2)
:   vestItems: [Number](Number "Number") - (Optional, default 2)
:   backpackItems: [Number](Number "Number") - (Optional, default 2)
:   assignedItems: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) returns [assignedItems](assignedItems "assignedItems") as well as [headgear](headgear "headgear") and [goggles](hmd "hmd")

Return Value:
:   [HashMap](HashMap "HashMap") in format itemClassname ([String](String "String")) → amount ([Number](Number "Number"))

### Examples

Example 1:
:   <private> _unitUniqueItems [=](a___b) uniqueUnitItems [<player>, 0, 2, 2, 2, <true>];
    <if> (_unitUniqueItems <getOrDefault> ["FirstAidKit", 0] [>](a_greater_b) 5) <then> { <hint> "I'm rich of FAK to give!"; };

Example 2:
:   <private> _unitUniqueItems [=](a___b) uniqueUnitItems [<cursorObject>];

### Additional Information

See also:
:   [getUnitLoadout](getUnitLoadout "getUnitLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=uniqueUnitItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=uniqueUnitItems&oldid=310366>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")