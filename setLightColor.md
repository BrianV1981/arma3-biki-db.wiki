From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set diffuse color of light. Illuminates surfaces that are facing the light.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   light setLightColor [r, g, b]

Parameters:
:   light: [Object](Object "Object")
:   r: [Number](Number "Number") - red value in range 0..1
:   g: [Number](Number "Number") - green value in range 0..1
:   b: [Number](Number "Number") - blue value in range 0..1

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myLight setLightColor [0.5,0,0]; // produces red

### Additional Information

See also:
:   [setLightAmbient](setLightAmbient "setLightAmbient") [setLightBrightness](setLightBrightness "setLightBrightness") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightIntensity](setLightIntensity "setLightIntensity") [setLightAttenuation](setLightAttenuation "setLightAttenuation") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightDayLight](setLightDayLight "setLightDayLight") [setLightIR](setLightIR "setLightIR")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setLightColor&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Feersum](offline_stub "User:Feersum") - [c](offline_stub "Special:Contributions/Feersum")
:   Posted on Dec 01, 2006 - 16:42 (UTC)
:   Light can be created with command [createVehicleLocal](createVehicleLocal "createVehicleLocal") with special vehicle class "#lightpoint"  
    for example:

    _light [=](a___b) "#lightpoint" <createVehicleLocal> pos;
    _light <setLightBrightness> 1.0;
    _light <setLightAmbient> [0.0, 1.0, 0.0];
    _light setLightColor [0.0, 1.0, 0.0];
    _light <lightAttachObject> [_object, [0,0,0]];

[ColonelSandersLite](offline_stub "User:ColonelSandersLite") - [c](offline_stub "Special:Contributions/ColonelSandersLite")
:   Posted on Aug 17, 2017 - 07:15 (UTC)
:   To clarify:

    * [setLightAmbient](setLightAmbient "setLightAmbient") - Terrain and surrounding objects are bathed in this colour.
    * setLightColor - Controls the "haze" seen around the lightsource (ex flares).

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 24, 2014 - 23:58 (UTC)
:   1. In Arma 3 ver 1.14 setLightColor will also change the color of the flare when [setLightUseFlare](setLightUseFlare "setLightUseFlare"), [setLightFlareSize](setLightFlareSize "setLightFlareSize") and [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") were used on the same light source. For example:

    _light <setLightUseFlare> <true>;
    _light <setLightFlareSize> 2;
    _light <setLightFlareMaxDistance> 60;
    _light setLightColor [1, 1, 1];

      
    2. When both [setLightAmbient](setLightAmbient "setLightAmbient") and setLightColor are [0,0,0], there won’t be any visual presentation on the light source.

Retrieved from "<https://community.bistudio.com/wiki?title=setLightColor&oldid=309010>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")