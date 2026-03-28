From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set variable to given value in the variable space of given element. Can be used to broadcast variables over the network.  
    To remove a variable, set it to [nil](nil "nil") (see [Example 5](#Example_5)) - note that this does not work on [Object](Object "Object") and [scripted](createLocation "createLocation") [Location](Location "Location") namespaces (the variable will be set to [nil](nil "nil") but will remain listed by [allVariables](allVariables "allVariables")).

    ⚠

    [missionNamespace](missionNamespace "missionNamespace"), [uiNamespace](uiNamespace "uiNamespace"), [parsingNamespace](parsingNamespace "parsingNamespace") and [profileNamespace](profileNamespace "profileNamespace") variables **cannot** be named as commands - e.g <missionNamespace> setVariable ["west", 123]; conflicts with the [west](west "west") command and will result in a Reserved variable in expression error, [west](west "west") being a scripting command (other namespaces do not have such limitation).
    See also [all available script commands](offline_stub "Category:Scripting Commands").

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Namespaces](offline_stub "Category:Command Group: Namespaces")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   varspace setVariable [name, value, public]

Parameters:
:   varspace: variable space in which variable can be set. Can be one of:

    * [Namespace](Namespace "Namespace")
    * [Object](Object "Object")
      + ![Checked](/wikidata/images/thumb/c/c0/Ico_ok.png/24px-Ico_ok.png "Checked") [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") CfgAmmo [Objects](Object "Object") (bullets, mines etc)
      + ![Unchecked](/wikidata/images/thumb/f/f6/Ico_none.png/24px-Ico_none.png "Unchecked") CfgNonAIVehicles [Objects](Object "Object") (butterflies, proxies etc - EmptyDetectors (triggers) work)
      + ![Unchecked](/wikidata/images/thumb/f/f6/Ico_none.png/24px-Ico_none.png "Unchecked") #local [Objects](Object "Object") (#lightpoint, #soundsource etc - see [createVehicleLocal](createVehicleLocal "createVehicleLocal"))
    * [Group](Group "Group")
    * [Location](Location "Location") ([![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [scripted ones](createLocation "createLocation") only)
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") [Team Member](Team_Member "Team Member")
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") [Task](Task "Task") - *value* will actually be set on the [Task](Task "Task")'s [FSM](FSM "FSM") **if** it exists.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50") [Control](Control "Control")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50") [Display](Display "Display")
:   name: [String](String "String") - variable name ([Identifier](Identifier "Identifier"))
:   value: [Anything](Anything "Anything") - variable value

since [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/25px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
:   public - (Optional, default [false](false "false")) can be one of:

    * [Boolean](Boolean "Boolean") - if set to [true](true "true"), the variable is broadcast globally and is persistent ([JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") compatible) [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")
    * [Number](Number "Number") - the variable is only set on the client with the given [Machine network ID](Multiplayer_Scripting#Machine_network_ID "Multiplayer Scripting"). If the number is negative, the variable is set on every client except for the one with the given ID.
    * [Array](Array "Array") of [Numbers](Number "Number") - array of [Machine network IDs](Multiplayer_Scripting#Machine_network_ID "Multiplayer Scripting")

    This parameter is only available if the **varspace** parameter is a [Namespace](Namespace "Namespace"), [Object](Object "Object") or [Group](Group "Group"). Furthermore, only the following [Data Types](offline_stub "Category:Data Types") can be broadcast:

    |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Type | [Number](Number "Number") | [Boolean](Boolean "Boolean") | [Object](Object "Object") | [Group](Group "Group") | [String](String "String") | [Text](Structured_Text "Structured Text") | [Array](Array "Array") | [Code](Code "Code") | [Nothing](Nothing "Nothing") ([nil](nil "nil")) | [HashMap](HashMap "HashMap") |
    | Since | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | | | | | | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09") | | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") |

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _myTruck setVariable ["TAG_myPublicVariable", 123, <true>];

Example 2:
:   _myTruck setVariable ["TAG_myLocalVariable", ["321", _var], <owner> <driver> _myTruck];

Example 3:
:   <missionNamespace> setVariable ["TAG_myName", "Brian"];
    <hint> TAG_myName; // hints "Brian"

Example 4:
:   Get the current value of a variable or, if it is undefined, define it and then get the value:

    <private> _var [=](a___b) <missionNamespace> <getVariable> "VarName";
    <if> (<isNil> "_var") <then>
    {
    _var [=](a___b) 123;
    <missionNamespace> setVariable ["VarName", _var];
    };
    // _var now contains the current value of the missionNamespace's variable varName

Example 5:
:   Remove TAG_myPublicVariable from [missionNamespace](missionNamespace "missionNamespace") (globally):

    <missionNamespace> setVariable ["TAG_myPublicVariable", <nil>, <true>];

### Additional Information

See also:
:   [getVariable](getVariable "getVariable") [allVariables](allVariables "allVariables") [setFSMVariable](setFSMVariable "setFSMVariable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVariable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killswitch](offline_stub "User:Killswitch") - [c](offline_stub "Special:Contributions/Killswitch")
:   Posted on Aug 18, 2007 - 09:51 (UTC)
:   According to [Suma](offline_stub "User:Suma"), beginning with ArmA version 1.08:

    «

    « setVariable now should work on any entity which can be targeted by AI, including soldier and game logic units. This includes most buildings, but not other static objects.
    **Using it with buildings one should be aware the building may be discarded because of streaming**. In such case the variable space is lost. When used for buildings, the storage should therefore be considered non-reliable. » – [Suma](offline_stub "User:Suma") ([source](offline_stub "Talk:setVariable"))

[Commy2](offline_stub "User:Commy2") - [c](offline_stub "Special:Contributions/Commy2")
:   Posted on Dec 09, 2015 - 20:18 (UTC)
:   This command does not work with CfgAmmo or CfgNonAIVehicles objects, like bullets, mines or butterflies.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Mar 23, 2022 - 08:59 (UTC)
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") setVariable works on CfgAmmo objects (such as bullets, missiles, grenades, mines, etc) as well.

Retrieved from "<https://community.bistudio.com/wiki?title=setVariable&oldid=369355>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")