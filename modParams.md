From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Returns list of mod parameters according to given options, values are in same order as the given options.

Groups:
:   [Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

### Syntax

Syntax:
:   modParams [modClass, options]

Parameters:
:   modClass: [String](String "String") - mod classname
:   options: [Array](Array "Array") of [Strings](String "String") - can be: Show text

    | Option | [Data Type](offline_stub "Category:Data Types") | Description |
    | --- | --- | --- |
    | "name" | [String](String "String") | Name to be shown (Arma 3 instead of A3, etc.) |
    | "picture" | [String](String "String") | Picture shown in Mod Launcher |
    | "logo" | [String](String "String") | Logo to be shown in Main Menu |
    | "logoOver" | [String](String "String") | Logo to be shown in Main Menu when mouse is over |
    | "logoSmall" | [String](String "String") | Small version of logo, prepared for drawing small icons |
    | "tooltip" | [String](String "String") | Tooltip to be shown on mouse over |
    | "tooltipOwned" | [String](String "String") | Tooltip to be shown on mouse over the icon when DLC is owned by player |
    | "action" | [String](String "String") | URL to be triggered when mod button is clicked |
    | "actionName" | [String](String "String") | What to put on Action Button |
    | "overview" | [String](String "String") | Overview text visible in expansion menu |
    | "hidePicture" | [Boolean](Boolean "Boolean") | Do not show mod picture icon in the main menu mod list |
    | "hideName" | [Boolean](Boolean "Boolean") | Do not show mod name in the main menu mod list |
    | "defaultMod" | [Boolean](Boolean "Boolean") | Default mods cannot be moved or disabled by Mod Launcher |
    | "serverOnly" | [Boolean](Boolean "Boolean") | Mod does not have to be installed on client in order to play on server with this mod running |
    | "active" | [Boolean](Boolean "Boolean") | Active mod (activated through command line or stored in profile by mod launcher) ⚠  Note that "active" does not actually tell if a mod is actually running. |

    [↑ Back to spoiler's top](#bikisp69c228730b614)

Return Value:
:   [Array](Array "Array") - retrieved requested data on success or empty array []

### Examples

Example 1:
:   _data [=](a___b) modParams ["Kart", ["name", "logo", "picture"]];

### Additional Information

See also:
:   [configSourceModList](configSourceModList "configSourceModList") [configSourceMod](configSourceMod "configSourceMod")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=modParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 24, 2017 - 21:25 (UTC)
:   This command used to spam .[rpt](rpt "rpt") when queried mod didn't exist, making it little awkward to use for testing if mod is active. For example:

    _superDuperModEnabled [=](a___b) modParams ["super_duper", ["active"]] <param> [0, <false>];

    Since v1.69 the command would fail silently if mod didn't exist, but would still log .rpt error if the mod name passed to the command was empty or there was an error processing one of the passed options.

[heyoxe](offline_stub "User:Heyoxe") - [c](offline_stub "Special:Contributions/heyoxe")
:   Posted on Feb 26, 2021 - 16:42 (UTC)
:   For each value, it will first read the value from the mod.cpp file, if the value is not in it (or the files does not exist), it will try to read it from the CfgMods entry as long as it has the **exact** same name. If you try to get "name" and the command cannot find it in either of those locations, it will return the same value as the modClass input.  
    In practice, this means that content from user mods will always be read from mod.cpp and never from the CfgMods.

[mikero](offline_stub "User:Mikero") - [c](offline_stub "Special:Contributions/mikero")
:   Posted on Oct 07, 2021 - 16:21 (UTC)
:   Later versions of PboProject and its friends with arma as the intended engine, will **never** allow a cfgmods to appear in a pbo. Instead, it will scribble it out to a mod.cpp in the mods\ folder that this pbo was intended for.

Retrieved from "<https://community.bistudio.com/wiki?title=modParams&oldid=329409>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")