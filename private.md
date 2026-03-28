From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets a variable to the innermost scope. See also [param](param "param") and [params](params "params").

    ⚠

    * private variables **must** start with an underscore: private **_**myVar1 = "myVar"; - see [Identifier](Identifier "Identifier").
    * **Always** make your local variables **private** (through private or [params](params "params")) in order to avoid [overwriting a local variable of the same name](Variables#Scopes "Variables").

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax 1

Syntax:
:   private variableName

Parameters:
:   variableName: [String](String "String") - e.g "_myVar"

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 2

Syntax:
:   private variableNameList

Parameters:
:   variableNameList: [Array](Array "Array") of [Strings](String "String") - e.g ["_target", "_damage"]

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

### Syntax 3

Syntax:
:   private _identifier = value **From Arma 2 v1.00 to Arma 3 v1.52:** see **[local](local "local")**

Parameters:
:   _identifier: underscored [variable name](Identifier "Identifier"), for example _myVar
:   value: [Anything](Anything "Anything"): value to assign to the variable

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   private _varname [=](a___b) "this is my new variable"; // since Arma 3 v1.54
    // identical, but less performant
    private "_varname";
    _varname [=](a___b) "this is my new variable";

Example 2:
:   private ["_varname1", "_varname2"];
    _varname1 [=](a___b) "variable 1";
    _varname2 [=](a___b) "variable 2";

Example 3:
:   _lol [=](a___b) 123; <call> { <hint> <str> [_lol] }; // [123]
    _lol [=](a___b) 123; <call> { private "_lol"; <hint> <str> [_lol] }; // [any]

Example 4:
:   _myvar [=](a___b) 123;
    <systemChat> <str> [_myvar]; // [123]
    <call> {
    <systemChat> <str> [_myvar]; // [123]
    private "_myvar";
    <systemChat> <str> [_myvar]; // [any]
    _myvar [=](a___b) 345;
    <systemChat> <str> [_myvar]; // [345]
    };
    <systemChat> <str> [_myvar]; // [123]

### Additional Information

See also:
:   [param](param "param") [params](params "params") [privateAll](privateAll "privateAll") [Variables - Scopes](Variables#Scopes "Variables")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=private&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Faguss](offline_stub "User:Faguss") - [c](offline_stub "Special:Contributions/Faguss")
:   Posted on Aug 04, 2010 - 13:30 (UTC)
:   The higher scope is also the script from which the function has been called.  
    in **script2.sqf**:

    _a [=](a___b) 2;

    in **script1.sqf**:

    _a [=](a___b) 1;
    <call> <compile> <preprocessFileLineNumbers> "script2.sqf";
    <hint> <format> ["%1", _a];

    Game will display 2.  
    Inserting private "_a" in the function prevents the change and so number 1 will be displayed on the screen.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Feb 25, 2015 - 17:06 (UTC)
:   Recursive loops require the use of private. Without it, your variables will be overwritten.

[654wak654](offline_stub "User:654wak654") - [c](offline_stub "Special:Contributions/654wak654")
:   Posted on Jan 31, 2018 - 10:37 (UTC)
:   This command is *similar* to javascript's [let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) keyword.  
    **EDIT:** in the way that it scopes the variable to the innermost scope. Otherwise, let and private can behave differently - [Lou Montana](offline_stub "User:Lou Montana") ([talk](User_talk_Lou_Montana "User talk:Lou Montana"))

Retrieved from "<https://community.bistudio.com/wiki?title=private&oldid=377850>"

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
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")