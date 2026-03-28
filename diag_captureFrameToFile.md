From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe")/[Profiling](Performance_Profiling "Performance Profiling") branch(es).

### Description

Description:
:   This command starts counting frames from the moment it is executed and when the count reaches the number passed as param, the current frame is captured and
    written to a log file in the same directory as the [.rpt file](Crash_Files "Crash Files").  
    The full Path to the log file is logged to simultaneously.  
    The data in the log file can be copied and pasted into the [diag_captureFrame](diag_captureFrame "diag captureFrame") UI dialog to get a visualisation later on.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

### Syntax

Syntax:
:   diag_captureFrameToFile frame

Parameters:
:   frame: [Number](Number "Number") - next n-th frame to be captured

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   diag_captureFrameToFile 1; //capture the first frame after command execution

Example 2:
:   diag_captureFrameToFile 24; //capture 24th frame after command execution

### Additional Information

See also:
:   [Performance Profiling](Performance_Profiling "Performance Profiling") [diag_captureSlowFrame](diag_captureSlowFrame "diag captureSlowFrame") [diag_logSlowFrame](diag_logSlowFrame "diag logSlowFrame") [diag_captureFrame](diag_captureFrame "diag captureFrame") [logEntities](logEntities "logEntities") [exportJIPMessages](exportJIPMessages "exportJIPMessages")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_captureFrameToFile&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_captureFrameToFile&oldid=318853>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Arma 3: Scripting Commands: Profiling Branch](offline_stub "Category:Arma 3: Scripting Commands: Profiling Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")