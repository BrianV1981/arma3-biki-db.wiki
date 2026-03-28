From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

ⓘ

This page is about Mission Optimisation. For *scripting* optimisation, see [Code Optimisation](Code_Optimisation "Code Optimisation").

This article will try to be a general guide about improving your **mission's** performance.  
As usual, moderation is the key; do not expect to find on this page a magical solution that makes it possible to run thousands of AI at 240 FPS.
Everything comes at a cost, the tweaks here will simply allow you to locate issues and calibrate your mission properly.

## Before Anything

Before optimising anything, make sure you do not have any performance issue running the game itself:

* Read [Arma 3: Performance Optimisation](Arma_3__Performance_Optimisation "Arma 3: Performance Optimisation")
* Open the editor, place a unit in the area you like and test your computer.
  + You can get current FPS in Arma 3 by going into **video options** or using [diag_fps](diag_fps "diag fps")
  + **Steam** allows you to display FPS in a screen corner, in *Settings > In game > FPS Counter*
* Use (unofficial) Performance Guides to get better performances:
  + [Arma 3 performance guide](https://steamcommunity.com/sharedfiles/filedetails/?id=1731305438)
  + [Arma 2 performance guide](https://www.moddb.com/forum/thread/arma-2-ultimate-tweak-thread)
  + [Armed Assault performance guide](https://forums.bohemia.net/forums/topic/50167-pc-optimization-for-arma/)
* Play your mission in singleplayer. If your mission runs fine, its network messages might very well be the issue. See [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") for good practice tips.
* Usual bottlenecks:
  + Lower your graphical settings (resolution, textures). If you get way better performances, at least your **GPU** limits you.
  + If the game keeps having low FPS when running @ 1024×768/low textures then your CPU is most likely the issue. Mission scripts may be performance-hogging too.

⚠

Please note that [view distance](viewDistance "viewDistance") (among other settings) impacts both GPU and CPU!

ⓘ

[View distance](viewDistance "viewDistance") can be separately set for each clients independently from the server's value through scripting.  
This can make or break performance for the client.

## Mission Creation

* Be sure to create your scripts with the latest available commands and functions.
  + In Arma 3 use [remoteExec](remoteExec "remoteExec") / [remoteExecCall](remoteExecCall "remoteExecCall") and **DITCH [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") FOR GOOD!** See [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") for more information.
  + In Arma 2 network communication is done using the [Arma 2: Multiplayer Framework](Arma_2__Multiplayer_Framework "Arma 2: Multiplayer Framework").
* Use the available frameworks and functions for each topic, unless you replace them by third-party ones:
  + [Arma 3: Respawn](Arma_3__Respawn "Arma 3: Respawn")
  + [Arma 3: Revive](Arma_3__Revive "Arma 3: Revive")
  + [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")
  + [Arma 3: Animated Briefing](Arma_3__Animated_Briefing "Arma 3: Animated Briefing")
  + [Arma 3: Animated Opening](Arma_3__Animated_Opening "Arma 3: Animated Opening")
  + [Arma 3: Dynamic Groups](Arma_3__Dynamic_Groups "Arma 3: Dynamic Groups")
  + [Arma 3: Key Frame Animation](Arma_3__Key_Frame_Animation "Arma 3: Key Frame Animation")
  + and most importantly: [Functions](Functions "Functions")

## Performance Impact Table

ⓘ

:   means a heavy impact on performance
:   means an average impact
:   means little to no performance impact.

| Topic | CPU | GPU | Net- work | Solution |
| --- | --- | --- | --- | --- |
| AI unit quantity |  |  |  | * Use [Agents](createAgent "createAgent") whenever possible * The more units there are, the more network updates there will be - hence the impact on both CPU and network. * If a client has a low-end machine, they should not lead a group of many AIs as these would then be locally computed. * [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") allows you to freeze AI that are distant from players. Many distance settings should be set according to the mission.   ⓘ  If you own more than one average computer, you could consider [Headless client](Arma_3__Headless_Client "Arma 3: Headless Client") to offload AI from the server. |
| Object quantity |  |  |  | The less objects, the more FPS you will have.  * Lower the quantity of objects in the mission, such as:   + AI units, agents   + vehicles, simple objects   + weapon attachments (their proxies are [attachedTo](attachedTo "attachedTo"))   + headgear, clothing, vests, backpacks   + head-mounted devices (NVGs, etc.) * Lower [view distance](viewDistance "viewDistance") * Lower [terrain details](setTerrainGrid "setTerrainGrid") * Lower the [Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") threshold * Use [Simple Objects](Arma_3__Simple_Objects "Arma 3: Simple Objects") * Use **Garbage Collection** in order to automatically delete bodies and wreckages:   + Arma 3's Eden-integrated [Garbage Collection](Description.ext#Corpse_.26_wreck_management "Description.ext")   + Arma 2's [Garbage Collector](Garbage_Collector "Garbage Collector")   + Take On Helicopters's [BIS_fnc_GC](BIS_fnc_GC "BIS fnc GC")   ⓘ  Only the *on-screen* objects will strongly impact the GPU. |
| General script mistakes |  |  |  | Having too many scripts running is a cause for severe performance issues and execution delays in singleplayer as well as multiplayer.  * You can track the number of running scripts using [diag_activeScripts](diag_activeScripts "diag activeScripts"); you can also use:   + [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts")   + [diag_activeSQSScripts](diag_activeSQSScripts "diag activeSQSScripts")   + [diag_activeMissionFSMs](diag_activeMissionFSMs "diag activeMissionFSMs") * A common bad practice is to [spawn](spawn "spawn") a function for each units that need it; the good practice would be to have a single script working with an array of units, array that is edited (unit added/removed) whenever needed: { [_x](Magic_Variables#x) <spawn> _myCode; } <forEach> _units; // bad   _units <spawn> _myCode; // good You can use [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts") to ensure you are not clogging your CPU with multiple instances of the same script. * **Not compiling your scripts:** running multiple times the same script with [execVM](execVM "execVM") will make the game read the file every single time; This is an issue, especially if you execute it frequently. <while> { <sleep> 5; <alive> <player> } <do> { <player> <execVM> "myScript.sqf"; }; // bad   <private> _myScript [=](a___b) <compile> <preprocessFileLineNumbers> "myScript.sqf";   <while> { <sleep> 5; <alive> <player> } <do> { <player> <spawn> _myScript; }; // better   <while> { <sleep> 5; <alive> <player> } <do> { <player> <spawn> TAG_fnc_myScript; }; // perfect! see [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") |
| High-frequency scripts |  |  |  | Checking a condition too often is usually a source of poor performance. Does your code execution need to be frame-perfect, or can you afford a delay of a few seconds?  * A [while](while "while")-loop checking without a minimum loop-[sleep](sleep "sleep") time is usually a sign of bad conception. <while> { <true> } // bad if you do not know what you are doing   <while> { <alive> <player> } // better   <while> { <sleep> 1 ; <alive> <player> } // perfect * By default, [Triggers](Trigger "Trigger") check their set condition **every 0.5 second**. If a large area is covered or condition code is too complex, this can become an issue; the triggers should then be converted to scripts if possible. Since [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") it is possible to change trigger intervals, either via [trigger attributes](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes") in [3DEN](offline_stub "Category:Eden Editor"), or via the scripting command [setTriggerInterval](setTriggerInterval "setTriggerInterval"). * [Triggers](Trigger "Trigger") can be made **Server-Side only** to save clients' resources.   ⚠  All of the mission-related calculation (objectives, completion distance, etc.) must be done **server-side**. Local effects should be calculated **client-side**. |
| High-frequency network messages |  |  |  | * Use [publicVariable](publicVariable "publicVariable") wisely; for specific cases, consider [publicVariableServer](publicVariableServer "publicVariableServer") / [publicVariableClient](publicVariableClient "publicVariableClient") * Creating [units](createUnit "createUnit")/[vehicles](createVehicle "createVehicle") globally implies a network synchronisation, keep them to a minimum / at one-point in the mission. * Keep [global effect](Multiplayer_Scripting#Locality "Multiplayer Scripting") commands to a minimum:   + e.g a [setPos](setPos "setPos") will synchronise the unit position to every client, a good practice is to use these commands punctually. If you need a frequent "set position" you may want to look at [attachTo](attachTo "attachTo") depending on your usage.   + [global](Multiplayer_Scripting#Locality "Multiplayer Scripting") [marker commands](offline_stub "Category:Command Group: Markers") always send *all* the marker's information. If you are creating/updating many markers e.g server-side, edit them with [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") commands, except the last one (that will be global) to send the whole marker's status over the network, once. * Lower client's [view distance](viewDistance "viewDistance") in order to lessen its object position update requests |
| Unscheduled code |  |  |  | [Unscheduled code](Scheduler#Unscheduled_Environment "Scheduler") can have a high impact on the framerate, as such code is not subject to the [scheduler](Scheduler "Scheduler")'s management (as its name suggests) and will run without limitation. Cyclic unscheduled low-performance code can make the game unplayable, up to freezing it.  * As only time-critical scripts should run unscheduled, [spawn](spawn "spawn") any other code from unscheduled environment once you have the required results: /* ... */ // unscheduled code   [_var1, _var2] <spawn> TAG_fnc_MyFunction;   /* ... */ // other unscheduled code   ⓘ  See also [Scheduler - Where code starts unscheduled](Scheduler#Where_code_starts_unscheduled "Scheduler"). |

## What Else?

If you have applied all these recommendations and your mission still does not run well in multiplayer (but does in singleplayer),
it might be caused by **mods** that you are running which could be badly, or not at all, optimised.

If you want to be sure, run the same mission with and without mods. If you have a big difference in performance, look no further.

## Performance Diagnostic Tools

### Server Commands

* [#monitor](Multiplayer_Server_Commands#Commands "Multiplayer Server Commands") 5
  + Shows performance information of the server. Interval 0 means to stop monitoring.
* [#monitords](Multiplayer_Server_Commands#Commands "Multiplayer Server Commands") 5
  + Shows performance information in the dedicated server console. Interval 0 means to stop monitoring. (since Arma 3 v1.64)

### Diagnostic Commands

* [Diag. commands only available in Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Diag. command available in all builds](offline_stub "Category:Command Group: Diagnostic")

## See Also

* [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")
* [Code Optimisation](Code_Optimisation "Code Optimisation")
* [Code Best Practices](Code_Best_Practices "Code Best Practices")
* [Performance Profiling](Performance_Profiling "Performance Profiling")
* [Dedmen](offline_stub "User:Dedmen")'s [ArmaScriptProfiler](ArmaScriptProfiler "ArmaScriptProfiler") ([forum post](https://forums.bohemia.net/forums/topic/211626-arma-script-profiler/))

Retrieved from "<https://community.bistudio.com/wiki?title=Mission_Optimisation&oldid=377936>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")