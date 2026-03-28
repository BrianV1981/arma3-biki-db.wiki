From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is deprecated since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52") and the introduction of [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall").

    This event handler will detect if a [missionNamespace](missionNamespace "missionNamespace") variable (it is attached to) has been broadcast over network with [publicVariable](publicVariable "publicVariable"), [publicVariableClient](publicVariableClient "publicVariableClient") or [publicVariableServer](publicVariableServer "publicVariableServer") commands and will execute EH code upon detection.

    ⓘ

    * This EH works **only** in Multiplayer environment
    * There is **no way** to remove this EH
    * This EH will not fire on the machine that executed broadcast with [publicVariable](publicVariable "publicVariable") command, only on the machines that receive the broadcast
    * The value of broadcast variable can be exactly the same, it is the actual broadcast that triggers EH not the change in variable

Problems:
:   ⚠

    The [Alternative Syntax](#Alternative_Syntax) does not work as intended.

Groups:
:   [Broken Commands](offline_stub "Category:Command Group: Broken Commands")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   varName addPublicVariableEventHandler code

Parameters:
:   varName: [String](String "String") - [missionNamespace](missionNamespace "missionNamespace") variable name
:   code: [Code](Code "Code") - by default, the code is executed in [missionNamespace](missionNamespace "missionNamespace"). _this arguments array is in format [varName, value, target]:

    * varName: [String](String "String") - broadcast variable name (same variable name EH is attached to)
    * value: [Anything](Anything "Anything") - broadcast variable value
    * target: [Object](Object "Object") or [Group](Group "Group") - target the variable got set on with [setVariable](setVariable "setVariable") (see [Alternative Syntax](#Alternative_Syntax))

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.46") [1.46](offline_stub "Category:Introduced with Arma 3 version 1.46")

### Alternative Syntax

Syntax:
:   varName addPublicVariableEventHandler [target, code]

Parameters:
:   varName: [String](String "String") - name of the variable set on target with [setVariable](setVariable "setVariable")
:   target: [Object](Object "Object"), [Group](Group "Group") or [Team Member](Team_Member "Team Member")
:   code: [Code](Code "Code")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "publicThis" addPublicVariableEventHandler {
    _varName [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _value [=](a___b) [_this](Magic_Variables#this) <select> 1;
    _target [=](a___b) [_this](Magic_Variables#this) <select> 2;
    <hint> <format> ["%1 has been updated to %2 for %3", _varName, _value, target];
    };

Example 2:
:   Client:

    "'^:)123BURP,+=lol" addPublicVariableEventHandler {<hint> ("NUTS are " [+](_) ([_this](Magic_Variables#this) <select> 1))};

    Server:

    <missionNamespace> <setVariable> ["'^:)123BURP,+=lol", "craZZZZy"];
    <publicVariable> "'^:)123BURP,+=lol";

### Additional Information

See also:
:   [publicVariable](publicVariable "publicVariable") [publicVariableClient](publicVariableClient "publicVariableClient") [publicVariableServer](publicVariableServer "publicVariableServer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addPublicVariableEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[TeRp](offline_stub "User:TeRp") - [c](offline_stub "Special:Contributions/TeRp")
:   Posted on Dec 22, 2007 - 13:30 (UTC)
:   Please note that varName indicates which variable you want to monitor with this eventhandler.  
    As a result, the example eventhandler on this page will only fire when the variable publicThis has been changed,
    but not if any other variable was changed by any other client via the publicVariable command.

[MulleDK13](offline_stub "User:MulleDK13") - [c](offline_stub "Special:Contributions/MulleDK13")
:   Posted on Feb 27, 2014 - 00:57 (UTC)
:   Note on using addPublicVariableEventHandler during initialization: If you need a function to call addPublicVariableEventHandler during initialization, you must use postInit. addPublicVariableEventHandler does not work during preInit.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Feb 27, 2014 - 08:40 (UTC)
:   [MulleDK13](offline_stub "User:MulleDK13")'s note above needs some clarification. You don't "must" use postInit and you absolutely can use preInit function to initialise addPublicVariableEventHandler if you start [scheduled](Scheduler#Scheduled_Environment "Scheduler") script from it.  

    // script with preInit = 1; in CfgFunctions
    0 <spawn> {
    "someVar" addPublicVariableEventHandler {
    // yourcode
    };
    };

[SilentSpike](offline_stub "User:SilentSpike") - [c](offline_stub "Special:Contributions/SilentSpike")
:   Posted on Nov 23, 2015 - 21:36 (UTC)
:   While it is true that the event handler will only fire on the machine receiving the broadcast value, please note that this machine can actually be the same machine broadcasting it in the cases of [publicVariableClient](publicVariableClient "publicVariableClient") and [publicVariableServer](publicVariableServer "publicVariableServer").
    Examples:

    <if> (<isServer>) <then>
    {
    "OnServer" addPublicVariableEventHandler { <hint> "This event handler still fired!"; };
    <publicVariableServer> "OnServer";
    };

    // This example assumes the client knows their own client ID
    // It does also work on the server (when the server ID is used) irrespective of the command name
    "OnClient" addPublicVariableEventHandler { <hint> "This event handler still fired!"; };
    clientID <publicVariableClient> "OnClient";

Retrieved from "<https://community.bistudio.com/wiki?title=addPublicVariableEventHandler&oldid=376526>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Broken Commands](offline_stub "Category:Command Group: Broken Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")