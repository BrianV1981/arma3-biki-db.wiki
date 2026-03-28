From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the current level of damage for a specific Hit Point. All hit points can be obtained with [getAllHitPointsDamage](getAllHitPointsDamage "getAllHitPointsDamage") command.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle setHitIndex [hitPartIndex, damage, useEffects, killer, instigator, breakRotor]

Parameters:
:   vehicle : [Object](Object "Object") - vehicle to be damaged
:   hitPartIndex: [Number](Number "Number") - hit part index of the Hit Point
:   damage: [Number](Number "Number") in range 0..1 - level of damage, 0 = no damage, 1 = full damage

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
:   useEffects: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to skip destruction effects

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   killer: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the entity that caused the damage. If the damage leads to the death of the unit, the killer will be used as the object that caused the kill.   

    * It can be used to show "killed by player" in debriefing statistics and kill messages in the chat (if death messages are enabled).
    * It will alter the killer's [rating](rating "rating") as if the killer directly killed the unit.
    * It will be listed as _killer parameter in the [Killed](Arma_3__Event_Handlers#Killed "Arma 3: Event Handlers") event handler.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
:   instigator: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the person that instigated the damage.

    * if a tank is a killer, the tank gunner that pulled the trigger is instigator
    * it will be listed as _instigator parameter in the [Killed](Arma_3__Event_Handlers#Killed "Arma 3: Event Handlers") event handler.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   breakRotor: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if the hitpoint is rotor on a helicopter, [true](true "true") will break the rotor as well as play corresponding sound if 'useEffects' is also [true](true "true").

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> setHitIndex [1, 1];

Example 2:
:   <player> setHitIndex [7, 0.5];

### Additional Information

See also:
:   [getAllHitPointsDamage](getAllHitPointsDamage "getAllHitPointsDamage") [getHitIndex](getHitIndex "getHitIndex") [getHitPointDamage](getHitPointDamage "getHitPointDamage") [setHitPointDamage](setHitPointDamage "setHitPointDamage") [setHit](setHit "setHit") [getHit](getHit "getHit") [setDamage](setDamage "setDamage") [damage](damage "damage") [forceHitPointsDamageSync](forceHitPointsDamageSync "forceHitPointsDamageSync")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setHitIndex&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setHitIndex&oldid=377888>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")