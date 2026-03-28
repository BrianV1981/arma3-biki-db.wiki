From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")

Hover & click on the images for description

### Description

Description:
:   Checks if given object can be stored into soldier's uniform.

    ⚠

    Avoid passing an empty string "" to this command as it will create a warning dialog:

    [![Warning Message: Bad vehicle type](/wikidata/images/a/a5/a3_warning_badvehicletype.jpg)](offline_stub "Warning Message: Bad vehicle type")

    This message will show once per mission restart.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unit canAddItemToUniform item

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Alternative Syntax

Syntax:
:   unit canAddItemToUniform [item, count, ignoreSoldierMaxLoad]

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")
:   count: [Number](Number "Number")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   ignoreSoldierMaxLoad: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to ignore 'soldierMaxLoad' param, container [maxLoad](maxLoad "maxLoad") is still counted.

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _item [=](a___b) "HandGrenade";
    _fits [=](a___b) <player> canAddItemToUniform _item;
    <if> (_fits) <then>
    {
    <player> <addItemToUniform> _item;
    }
    <else>
    {
    <hint> "no room!";
    };

### Additional Information

See also:
:   [canAdd](canAdd "canAdd") [canAddItemToBackpack](canAddItemToBackpack "canAddItemToBackpack") [canAddItemToVest](canAddItemToVest "canAddItemToVest")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=canAddItemToUniform&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=canAddItemToUniform&oldid=376946>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")