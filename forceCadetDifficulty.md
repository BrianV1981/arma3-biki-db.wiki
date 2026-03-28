From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Forces showCadetHints and showCadetWP global Cadet [Arma 3 difficulty](Arma_3__Difficulty_Settings "Arma 3: Difficulty Settings"), returns previous settings.

Groups:
:   [Difficulty](offline_stub "Category:Command Group: Difficulty")

### Syntax

Syntax:
:   forceCadetDifficulty [showCadetHints, showCadetWP]

Parameters:
:   showCadetHints: [Boolean](Boolean "Boolean") - showCadetHints difficulty
:   showCadetWP: [Boolean](Boolean "Boolean") - showCadetWP difficulty

Return Value:
:   [Array](Array "Array") of [Booleans](Boolean "Boolean") - [prev_showCadetHints, prev_showCadetWP]

### Examples

Example 1:
:   <private> _previousSettings [=](a___b) forceCadetDifficulty [<true>, <false>];

Example 2:
:   <private> _fnc_forceCadetDifficulty [=](a___b)
    {
    <params> ["_OKButtonPressed"];
    <if> (_OKButtonPressed) <then>
    {
    forceCadetDifficulty (<switch> (<toLowerANSI> <configName> ((<configFile> [>>](config_greater_greater_name) "CfgDifficultyPresets") <select> <difficulty>)) <do>
    {
    <case> "recruit";
    <case> "regular"[:](a___b)
    {
    // showCadetHints = 1;
    // showCadetWP = 1;
    [<true>, <true>]
    };
    <case> "veteran"[:](a___b)
    {
    // showCadetHints = 0;
    // showCadetWP = 1;
    [<false>, <true>]
    };
    <default>
    {
    // showCadetHints = 0;
    // showCadetWP = 0;
    [<false>, <false>]
    };
    });
    };
    };
    [<true>] <call> _fnc_forceCadetDifficulty;
    [<missionNamespace>, "OnGameOptionsExited", _fnc_forceCadetDifficulty] <call> <BIS_fnc_addScriptedEventHandler>;

### Additional Information

See also:
:   [difficulty](difficulty "difficulty") [cadetMode](cadetMode "cadetMode") [hintCadet](hintCadet "hintCadet") [Arma 3 Scripted Event Handlers](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forceCadetDifficulty&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=forceCadetDifficulty&oldid=310147>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Difficulty](offline_stub "Category:Command Group: Difficulty")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")