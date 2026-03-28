From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   Returns various properties for the given #lightpoint or #lightreflector. ConePars and VolumeShapePars are exclusive properties of #lightreflector only.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getLightInfo light

Parameters:
:   light: [Object](Object "Object") - #lightpoint or #lightreflector

Return Value:
:   [Array](Array "Array") with [intensity, diffuseColor, ambientColor, dayLight, IR, useFlare, flareSize, flareMaxDistance, attenuationPars, attachedToPars, conePars, volumeShapePars]

    * 0 - intensity: [Number](Number "Number") - getter for [setLightIntensity](setLightIntensity "setLightIntensity") ([setLightBrightness](setLightBrightness "setLightBrightness") also sets intensity in a weird way, but it is also obsolete)
    * 1 - diffuseColor: [Color](Color "Color") - getter for [setLightColor](setLightColor "setLightColor")
    * 2 - ambientColor: [Color](Color "Color") - getter for [setLightAmbient](setLightAmbient "setLightAmbient")
    * 3 - dayLight: [Boolean](Boolean "Boolean") - getter for [setLightDayLight](setLightDayLight "setLightDayLight")
    * 4 - IR: [Boolean](Boolean "Boolean") - getter for [setLightIR](setLightIR "setLightIR")
    * 5 - useFlare: [Boolean](Boolean "Boolean") - getter for [setLightUseFlare](setLightUseFlare "setLightUseFlare")
    * 6 - flareSize: [Number](Number "Number") - getter for [setLightFlareSize](setLightFlareSize "setLightFlareSize")
    * 7 - flareMaxDistance: [Number](Number "Number") - getter for [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance")
    * 8 - attenuationPars: [Array](Array "Array") - getter for [setLightAttenuation](setLightAttenuation "setLightAttenuation")
    * 9 - attachedToPars: [Array](Array "Array") - getter for [lightAttachObject](lightAttachObject "lightAttachObject"), [lightDetachObject](lightDetachObject "lightDetachObject")
    * 10 - conePars: [Array](Array "Array") - getter for [setLightConePars](setLightConePars "setLightConePars")
    * 11 - volumeShapePars: [Array](Array "Array") - getter for [setLightVolumeShape](setLightVolumeShape "setLightVolumeShape")

### Alternative Syntax

Syntax:
:   light getLightInfo index

Parameters:
:   light: [Object](Object "Object") - #lightpoint or #lightreflector
:   index: [Number](Number "Number") - property index (see main syntax, for example 0 for light intensity)

Return Value:
:   [Anything](Anything "Anything") - depends on the requested property, or [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _lightInfo [=](a___b) getLightInfo light1;

Example 2:
:   <private> _lightIntensity [=](a___b) light1 getLightInfo 0;

### Additional Information

See also:
:   [setLightIntensity](setLightIntensity "setLightIntensity") [setLightColor](setLightColor "setLightColor") [setLightAmbient](setLightAmbient "setLightAmbient") [setLightDayLight](setLightDayLight "setLightDayLight") [setLightIR](setLightIR "setLightIR") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightAttenuation](setLightAttenuation "setLightAttenuation") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightConePars](setLightConePars "setLightConePars") [getUnitFreefallInfo](getUnitFreefallInfo "getUnitFreefallInfo") [setLightConePars](setLightConePars "setLightConePars") [getEntityInfo](getEntityInfo "getEntityInfo") [getModelInfo](getModelInfo "getModelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getLightInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getLightInfo&oldid=377685>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")