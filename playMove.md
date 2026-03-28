From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   When used on a person, smooth transition to given move will be done.  
    The difference between playMove and [playMoveNow](playMoveNow "playMoveNow") is that playMove adds another move to the move queue, while [playMoveNow](playMoveNow "playMoveNow") replaces the whole move queue with new move (see [Example 2](#Example_2)).

    ⓘ

    see [Category:Moves](offline_stub "Category:Moves") for respective games animations.

    ⚠

    A transition is only possible if the current and provided animation nodes are connected to each other in config (via connectTo/From and interpolateTo/From). The connection can be indirect (using intermediate animations)

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   unitName playMove moveName

Parameters:
:   unitName: [Object](Object "Object")
:   moveName: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   soldierOne playMove "Stand";

Example 2:
:   <player> <switchMove> "AmovPercMstpSrasWrflDnon";
    0 <spawn>
    {
    <sleep> 0.5;
    <player> playMove "AmovPpneMstpSrasWrflDnon"; // player goes prone
    <player> playMove "amovPknlMstpSrasWrflDnon"; // player gets up on one knee
    };

Example 3:
:   <player> <switchMove> "AmovPercMstpSrasWrflDnon";
    0 <spawn>
    {
    <sleep> 0.5;
    <player> playMove "AmovPpneMstpSrasWrflDnon"; // player never goes prone
    <player> <playMoveNow> "AmovPknlMstpSrasWrflDnon"; // player goes down on one knee straight away
    };

### Additional Information

See also:
:   [playMoveNow](playMoveNow "playMoveNow") [switchMove](switchMove "switchMove") [playAction](playAction "playAction") [playActionNow](playActionNow "playActionNow")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playMove&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Macguba](offline_stub "User:Macguba") - [c](offline_stub "Special:Contributions/Macguba")
:   Posted on Apr 16, 2006 - 02:39 (UTC)
:   For an immediate transition use [switchMove](switchMove "switchMove"). This command must be executed after mission start. If you place it into init.sqs / init.sqf or in the Init field of some unit, it will not work. Just add a little delay (~0.001) and then place the command.

Retrieved from "<https://community.bistudio.com/wiki?title=playMove&oldid=373663>"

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
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")