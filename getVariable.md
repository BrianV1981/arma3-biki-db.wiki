From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the value of variable in the variable space assigned to various data types.
    All available data types combinations:

    | Primary syntax ([String](String "String")) | | Alternative syntax ([Array](Array "Array")) | |
    | --- | --- | --- | --- |
    | **Code** | **Since** | **Code** | **Since** |
    | [Namespace](Namespace "Namespace") getVariable [String](String "String") | - | [Namespace](Namespace "Namespace") getVariable [Array](Array "Array") | Arma 2: Operation Arrowhead v1.60 |
    | [Object](Object "Object") getVariable [String](String "String") | - | [Object](Object "Object") getVariable [Array](Array "Array") | - |
    | [Group](Group "Group") getVariable [String](String "String") | - | [Group](Group "Group") getVariable [Array](Array "Array") | - |
    | [Team Member](Team_Member "Team Member") getVariable [String](String "String") | - | [Team Member](Team_Member "Team Member") getVariable [Array](Array "Array") | - |
    | [Task](Task "Task") getVariable [String](String "String") | - | [Task](Task "Task") getVariable [Array](Array "Array") | Arma 3 v1.68 |
    | [Location](Location "Location") getVariable [String](String "String") | - | [Location](Location "Location") getVariable [Array](Array "Array") | Arma 3 v1.68 |
    | [Control](Control "Control") getVariable [String](String "String") | - | [Control](Control "Control") getVariable [Array](Array "Array") | Arma 3 v1.56 |
    | [Display](Display "Display") getVariable [String](String "String") | Arma 3 v1.56 | [Display](Display "Display") getVariable [Array](Array "Array") | Arma 3 v1.56 |

    ⚠

    When variable is [set](setVariable "setVariable") on a [Task](Task "Task"), it is not actually set on the task itself, but on the FSM attached to the task.  
    If there is no FSM, getVariable will not work.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In the case of Alt Syntax usage in Arma 3, *defaultValue* will be returned if:

    * Requested variable is either undefined or [nil](nil "nil")
    * Variable namespace is null ([objNull](objNull "objNull"), [grpNull](grpNull "grpNull"), etc.)

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Namespaces](offline_stub "Category:Command Group: Namespaces")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   varspace getVariable name

Parameters:
:   varspace: [Namespace](Namespace "Namespace"), [Object](Object "Object"), [Display](Display "Display"), [Control](Control "Control"), [Group](Group "Group"), [Location](Location "Location"), [Task](Task "Task"), [Team Member](Team_Member "Team Member"), [Display](Display "Display"), [Control](Control "Control")
:   name: [String](String "String") - variable name in given namespace

Return Value:
:   [Anything](Anything "Anything") or [Nothing](Nothing "Nothing") if the variable doesn't exist

### Alternative Syntax

Syntax:
:   varspace getVariable [name, defaultValue]

Parameters:
:   varspace: [Namespace](Namespace "Namespace"), [Object](Object "Object"), [Display](Display "Display"), [Control](Control "Control"), [Group](Group "Group"), [Location](Location "Location"), [Task](Task "Task"), [Team Member](Team_Member "Team Member"), [Display](Display "Display"), [Control](Control "Control")
:   name: [String](String "String") - variable name in given namespace
:   defaultValue: [Anything](Anything "Anything") - value to return if variable doesn't exist

    ⚠

    A dynamic *defaultValue* e.g <random> 500 will always be executed, even if the variable is defined.

Return Value:
:   [Anything](Anything "Anything") - current value of the variable or *defaultValue* if the variable doesn't exist.

### Examples

Example 1:
:   <private> _variable [=](a___b) myTruck getVariable "myVariable"; // returns nil if "myVariable" is not set

Example 2:
:   <private> _variable [=](a___b) myTruck getVariable ["myVariable", 50]; // returns 50 if "myVariable" is not set

Example 3:
:   <for> "_i" <from> 0 <to> 5 <do>
    {
    _car [=](a___b) <missionNamespace> getVariable ("car" [+](_) <str> _i);
    _car <setDamage> 0;
    }; // Set damage of car0..car5 to 0

Example 4:
:   myMissionVar [=](a___b) 2015;
    <missionNamespace> getVariable "myMissionVar"; // returns 2015

Example 5:
:   Get current value of a variable and if it is undefined, define it and get the defined value:

    <private> _var [=](a___b) <missionNamespace> getVariable "varName";
    <if> (<isNil> "_var") <then>
    {
    <missionNamespace> <setVariable> ["varName", 123];
    _var [=](a___b) 123;
    };
    // _var here will contain current value of the variable varName

### Additional Information

See also:
:   [setVariable](setVariable "setVariable") [allVariables](allVariables "allVariables") [getFSMVariable](getFSMVariable "getFSMVariable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getVariable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ebay](offline_stub "User:Ebay") - [c](offline_stub "Special:Contributions/Ebay")
:   Posted on Aug 13, 2016 - 17:13 (UTC)
:   **NOTE: Arma 2 only! In Arma 3 this will return default value:**
    Warning: the alternative syntax returns undefined when the namespace is an object and that object is null. Example:  

    _test [=](a___b) <objNull> getVariable ["test", "0"];
    <systemChat> _test;

    Errors because _test is undefined. Tested in Arma 2: Operation Arrowhead 1.63.131129

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Aug 31, 2017 - 03:29 (UTC)
:   You can do typechecking using [param](param "param"):

    <private> _myVar [=](a___b) [<player> getVariable "myVar"] <param> [0, "", [""]];

    and [params](params "params"):

    [<player> getVariable "myVar"] <params> [["_myVar", "", [""]]];

Retrieved from "<https://community.bistudio.com/wiki?title=getVariable&oldid=369203>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")