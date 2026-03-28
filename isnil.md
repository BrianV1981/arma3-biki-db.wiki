From Bohemia Interactive Community

(Redirected from [isnil](index "isnil"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Tests whether a variable is [nil](nil "nil") or undefined from its [identifier](Identifier "Identifier"), or whether the given expression evaluates to [nil](nil "nil") or [Nothing](Nothing "Nothing").

    [![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

    This command does not exist in Operation Flashpoint/Arma: Cold War Assault but can be emulated (see [Example 5](#Example_5)).

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax 1

Syntax:
:   isNil variableName

Parameters:
:   variableName: **[String](String "String")** - [missionNamespace](missionNamespace "missionNamespace")'s or local [variable](Variables "Variables")'s [identifier](Identifier "Identifier") (e.g "globalVariable", "_localVariable")

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if variable is [nil](nil "nil") or undefined

### Syntax 2

Syntax:
:   isNil code

Parameters:
:   code: [Code](Code "Code") - code to evaluate:

    * the code **will** be executed; isNil { <player> <setDamage> 1 }; *will* kill the player
    * the code will not be allowed to [suspend](canSuspend "canSuspend") while expression is evaluated, even if the parent scope allows it (see [Example 4](#Example_4)).

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if *code* returns [Nothing](Nothing "Nothing"), [false](false "false") otherwise

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   namespace isNil variableName

Parameters:
:   namespace: [Namespace](Namespace "Namespace"), [Object](Object "Object"), [Group](Group "Group"), [HashMap](HashMap "HashMap"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") [Control](Control "Control") and [Display](Display "Display")
:   variableName: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if variable is [nil](nil "nil") or undefined

### Examples

Example 1:
:   <if> (isNil "TAG_globalVariable") <then> { TAG_globalVariable [=](a___b) 0 };
    <if> (isNil "_localVariable") <then> { <hint> "_localVariable is nil" };

Example 2:
:   isNil { <player> <getVariable> "someVar" };

Example 3:
:   _myArray [=](a___b) [0, 1];
    isNil { _myArray <select> 0 }; // returns false
    isNil { _myArray <select> 1 }; // returns false
    isNil { _myArray <select> 2 }; // returns true
    isNil { _myArray <select> 3 }; // throws a script error. only length+1 select is allowed

Example 4:
:   This trick forces executing something in [Unscheduled Environment](Scheduler "Scheduler"):

    0 <spawn> {
    <systemChat> <str> <canSuspend>; // chat shows true
    isNil { <hint> <str> <canSuspend> }; // hint shows false
    };

Example 5:
:   Operation Flashpoint [String](String "String") comparison workaround  
    [SQS Syntax](SQS_Syntax "SQS Syntax"):

    _nil [=](a___b) <format> ["%1", _undefinedVariable]
    [?](SQS_Syntax#Conditional) (<format> ["%1", variableToTest] [==](a____b) _nil) [:](SQS_Syntax#Conditional) <hint> "variableToTest is nil"

    [SQF Syntax](SQF_Syntax "SQF Syntax"):

    _nil [=](a___b) <format> ["%1", _undefinedVariable];
    <if> (<format> ["%1", variableToTest] [==](a____b) _nil) <then> { <hint> "variableToTest is nil" };

### Additional Information

See also:
:   [nil](nil "nil") [Variables](Variables "Variables") [Scheduler](Scheduler "Scheduler")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isNil&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isNil&oldid=370850>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")