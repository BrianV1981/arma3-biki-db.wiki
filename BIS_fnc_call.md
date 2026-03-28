From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Execute given code with or without parameter.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50"), use [remoteExec](remoteExec "remoteExec")/[remoteExecCall](remoteExecCall "remoteExecCall") instead.

Execution:
:   [call](call "call")

Groups:
:   [Program Flow](offline_stub "Category:Function Group: Program Flow")

### Syntax

Syntax:
:   [params, code] call BIS_fnc_call

Parameters:
:   params: [Anything](Anything "Anything") - function arguments
:   code: [Code](Code "Code") - function code

Return Value:
:   [Anything](Anything "Anything")

### Alternative Syntax

Syntax:
:   code call BIS_fnc_call

Parameters:
:   code: [Code](Code "Code")

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   Show a message for the current player.

    [["Hello"], {<hint> ([_this](Magic_Variables#this) <select> 0);}] <call> BIS_fnc_call;

Example 2:
:   Alternative syntax

    { <hint> "Hello"; } <call> BIS_fnc_call;

### Additional Information

See also:
:   [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall") [BIS_fnc_spawn](BIS_fnc_spawn "BIS fnc spawn") [BIS_fnc_execVM](BIS_fnc_execVM "BIS fnc execVM") [BIS_fnc_execFSM](BIS_fnc_execFSM "BIS fnc execFSM") [BIS_fnc_execRemote](BIS_fnc_execRemote "BIS fnc execRemote")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_call&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Strangepete](offline_stub "User:Strangepete") - [c](offline_stub "Special:Contributions/Strangepete")
:   Posted on Nov 30, 2014 - 02:22 (UTC)
:   As of writing (ver. 1.37) BIS_fnc_call is only a wrapper for [BIS_fnc_spawn](BIS_fnc_spawn "BIS fnc spawn"). Both functions use [call](call "call") to execute the code.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_call&oldid=327597>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Program Flow](offline_stub "Category:Function Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")