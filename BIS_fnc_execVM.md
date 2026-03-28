From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   🕖

    This information is **obsolete** as of Arma 3 v1.50. Reason: use [remoteExec](remoteExec "remoteExec")/[remoteExecCall](remoteExecCall "remoteExecCall") instead.

    [execVM](execVM "execVM") desired script with desired argument(s). This function is only really useful when combined with [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") to execute a script remotely.

Execution:
:   [call](call "call")

Groups:
:   [Program Flow](offline_stub "Category:Function Group: Program Flow")

### Syntax

Syntax:
:   filename call BIS_fnc_execVM

Parameters:
:   filename: [String](String "String")

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - can be used to determine (via [scriptDone](scriptDone "scriptDone")) when the script has finished.

### Alternative Syntax

Syntax:
:   [arguments, filename] call BIS_fnc_execVM

Parameters:
:   arguments: [Anything](Anything "Anything") - arguments are passed to script as magic variable [_this](Magic_Variables#this "Magic Variables").
:   filename: [String](String "String")

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - can be used to determine (via [scriptDone](scriptDone "scriptDone")) when the script has finished.

### Examples

Example 1:
:   "Bonus\initializeExtras.sqf" <call> BIS_fnc_execVM;

Example 2:
:   [<player>, "reposition.sqf"] <call> BIS_fnc_execVM;

Example 3:
:   // before Arma 3 v1.50
    [[[_param1, _param2], "addBonus.sqf"], "BIS_fnc_execVM", <true>] <call> <BIS_fnc_MP>;
    // since Arma 3 v1.50
    [[_param1, _param2], "addBonus.sqf"] <remoteExec> ["execVM"];

### Additional Information

See also:
:   [BIS_fnc_execFSM](BIS_fnc_execFSM "BIS fnc execFSM") [BIS_fnc_execRemote](BIS_fnc_execRemote "BIS fnc execRemote") [BIS_fnc_spawn](BIS_fnc_spawn "BIS fnc spawn") [BIS_fnc_call](BIS_fnc_call "BIS fnc call")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_execVM&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_execVM&oldid=336359>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Program Flow](offline_stub "Category:Function Group: Program Flow")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")