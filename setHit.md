From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   | [Event Handler](offline_stub "Category:Event Handlers") | Triggered |
    | --- | --- |
    | Hit | Unchecked |
    | HandleDamage | Unchecked |
    | Killed | Checked |
    | MPKilled | Checked |

    Set damage on a part of an object.

    ⓘ

    Some part names are in Czech; see the [translation table](ArmA__Armed_Assault__Selection_Translations "ArmA: Armed Assault: Selection Translations").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setHit [part, damage, useEffects, killer, instigator, breakRotor]

Parameters:
:   object: [Object](Object "Object") - [local](local "local") object
:   part: [String](String "String") - name of the part ([selection](Named_Selection "Named Selection") name)
:   damage: [Number](Number "Number") - damage value ranging 0..1, 0 being fully functional, 1 being destroyed

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
:   useEffects: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to skip destruction effects

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   killer: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the entity that caused the damage. If the damage leads to the death of the unit, the killer will be used as the object that caused the kill.

    * it can be used to show "killed by player" in debriefing statistics and kill messages in the chat (if death messages are enabled).
    * it will alter the killer's [rating](rating "rating") as if the killer directly killed the unit.
    * it will be listed as _killer parameter in the [Killed](Arma_3__Event_Handlers#Killed "Arma 3: Event Handlers") event handler.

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
:   <vehicle> <player> setHit ["motor", 1];

Example 2:
:   <vehicle> <player> setHit ["mala vrtule", 0.95];

Example 3:
:   <if> (<local> _heli) <then>
    {
    _heli setHit ["velka vrtule", 0];
    }
    <else>
    {
    <hint> ("Vehicle " [+](_) <str> _heli [+](_) " must be local to this machine to do that!");
    };

### Additional Information

See also:
:   [getHit](getHit "getHit") [getHitPointDamage](getHitPointDamage "getHitPointDamage") [setHitPointDamage](setHitPointDamage "setHitPointDamage") [damage](damage "damage") [setDamage](setDamage "setDamage") [setFuel](setFuel "setFuel") [setAmmo](setAmmo "setAmmo") [getHitIndex](getHitIndex "getHitIndex") [setHitIndex](setHitIndex "setHitIndex") [forceHitPointsDamageSync](forceHitPointsDamageSync "forceHitPointsDamageSync")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setHit&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Deadfast](offline_stub "User:Deadfast") - [c](offline_stub "Special:Contributions/Deadfast")
:   Posted on Aug 24, 2009 - 11:09 (UTC)
:   [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

    Damaging specific parts of the vehicle will not update its overall [damage](damage "damage") value (as of v1.03):

    <player> setHit ["hands", 0.9];
    <hint> <str> (<damage> <player>); // will return 0

[DenV](offline_stub "User:DenV") - [c](offline_stub "Special:Contributions/DenV")
:   Posted on Mar 29, 2011 - 14:25 (UTC)
:   Direct use of the names of sections of the model is likely a bad practice, and will not work on some addons.
    So instead:

    _MH60S setHit ["elektronika", _hit];

    should be used:

    _MH60S setHit [<getText> (<configFile> [>>](config_greater_greater_name) "cfgVehicles" [>>](config_greater_greater_name) "MH60S" [>>](config_greater_greater_name) "HitPoints" [>>](config_greater_greater_name) "HitAvionics" [>>](config_greater_greater_name) "name"), _hit];

Retrieved from "<https://community.bistudio.com/wiki?title=setHit&oldid=369851>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")