From Bohemia Interactive Community

(Redirected from [- a](index "- a"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00") [1.00](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](Category_Introduced_with_Operation_Flashpoint__Elite_version_1.00 "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](Category_Introduced_with_Operation_Flashpoint__Elite_version_1.00 "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](Category_Introduced_with_Armed_Assault_version_1.00 "Category:Introduced with Armed Assault version 1.00") [1.00](Category_Introduced_with_Armed_Assault_version_1.00 "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00") [1.00](Category_Introduced_with_Arma_2_version_1.00 "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](Category_Introduced_with_Arma_2__Operation_Arrowhead_version_1.50 "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00") [1.00](Category_Introduced_with_Take_On_Helicopters_version_1.00 "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](Category_Introduced_with_Arma_3_version_0.50 "Category:Introduced with Arma 3 version 0.50") [0.50](Category_Introduced_with_Arma_3_version_0.50 "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Subtracts numbers or arrays from each another, negates a number. For arrays also see [deleteAt](deleteAt "deleteAt") and [deleteRange](deleteRange "deleteRange").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](Category_Arma_3 "Arma 3")

    In Arma 3 it is possible to subtract nested arrays.

Groups:
:   [Math](Category_Command_Group__Math "Category:Command Group: Math")[Arrays](Category_Command_Group__Arrays "Category:Command Group: Arrays")

### Syntax 1

Syntax:
:   numberA - numberB

Parameters:
:   numberA: [Number](Number "Number")
:   numberB: [Number](Number "Number")

Return Value:
:   [Number](Number "Number")

### Syntax 2

Syntax:
:   - numberA

Parameters:
:   numberA: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") - the negative of *numberA*

### Syntax 3

Syntax:
:   arrayA - arrayB

Parameters:
:   arrayA: [Array](Array "Array") of [Anything](Anything "Anything")
:   arrayB: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything")

### Examples

Example 1:
:   _result [=](a___b) 10 - 7; // result is 3

Example 2:
:   _numA [=](a___b) 4;
    _numB [=](a___b) -_numA; // result is -4
    _numB [=](a___b) -_numB; // result is 4

Example 3:
:   _result [=](a___b) [1, 2, 2, <player>, "String"] - [2, <player>, <player>, "String"]; // _result is [1]

Example 4:
:   _result [=](a___b) [0, [0], [[0]]] - [0]; // [[0], [0](index "0 (page does not exist)")]

Example 5:
:   _result [=](a___b) [0, [0], [[0]]] - [[0]]; // [0, [[0]]] - Since Arma 3
    _result [=](a___b) [0, [0], [[0]]] - [[[0]]]; // [0, [0]] - Since Arma 3

### Additional Information

See also:
:   [Array](Array "Array") [Operators](Operators "Operators") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=-&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=-&oldid=377197>"

[Categories](Special_Categories "Special:Categories"):

* [Scripting Commands](Category_Scripting_Commands "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](Category_Introduced_with_Operation_Flashpoint_version_1.00 "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](Category_Operation_Flashpoint__New_Scripting_Commands "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](Category_Operation_Flashpoint__Scripting_Commands "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](Category_Operation_Flashpoint__Elite__Scripting_Commands "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](Category_ArmA__Armed_Assault__Scripting_Commands "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](Category_Arma_2__Scripting_Commands "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](Category_Arma_2__Operation_Arrowhead__Scripting_Commands "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](Category_Take_On_Helicopters__Scripting_Commands "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](Category_Arma_3__Scripting_Commands "Category:Arma 3: Scripting Commands")
* [Command Group: Math](Category_Command_Group__Math "Category:Command Group: Math")
* [Command Group: Arrays](Category_Command_Group__Arrays "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](Category_Maintenance_RV "Category:Maintenance/RV")