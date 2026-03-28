From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Shows advanced hint to player.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [classes, duration1, condition1, duration2, condition2, showing, onlyFullHint, onlyOnce, useSound] call BIS_fnc_advHint

Parameters:
:   **classes**: [Array](Array "Array") - array in format ["hint main class", "hint class"]
:   **duration1**: [Number](Number "Number") - (Optional, default 15) duration of short hint in seconds
:   **condition1**: [String](String "String") - (Optional, default "") condition for hiding the short hint
:   **duration2**: [Number](Number "Number") - (Optional, default 35) duration of full hint in seconds
:   **condition2**: [String](String "String") - (Optional, default "") condition for hiding the full hint
:   **showing**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true shows hint even if tutorial hints are disabled in game settings
:   **onlyFullHint**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true shows full hint without using of short hint
:   **onlyOnce**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) show the hint in mission only once (true) or multiple times (false)
:   **useSound**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) true plays a sound when the hint is opened

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [["Common", "GPS"]] <call> BIS_fnc_advHint;

Example 2:
:   [["Common", "GPS"], 15, "", 35, "", <false>, <false>, <false>, <true>] <call> BIS_fnc_advHint; // default

### Additional Information

See also:
:   [Advanced Hints](Arma_3__Advanced_Hints__Field_Manual_ "Arma 3: Advanced Hints (Field Manual)") [BIS_fnc_advHintFormat](BIS_fnc_advHintFormat "BIS fnc advHintFormat") [BIS_fnc_advHintCall](BIS_fnc_advHintCall "BIS fnc advHintCall") [BIS_fnc_advHintArg](BIS_fnc_advHintArg "BIS fnc advHintArg")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_advHint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sixtyfour](offline_stub "User:Sixtyfour") - [c](offline_stub "Special:Contributions/Sixtyfour")
:   Posted on Aug 13, 2016 - 12:09 (UTC)
:   This command will not do anything for players who have "Tutorial Hints" disabled in their Options > Game difficulty settings or on servers that disable it in their relevant difficulty preset.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_advHint&oldid=327971>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")