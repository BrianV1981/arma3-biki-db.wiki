From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Attempts to run given code with given arguments given number of cycles in unscheduled environment and returns average time it took to run the code as well as actual number of executions performed.
    The command will return as soon as possible if the tested code is slow and the duration of the command exceeds 1 second.
    Engine alternative to [BIS_fnc_codePerformance](BIS_fnc_codePerformance "BIS fnc codePerformance").

Multiplayer:
:   For security purposes, this command will only run for 1 cycle in multiplayer, unless in-game [debug console](Arma_3__Debug_Console "Arma 3: Debug Console") is available via [description.ext](Description.ext "Description.ext") option or [Eden](offline_stub "Category:Eden Editor") attribute setting.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

### Syntax

Syntax:
:   diag_codePerformance [code, arguments, cycles]

Parameters:
:   code: [Code](Code "Code") - code to compare performance
:   arguments: [Anything](Anything "Anything") - (Optional, default [nil](nil "nil")) arguments to pass to the code in _this variable. Default: [nil](nil "nil")
:   cycles: [Number](Number "Number") - (Optional, default 100000) wanted number of cycles to run the given code. > 1000 is recommended

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
:   ignoreTimeLimit: [Boolean](Boolean "Boolean") - (Optional, default false) - ignore the 1 second timelimit, and always run the provided number of cycles (except in multiplayer)

Return Value:
:   [Array](Array "Array") with [duration, cycles]

    * duration: [Number](Number "Number") - average duration of 1 execution in milliseconds
    * cycles: [Number](Number "Number") - actual number of cycles executed

### Examples

Example 1:
:   <private> _result [=](a___b) diag_codePerformance [{ <private> _a [=](a___b) 123; }, 0, 10000];

### Additional Information

See also:
:   [diag_log](diag_log "diag log") [BIS_fnc_codePerformance](BIS_fnc_codePerformance "BIS fnc codePerformance") [Code Optimisation](Code_Optimisation "Code Optimisation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_codePerformance&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_codePerformance&oldid=377699>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")