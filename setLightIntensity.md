From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets intensity of light directly. [setLightBrightness](setLightBrightness "setLightBrightness") uses setLightIntensity internally, therefore avoid using [setLightBrightness](setLightBrightness "setLightBrightness") alltogether to avoid confusion

    ⓘ

    Intensity formula is as follows (IF SET VIA [setLightBrightness](setLightBrightness "setLightBrightness")):

    Intensity [=](a___b) Brightness [^](a___b) 2 [*](a___b) 2500;

    Test code

    [4096, 4096, 10] <spawn> {
    <private> _brightness [=](a___b) 1;
    <private> _intensity [=](a___b) _brightness [^](a___b) 2 [*](a___b) 2500;
    <private> _obj [=](a___b) "Sign_Sphere10cm_F" <createVehicleLocal> [_this](Magic_Variables#this);
    <private> _light [=](a___b) "#lightpoint" <createVehicleLocal> [_this](Magic_Variables#this);
    _light <setLightDayLight> <true>;
    _light <setLightAmbient> [1, 1, 1];
    _light <setLightColor> [1, 1, 1];
    _light <setLightBrightness> _brightness;
    <sleep> 0.2;
    _brightness [=](a___b) <getLightingAt> _obj <select> 3;
    _light setLightIntensity _intensity;
    <sleep> 0.2;
    _intensity [=](a___b) <getLightingAt> _obj <select> 3;
    <systemChat> <format> ["%1 (%2, %3)", _brightness [==](a____b) _intensity, _brightness, _intensity];
    <deleteVehicle> _light;
    <deleteVehicle> _obj;
    };

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   light setLightIntensity value

Parameters:
:   light: [Object](Object "Object")
:   value: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myLight setLightIntensity 4;

### Additional Information

See also:
:   [setLightAmbient](setLightAmbient "setLightAmbient") [setLightColor](setLightColor "setLightColor") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightBrightness](setLightBrightness "setLightBrightness") [setLightAttenuation](setLightAttenuation "setLightAttenuation") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightDayLight](setLightDayLight "setLightDayLight") [getLightInfo](getLightInfo "getLightInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setLightIntensity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 24, 2014 - 23:37 (UTC)
:   In Arma 3 ver1.14 setLightIntensity will overwrite the previous effect processed by [setLightBrightness](setLightBrightness "setLightBrightness") on the same light source, vice versa. And both of them currently play the same role on brightness, for example:

    _light setLightIntensity 3000;
    // same as
    _light <setLightBrightness> 1;

Retrieved from "<https://community.bistudio.com/wiki?title=setLightIntensity&oldid=376690>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")