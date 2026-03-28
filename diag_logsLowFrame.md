From Bohemia Interactive Community

(Redirected from [diag logsLowFrame](index "diag logsLowFrame"))

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63") [1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")

Hover & click on the images for description

### Description

Description:
:   Log all frames, where section takes longer than the threshold (in seconds).

    ⓘ

    Only available in specific builds. See [Performance Profiling](Performance_Profiling "Performance Profiling") for details.

    ⚠

    This command is not implemented in **Arma 3** builds. [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") Use [diag_captureSlowFrame](diag_captureSlowFrame "diag captureSlowFrame") with **toFile** parameter instead. Or [admin chat commands](Multiplayer_Server_Commands#Performance_profiling "Multiplayer Server Commands") for server side captures.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")

### Syntax

Syntax:
:   diag_logSlowFrame [section, threshold]

Parameters:
:   section: [String](String "String")
:   threshold: [Number](Number "Number") - duration of frame in seconds

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   diag_logSlowFrame ['total', 0.3];

### Additional Information

See also:
:   [Performance Profiling](Performance_Profiling "Performance Profiling") [diag_captureFrame](diag_captureFrame "diag captureFrame") [diag_captureSlowFrame](diag_captureSlowFrame "diag captureSlowFrame") [diag_captureFrameToFile](diag_captureFrameToFile "diag captureFrameToFile") [Admin chat commands](Multiplayer_Server_Commands#Performance_Profiling "Multiplayer Server Commands")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_logSlowFrame&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_logSlowFrame&oldid=370296>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")