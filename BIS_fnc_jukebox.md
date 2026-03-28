From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.08") [1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")

Hover & click on the images for description

### Description

Description:
:   Plays music, depending on the player group status.

    ⓘ

    If no music classes are given, the function will get them from config automatically.

Execution:
:   [call](call "call")

Groups:
:   [Sound](offline_stub "Category:Function Group: Sound")

### Syntax

Syntax:
:   [function, parameters] call BIS_fnc_jukebox

Parameters:
:   function: [String](String "String") - (Optional, default "initialize") can be one of:

    * "initialize"
    * "terminate"
    * "readContainerFromConfig"
    * "isInitialized"
    * "forceBehaviour"
    * "status"
    * "randomMusic"
    * "selectMusic"
    * "playMusic"
    * "nearEnemies"
    * "hasContact"
    * "isContact"
    * "isStealth"
    * "isCombat"
    * "isSafe"
    * "onEachFrame"
:   parameters: [Array](Array "Array") - (Optional)

    * **"initialize"**: [stealthMusics, combatMusics, safeMusics, volume, transition, radius, executionRate, noRepeat]
      + stealthMusics: [Array](Array "Array") of [Strings](String "String")
      + combatMusics: [Array](Array "Array") of [Strings](String "String")
      + safeMusics: [Array](Array "Array") of [Strings](String "String")
      + volume: [Number](Number "Number")
    * **"terminate"**: none
    * **"readContainerFromConfig"**: [wantedTheme]
    * **"isInitialized"**: none
    * **"forceBehaviour"**: [behaviour]
      + behaviour: [String](String "String") - can be "stealth", "combat" or "safe". Any other value will reset the forced behaviour.
    * **"status"**: none
    * **"randomMusic"**: [container]
      + container: [Array](Array "Array") of [Strings](String "String") - music list to choose from
    * **"selectMusic"**: none
    * **"playMusic"**: [musicName]
      + musicName: [String](String "String")
    * **"nearEnemies"**: none
    * **"hasContact"**: none
    * **"isContact"**: none
    * **"isStealth"**: none
    * **"isCombat"**: none
    * **"isSafe"**: none
    * **"onEachFrame"**: none

Return Value:
:   * [Array](Array "Array") for:
      + "readContainerFromConfig"
      + "nearEnemies" - a list of enemies nearby

    * [Boolean](Boolean "Boolean") for:
      + "isInitialized"
      + "hasContact"
      + "isContact"
      + "isStealth"
      + "isCombat"
      + "isSafe"

    * [String](String "String") for:
      + "status" - can be "stealth", "combat", "safe" or "error"
      + "randomMusic" - one of the available musics
      + "selectMusic"

    * [Nothing](Nothing "Nothing") for:
      + "initialize"
      + "terminate"
      + "forceBehaviour"
      + "playMusic"
      + "onEachFrame"

### Examples

Example 1:
:   [] <call> BIS_fnc_jukebox;

### Additional Information

See also:
:   [playMusic](playMusic "playMusic") [BIS_fnc_music](BIS_fnc_music "BIS fnc music")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_jukebox&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_jukebox&oldid=352108>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sound](offline_stub "Category:Function Group: Sound")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")