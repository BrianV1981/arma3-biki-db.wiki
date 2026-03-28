From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays positional sound with given *filename* on every computer on network. To stop the sound use [stopSound](stopSound "stopSound")

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   playSound3D [filename, soundSource, isInside, soundPosition, volume, soundPitch, distance, offset, local, loop]

Parameters:
:   filename: [String](String "String") - see [Arma 3: Sound Files](Arma_3__Sound_Files "Arma 3: Sound Files") for available file names or [Example 3](#Example_3) to use mission files

    ⚠

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") the file name can start with a leading backslash **\**a3\....  
    However a leading backslash must **not** be used for an **addon** sound file.
:   soundSource: [Object](Object "Object") - the object emitting the sound. If *soundPosition* below is specified this parameter is ignored
:   isInside: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) - [true](true "true") to simulate a sound played inside a building or similar
:   soundPosition: [PositionASL](Position#PositionASL "Position") - (Optional, default [0,0,0]) position for sound emitter, overrides *soundSource*. [Object](Object "Object") is also supported (see note below).

    ⓘ

    If a following parameter has to be used, simply use <getPosASL> _soundSource for *soundPosition* instead of _soundSource for *soundSource*.

    ⚠

    This parameter also takes [Object](Object "Object") but their [AGL](Position#PositionAGL "Position") position is used instead of [ASL](Position#PositionASL "Position") resulting in sound source being underground if they're above ground, always use [PositionASL](Position#PositionASL "Position") instead.
:   volume: [Number](Number "Number") - (Optional, default 1) sound volume. A value greater than 5 gets capped
:   soundPitch: [Number](Number "Number") - (Optional, default 1)

    * 1.0 → normal
    * 0.5 → Darth Vader
    * 2.0 → Chipmunks
:   distance: [Number](Number "Number") - (Optional, default 0) how far the sound is audible, in meters. 0 means no maximum distance

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
:   offset: [Number](Number "Number") - (Optional, default 0) offset in seconds. Same as with [playMusic](playMusic "playMusic") (ignored if sound is set to play repeatedly, see 'loop')

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
:   local: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true") the sound will not be broadcast over network

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
:   loop: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true") the sound will repeat indefinitely. In MP, requires 'local' to be set to [true](true "true"). Use [stopSound](stopSound "stopSound") to stop.

Return Value:
:   [Number](Number "Number") - id of the sound (0..65535) (was [Nothing](Nothing "Nothing") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12"))

### Examples

Example 1:
:   playSound3D ["A3\Sounds_F\sfx\blip1.wss", <player>];

Example 2:
:   playSound3D ["A3\Sounds_F\sfx\blip1.wss", <player>, <false>, <getPosASL> <player>, 1, 1, 0];

Example 3:
:   playSound3D [<getMissionPath> "mySound.ogg", <player>]; // to play a mission directory sound

Example 4:
:   Sound file extension must be specified even if a config entry has none:

    playSound3D ["A3\Sounds_F\sfx\alarm_independent", <player>]; // no sound
    playSound3D ["A3\Sounds_F\sfx\alarm_independent.wss", <player>]; // alarm

### Additional Information

See also:
:   [say3D](say3D "say3D") [playSound](playSound "playSound") [say2D](say2D "say2D") [say](say "say") [createSoundSource](createSoundSource "createSoundSource") [setRandomLip](setRandomLip "setRandomLip") [getMissionPath](getMissionPath "getMissionPath") [playSoundUI](playSoundUI "playSoundUI") [stopSound](stopSound "stopSound")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playSound3D&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 26, 2014 - 09:18 (UTC)
:   Currently, playSound3D is not JIP compatible, so joining players will not hear the sound if is started before and is still playing when player joins.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 08, 2014 - 21:48 (UTC)
:   When object is supplied but not a position, the position is taken from object, otherwise the position is taken from supplied position. That doesn't mean that when position is taken from object it is going to follow object when it changes position. The sound is generated at object position and it stays there.  
      
    One other important note: If *soundSource* param is [objNull](objNull "objNull") then this command develops the same bug with first person view as [createSoundSource](createSoundSource "createSoundSource") and [say3D](say3D "say3D"). If *soundSource* is [player](player "player") then the bug is inverted. It seems that passing [vehicle](vehicle "vehicle") [player](player "player") as *soundSource* param is the only way to make it behave correctly when vehicles involved.

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Oct 07, 2020 - 12:24 (UTC)
:   The sound will be distorted according to the [Doppler effect](https://en.wikipedia.org/wiki/Doppler_effect) when passing by the sound source quickly.

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on May 14, 2023 - 13:57 (UTC)
:   Wait for sound to end:

    <private> _sound [=](a___b) playSound3D ["A3\Sounds_F\sfx\blip1.wss", <player>];
    <waitUntil> { <soundParams> _sound <isEqualTo> [] };

Retrieved from "<https://community.bistudio.com/wiki?title=playSound3D&oldid=377465>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")