From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the #lightreflector's cone params.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   lightReflector setLightConePars [outerAngle, innerAngle, fadeCoef]

Parameters:
:   lightReflector: [Object](Object "Object") - object of class #lightreflector
:   outerAngle: [Number](Number "Number")
:   innerAngle: [Number](Number "Number")
:   fadeCoef: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _light setLightConePars [90, 45, 1];

### Additional Information

See also:
:   [setLightColor](setLightColor "setLightColor") [setLightAmbient](setLightAmbient "setLightAmbient") [setLightBrightness](setLightBrightness "setLightBrightness") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightIntensity](setLightIntensity "setLightIntensity") [setLightAttenuation](setLightAttenuation "setLightAttenuation") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightDayLight](setLightDayLight "setLightDayLight") [setLightIR](setLightIR "setLightIR")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setLightConePars&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Jul 20, 2022 - 07:26 (UTC)
:   Responds to [setLightIntensity](setLightIntensity "setLightIntensity"), **not** [setLightBrightness](setLightBrightness "setLightBrightness"):

    <private> _light [=](a___b) "#lightreflector" <createVehicleLocal> (<player> <modelToWorld> [0, 0.5, 0]);
    _light <setLightIntensity> 3000;
    _light <setLightAmbient> [0, 1, 0];
    _light <setLightColor> [0, 1, 0];
    _light setLightConePars [45, 10, 1];

Retrieved from "<https://community.bistudio.com/wiki?title=setLightConePars&oldid=376693>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")