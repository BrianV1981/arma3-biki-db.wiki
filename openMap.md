From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.03") [1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Opens or closes in-game map.

    ⚠

    If forced param is set to [true](true "true") and map is set to open, when the map is opened it cannot be closed manually and the user can get stuck requiring the game restart.

    Make sure you provide scripted mechanics to resolve this, should you need to force the map.

    Useful when you wish to keep user for example on respawn screen, where they could still interact with the map but cannot enter the game until the time is up.

Groups:
:   [Map](offline_stub "Category:Command Group: Map")[Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   openMap show

Parameters:
:   show: [Boolean](Boolean "Boolean") - if [true](true "true") opens map, if [false](false "false") closes map, provided it is not *forced*

Return Value:
:   [Boolean](Boolean "Boolean") - equivalent of [visibleMap](visibleMap "visibleMap")

### Alternative Syntax

Syntax:
:   openMap [show, forced]

Parameters:
:   show: [Boolean](Boolean "Boolean") - if [true](true "true") opens map, if [false](false "false") closes map, provided it is not *forced*.
:   forced: [Boolean](Boolean "Boolean") - if [true](true "true") keeps map from closing when map is open. [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") if [false](false "false"), forces map to stay closed if *show* is [false](false "false") (see [Example 1](#Example_1))

Return Value:
:   [Boolean](Boolean "Boolean") - equivalent of [visibleMap](visibleMap "visibleMap")

### Examples

Example 1:
:   openMap [<true>, <false>]; // opens map normally
    openMap [<false>, <false>]; // closes an opened map normally
    openMap [<true>, <true>]; // force opens map and keeps it open (the user cannot close it on their own)
    openMap [<false>, <true>]; // since Arma 3 2.06: prevents map from opening, closes open map and forces it to stay close (the user cannot open it on their own)

### Additional Information

See also:
:   [forceMap](forceMap "forceMap") [forcedMap](forcedMap "forcedMap") [visibleMap](visibleMap "visibleMap") [showMap](showMap "showMap") [shownMap](shownMap "shownMap")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=openMap&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Fraali](offline_stub "User:Fraali (page does not exist)") - [c](offline_stub "Special:Contributions/Fraali")
:   Posted on Dec 08, 2021 - 11:00 (UTC)
:   (**As of Arma 3 ver.2.06.148470**)   
    Trying to close a map using openMap <false> inside of a map event handler like

    <addMissionEventHandler> ["Map", { openMap <false> }];

    will cause the game to crash.  
    To fix this, please use it inside of a spawned script.

    <addMissionEventHandler> ["Map", { 0 <spawn> { openMap <false> }; }];

      
    This should stop any issue of crashing when you close the map.

Retrieved from "<https://community.bistudio.com/wiki?title=openMap&oldid=349654>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Map](offline_stub "Category:Command Group: Map")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")