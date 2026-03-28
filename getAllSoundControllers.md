From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

Hover & click on the images for description

### Description

Description:
:   Returns an array containing names and values of the sound controllers that can be used in simple expressions when configuring sounds.

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   getAllSoundControllers vehicle

Parameters:
:   vehicle: [Object](Object "Object") - a **vehicle** - this does not work on humans

Return Value:
:   [Array](Array "Array") with [["controllerA", valueA], ["controllerB", valueB], ...], controllers being, in order:

    * "rpm"
    * "randomizer"
    * "speed"
    * "thrust"
    * "campos"
    * "engineon"
    * "rotorspeed"
    * "rotorthrust"
    * "angvelocity"
    * "gmeterz"
    * "roughness"
    * "dustness"
    * "damper0"
    * "damper1"
    * "damper2"
    * "damper3"
    * "rock"
    * "sand"
    * "grass"
    * "mud"
    * "gravel"
    * "asphalt"
    * "gear"
    * "flaps"
    * "rotpos"
    * "water"
    * "apu"
    * "batteries"
    * "rpmstarter"
    * "rpm1"
    * "rpmstarter1"
    * "motordamage"
    * "transmissiondamage"
    * "rotorbrake"
    * "slingloadactive"
    * "latslip"
    * "latslipdrive"
    * "longslip"
    * "longslipdrive"
    * "scrubland"
    * "scrubobject"
    * "scrubtree"
    * "scrubbuilding"
    * "scrubarmor"
    * "engineeffectivity"
    * "rain"
    * "wind"
    * "lateralmovement"
    * "playerpos"
    * "rotordamage"
    * "distance"
    * "machcone"
    * "camint"
    * "camext"
    * "houses"
    * "meadow"
    * "forest"
    * "trees"
    * "altRadar"
    * "acceleration"
    * "CustomSoundController1"
    * "CustomSoundController2"
    * "CustomSoundController3"
    * "CustomSoundController4"
    * "CustomSoundController5"
    * "CustomSoundController6"
    * "CustomSoundController7"
    * "CustomSoundController8"
    * "CustomSoundController9"
    * "CustomSoundController10"
    * "CustomSoundController11"
    * "CustomSoundController12"
    * "CustomSoundController13"
    * "CustomSoundController14"
    * "CustomSoundController15"
    * "CustomSoundController16"
    * "CustomSoundController17"
    * "CustomSoundController18"
    * "CustomSoundController19"
    * "CustomSoundController20"
    * "CustomSoundController21"
    * "CustomSoundController22"
    * "CustomSoundController23"
    * "CustomSoundController24"
    * "CustomSoundController25"
    * "CustomSoundController26"
    * "CustomSoundController27"
    * "CustomSoundController28"
    * "CustomSoundController29"
    * "CustomSoundController30"
    * "CustomSoundController31"
    * "CustomSoundController32"

### Examples

Example 1:
:   getAllSoundControllers <vehicle> <player>;
    /*
    returns e.g
    [
    ["rpm",0],
    ["randomizer",0.874332],
    ["speed",0],
    ["thrust",0],
    ...
    ]
    */

### Additional Information

See also:
:   [Arma 3: Sound](Arma_3__Sound "Arma 3: Sound") [getSoundController](getSoundController "getSoundController") [getSoundControllerResult](getSoundControllerResult "getSoundControllerResult") [getEnvSoundController](getEnvSoundController "getEnvSoundController") [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers") [getCustomSoundController](getCustomSoundController "getCustomSoundController") [setCustomSoundController](setCustomSoundController "setCustomSoundController") [getCustomSoundControllerCount](getCustomSoundControllerCount "getCustomSoundControllerCount")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAllSoundControllers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getAllSoundControllers&oldid=377631>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")