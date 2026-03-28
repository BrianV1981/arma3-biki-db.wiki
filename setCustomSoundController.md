From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.86") [1.86](offline_stub "Category:Introduced with Arma 3 version 1.86")

Hover & click on the images for description

### Description

Description:
:   Sets value of the specified custom sound controller to be used in [simple expressions](simple_expression "simple expression") in config. Returns [true](true "true") if value was set to the controller, [false](false "false") if command fails, for example if vehicle is not a transport or controller name is not recognised.

    ⚠

    Custom sound controller name is case sensitive and of the following format:

    <format> ["CustomSoundController%1", _number];

    Where _number is a number from 1 to [getCustomSoundControllerCount](getCustomSoundControllerCount "getCustomSoundControllerCount") (currently 32)

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   setCustomSoundController [vehicle, controller, value]

Parameters:
:   vehicle: [Object](Object "Object") - a transport type vehicle. Does not work on characters or buildings
:   controller: [String](String "String") - name of the custom sound controller - needs to be full string e.g "CustomSoundController1". It goes from "CustomSoundController1" to "CustomSoundController32"
:   value: [Number](Number "Number") - desired value

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success

### Examples

Example 1:
:   Change value of CustomSoundController1 to 12

    setCustomSoundController [<vehicle> <player>, "CustomSoundController1", 12];

### Additional Information

See also:
:   [Arma 3: Sound](Arma_3__Sound "Arma 3: Sound") [getCustomSoundController](getCustomSoundController "getCustomSoundController") [getCustomSoundControllerCount](getCustomSoundControllerCount "getCustomSoundControllerCount") [getSoundController](getSoundController "getSoundController") [getSoundControllerResult](getSoundControllerResult "getSoundControllerResult") [getAllSoundControllers](getAllSoundControllers "getAllSoundControllers") [getEnvSoundController](getEnvSoundController "getEnvSoundController") [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCustomSoundController&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setCustomSoundController&oldid=309208>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.86](offline_stub "Category:Introduced with Arma 3 version 1.86")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")