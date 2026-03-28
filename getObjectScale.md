From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Returns the render scale of an object relative to the original model.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getObjectScale object

Parameters:
:   object: [Object](Object "Object") - object to return scale of. Can also be a [terrain object](nearestTerrainObjects "nearestTerrainObjects").

Return Value:
:   [Number](Number "Number") - scale relative to the original model

### Examples

Example 1:
:   <private> _objectScale [=](a___b) getObjectScale MyObject;
    <if> (_objectScale [==](a____b) 1) <exitWith> { <systemChat> "Original scale"; };
    <if> (_objectScale [>](a_greater_b) 1) <then>
    {
    <systemChat> "Scaled up";
    }
    <else>
    {
    <systemChat> "Scaled down";
    };

### Additional Information

See also:
:   [setObjectScale](setObjectScale "setObjectScale")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getObjectScale&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jun 10, 2024 - 12:26 (UTC)
:   Some objects can be scaled by XYZ individually by the engine. Rope segments are one example, they only scale by Z and this command returns average of all dimensions giving no real picture of the scale. You can get real scale of each dimension with:

    [<vectorMagnitude> <vectorSideVisual> _seg, <vectorMagnitude> <vectorDirVisual> _seg, <vectorMagnitude> <vectorUpVisual> _seg]

    for rope segment it will be something like [1,1,1.54066]

Retrieved from "<https://community.bistudio.com/wiki?title=getObjectScale&oldid=364985>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")