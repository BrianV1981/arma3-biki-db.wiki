From Bohemia Interactive Community

(Redirected from [switch do](index "switch do"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks if the given parameter matches any [case](case "case"). If so, the code block of that case will be executed. After that the switch ends so no further cases will be checked.  
    If a case has no code block the code of the next case will automatically be executed, making it possible to formulate a logical "or" for cases which would otherwise contain the exact same code (see [Example 2](#Example_2)).  
    The [default](default "default") block will be executed **only** if no case matches, no matter its position inside the code block. It is not a [case](case "case"), and will **never** be entered by fallthrough.

    ⓘ

    * [String](String "String") comparison is case-sensitive. Use [toUpper](toUpper "toUpper"), [toLower](toLower "toLower"), [toLowerANSI](toLowerANSI "toLowerANSI") or [toUpperANSI](toUpperANSI "toUpperANSI") to force all [strings](String "String") to the same case.
    * if no [default](default "default") block is provided and no [case](case "case") is matched, the switch block returns the default value [true](true "true"), otherwise it returns what the valid case block returns.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   switch value

Parameters:
:   value: [Anything](Anything "Anything")

Return Value:
:   [Switch Type](Switch_Type "Switch Type")

### Examples

Example 1:
:   switch (<floor> <random> 5) <do>
    {
    <case> 1[:](a___b) { <hint> "one"; };
    <case> 2[:](a___b) { <hint> "two"; };
    <default> { <hint> "zero, three or four" };
    };

Example 2:
:   switch (_condition) <do>
    {
    <case> "string1";
    <case> "string2"[:](a___b) { <hint> "string1 or string2" };
    <case> "string3";
    <case> "string4"[:](a___b) { <hint> "string3 or string4" };
    <case> "string5"; // will never enter default's code
    <default> { <hint> "default" };
    };

Example 3:
:   <private> _color [=](a___b) switch (<side> <player>) <do>
    {
    <case> <west>[:](a___b) { "ColorGreen" };
    <case> <east>[:](a___b) { "ColorRed" };
    };

Example 4:
:   <private> _fn_moveForward [=](a___b) { /*...code...*/ };
    <private> _fn_moveBackward [=](a___b) { /*...code...*/ };
    <private> _fn_invalidKey [=](a___b) { /*...code...*/ };
    switch <true> <do>
    {
    <case> (_dikCode <in> <actionKeys> "MoveForward")[:](a___b) _fn_moveForward;
    <case> (_dikCode <in> <actionKeys> "MoveBackward")[:](a___b) _fn_moveBackward;
    <default> _fn_invalidKey;
    };

Example 5:
:   switch _var <do>
    {
    <case> "0";
    <default> { <hint> <str> ["default", _var] };
    <case> "3"[:](a___b) { <hint> <str> ["3", _var] };
    <case> "1";
    <case> "4";
    <case> "2"[:](a___b) { <hint> <str> ["2", _var] };
    };
    _var [=](a___b) "0"; // -> ["3", "0"]
    _var [=](a___b) "1"; // -> ["2", "1"]
    _var [=](a___b) "2"; // -> ["2", "2"]
    _var [=](a___b) "3"; // -> ["3", "3"]
    _var [=](a___b) "4"; // -> ["2", "4"]
    _var [=](a___b) "5"; // -> ["default", "5"]

### Additional Information

See also:
:   [Control Structures](Control_Structures "Control Structures") [a:b](a_b "a:b") [case](case "case") [default](default "default")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=switch&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ColonelSandersLite](offline_stub "User:ColonelSandersLite") - [c](offline_stub "Special:Contributions/ColonelSandersLite")
:   Posted on Aug 07, 2007 - 07:49 (UTC)
:   Be careful of the parentheses around the variable you're switching on.
    If you accidentally use braces instead (e.g: switch { _myVar } <do> { /*... */ }), it won't error, but will always return default.

    ⓘ

    This is due to { _myvar } being [Code](Code "Code").

[Iva](offline_stub "User:Iva") - [c](offline_stub "Special:Contributions/Iva")
:   Posted on Oct 06, 2009 - 14:43 (UTC)
:   It's possible to use [Boolean](Boolean "Boolean") value as a switch and [Code](Code "Code") as case. One thing to take special care in such case is that code must be in parentheses. Example:

    switch (<true>) <do>
    {
    <case> (_boolVar)[:](a___b) { someCode };
    <case> (unit1 <distance> unit2 [>](a_greater_b) 5)[:](a___b) { someCode };
    };

[Freddo3000](offline_stub "User:Freddo3000") - [c](offline_stub "Special:Contributions/Freddo3000")
:   Posted on Nov 01, 2020 - 10:05 (UTC)
:   You are able to call code within the switch statements, such as:

    <private> _myFunc [=](a___b) {
    <systemChat> "0";
    <case> 1[:](a___b) { <systemChat> "1" };
    <systemChat> "2";
    };
    <private> _myParameter [=](a___b) 1;
    switch (_myParameter) <do>
    {
    _myParameter <call> _myFunc;
    <case> 1[:](a___b) { <systemChat> "4" };
    <systemChat> "3";
    <default> { <systemChat> "-1"; };
    };

    However the order in which it is executed is difficult to make sense of, see the code comment.
    This is used by [BIS_fnc_missionConversations](BIS_fnc_missionConversations "BIS fnc missionConversations") and [BIS_fnc_missionTasks](BIS_fnc_missionTasks "BIS fnc missionTasks")

Retrieved from "<https://community.bistudio.com/wiki?title=switch&oldid=352209>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")