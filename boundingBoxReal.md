From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![Boundingbox.jpg](/wikidata/images/thumb/8/83/Boundingbox.jpg/200px-Boundingbox.jpg)](offline_stub)

    Returns a raw bounding box of given object in model coordinates space. This command is similar to [boundingBox](boundingBox "boundingBox") but gives more precise measurements.  
    The alternative syntax allows to specify clipping type to be used, which in some cases could make the result even more precise.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax 1

Syntax:
:   boundingBoxReal object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [PositionRelative](Position#PositionRelative "Position") - the extreme points of the model, as well as (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")) bounding box sphere radius, to format [[xmin, ymin, zmin], [xmax, ymax, zmax], boundingSphereRadius]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

### Syntax 2

Syntax:
:   clippingType boundingBoxReal object

Parameters:
:   clippingType: [Number](Number "Number") - can be one of:

    * 0 - ClipVisual (can significantly reduce bounding box's size on buildings)
    * 1 - ClipShadow
    * 2 - ClipGeometry
    * 3 - ClipGeneral (same type that is used in the main syntax)
:   object: [Object](Object "Object")

Return Value:
:   [PositionRelative](Position#PositionRelative "Position") - the extreme points of the model, as well as bounding box sphere radius, to format [[xmin, ymin, zmin], [xmax, ymax, zmax], boundingSphereRadius]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Syntax 3

Syntax:
:   boundingBoxReal [object, LOD]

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
:   [PositionRelative](Position#PositionRelative "Position") - the extreme points of the model, as well as bounding box sphere radius, to format [[xmin, ymin, zmin], [xmax, ymax, zmax], boundingSphereRadius]

### Examples

Example 1:
:   <private> _bbr [=](a___b) boundingBoxReal <vehicle> <player>;
    <private> _p1 [=](a___b) _bbr <select> 0;
    <private> _p2 [=](a___b) _bbr <select> 1;
    <private> _maxWidth [=](a___b) <abs> ((_p2 <select> 0) <-> (_p1 <select> 0));
    <private> _maxLength [=](a___b) <abs> ((_p2 <select> 1) <-> (_p1 <select> 1));
    <private> _maxHeight [=](a___b) <abs> ((_p2 <select> 2) <-> (_p1 <select> 2));

Example 2:
:   <hint> <str> (0 boundingBoxReal <cursorObject>);

### Additional Information

See also:
:   [boundingBox](boundingBox "boundingBox") [sizeOf](sizeOf "sizeOf") [boundingCenter](boundingCenter "boundingCenter")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=boundingBoxReal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=boundingBoxReal&oldid=377832>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")