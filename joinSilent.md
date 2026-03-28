From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.06") [1.06](offline_stub "Category:Introduced with Armed Assault version 1.06")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Join all units in the array to given group silently (without radio message). To have a group member leave a group, join him with the [grpNull](grpNull "grpNull") group (e.g. [guy1] joinSilent [grpNull](grpNull "grpNull")), but **beware**, as brand new group is created for the leaving unit and this could result in the number of groups in a mission growing out of control.

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   unitArray joinSilent group

Parameters:
:   unitArray: [Array](Array "Array") of [Objects](Object "Object") - units to join group
:   group: [Object](Object "Object") or [Group](Group "Group")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_unitOne, _unitTwo] joinSilent (<group> <player>);

Example 2:
:   [_unitOne, _unitTwo] joinSilent <player>;

### Additional Information

See also:
:   [join](join "join") [joinAs](joinAs "joinAs") [joinAsSilent](joinAsSilent "joinAsSilent") [group](group "group") [leader](leader "leader") [doFollow](doFollow "doFollow")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=joinSilent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-08-04 - 23:22 (UTC)

[ThorViking](offline_stub "User:ThorViking (page does not exist)")
:   If all units of a group are joined to another group then the first group will be NULL-group afterward.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Feb 17, 2022 - 12:22 (UTC)
:   If the group is the same as the current group, the command will act similar to Return To Formation command. It is more strong than [doFollow](doFollow "doFollow") ([doFollow](doFollow "doFollow") doesn't work with player-issued commands, i.e via the commanding menu keys):

    [_unit] joinSilent <group> _unit; // return to formation

    Note that the group must have **at least 2 units**, and not all units should be joined at once, otherwise the group will temporarily become empty and all its waypoints **will be lost**!

Retrieved from "<https://community.bistudio.com/wiki?title=joinSilent&oldid=377895>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.06](offline_stub "Category:Introduced with Armed Assault version 1.06")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")