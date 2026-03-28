From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays given [CfgSounds](CfgSounds "CfgSounds") sound or a  [sound file](Arma_3__Sound_Files "Arma 3: Sound Files") given by file path through a dedicated UI sound channel unaffected by the global mixer volumes. If the file path is given, the leading slash will be ignored. To stop the sound use [stopSound](stopSound "stopSound")

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   playSoundUI [sound, volume, soundPitch, isEffect, offset, loop]

Parameters:
:   sound: [String](String "String") - [CfgSounds](CfgSounds "CfgSounds") class or file as used in [playSound3D](playSound3D "playSound3D") (see [Arma 3: Sound Files](Arma_3__Sound_Files "Arma 3: Sound Files") for available file names)
:   volume: [Number](Number "Number") - (Optional, default 1) sound volume clamped in range 0..5
:   soundPitch: [Number](Number "Number") - (Optional, default 1)

    * 1.0 → normal
    * 0.5 → Darth Vader
    * 2.0 → Chipmunks
:   isEffect: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), diverts sound through effects channel (see [fadeSound](fadeSound "fadeSound"), [soundVolume](soundVolume "soundVolume"))

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
:   offset: [Number](Number "Number") - (Optional, default 0) offset in seconds. Same as with [playSound3D](playSound3D "playSound3D") (ignored if sound is set to 'loop')

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
:   loop: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) If [true](true "true") the sound will loop forever. Use [stopSound](stopSound "stopSound") to stop

Return Value:
:   [Number](Number "Number") - id of the sound (0..65535) since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") (was [Nothing](Nothing "Nothing") before that)

### Examples

Example 1:
:   playSoundUI ["Alarm", 0.5, 0.5];

Example 2:
:   playSoundUI ["A3\Sounds_F\sfx\blip1.wss"];

Example 3:
:   Sound file extension must be specified even if a config entry has none:

    playSoundUI ["A3\Sounds_F\sfx\alarm_independent", 5, 1]; // no sound
    playSoundUI ["A3\Sounds_F\sfx\alarm_independent.wss", 5, 1]; // alarm

### Additional Information

See also:
:   [stopSound](stopSound "stopSound") [soundParams](soundParams "soundParams") [say3D](say3D "say3D") [playSound](playSound "playSound") [say2D](say2D "say2D") [say](say "say") [createSoundSource](createSoundSource "createSoundSource") [setRandomLip](setRandomLip "setRandomLip") [getMissionPath](getMissionPath "getMissionPath") [playSound3D](playSound3D "playSound3D")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playSoundUI&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=playSoundUI&oldid=376806>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")