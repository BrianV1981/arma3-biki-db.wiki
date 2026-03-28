From Bohemia Interactive Community

Categories: [To-do](offline_stub "Category:To-do")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Arma 3: Troubleshooting](offline_stub "Category:Arma 3: Troubleshooting")[Scripting Topics](offline_stub "Category:Scripting Topics")

🚧

**[TODO](offline_stub "Category:To-do"):** Sort out overlap between this page and the [Crash Files](Crash_Files "Crash Files") page.

⚠

See [Arma 3 Known Issues](https://dev.arma3.com/known-issues).

### Error types

Errors can be Normal, or DebugOnly. If it is DebugOnly, the error will only show when Arma 3 is in [debug mode](Arma_3__Debug_Mode "Arma 3: Debug Mode").

Errors can also occur with, or without context. This is additional information about where the error occurs to improve the experience of debugging. However, even if an error occurs, additional context for the error will only be shown if Arma 3 is in [debug mode](Arma_3__Debug_Mode "Arma 3: Debug Mode")

### Script errors

| Error | Type | Description | Example |
| --- | --- | --- | --- |
| Generic Error in Expression | Normal | The type of an argument to a command is incorrect. | <systemChat> 10 |
| A command that can only be run in a [scheduled environment](Scheduler#Scheduled_Environment "Scheduler") was instead run in an [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") ([sleep](sleep "sleep"), [spawn](spawn "spawn")) | <sleep> 10 |
| Zero Divisor | Normal | A number was divided by 0 | 10 [/](a___b) 0 |
| An array index was accessed that doesn't exist | [1,2,3] <select> 20 |
| Attempt to override final function | Normal | A [compileFinaled](compileFinal "compileFinal") function was attempted to be overwritten | <BIS_fnc_endMission> [=](a___b) {<systemChat> "Trying to do bad things"} |
| getVariable called on null object | DebugOnly | [getVariable](getVariable "getVariable") was called on a null namespace | <objNull> <getVariable> "varname" |
| getVariable called on null group | <grpNull> <getVariable> "varname" |
| Serialization of Control variables is not implemented | Normal | [Control](Control "Control") variables cannot be saved by the game when a mission is saved, as they are specific to the time it was loaded. This means that this error will occur if such an item is saved in [missionNamespace](missionNamespace "missionNamespace") or if any script using control variables didn't run the [disableSerialization](disableSerialization "disableSerialization") command first.   To fix this you can store [Control](Control "Control") values in [uiNamespace](uiNamespace "uiNamespace") instead and make sure that any scripts handling these variables have [disableSerialization](disableSerialization "disableSerialization") set. | cant_put_that_here [=](a___b) <allControls> (<allDisplays> [#](a_hash_b) 0) |

### Stringtable errors

| Error | Type | Description | Example |
| --- | --- | --- | --- |
| Unsupported language English in stringtable | Normal | This happens if an entry was not found in the desired language e.g., English | N/A |

### Config errors

| Error | Type | Description | Example |
| --- | --- | --- | --- |
| Cannot delete class xxxx, it is referenced somewhere (used as a base class probably) | Normal | This happens if you try and delete a config entry that is inherited by another class. For more info see [delete](Class_Inheritance#delete "Class Inheritance") | N/A |
| Updating base class RscShortcutButton->RscButton... | Normal | Caused by inheriting from wrong config while modifiying an existing base class. Currently Arma 3 has a lot of these issues out of the box. |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Error_Messages&oldid=340811>"

[Categories](offline_stub "Special:Categories"):

* [To-do](offline_stub "Category:To-do")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Arma 3: Troubleshooting](offline_stub "Category:Arma 3: Troubleshooting")
* [Scripting Topics](offline_stub "Category:Scripting Topics")