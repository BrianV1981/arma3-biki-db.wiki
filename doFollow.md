From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Order the given unit(s) to follow another from his own group as his [formation leader](formLeader "formLeader") (without radio messages).  
    It is also used to order the unit to **return to formation** after e.g [doStop](doStop "doStop") even if it is the leader himself that should return to formation (see [Example 2](#Example_2)).

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   unit doFollow unitLead

Parameters:
:   unit: [Object](Object "Object") or [Array](Array "Array") of [Objects](Object "Object")
:   unitLead: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier1 doFollow _soldier2;

Example 2:
:   <units> _group doFollow <leader> _group; // returns all the units to formation

### Additional Information

See also:
:   [doStop](doStop "doStop") [doMove](doMove "doMove") [commandFollow](commandFollow "commandFollow") [formationLeader](formationLeader "formationLeader") [formLeader](formLeader "formLeader") [isFormationLeader](isFormationLeader "isFormationLeader") [leader](leader "leader") [selectLeader](selectLeader "selectLeader") [setLeader](setLeader "setLeader")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=doFollow&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Mojito69](offline_stub "User:Mojito69") - [c](offline_stub "Special:Contributions/Mojito69")
:   Posted on Oct 11, 2010 - 18:00 (UTC)
:   These commands (doFollow or [commandFollow](commandFollow "commandFollow")) work only if the two units are in the same group.

[BaerMitUmlaut](offline_stub "User:BaerMitUmlaut") - [c](offline_stub "Special:Contributions/BaerMitUmlaut")
:   Posted on Aug 29, 2016 - 23:48 (UTC)
:   The name of this command is a bit misleading, it is used to make a unit return to the formation of its group or subformation.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Feb 17, 2022 - 12:25 (UTC)
:   doFollow doesn't work with player-issued commands (those issued via the commanding menus). As a workaround, it is possible to use [joinSilent](joinSilent "joinSilent") instead, and join the unit into its current group:

    [_unit] <joinSilent> <group> _unit; // return to formation

    Note that the group must have **at least 2 units**, and not all units should be joined at once, otherwise the group will temporarily become empty and all its waypoints **will be lost**!

Retrieved from "<https://community.bistudio.com/wiki?title=doFollow&oldid=353189>"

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
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")