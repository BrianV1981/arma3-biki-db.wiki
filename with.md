From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates a [With Type](With_Type "With Type") that is used inside a [do](do "do") construct in order to execute code inside a given namespace.

    ⚠

    To avoid the below-mentioned issue error (whether in [scheduled](Scheduler#Scheduled_Environment "Scheduler") or [unscheduled](Scheduler#Unscheduled_Environment "Scheduler") environment) use [setVariable](setVariable "setVariable")/[getVariable](getVariable "getVariable") with the desired [Namespace](Namespace "Namespace").

Problems:
:   When used in a do-construct in scripts with allowed suspension, a namespace switching might unexpectedly occur inside some scopes ([for](for "for"), [if](if "if"), [try](try "try"), [call](call "call")) started in a [scheduled](Scheduler#Scheduled_Environment "Scheduler") environment after small suspension if with was not the main scope; however, the issue does not arise if with is used in the parent scope:

    | namespace switch risk | namespace switch safe |
    | --- | --- |
    | 0 <spawn> { with <uiNamespace> <do> { <for> "_i" <from> 1 <to> 1 <do> { <systemChat> <str> [ <currentNamespace> <isEqualTo> <uiNamespace>, <currentNamespace> <isEqualTo> <missionNamespace> ]; // result [true, false] <sleep> 0.05; // <-- small suspension <systemChat> <str> [ <currentNamespace> <isEqualTo> <uiNamespace>, <currentNamespace> <isEqualTo> <missionNamespace> ]; // result [false, true] <-- switching }; }; }; | with <uiNamespace> <do> { 0 <spawn> { <for> "_i" <from> 1 <to> 1 <do> { <systemChat> <str> [ <currentNamespace> <isEqualTo> <uiNamespace>, <currentNamespace> <isEqualTo> <missionNamespace> ]; // result [true, false] <sleep> 0.05; // <-- small suspension <systemChat> <str> [ <currentNamespace> <isEqualTo> <uiNamespace>, <currentNamespace> <isEqualTo> <missionNamespace> ]; // result [true, false] <-- NO switching }; }; }; |

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")[Namespaces](offline_stub "Category:Command Group: Namespaces")

### Syntax

Syntax:
:   with namespace

Parameters:
:   namespace: [Namespace](Namespace "Namespace")

Return Value:
:   [With Type](With_Type "With Type")

### Examples

Example 1:
:   _myWithType [=](a___b) with <uiNamespace>;

Example 2:
:   with <missionNamespace> <do> { global [=](a___b) global [+](_) 1 };

### Additional Information

See also:
:   [missionNamespace](missionNamespace "missionNamespace") [uiNamespace](uiNamespace "uiNamespace") [parsingNamespace](parsingNamespace "parsingNamespace") [currentNamespace](currentNamespace "currentNamespace")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=with&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Feb 23, 2023 - 07:05 (UTC)
:   **Using with:**

    with <profileNamespace> <do> {
    myVariable [=](a___b) "Hello!";
    };

    **is the same as:**

    <profileNamespace> <setVariable> ["myVariable", "Hello!"];

    This allows you to quickly modify/use variables within a namespace without using **get/setvariable** every time.

Retrieved from "<https://community.bistudio.com/wiki?title=with&oldid=369023>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")