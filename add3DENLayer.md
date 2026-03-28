From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Adds an editing layer in [Eden Editor](offline_stub "Category:Eden Editor").

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   parentLayerID add3DENLayer name

Parameters:
:   parentLayerID : [Number](Number "Number") - ID of the parent layer. No layer will be created when the ID does not point to a layer. Use -1 to create the layer to root.
:   name: [String](String "String") - layer display name

Return Value:
:   [Number](Number "Number") - layer ID

### Examples

Example 1:
:   _myLayer [=](a___b) -1 add3DENLayer "Enemy Base";
    _myLayerFort [=](a___b) _myLayer add3DENLayer "Fortifications";
    _myLayerPatrol [=](a___b) _myLayer add3DENLayer "Patrols";

### Additional Information

See also:
:   [remove3DENLayer](remove3DENLayer "remove3DENLayer") [set3DENLayer](set3DENLayer "set3DENLayer") [get3DENLayerEntities](get3DENLayerEntities "get3DENLayerEntities")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=add3DENLayer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Apr 04, 2023 - 17:28 (UTC)
:   To get the list of all 3DEN layers, use [all3DENEntities](all3DENEntities "all3DENEntities").

Retrieved from "<https://community.bistudio.com/wiki?title=add3DENLayer&oldid=369092>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")