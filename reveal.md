From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Reveals a target to a [group](group "group"). If *toWhom* is a unit, unit's group is considered. If *toWhom* is a vehicle, vehicle commander's group is considered. The [knowledge value](knowsAbout "knowsAbout") will be set to the highest level any unit of the revealing side has about the revealed target. If the revealing side has *no* knowledge about the revealed target, the value will be set to 1.

    ⓘ

    The knowledge level can only be increased by this command, not decreased. Use [forgetTarget](forgetTarget "forgetTarget") first if you need to decrease value.

Multiplayer:
:   [targetKnowledge](targetKnowledge "targetKnowledge") and [knowsAbout](knowsAbout "knowsAbout") information only get updated on the PC where this command was executed.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   toWhom reveal target

Parameters:
:   toWhom: [Object](Object "Object") or [Group](Group "Group") - which receives revealing information
:   target: [Object](Object "Object") - which is revealed

Return Value:
:   [Nothing](Nothing "Nothing")

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")

### Alternative Syntax

Syntax:
:   toWhom reveal [target, accuracy]

Parameters:
:   toWhom: [Object](Object "Object") or [Group](Group "Group") - which receives revealing information
:   target: [Object](Object "Object") - which is revealed
:   accuracy: [Number](Number "Number") - knowledge value, clamped to 0..4 range

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldierOne reveal _soldierTwo; // soldierOne knowsAbout information about soldierTwo is updated

Example 2:
:   <player> reveal <cursorObject>; // player knowsAbout information about object under cursor is updated

Example 3:
:   _soldierOne reveal [_soldierTwo, 1.5];

### Additional Information

See also:
:   [nearTargets](nearTargets "nearTargets") [knowsAbout](knowsAbout "knowsAbout") [forgetTarget](forgetTarget "forgetTarget") [ignoreTarget](ignoreTarget "ignoreTarget")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=reveal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2007-01-15

[Ceeeb](offline_stub "User:Ceeeb")
:   In **OFP v1.96**, When a target is revealed to a unit, its knowsAbout rating is set to 1, unless it was already more than 1 in which case reveal does nothing. See [knowsAbout](knowsAbout "knowsAbout") for more details about knowsAbout ratings and limitations.

:   Posted on 2008-01-24

[Doolittle](offline_stub "User:Doolittle")
:   Use reveal to allow client to *see* a [created vehicle](createVehicle "createVehicle") faster - the associated menu interaction will become available therefore, like the player has option to get in sooner.

    _tank [=](a___b) "M1A1" <createVehicle> (<position> <player>);
    <player> reveal _tank;
    // get in user actions become available instantly

:   Posted on 2012-01-15

[.kju](offline_stub "User:.kju")
:   The same idea from Doolittle's note applies to beaming of units. If you [setPos](setPos "setPos") an unit or a player, reveal (all) nearby objects and vehicles to make the interaction possible a lot quicker.

:   Posted on 2012-01-15

[.kju](offline_stub "User:.kju")
:   Revealing a targetUnit will also add it to [nearTargets](nearTargets "nearTargets") database of the given sourceUnit. The quality/detail level of the info depends on the [knowsAbout](knowsAbout "knowsAbout") value used with reveal. More detail in the [nearTargets](nearTargets "nearTargets") page.
:   Posted on 2014-10-21 - 15:37 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   Units that have been previously subjected to [enableSimulation](enableSimulation "enableSimulation") false; or [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") false; may stay unrecognised for a long time even after simulation was re-enabled, returning [objNull](objNull "objNull") as [cursorTarget](cursorTarget "cursorTarget"). Force revealing units with reveal command usually solves the problem. For example:

    {<player> reveal [_x](Magic_Variables#x)} <forEach> <allUnits>;

Retrieved from "<https://community.bistudio.com/wiki?title=reveal&oldid=369307>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")