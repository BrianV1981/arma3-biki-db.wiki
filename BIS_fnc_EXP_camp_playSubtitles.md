From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Displays the given subtitles at the correctly defined moments. Each array added to the parameters represents one subtitle.

    ⓘ

    Subtitles can be cancelled by setting BIS_fnc_EXP_camp_playSubtitles_terminate to [true](true "true").

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [subtitleDetail1, subtitleDetail2, ...] spawn BIS_fnc_EXP_camp_playSubtitles

Parameters:
:   subtitleDetailN: [Array](Array "Array") - format [speaker, text, timing]:

    * speaker: [String](String "String") - speaker's name
    * text: [String](String "String") - subtitle
    * timing: [Number](Number "Number") - time at which the subtitle is played

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if successful, [false](false "false") if not

### Examples

Example 1:
:   [
    ["CROSSROAD", "Mission is a go, I repeat, mission is a go! Crossroad, out.", 0]
    ] <spawn> BIS_fnc_EXP_camp_playSubtitles; // shows a subtitle immediately

Example 2:
:   [
    ["Speaker1", "Subtitle1", 0],
    ["Speaker2", "Subtitle2", 5],
    ["Speaker3", "Subtitle3", 10],
    ["Speaker4", "Subtitle4", 15]
    ] <spawn> BIS_fnc_EXP_camp_playSubtitles; // displays 4 subtitles with 5 seconds between them
    <sleep> 7;
    BIS_fnc_EXP_camp_playSubtitles_terminate [=](a___b) <true>; // closes subtitles

### Additional Information

See also:
:   [Conversations](Conversations "Conversations") [BIS_fnc_showSubtitle](BIS_fnc_showSubtitle "BIS fnc showSubtitle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_playSubtitles&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_playSubtitles&oldid=364461>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")