From Bohemia Interactive Community

(Redirected from [enableGunLights Arma 2](index "enableGunLights Arma 2"))

![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/24px-A2_OA_Logo.png) Arma 2: Operation Arrowhead **to** ![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Toggles the target group's gun light(s).

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   target enableGunLights state

Parameters:
:   target: [Group](Group "Group") or [Object](Object "Object") - the group forced to use gun lights. If unit is supplied as argument, unit's group is used
:   state: [Boolean](Boolean "Boolean") - [true](true "true") to enable, [false](false "false") to disable

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _group enableGunLights <false>;

### Additional Information

See also:
:   [isFlashlightOn](isFlashlightOn "isFlashlightOn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableGunLights&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Toggles the target group's gun lights. [disableAI](disableAI "disableAI") "LIGHTS" will disable the use of gun lights.

    ⚠

    This command acts on each unit of the provided group or provided unit's group; there is no need to apply it on each unit.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   target enableGunLights mode

Parameters:
:   target: [Group](Group "Group") or [Object](Object "Object") - the group forced to use gun lights. If unit is supplied as argument, unit's group is used
:   mode: [String](String "String") - can be:

    * "Auto" - Depends on combat mode
    * "ForceOn" - Always on
    * "ForceOff" - Always off

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _groupA enableGunLights "Auto";

Example 2:
:   _unit1 enableGunLights "ForceOff"; // sets _unit1's GROUP behaviour to not use gun lights

### Additional Information

See also:
:   [isFlashlightOn](isFlashlightOn "isFlashlightOn") [enableIRLasers](enableIRLasers "enableIRLasers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableGunLights&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=enableGunLights&oldid=351992>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")