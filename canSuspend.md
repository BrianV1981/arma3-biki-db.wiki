From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Returns [true](true "true") if [sleep](sleep "sleep"), [uiSleep](uiSleep "uiSleep") or [waitUntil](waitUntil "waitUntil") commands can be used in the current scope.
    Usually when suspension is not allowed but used, for example when code is executed in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler"), the script engine would ignore any suspension command and throw error: "Suspending not allowed in this context".
    Using canSuspend command allows to detect the correct environment for the code.

    ⓘ

    The definition of [scheduled](Scheduler#Scheduled_Environment "Scheduler") and [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") is not the same as whether or not the script execution can or cannot be suspended.

    For example while .*sqs* and .*fsm* scripts are [scheduled](Scheduler#Scheduled_Environment "Scheduler") (i.e. added to the [scheduler](Scheduler "Scheduler"):

    [diag_activeSQSScripts](diag_activeSQSScripts "diag activeSQSScripts"), [diag_activeMissionFSMs](diag_activeMissionFSMs "diag activeMissionFSMs")), they cannot use [sleep](sleep "sleep") or be suspended like [execVM](execVM "execVM") or [spawn](spawn "spawn") scripts can, therefore canSuspend for these types of scripts will return [false](false "false").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   canSuspend

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <onEachFrame>
    {
    <systemChat> <str> canSuspend; // false
    0 <spawn> { <hint> <str> canSuspend }; // true
    <onEachFrame> {};
    };

Example 2:
:   Make sure the function code is always spawned even when called:

    <private> _sleepingCode [=](a___b)
    {
    <if> ([!](__a)canSuspend) <exitWith> { [_this](Magic_Variables#this) <spawn> _sleepingCode };
    <sleep> [_this](Magic_Variables#this);
    <hint> ("slept " [+](_) <str> [_this](Magic_Variables#this));
    };
    5 <call> _sleepingCode;

### Additional Information

See also:
:   [sleep](sleep "sleep") [uiSleep](uiSleep "uiSleep") [waitUntil](waitUntil "waitUntil") [call](call "call") [spawn](spawn "spawn") [execVM](execVM "execVM") [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") [isUIContext](isUIContext "isUIContext") [isGamePaused](isGamePaused "isGamePaused") [isGameFocused](isGameFocused "isGameFocused")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=canSuspend&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=canSuspend&oldid=353403>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")