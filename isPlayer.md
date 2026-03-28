From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Checks if given person is a [player](player "player"). Returns [true](true "true") for headless clients as well.

    ⓘ

    Prior to Arma 3 v2.02, in some cases the identity of certain player units could fail to propagate to other clients and the server, which caused isPlayer and [getPlayerUID](getPlayerUID "getPlayerUID") to incorrectly return [false](false "false") and "" respectively, where the affected units were [not](not "not") [local](local "local"). See [this GitHub bug report](https://github.com/michail-nikolaev/task-force-arma-3-radio/issues/1096) for more info. Remain vigilant toward potential false negatives.

    ⚠

    When used on vehicles, this command will return [true](true "true") if [effectiveCommander](effectiveCommander "effectiveCommander") of the vehicle is player. Just because it returns [true](true "true") does not automatically mean we have a [player](player "player") unit. Unlike main syntax, alternative syntax always returns [false](false "false") when used on vehicles, even if they're controlled by a player.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   isPlayer unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Alternative Syntax

Syntax:
:   isPlayer [person]

Parameters:
:   person: [Object](Object "Object") - dead or alive unit

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if is/was player **and** the identity still exists on the (dead) body

### Examples

Example 1:
:   <if> (isPlayer _Soldier1) <then>
    {
    _soldier1 <setDamage> 1;
    };

Example 2:
:   _playerCount [=](a___b) { isPlayer [_x](Magic_Variables#x) } <count> <playableUnits>;

Example 3:
:   <private> _wasPlayer [=](a___b) isPlayer [_deadBody]; // returns true if _deadBody's identity still exists and was controlled by a player

### Additional Information

See also:
:   [player](player "player") [playableSlotsNumber](playableSlotsNumber "playableSlotsNumber") [playableUnits](playableUnits "playableUnits") [playersNumber](playersNumber "playersNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isPlayer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Aug 01, 2006 - 00:00 (UTC)
:   This is not the same as testing object == [player](player "player"), because in MP it tests for any player, not only for the local one. If object is a vehicle, the test is done for the vehicle commander.

Retrieved from "<https://community.bistudio.com/wiki?title=isPlayer&oldid=363376>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")