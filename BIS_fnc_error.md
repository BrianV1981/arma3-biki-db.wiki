From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   [![BIS fnc error.png](/wikidata/images/thumb/5/5b/BIS_fnc_error.png/300px-BIS_fnc_error.png)](offline_stub)

    Logs an error message and shows an ingame error message. The message is shown when either of the following is true:

    * In [2D Editor](2D_Editor "2D Editor")
    * In [Eden Editor](Eden_Editor "Eden Editor") via [BIS_fnc_3DENNotification](BIS_fnc_3DENNotification "BIS fnc 3DENNotification")
    * Display 313 ([Eden Editor](Eden_Editor "Eden Editor") display) is available
    * <profileNamespace> <getVariable> ["BIS_fnc_init_displayErrors", <false>] is set to <true>.

    **Output format:**

    * In multiplayer ([isMultiplayer](isMultiplayer "isMultiplayer")) the function will add the [profileName](profileName "profileName") in front of the message
    * If _fnc_error_exit is set to <true> before the function call, the log message will display HALT: instead of ERROR:
    * If function is called from within another function, the name of the parent function will be displayed. This can be overwritten by setting [_fnc_scriptName](Magic_Variables#fnc_scriptName) to a custom value

    ⓘ

    [allowFunctionsLog](Description.ext#allowFunctionsLog "Description.ext") has to be set to **1** in [Description.ext](Description.ext "Description.ext") for this function to have any effect.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [message, param1, ..., paramN] call BIS_fnc_error

Parameters:
:   message: [String](String "String") - ([formatted](format "format")) logged message
:   param1..paramN: [Anything](Anything "Anything") - (Optional) [format](format "format") arguments, if any

Return Value:
:   [Array](Array "Array") in format: [message, param1..paramN]

### Examples

Example 1:
:   ["Player is too far away (%1 metres)", <round> (<player> <distance> [0, 0, 0])] <call> BIS_fnc_error;

Example 2:
:   // some useful function cases
    <if> ([!](__a)<isServer>) <exitWith> { ["This function must run on the server"] <call> BIS_fnc_error };
    <if> ([!](__a)<hasInterface>) <exitWith> { ["This function must not run on a headless machine"] <call> BIS_fnc_error };
    <if> ([!](__a)<local> _vehicle) <exitWith> { ["This function must run on the vehicle owner's machine"] <call> BIS_fnc_error };

Example 3:
:   // Change rpt log to "HALT" indicating that function exited
    <private> _fnc_error_exit [=](a___b) <true>;
    <if> (exitHere) <exitWith>
    {
    "Some error message!" <call> BIS_fnc_error; // Output in rpt: "log: HALT: [BIS_fnc_debugConsoleExec] Some error message!"
    };

Example 4:
:   <private> [_fnc_scriptName](Magic_Variables#fnc_scriptName) [=](a___b) "My_Awesome_Custom_Function";
    "Some error message!" <call> BIS_fnc_error; // Output in rpt: "log: ERROR: [My_Awesome_Custom_Function] Some error message!"

### Additional Information

See also:
:   [BIS_fnc_errorMsg](BIS_fnc_errorMsg "BIS fnc errorMsg") [BIS_fnc_log](BIS_fnc_log "BIS fnc log") [BIS_fnc_logFormat](BIS_fnc_logFormat "BIS fnc logFormat") [BIS_fnc_logFormatServer](BIS_fnc_logFormatServer "BIS fnc logFormatServer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_error&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_error&oldid=352467>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")