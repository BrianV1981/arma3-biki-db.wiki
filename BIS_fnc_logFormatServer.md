From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Logs (using [diag_log](diag_log "diag log")) a debug message ([profileName](profileName "profileName"), [playerUID](getPlayerUID "getPlayerUID"), [_fnc_scriptName](Magic_Variables#fnc_scriptName "Magic Variables"), provided text) to **server**'s [.RPT](Crash_Files "Crash Files"). In singleplayer, [BIS_fnc_logFormat](BIS_fnc_logFormat "BIS fnc logFormat") is used.

    ⓘ

    [allowFunctionsLog](Description.ext#allowFunctionsLog "Description.ext") has to be set to **1** in [Description.ext](Description.ext "Description.ext") for this function to have any effect.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [text, argument1, argument2, ...] call BIS_fnc_logFormatServer

Parameters:
:   text: [String](String "String") or [Anything](Anything "Anything") - text using [format](format "format") standard (with %). Any non-[String](String "String") value will be converted (with [str](str "str"))
:   argument1..n: [Anything](Anything "Anything") - same as [format](format "format") arguments - referenced in *text* as %1, %2 etc

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   <private> _currentFPS [=](a___b) <diag_fps>;
    <if> (_currentFPS [<](a_less_b) 10) <then>
    {
    ["Player %1 has performance issues (%2 FPS)", <name> <player>, _currentFPS] <call> BIS_fnc_logFormatServer;
    };

### Additional Information

See also:
:   [BIS_fnc_error](BIS_fnc_error "BIS fnc error") [BIS_fnc_logFormat](BIS_fnc_logFormat "BIS fnc logFormat") [BIS_fnc_errorMsg](BIS_fnc_errorMsg "BIS fnc errorMsg") [BIS_fnc_log](BIS_fnc_log "BIS fnc log")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_logFormatServer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_logFormatServer&oldid=351746>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")