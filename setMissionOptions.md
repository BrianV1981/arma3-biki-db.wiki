From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets various mission options. The options are automatically reset between missions and are saved/restored with the save system.  
    Available Options:

    * IgnoreNoDamage: [Boolean](Boolean "Boolean") - (default [false](false "false")) [true](true "true") to filter out no change in damage from [HandleDamage](Arma_3__Event_Handlers#HandleDamage "Arma 3: Event Handlers") calls
    * IgnoreFakeHeadHit: [Boolean](Boolean "Boolean") - (default [false](false "false")) [true](true "true") to filter out FakeHeadHit context from [HandleDamage](Arma_3__Event_Handlers#HandleDamage "Arma 3: Event Handlers") calls
    * IgnoreUpsideDownDamage: [Boolean](Boolean "Boolean") - (default [false](false "false")) [true](true "true") to ignore some minor upside down damage accumulation for a helicopter
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") SnakesCanOpenDoors: [Boolean](Boolean "Boolean") - (default [false](false "false")) [true](true "true") to revert to legacy behaviour when snakes would open doors when entering houses
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") AIThinkOnlyLocal: [Boolean](Boolean "Boolean") - (default [false](false "false")) [true](true "true") to disable processing targetting data for remote AI units, [knowsAbout](knowsAbout "knowsAbout"), [targets](targets "targets") and similar commands will cease to work on remote units. For a gain in client performance because they no longer have to calculate all AI units.

    Providing a empty HashMap will reset all options to defaults.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   setMissionOptions options

Parameters:
:   options: [HashMap](HashMap "HashMap") - a HashMap containing all the options to be changed

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   setMissionOptions <createHashMapFromArray> [["IgnoreNoDamage", <true>], ["IgnoreFakeHeadHit", <true>], ["IgnoreUpsideDownDamage", <true>]];

Example 2:
:   setMissionOptions <createHashMap>; // reset options to default

### Additional Information

See also:
:   [getMissionOptions](getMissionOptions "getMissionOptions") [getResolution](getResolution "getResolution") [getAudioOptionVolumes](getAudioOptionVolumes "getAudioOptionVolumes") [getSubtitleOptions](getSubtitleOptions "getSubtitleOptions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMissionOptions&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMissionOptions&oldid=373073>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")