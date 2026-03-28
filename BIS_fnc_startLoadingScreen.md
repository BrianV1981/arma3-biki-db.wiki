From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.58") [0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")

Hover & click on the images for description

### Description

Description:
:   Register a loading screen. Start the loading when it is the first one registered.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    The loading screen can be force-ended with the [ENDLOAD cheat code](Arma_3__Cheats#ENDLOAD "Arma 3: Cheats").

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [screenId, layout] call BIS_fnc_startLoadingScreen

Parameters:
:   screenId: [String](String "String") - screen ID, will be used in [BIS_fnc_endLoadingScreen](BIS_fnc_endLoadingScreen "BIS fnc endLoadingScreen")
:   layout: [String](String "String") - loading text. *has no effect in Arma 3*

Return Value:
:   [Boolean](Boolean "Boolean") - true when registered

### Examples

Example 1:
:   ["myLoadingScreen", "Loading… wait for my splendid™ mission!"] <call> BIS_fnc_startLoadingScreen;
    <uiSleep> 3;
    "myLoadingScreen" <call> <BIS_fnc_endLoadingScreen>;

### Additional Information

See also:
:   [BIS_fnc_endLoadingScreen](BIS_fnc_endLoadingScreen "BIS fnc endLoadingScreen") [startLoadingScreen](startLoadingScreen "startLoadingScreen") [endLoadingScreen](endLoadingScreen "endLoadingScreen")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_startLoadingScreen&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_startLoadingScreen&oldid=369455>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")