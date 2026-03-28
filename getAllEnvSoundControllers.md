From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

Hover & click on the images for description

### Description

Description:
:   Returns an array containing the names and values of environmental 2D sound controllers, variables that can be used in simple expressions when configuring sounds.

    ⚠

    * Controller names are case sensitive
    * Please note that the name for the wind param for **2D** controller is 'windy', 'wind' being the name for the **3D** controller [getAllEnv3DSoundControllers](getAllEnv3DSoundControllers "getAllEnv3DSoundControllers").

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   getAllEnvSoundControllers position

Parameters:
:   position: [Position](Position "Position")

Return Value:
:   [Array](Array "Array") with [["controllerA", valueA], ["controllerB", valueB], ...], controllers being, in order:

    * "rain"
    * "night"
    * "windy"
    * "daytime"
    * "meadows"
    * "trees"
    * "houses"
    * "forest"
    * "sea"
    * "coast"
    * "altitudeGround"
    * "altitudeSea"
    * "shooting"
    * "deadbody"
    * "fog"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") "yearTime"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") "ambientTemp"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") "snow"

### Examples

Example 1:
:   getAllEnvSoundControllers <position> <player>;
    /*
    returns e.g
    [
    ["rain",0],
    ["night",0],
    ["windy",0.161588],
    ...
    ]
    */

### Additional Information

See also:
:   [getAllEnv3DSoundControllers](getAllEnv3DSoundControllers "getAllEnv3DSoundControllers") [getEnv3DSoundController](getEnv3DSoundController "getEnv3DSoundController") [allEnv3DSoundSources](allEnv3DSoundSources "allEnv3DSoundSources") [selectBestPlaces](selectBestPlaces "selectBestPlaces") [getSoundController](getSoundController "getSoundController") [getSoundControllerResult](getSoundControllerResult "getSoundControllerResult") [getEnvSoundController](getEnvSoundController "getEnvSoundController") [getAllSoundControllers](getAllSoundControllers "getAllSoundControllers") [getCustomSoundController](getCustomSoundController "getCustomSoundController") [setCustomSoundController](setCustomSoundController "setCustomSoundController") [getCustomSoundControllerCount](getCustomSoundControllerCount "getCustomSoundControllerCount") [Arma 3: Sound](Arma_3__Sound "Arma 3: Sound")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAllEnvSoundControllers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getAllEnvSoundControllers&oldid=377626>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")