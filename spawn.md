From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Adds given set of compiled instructions to the [scheduler](Scheduler "Scheduler").
    Exactly when the code will be executed is unknown, it depends on how busy is the engine and how filled up is the [scheduler](Scheduler "Scheduler").
    Therefore spawn does not wait for the supplied code to finish, instead, spawn returns a [Script](Script_Handle "Script Handle") handle to the [scheduler](Scheduler "Scheduler") task.
    [scriptDone](scriptDone "scriptDone") command can be used to check the code completion. Additional arguments are passed to the code in local variable [_this](Magic_Variables#this "Magic Variables").
    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56") the script handle also exists inside the code in _thisScript variable.
    To see what spawned scripts are currently in the scheduler, use [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts") command.

    ⚠

    When multiple [Code](Code "Code") is spawned in an order, there is no guarantee that the spawned [Code](Code "Code") will execute in the same order (see [Example 2](#Example_2)). If the order is important, use [BIS_fnc_spawnOrdered](BIS_fnc_spawnOrdered "BIS fnc spawnOrdered").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax 1

Syntax:
:   arguments spawn code

Parameters:
:   arguments: [Anything](Anything "Anything") - arguments passed to the script, which later available in _this variable inside the script.
:   code: [Code](Code "Code")

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - can be used to determine (via [scriptDone](scriptDone "scriptDone") (also via [isNull](isNull "isNull") in Arma 3)) when the spawned script has finished. In Arma 3, the handle is also available inside the spawned script in _thisScript variable

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 2

Syntax:
:   spawn code

Parameters:
:   code: [Code](Code "Code")

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 3

Syntax:
:   spawn name

Parameters:
:   name: [String](String "String") - The name of a "Empty Handle". Behaves like [scriptName](scriptName "scriptName") inside a function.

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - A "Empty Handle" to be used as a [Promise](Script_Handle#Promise_Handles "Script Handle")

### Examples

Example 1:
:   _handle [=](a___b) 0 spawn { <player> <globalChat> "Hello world!" };

Example 2:
:   There is no guarantee that spawned scripts will be executed in the same order they spawned:

    <for> "_i" <from> 0 <to> 100 <do>
    {
    _i spawn
    {
    <diag_log> [_this](Magic_Variables#this);
    };
    }; // Result: 51,1,2...49,50,0,52,53...100

Example 3:
:   Local variables declared in the main scope are not available in the spawned code. You have to pass them as parameters:

    <private> _localVariable [=](a___b) 1234;
    [_localVariable] spawn
    {
    <systemChat> <format> ["_localVariable does not exist: %1", <isNil> "_localVariable"]; // _localVariable does not exist: true
    <params> ["_localVariable"];
    <systemChat> <format> ["_localVariable is now: %1", _localVariable]; // _localVariable is now: 1234
    };

### Additional Information

See also:
:   [call](call "call") [execVM](execVM "execVM") [execFSM](execFSM "execFSM") [exec](exec "exec") [compile](compile "compile") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") [preprocessFile](preprocessFile "preprocessFile") [terminate](terminate "terminate") [scriptDone](scriptDone "scriptDone") [remoteExec](remoteExec "remoteExec") [sleep](sleep "sleep") [uiSleep](uiSleep "uiSleep") [canSuspend](canSuspend "canSuspend")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=spawn&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Mar 06, 2009 - 00:20 (UTC)
:   spawn cannot call other local functions on the same scope as itself.  
    It can, however, call other global functions:

    _addOne [=](a___b) { TST [=](a___b) TST [+](_) 1 };
    TST_addOne [=](a___b) { TST [=](a___b) TST [+](_) 1 };
    _add [=](a___b) {
    TST [=](a___b) TST[+](_)1;
    <player> <sideChat> <format> ["added: %1",TST];
    <call> _addOne;
    <player> <sideChat> <format> ["called local: %1",TST];
    <call> TST_addOne;
    <player> <sideChat> <format> ["called global: %1",TST];
    };
    TST [=](a___b) 0;
    <call> _add;
    0 spawn _add;

    The call of _addOne from the spawned function does not do anything.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Oct 21, 2014 - 23:33 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50") spawn requires a script handle when used in the [2D-Editor](Editor "Editor").  
    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") In [Eden Editor](offline_stub "Category:Eden Editor") this is no longer necessary.  
      
    In scripts and in the  [debug console](Arma_3__Debug_Console "Arma 3: Debug Console"), it is not required, but very useful for keeping track of running scripts. Having a script handle also makes it easy to [terminate](terminate "terminate") scripts at any time.  
      
    Since spawn creates a new [scheduled environment](Scheduler#Scheduled_Environment "Scheduler"), having an excess of open [threads](Scheduler#Threads "Scheduler") can make the [scheduler](Scheduler#Scheduler "Scheduler") queue extremely long, significantly increasing the execution time of each [thread](Scheduler#Threads "Scheduler"). (it takes an extremely large amount of [threads](Scheduler#Threads "Scheduler"), though)

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on Aug 25, 2015 - 13:39 (UTC)
:   If you have a local (private) function that you want to access from within code created with spawn, you can pass that private function to the code of spawn, like so:

    _someFunction [=](a___b) {};
    [ _someFunction ] spawn { <call>( [_this](Magic_Variables#this) <select> 0 ) };

Retrieved from "<https://community.bistudio.com/wiki?title=spawn&oldid=373975>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")