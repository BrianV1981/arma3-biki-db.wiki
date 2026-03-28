From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Unassign and delete existing item from its assigned slot. If item does not exist or is not in the assigned slot, command simply fails. See also [unassignItem](unassignItem "unassignItem").

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unit unlinkItem item

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   bluforUnit unlinkItem "NVGoggles";
    opforUnit unlinkItem "NVGoggles_OPFOR";
    independentUnit unlinkItem "NVGoggles_INDEP";

### Additional Information

See also:
:   [linkItem](linkItem "linkItem") [addItem](addItem "addItem") [assignItem](assignItem "assignItem") [removeItem](removeItem "removeItem") [unassignItem](unassignItem "unassignItem") [assignedItems](assignedItems "assignedItems") [removeAllAssignedItems](removeAllAssignedItems "removeAllAssignedItems")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=unlinkItem&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2018-10-15 - 14:46 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   With this command you can also unlink [vest](vest "vest"), [uniform](uniform "uniform") and [headgear](headgear "headgear")

Retrieved from "<https://community.bistudio.com/wiki?title=unlinkItem&oldid=369129>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")