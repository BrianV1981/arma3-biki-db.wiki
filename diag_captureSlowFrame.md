From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63") [1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe")/[Profiling](Performance_Profiling "Performance Profiling") branch(es).

### Description

Description:
:   [![CaptureSlowFrame.jpg](/wikidata/images/thumb/6/67/CaptureSlowFrame.jpg/200px-CaptureSlowFrame.jpg)](offline_stub)

    Opens "capture frame" dialog if current frame exceeds set threshold in seconds. One can indicate to either capture duration of a specific profiling selection or the total duration of the frame.
    The selection names can be obtained by expanding the profiling tree. Clicking on a tree item will highlight the item on the graph and vice versa.
    The GUI also provides method of copying of the displayed data to clipboard.

    ⓘ

    **Chrome export format**:

    Capturing to file also creates a .trace file, which can be imported into chrome://tracing (in chromium based webbrowsers), or <https://ui.perfetto.dev/>

    The same format can be exported by pressing the "COPY ALL" button, in the capture frame UI, with `Ctrl` key being held down.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

### Syntax

Syntax:
:   diag_captureSlowFrame [section, threshold, frameSkip, toFile, continuousCounter]

Parameters:
:   section: [String](String "String") - **case-sensitive**; some of the selections:

    :   | Render | Main Thread | Visualize | Mjob |
        | --- | --- | --- | --- |
        | * bgD3D | * total * sLoop (for dedicated server) * cLoop (for headless client) * memAl | * visul | * Mjob |

:   threshold: [Number](Number "Number") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") [String](String "String")

    * [Number](Number "Number"): section duration in seconds. 0 captures always **IF** the section you gave as section filter appears inside the given frame. "total" always appears, while "callExt" might not always appear for example.
    * [String](String "String"): number with unit (s / ms / us / ns / fps, e.g "30fps" - see [SI prefixes](https://en.wikipedia.org/wiki/Second#SI_multiples) for more unit information)

      ⚠

      The capture happens "when the section/scope duration is larger/longer than this", except with "fps" where it is "when smaller/lower".

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.18") [1.18](offline_stub "Category:Introduced with Arma 3 version 1.18")
:   frameSkip: [Number](Number "Number") - (Optional, default 0) number of frames to ignore before measuring

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   toFile: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if true, doesn't open UI and writes straight to file. If logging to file, it automatically also outputs a .trace file. Note: even if false it might still force to file if it doesn't have a UI, like a server or HC

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   continuousCounter: [Number](Number "Number") - (Optional, default 0) captures N slow frames. 0 or 1 will only capture one frame - do **not** set it to negative! Can be aborted by running [diag_captureFrame](diag_captureFrame "diag captureFrame") or another diag_captureSlowFrame usage

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   diag_captureSlowFrame ["total", 0.003];

Example 2:
:   diag_captureSlowFrame ["total", "0.003s"];

Example 3:
:   diag_captureSlowFrame ["total", "3ms"];

Example 4:
:   diag_captureSlowFrame ["total", "333fps"];

Example 5:
:   diag_captureSlowFrame ["memAl", 0.0001, 30];

Example 6:
:   diag_captureSlowFrame ["total", 0, 0, <false>, 3]; // opens the capture UI three times

### Additional Information

See also:
:   [Arma 3: Diagnostics Exe](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") [Performance Profiling](Performance_Profiling "Performance Profiling") [Arma 3: Cheats](Arma_3__Cheats "Arma 3: Cheats") [Admin chat commands](Multiplayer_Server_Commands#Performance_Profiling "Multiplayer Server Commands") [diag_captureFrameToFile](diag_captureFrameToFile "diag captureFrameToFile") [diag_captureFrame](diag_captureFrame "diag captureFrame") [diag_logSlowFrame](diag_logSlowFrame "diag logSlowFrame") [logEntities](logEntities "logEntities") [exportJIPMessages](exportJIPMessages "exportJIPMessages")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_captureSlowFrame&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_captureSlowFrame&oldid=370412>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Arma 3: Scripting Commands: Profiling Branch](offline_stub "Category:Arma 3: Scripting Commands: Profiling Branch")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Performance Profiling](offline_stub "Category:Command Group: Performance Profiling")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")