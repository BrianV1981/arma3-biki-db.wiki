From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets custom eye accommodation camera aperture.

    ⓘ

    If HDR is enabled, when setAperture value is used it also forces [setApertureNew](setApertureNew "setApertureNew") to the following values: [value, value, value, 1].
    Execute [setApertureNew](setApertureNew "setApertureNew") after setAperture to override this default mechanic.

    ⚠

    The aperture is set to default by the engine at the mission start. If you set it before the mission started it will reset like it never happened.
    Make sure you set it at the right time (see [Example 2](#Example_2)).

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")[Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   setAperture aperture

Parameters:
:   aperture: [Number](Number "Number") - aperture value; a value <= 0 will set the aperture automatically. Maximum value which has an effect seems to be 100.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   setAperture 0.3;

Example 2:
:   0 <spawn> { <sleep> 0.1; setAperture 100 };

### Additional Information

See also:
:   [setApertureNew](setApertureNew "setApertureNew") [apertureParams](apertureParams "apertureParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setAperture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Namikaze](offline_stub "User:Namikaze") - [c](offline_stub "Special:Contributions/Namikaze")
:   Posted on Mar 17, 2009 - 19:43 (UTC)
:   The aperture value to simulate typical daylight (outdoor) conditions is 50. The aperture value to simulate typical daylight (indoor) conditions is 30.
    Setting the value to less than 20 will result in a very bright scene, suitable for night conditions.
    The closer the number is to 0, the more light will be let into the lens, to carry on the aperture metaphor.
    Different lighting/weather conditions can change the actual indoor and outdoor aperture values. Experiment and test to be sure.

Retrieved from "<https://community.bistudio.com/wiki?title=setAperture&oldid=340862>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")