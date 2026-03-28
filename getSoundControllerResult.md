From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

Hover & click on the images for description

### Description

Description:
:   Returns the calculated value of [simple expression](simple_expression "simple expression") defined in config. Config could be any config entry, even  [mission config](missionConfigFile "missionConfigFile") entry. It is more important that the vehicle is a transport and not any object. If the expression contains sound controllers, the controller values will be taken from the given vehicle.

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   vehicle getSoundControllerResult config

Parameters:
:   vehicle: [Object](Object "Object") - transport vehicle
:   config: [Config](Config "Config") - path to config entry containing the expression

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _result [=](a___b) (<vehicle> <player>) getSoundControllerResult (<configFile> [>>](config_greater_greater_name) "cfgVehicles" [>>](config_greater_greater_name) <typeOf> (<vehicle> <player>) [>>](config_greater_greater_name) "sounds" [>>](config_greater_greater_name) "idle_ext" [>>](config_greater_greater_name) "volume");

Example 2:
:   // mission config entry to reverse rain strength:
    // myExpression = "rain factor [1,0]";
    _result [=](a___b) "PaperCar" <createVehicleLocal> <position> <player> getSoundControllerResult (<missionConfigFile> [>>](config_greater_greater_name) "myExpression");

### Additional Information

See also:
:   [Arma 3: Sound](Arma_3__Sound "Arma 3: Sound") [getSoundController](getSoundController "getSoundController") [getEnvSoundController](getEnvSoundController "getEnvSoundController") [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers") [getAllSoundControllers](getAllSoundControllers "getAllSoundControllers") [getCustomSoundController](getCustomSoundController "getCustomSoundController") [setCustomSoundController](setCustomSoundController "setCustomSoundController") [getCustomSoundControllerCount](getCustomSoundControllerCount "getCustomSoundControllerCount")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getSoundControllerResult&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getSoundControllerResult&oldid=323118>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")