From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Unassigns and deletes all linked items from inventory.
    The commands operates on [assignedItems](assignedItems "assignedItems") array, which does not include goggles or headgear but includes binoculars, which is a weapon.  
    Use [removeGoggles](removeGoggles "removeGoggles") and [removeHeadgear](removeHeadgear "removeHeadgear") for those.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   removeAllAssignedItems unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   removeAllAssignedItems [unit, allItems, includeBinocs]

Parameters:
:   unit: [Object](Object "Object") - soldier
:   allItems: [Boolean](Boolean "Boolean") - [true](true "true") to include all slot items, [false](false "false") exclude goggles and headgear
:   includeBinocs: [Boolean](Boolean "Boolean") - [true](true "true") to include binoculars (which is a weapon), [false](false "false") to exclude it

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   removeAllAssignedItems <player>;

### Additional Information

See also:
:   [assignedItems](assignedItems "assignedItems") [linkItem](linkItem "linkItem") [unlinkItem](unlinkItem "unlinkItem") [assignItem](assignItem "assignItem") [unassignItem](unassignItem "unassignItem") [addItem](addItem "addItem") [removeItem](removeItem "removeItem") [removeAllContainers](removeAllContainers "removeAllContainers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=removeAllAssignedItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=removeAllAssignedItems&oldid=352419>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")