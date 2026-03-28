From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set brightness of light. Does nothing for light reflector, for light point the formula is [setLightIntensity](setLightIntensity "setLightIntensity") ((brightness * 50) ^ 2)

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is outdated. Use [setLightIntensity](setLightIntensity "setLightIntensity") instead.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   light setLightBrightness brightness

Parameters:
:   light: [Object](Object "Object")
:   brightness: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myLight setLightBrightness 2;

### Additional Information

See also:
:   [setLightIntensity](setLightIntensity "setLightIntensity") [setLightAmbient](setLightAmbient "setLightAmbient") [setLightColor](setLightColor "setLightColor") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightAttenuation](setLightAttenuation "setLightAttenuation") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightDayLight](setLightDayLight "setLightDayLight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setLightBrightness&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Feersum](offline_stub "User:Feersum") - [c](offline_stub "Special:Contributions/Feersum")
:   Posted on Dec 01, 2006 - 16:42 (UTC)
:   Light can be created with command [createVehicleLocal](createVehicleLocal "createVehicleLocal") with special vehicle class "#lightpoint"  
    for example:

    _light [=](a___b) "#lightpoint" <createVehicleLocal> _posAGL;
    _light setLightBrightness 1.0;
    _light <setLightAmbient> [0.0, 1.0, 0.0];
    _light <setLightColor> [0.0, 1.0, 0.0];
    _light <lightAttachObject> [_object, [0,0,0]];

Retrieved from "<https://community.bistudio.com/wiki?title=setLightBrightness&oldid=376672>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")