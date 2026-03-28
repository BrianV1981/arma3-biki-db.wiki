From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Suspends execution of [scheduled](Scheduler "Scheduler") script until the given condition satisfied.

    * This command will loop and call the code inside {} **mostly every frame**, depends on complexity of the condition and the overall engine load, until the [code](Code "Code") returns [true](true "true")
    * If the very first execution of the code returns [true](true "true") the command will exit immediately, therefore it will not produce any "Suspending not allowed in this context" error when used inside [non-scheduled](Scheduler#Unscheduled_Environment "Scheduler") script. For all other uses it must be executed in environment that allows [suspension](Scheduler#Suspension "Scheduler") ([canSuspend](canSuspend "canSuspend")), such as [spawned](spawn "spawn") or [execVMed](execVM "execVM") code
    * Avoid doing waitUntil { <time> [>](a_greater_b) 20 }; and use <sleep> 20; instead!
    * If you can, add a [sleep](sleep "sleep") to the condition to save some cpu cycles waitUntil { <sleep> 1; [!](__a)<alive> <player> };

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.94, a *condition* returning anything other than [true](true "true") or [false](false "false") **will** result in an appropriate type error.

Problems:
:   For some unknown reason if you have waitUntil loop active and game is **saved/loaded**, some variables in the expression may appear undefined for a short time. As a workaround, assign expression to a variable and make sure it is defined before waitUntil checks it:

    waitUntil { <private> _expression [=](a___b) someBooleanVar [&&](a____b) (someNumberVar [>](a_greater_b) 10); [!](__a)<isNil> "_expression" [&&](a____b) { _expression } };

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax 1

Syntax:
:   waitUntil condition

Parameters:
:   condition: [Code](Code "Code") - the expression that **must** return a [Boolean](Boolean "Boolean"), [true](true "true") to finish waiting or [false](false "false") to continue waiting

Return Value:
:   [Anything](Anything "Anything") - the value the condition evaluates to when the wait is over (normally [true](true "true"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 2

Syntax:
:   waitUntil [condition, timeout, interval]

Parameters:
:   condition: [Code](Code "Code") - the expression that **must** return a [Boolean](Boolean "Boolean"), [true](true "true") to finish waiting or [false](false "false") to continue waiting
:   timeout: [Number](Number "Number") - a timeout in seconds of game time ([sleep](sleep "sleep") vs [uiSleep](uiSleep "uiSleep")). The timeout is only checked after the condition was checked.
:   interval: [Number](Number "Number") - (Optional, default 0) the time interval in seconds of game time between condition checks, this is equivalent to using a "sleep" after the condition.

Return Value:
:   [Anything](Anything "Anything") - the value the condition evaluates to when the wait is over (normally [true](true "true")), or [Nothing](Nothing "Nothing") if the timeout ended the wait

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 3

Syntax:
:   waitUntil scriptHandle

Parameters:
:   scriptHandle: [Script Handle](Script_Handle "Script Handle") - a script handle or [promise](Script_Handle "Script Handle") to wait on

Return Value:
:   [Anything](Anything "Anything") - The result of the script or [Promise](Script_Handle#Promise_Handles "Script Handle")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 4

Syntax:
:   waitUntil [scriptHandle, timeout]

Parameters:
:   scriptHandle: [Script Handle](Script_Handle "Script Handle") - a script handle or [promise](Script_Handle "Script Handle") to wait on
:   timeout: [Number](Number "Number") - a timeout in seconds of game time ([sleep](sleep "sleep") vs [uiSleep](uiSleep "uiSleep"))

Return Value:
:   [Anything](Anything "Anything") - the result of the script or [Promise](Script_Handle#Promise_Handles "Script Handle"). Or [Nothing](Nothing "Nothing") if timed out.

### Examples

Example 1:
:   waitUntil { <not> <alive> <player> };

Example 2:
:   _i [=](a___b) 0; waitUntil { _i [=](a___b) _i [+](_) 1; _i [>=](a_greater__b) 100 };

Example 3:
:   waitUntil can lead to performance loss if used improperly:

    waitUntil { <not> <alive> <player> }; // bad
    waitUntil { <sleep> 1; <not> <alive> <player> }; // good - checks every 1 second
    <player> <addEventHandler> ["Killed", { }]; // best - don't forget about Event Handlers

Example 4:
:   An on-the-fly custom [event handler](Arma_3__Event_Handlers "Arma 3: Event Handlers"):

    _myEH [=](a___b) ["ZoomIn"] <spawn> {
    <while> { <true> } <do>
    {
    waitUntil { <inputAction> ([_this](Magic_Variables#this) <select> 0) [==](a____b) 1 };
    <diag_log> <format> ["%1 @ %2", [_this](Magic_Variables#this) <select> 0, <diag_tickTime>];
    };
    };

    Although it may be better to use [onEachFrame](onEachFrame "onEachFrame") ([stacked](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler")) [mission Event Handler](Arma_3__Mission_Event_Handlers#EachFrame "Arma 3: Mission Event Handlers"), depending on the application.

Example 5:
:   Use [getVariable](getVariable "getVariable") with default value to prevent unexcepted script errors:

    waitUntil { bank <getVariable> ["money", 0] [>](a_greater_b) 0 };
    waitUntil { <missionNamespace> <getVariable> ["isready", <false>] };

Example 6:
:   Always return [Boolean](Boolean "Boolean"):

    waitUntil { <sleep> 1; <if> (<not> <alive> <player>) <exitWith> {}; [_time](Magic_Variables#time) [=](a___b) [_time](Magic_Variables#time) [+](_) 1 }; // bad
    waitUntil { <sleep> 1; <if> (<not> <alive> <player>) <exitWith> { <true> }; [_time](Magic_Variables#time) [=](a___b) [_time](Magic_Variables#time) [+](_) 1; <false> }; // good
    waitUntil { <sleep> 1; <not> <alive> <player> }; // perfect

### Additional Information

See also:
:   [sleep](sleep "sleep") [uiSleep](uiSleep "uiSleep") [canSuspend](canSuspend "canSuspend") [spawn](spawn "spawn") [execVM](execVM "execVM") [while](while "while") [Control Structures](Control_Structures "Control Structures")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=waitUntil&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[CrashDome](offline_stub "User:CrashDome") - [c](offline_stub "Special:Contributions/CrashDome")
:   Posted on Dec 20, 2006 - 19:55 (UTC)
:   waitUntil suspends both SQF functions and SQF scripts. In functions, the calling script is still in suspension due to waiting for a return from the [call](call "call") command. The game engine will continue, however. See [Function](Function "Function") for more detail.

[RoehrenRadio](offline_stub "User:RoehrenRadio") - [c](offline_stub "Special:Contributions/RoehrenRadio")
:   Posted on Apr 02, 2010 - 17:10 (UTC)
:   Prior to Arma 3 v1.94 if waitUntil uses an undefined [call](call "call") code, waitUntil won't release, even when this code is separated from other conditions through [or](or "or"). Be warned that this won't cause an error message.

[Commy2](offline_stub "User:Commy2") - [c](offline_stub "Special:Contributions/Commy2")
:   Posted on Dec 13, 2014 - 23:25 (UTC)
:   If you want to use waitUntil together with [exitWith](exitWith "exitWith"), remember that the loop only exits if the code block returns true.  
      
    It should look like this:

    waitUntil {
    // exit loop if the unit gets deleted
    <if> (<isNull> _unit) <exitWith> { <true> }; // has to return true to continue
    [!](__a)<alive> _unit;
    };

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Apr 19, 2022 - 06:05 (UTC)
:   It's a good idea to include a timeout with the condition if there's any possibility that it never becomes true:

    <disableUserInput> <true>;
    <player> <moveInDriver> _vehicle; // this command is asynchronous and can fail sometimes
    [_time](Magic_Variables#time) [=](a___b) <time>;
    waitUntil {<vehicle> <player> [==](a____b) _vehicle [||](a_or_b) <time> <-> [_time](Magic_Variables#time) [>](a_greater_b) 3};
    <disableUserInput> <false>;

Retrieved from "<https://community.bistudio.com/wiki?title=waitUntil&oldid=378204>"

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