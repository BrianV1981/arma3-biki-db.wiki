From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns true if the vehicle has its laser turned on. Not to be confused with [isIRLaserOn](isIRLaserOn "isIRLaserOn") which is for units. Main syntax is for primary gunner turret.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   isLaserOn entity

Parameters:
:   entity: [Object](Object "Object") - unit or vehicle

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when laser is on, [false](false "false") otherwise

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

### Alternative Syntax

Syntax:
:   vehicle isLaserOn turret

Parameters:
:   vehicle: [Object](Object "Object") - transport
:   turret: [Turret Path](Turret_Path "Turret Path") - [-1] for driver turret

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when laser is on, [false](false "false") otherwise

### Examples

Example 1:
:   <if> (isLaserOn _vehicle) <then> { <hint> "target ready" };

### Additional Information

See also:
:   [laserTarget](laserTarget "laserTarget") [enableIRLasers](enableIRLasers "enableIRLasers") [isIRLaserOn](isIRLaserOn "isIRLaserOn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isLaserOn&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Dec 27, 2022 - 08:27 (UTC)
:   Does not mean there is actual laser object present. Returns laser designator weapon's toggle state. In other words isLaserOn can return <true> while [laserTarget](laserTarget "laserTarget") returns <NULL-object>, for example in case laser was turned on and unit left the vehicle, there would be no laser target entity anymore, while designator is still turned on.

Retrieved from "<https://community.bistudio.com/wiki?title=isLaserOn&oldid=377491>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")