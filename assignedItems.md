From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Get array with assigned items. The resulting [Array](Array "Array") order is not guaranteed.
    To check availability of a particular slot item use [getSlotItemName](getSlotItemName "getSlotItemName").
    To return stored items see [items](items "items") and [itemsWithMagazines](itemsWithMagazines "itemsWithMagazines").

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   assignedItems unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   assignedItems [unit, allItems, includeBinocs]

Parameters:
:   unit: [Object](Object "Object") - soldier
:   allItems: [Boolean](Boolean "Boolean") - [true](true "true") to include all slot items, [false](false "false") exclude goggles and headgear
:   includeBinocs: [Boolean](Boolean "Boolean") - [true](true "true") to include binoculars (which is a weapon), [false](false "false") to exclude it

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   <hint> <str> assignedItems <player>;

### Additional Information

See also:
:   [getSlotItemName](getSlotItemName "getSlotItemName") [assignItem](assignItem "assignItem") [unassignItem](unassignItem "unassignItem") [linkItem](linkItem "linkItem") [unlinkItem](unlinkItem "unlinkItem") [addItem](addItem "addItem") [removeItem](removeItem "removeItem") [removeAllAssignedItems](removeAllAssignedItems "removeAllAssignedItems") [items](items "items") [itemsWithMagazines](itemsWithMagazines "itemsWithMagazines") [backpacks](backpacks "backpacks")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=assignedItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Druid](offline_stub "User:Druid") - [c](offline_stub "Special:Contributions/Druid")
:   Posted on Jun 18, 2013 - 14:26 (UTC)
:   Arma 3, version 0.70 - headgear and goggles are not present in returned array now.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 22, 2013 - 17:52 (UTC)
:   For head gear use [headgear](headgear "headgear"), [addHeadgear](addHeadgear "addHeadgear") and [removeHeadgear](removeHeadgear "removeHeadgear"). For goggles use [goggles](goggles "goggles"), [addGoggles](addGoggles "addGoggles") and [removeGoggles](removeGoggles "removeGoggles")

Retrieved from "<https://community.bistudio.com/wiki?title=assignedItems&oldid=378170>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")