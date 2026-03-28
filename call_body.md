From Bohemia Interactive Community

(Redirected from [call body](index "call body"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Adds given set of compiled instructions to the current stack and waits for it to finish and return, provides an option to pass arguments to the executed [Code](Code "Code").
    See [Scheduler](Scheduler "Scheduler") to learn more about how the code is executed and behaves.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax 1

Syntax:
:   call code

Parameters:
:   code: [Code](Code "Code") - [compiled](compile "compile") instructions

    [![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

    Operation Flashpoint takes [String](String "String").

    ⓘ

    This way of calling has access to its parent scope's [_this](Magic_Variables#this), as all it does is creating a scope.

Return Value:
:   [Anything](Anything "Anything") - the last value given in the function is returned - see the topic [Function](Function#Return_Values "Function") for more information

### Syntax 2

Syntax:
:   args call code

Parameters:
:   args: [Anything](Anything "Anything") - arguments that are passed to the function in the [_this](Magic_Variables#this) variable.
:   code: [Code](Code "Code") - [compiled](compile "compile") instructions

    [![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

    Operation Flashpoint takes [String](String "String").

Return Value:
:   [Anything](Anything "Anything") - the last value given in the function is returned. See the topic [Function](Function#Return_Values "Function") for more information.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Syntax 3

Syntax:
:   hashMapObj call [methodName, arguments]

Parameters:
:   hashMapObj: [HashMap](HashMap "HashMap") - the HashMap (not necessarily created through [createHashMapObject](createHashMapObject "createHashMapObject")) to call the method on
:   methodName: [String](String "String") - the name of the method to call (the method must be defined in *hashMapObj*; see [createHashMapObject](createHashMapObject "createHashMapObject"))
:   arguments: [Anything](Anything "Anything") - (Optional, default parent scope's _this) arguments passed to the method in the [_this](Magic_Variables#this) variable

Return Value:
:   [Anything](Anything "Anything") - the value returned by the *methodName* method

### Examples

Example 1:
:   call { <hint> <str> 123; };

Example 2:
:   123 call { <hint> <str> [_this](Magic_Variables#this); };

Example 3:
:   _sum [=](a___b) [1, 2] call { ([_this](Magic_Variables#this) <select> 0) [+](_) ([_this](Magic_Variables#this) <select> 1); };
    <hint> <str> _sum; // displays 3

Example 4:
:   123 call <compile> "hint str _this;";

Example 5:
:   _result [=](a___b) 123 call <compile> <preprocessFileLineNumbers> "myFile.sqf";

Example 6:
:   <private> _hashMapObj [=](a___b) <createHashMapObject> [[
    ["MyMethod", { <systemChat> ("MyMethod arguments: " [+](_) <str> [_this](Magic_Variables#this)); }]
    ]];
    _hashMapObj call ["MyMethod", ["Hello there", <player>, 123]]; // hints 'MyMethod arguments: ["Hello there", player, 123]'

### Additional Information

See also:
:   [spawn](spawn "spawn") [execVM](execVM "execVM") [canSuspend](canSuspend "canSuspend") [compile](compile "compile") [compileScript](compileScript "compileScript") [preprocessFile](preprocessFile "preprocessFile") [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=call&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Nov 05, 2021 - 10:52 (UTC)
:   Contrary to a widespread misconception in the community, call doesn't necessarily execute the code in the [Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler"). Call simply means: "execute the code here", just like how you execute a code using [then](then "then") (<if> (<true>) <then> _code) or [do](do "do"). Therefore it does not change the environment:

    | *call* executed in environment: | Resulting environment of the code: |
    | --- | --- |
    | Scheduled | Scheduled |
    | Unscheduled | Unscheduled |

    This means that doing something like this (which is misused very often):

    <private> _handle [=](a___b) _params <spawn> MY_fnc_Function;
    <waitUntil> { <scriptDone> _handle };

    is not needed, because a lot of performance would be wasted compared to simply doing this:

    _params call MY_fnc_Function;

    which does the exact same thing as the previous code, except no new *"scheduler thread"* is created and the function executes seamlessly, plus the added performance benefit as mentioned before.  
    If it is necessary to execute a code in the [Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler"), one can use [isNil](isNil "isNil") instead:

    <isNil> {_params call MY_fnc_Function}; // MY_fnc_Function is always executed unscheduled, regardless of the current environment

    or if there are no parameters, one can simply do this:

    <isNil> MY_fnc_Function

Retrieved from "<https://community.bistudio.com/wiki?title=call&oldid=373729>"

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