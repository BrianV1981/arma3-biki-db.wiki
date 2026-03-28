From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   This operator creates a [If Type](If_Type "If Type") which is used in the if-construct as described [here](Control_Structures#if-Statement "Control Structures").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   if condition

Parameters:
:   condition: [Boolean](Boolean "Boolean") - if it evaluates as [true](true "true"), the [then](then "then") clause is executed. Otherwise, the [else](else "else") clause (if present) is executed

Return Value:
:   [If Type](If_Type "If Type") - predicate which will execute 1st or 2nd option when used. This predicate is used in [then](then "then") or [exitWith](exitWith "exitWith") commands

### Examples

Example 1:
:   _retVal [=](a___b) if (1 [>](a_greater_b) 0) <then> { "It's true" } <else> { "It's false" };
    <hint> <str> _retVal;

Example 2:
:   _val [=](a___b) if (<true>) <then> [{ "true" }, { "false" }];
    <hint> _val;

### Additional Information

See also:
:   [else](else "else") [exitWith](exitWith "exitWith") [then](then "then") [Control Structures](Control_Structures "Control Structures") [Lazy evaluation](Code_Optimisation#Lazy_evaluation "Code Optimisation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=if&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Jan 31, 2007 - 04:08 (UTC)
:   Any _local variables you declare within the body of an if/[then](then "then") statement (ie between the curly braces) are local to that 'if' statement, and are destroyed at the end of the statement. If you know you want to use the variable outside the 'if' statement, make sure your declare it before the 'if' statement.

[Galzohar](offline_stub "User:Galzohar") - [c](offline_stub "Special:Contributions/Galzohar")
:   Posted on Jan 17, 2010 - 02:40 (UTC)
:   [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.05") [1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")

    If the condition is nil then neither the "then" nor the "else" section get executed, but the script will proceed with no error messages.  
    Example code:

    <systemChat> "script started"; // will get executed
    if (<nil>) <then>
    {
    <systemChat> "true"; // will never get executed
    }
    <else>
    {
    <systemChat> "false"; // will never get executed
    };
    <systemChat> "script ended"; // will get executed

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jun 05, 2015 - 09:35 (UTC)
:   If you only need to choose between 2 raw values, it is possible to use the following trick to avoid using code blocks, as required by the if command, which results in greater atomicity and faster execution:

    _result [=](a___b) [falseValue, trueValue] <select> condition;

    The select command treats "false" as 0 and "true" as 1, therefore you can feed it a condition determining the array index of the value to be returned. Here is another example:

    _result [=](a___b) [1,-1] <select> ([_this](Magic_Variables#this) [<](a_less_b) 0); // if _this is less than 0, _result will be equal to -1, otherwise it will be 1

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on May 19, 2022 - 01:11 (UTC)
:   When using **if** to assign values to a variable, if you not have an [else](else "else") block it is treated as [nil](nil "nil") and returned, setting the variable value to [nil](nil "nil"). A3 2.08.149102

    <private> _myVar [=](a___b) "value";
    <private> _condition [=](a___b) <false>;
    _myVar [=](a___b) if (_condition) <then> { "another value" }; //perfectly valid sqf
    <systemChat> <str> (<isNil> "_myVar"); //returns true
    //_myVar is now nil
    _myVar [=](a___b) if (_condition) <then> { "another value" } <else> { "value" };
    <systemChat> _myVar; //returns "value"

    This behavior can be both desirable and undesirable depending on your needs

Retrieved from "<https://community.bistudio.com/wiki?title=if&oldid=369387>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")