From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns a list of named properties on Geometry LOD.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   namedProperties object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") of [Strings](String "String"), in format: [[namedProperty1, propertyValue1], [namedProperty2, propertyValue2], ...]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   object namedProperties [LOD]

Parameters:
:   object: [Object](Object "Object")
:   LOD: [String](String "String") or [Number](Number "Number") - can be one of:

    * "Memory"
    * "Geometry"
    * "FireGeometry"
    * "LandContact"
    * "HitPoints"
    * "ViewGeometry"

    When [Number](Number "Number") is used, command searches for a LOD with the similar [LOD resolution](LOD_resolutions "LOD resolutions")

Return Value:
:   [HashMap](HashMap "HashMap")

### Examples

Example 1:
:   <private> _properties [=](a___b) namedProperties _object; // [["sbsource","shadowvolume"],["prefershadowvolume","1"],["reversed","1"],["buoyancy","1"]]

Example 2:
:   <private> _namedProperties [=](a___b) <cursorObject> namedProperties ["FireGeometry"];

### Additional Information

See also:
:   [selectionNames](selectionNames "selectionNames") [animationNames](animationNames "animationNames") [Arma 3: Named Properties](Arma_3__Named_Properties "Arma 3: Named Properties") [allLODs](allLODs "allLODs")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=namedProperties&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=namedProperties&oldid=338564>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")