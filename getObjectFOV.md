From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

Hover & click on the images for description

### Description

Description:
:   Returns Field of View of the given object in [radians](rad "rad"). Static objects return default value, which is 1.
    FOV of [objNull](objNull "objNull") is 0.
    Object FOV is indirectly connected with optics magnification or player view zoom, the narrower the angle the greater the zoom.

    ⓘ

    The FOV returned by this command doesn't change if user has custom FOV set in profile. Use it in combination with [getResolution](getResolution "getResolution") to adjust for the difference if required.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getObjectFOV object

Parameters:
:   object: [Object](Object "Object") - for units it queries unit weapon optics/zoom, for vehicles - vehicle optics/zoom

Return Value:
:   [Number](Number "Number") - FOV in [radians](rad "rad")

### Examples

Example 1:
:   <private> _objFOV [=](a___b) getObjectFOV <player>;

Example 2:
:   <private> _objFOVinDegrees [=](a___b) <deg> getObjectFOV <cursorObject>;

Example 3:
:   Perceived distance to an object:

    <private> _vdist [=](a___b) (<player> <distance> _obj) [*](a___b) (getObjectFOV <player> [/](a___b) 0.75);

### Additional Information

See also:
:   [getObjectType](getObjectType "getObjectType") [getResolution](getResolution "getResolution")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getObjectFOV&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getObjectFOV&oldid=309149>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")