From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Returns array of all containers (uniforms, vests, backpacks) stored in given crate or vehicle. Used for accessing containers content stored in ammo box or ground holder.

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   everyContainer object

Parameters:
:   object: [Object](Object "Object") - vehicle or ammo box

Return Value:
:   [Array](Array "Array")

### Examples

Example 1:
:   everyContainer <cursorTarget>;
    /*
    returns e.g
    [
    ["V_PlateCarrier1_rgr",2bc06b00# 163955: dummyweapon.p3d],
    ["U_B_CombatUniform_mcam",2bc07900# 163954: dummyweapon.p3d]
    ]
    */

### Additional Information

See also:
:   [everyBackpack](everyBackpack "everyBackpack") [uniformContainer](uniformContainer "uniformContainer") [vestContainer](vestContainer "vestContainer") [backpackContainer](backpackContainer "backpackContainer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=everyContainer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Yuval](offline_stub "User:Yuval (page does not exist)") - [c](offline_stub "Special:Contributions/Yuval")
:   Posted on Jul 20, 2017 - 12:07 (UTC)
:   The returned array is in the following format:

    [
    [containerClassname1, containerObject1],
    [containerClassname2, containerObject2],
    // ...
    [containerClassnameN, containerObjectN]
    ]

    Please do note that [typeOf](typeOf "typeOf") containerObjectN **does not** return containerClassnameN but rather the containerClass configured in config (usually "supplyN")

Retrieved from "<https://community.bistudio.com/wiki?title=everyContainer&oldid=330758>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")