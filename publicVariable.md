From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Reliably broadcasts [missionNamespace](missionNamespace "missionNamespace") variable and its **current** value to all computers (server/client).  
    Variables broadcast with publicVariable during a mission will be available to [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") clients with the value they held at the time.  
    Such variables are persistent and sent to the JIP client before the first batch of client-side [Event Scripts](Event_Scripts "Event Scripts") (such as [init.sqf](init.sqf "init.sqf")) is run.

    ⚠

    Using publicVariable too frequently and/or with a lot of data can cause other aspects of the game to experience bandwidth problems.

    The following  [Data Types](offline_stub "Category:Data Types") are supported:

    |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Type | [Number](Number "Number") | [Boolean](Boolean "Boolean") | [Object](Object "Object") | [Group](Group "Group") | [String](String "String") | [Text](Structured_Text "Structured Text") | [Array](Array "Array") | [Code](Code "Code") | [Nothing](Nothing "Nothing") ([nil](nil "nil")) | [HashMap](HashMap "HashMap") |
    | Since | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") | | | | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09") | | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") |

    ⚠

    It is not possible (and illogical) to transfer a local entity reference, such as [scripts](Script_Handle "Script Handle"), [displays](Display "Display") or [local objects](createVehicleLocal "createVehicleLocal").  
    Also, note that [Team Member](Team_Member "Team Member") is not supported.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   publicVariable varName

Parameters:
:   varName: [String](String "String") - the [global variable](Variables#Global_Scope "Variables")'s [Identifier](Identifier "Identifier")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   TAG_MyPublicVariable [=](a___b) 0;
    TAG_MyPublicVariable [=](a___b) 1;
    publicVariable "TAG_MyPublicVariable"; // other clients will receive the "TAG_MyPublicVariable" variable with a 1 value
    TAG_MyPublicVariable [=](a___b) 2; // needs to be broadcast again - synchronisation is not automatic

Example 2:
:   JIP example:

    <if> (<isNil> "TAG_CurrentTarget") <then> // has the variable already been set and broadcast?
    {
    TAG_CurrentTarget [=](a___b) <objNull>; // if not, set it on the local machine
    };
    <player> <doTarget> TAG_CurrentTarget;

Example 3:
:   TAG_BossName [=](a___b) "EvilBigBoss";
    publicVariable TAG_BossName; // wrong - will try to publicVariable "EvilBigBoss" variable, that does not exist
    publicVariable "TAG_BossName"; // correct - important, do not forget the QUOTES

### Additional Information

See also:
:   [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") [Initialisation Order](Initialisation_Order "Initialisation Order") [addPublicVariableEventHandler](addPublicVariableEventHandler "addPublicVariableEventHandler") [publicVariableClient](publicVariableClient "publicVariableClient") [publicVariableServer](publicVariableServer "publicVariableServer") [Global Variable](Variables#Global_Scope "Variables") [Event Scripts](Event_Scripts "Event Scripts") [Join In Progress](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=publicVariable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=publicVariable&oldid=343848>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")