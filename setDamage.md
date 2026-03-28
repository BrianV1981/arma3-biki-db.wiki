From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version")[?](offline_stub "Category:Introduced with Operation Flashpoint version (page does not exist)")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   | [Event Handler](offline_stub "Category:Event Handlers") | Triggered |
    | --- | --- |
    | Hit | Unchecked |
    | HandleDamage | Unchecked |
    | Killed | Checked |
    | MPKilled | Checked |

    Sets the damage (or lack thereof) of an object/unit. The alternative syntax allows to skip destruction effects for vehicles and buildings and set a tree/pole/wall fall direction (away from *killer*).

Alias:
:   [setDammage](setDammage "setDammage")

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setDamage damage

Parameters:
:   object: [Object](Object "Object")
:   damage: [Number](Number "Number") - range 0..1, 0 = pristine/healthy condition, 1 = entirely destroyed/killed

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Alternative Syntax

Syntax:
:   object setDamage [damage, useEffects, killer, instigator, allowResurrection]

Parameters:
:   object: [Object](Object "Object")
:   damage: [Number](Number "Number") - range 0..1, 0 = pristine/healthy condition, 1 = entirely destroyed/killed
:   useEffects: [Boolean](Boolean "Boolean") (Optional, default [true](true "true")) - [false](false "false") to skip destruction effects

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
:   [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting") killer: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the entity that caused the damage (can be anything). If the damage leads to the death of the unit, the killer will be used as the object that caused the kill.

    * it can be used to show "killed by player" in debriefing statistics and kill messages in the chat (if death messages are enabled).
    * it will alter the killer's [rating](rating "rating") as if the killer directly killed the unit
    * it will be listed as _killer parameter in the [Killed](Arma_3__Event_Handlers#Killed "Arma 3: Event Handlers") event handler
    * it influences a tree/pole/wall fall direction (it will fall *away* from *killer*)
    * *killer* is ignored if setDamage is called on a player client machine unless *object* is one of these three entity types - see [Example 3](#Example_3)
    * MP restricted similar to [setShotParents](setShotParents "setShotParents"), will be ignored unless executed on the server or headless client in MP

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
:   [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting") instigator: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) the person that instigated the damage.

    * if a tank is a killer, the tank gunner that pulled the trigger is instigator
    * it will be listed as _instigator parameter in the [Killed](Arma_3__Event_Handlers#Killed "Arma 3: Event Handlers") event handler
    * MP restricted similar to [setShotParents](setShotParents "setShotParents"), will be ignored unless executed on the server or headless client in MP
      + the above MP restriction does not apply to trees, poles and walls

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
:   allowResurrection: [Boolean](Boolean "Boolean") - (Optional, default false) - Will re-set [alive](alive "alive") state of previously dead object.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier1 setDamage 1;

Example 2:
:   _house1 setDamage [1, <false>];

Example 3:
:   // executed on a client
    _remoteVehicle setDamage [1, <true>, <player>]; // killer (here, player) is not considered if the command is not called on the server
    // the vehicle still gets destroyed
    _tree setDamage [1, <true>, <player>]; // the tree is destroyed and falls away from the player
    _pole setDamage [1, <true>, <player>]; // these three cases are the only ones where *killer* is considered
    _wall setDamage [1, <true>, <player>]; // when setDamage is called on a non-server machine (neither server or headless client)

### Additional Information

See also:
:   [setVehicleArmor](setVehicleArmor "setVehicleArmor") [damage](damage "damage") [setHit](setHit "setHit") [getHit](getHit "getHit") [getHitIndex](getHitIndex "getHitIndex") [setHitIndex](setHitIndex "setHitIndex") [getHitPointDamage](getHitPointDamage "getHitPointDamage") [setHitPointDamage](setHitPointDamage "setHitPointDamage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setDamage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Fragorl](offline_stub "User:Fragorl") - [c](offline_stub "Special:Contributions/Fragorl")
:   Posted on Apr 17, 2006 - 07:36 (UTC)
:   [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

    In **Operation Flashpoint**, setting a unit's damage to a negative value will set it is health to full, but impair their aim.

[KamikazeXeX](offline_stub "User:KamikazeXeX") - [c](offline_stub "Special:Contributions/KamikazeXeX")
:   Posted on May 29, 2015 - 11:23 (UTC)
:   Using this possible overrides individual hit damages such as [setHitPointDamage](setHitPointDamage "setHitPointDamage") ["HitHead", _value]; if you're having issues try setting hitdamage *after* setdamage.

[Sarogahtyp](offline_stub "User:Sarogahtyp") - [c](offline_stub "Special:Contributions/Sarogahtyp")
:   Posted on Jun 24, 2021 - 10:31 (UTC)
:   You are able to repair buildings with this command if you just store the original object and use setDamage on this and not on the wreck which is shown after the building was destroyed. This works in debug console when pointing a house:

    0 <spawn>
    {
    <private> _house [=](a___b) <cursorObject>;
    _house setDamage 1;
    <sleep> 5;
    _house setDamage 0;
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setDamage&oldid=376278>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version](offline_stub "Category:Introduced with Operation Flashpoint version (page does not exist)")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Version1 needed](offline_stub "Category:Maintenance/RV/Version1 needed")