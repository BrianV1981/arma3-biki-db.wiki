From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Lets an object say given sound in 3D space.
    This allows broadcasting of positional music or sound from a source, without having to script a fade sound or music command.
    Compare this with [say2D](say2D "say2D") which will always play a sound at the location of the player after he has been in the vicinity of a broadcasting sound.
    Sound is defined in ["CfgSounds"](Description.ext#CfgSounds "Description.ext") of the [Description.ext](Description.ext "Description.ext") or main config.

    ⓘ

    * an object can only "say" **one** sound at a time
    * in order to stop a say3D sound:
      + delete the returned **sound source** with [deleteVehicle](deleteVehicle "deleteVehicle"), or
      + kill the **sound source** with e.g [setDamage](setDamage "setDamage").
    * prior to [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"), the **sound source** object was not returned by the command, so the **from** object had to be deleted instead (see Examples [2](#Example_2) and [3](#Example_3)).
    * forcing the speed of sound simulation:
      + may delay the queued sound to play right after the previous sound, even if the second sound does not simulate sound delay (e.g sound 1 plays with a 5s delay, ends, *then* sound 2 plays)
      + if the queued sound uses speed of sound simulation, it will be delayed from the end of the first sound (they will not follow "as expected")
      + makes the *offset* parameter ignored.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In earlier Arma 3 versions, the sound created was greatly attenuated if the player was in first person view inside a vehicle at the moment of execution.

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   from say3D sound

Parameters:
:   from: [Object](Object "Object") or [Array](Array "Array") of [Objects](Object "Object")

    * [Object](Object "Object") - origin of the sound
    * [Array](Array "Array") with [from, to]
      + from: [Object](Object "Object") - origin of the sound
      + to: [Object](Object "Object") - target
:   sound: [String](String "String") or [Array](Array "Array")

    * [String](String "String") - classname of the sound to be played. Defined in [CfgSounds](CfgSounds "CfgSounds") including [Description.ext](Description.ext "Description.ext")
    * [Array](Array "Array") with [sound, maxDistance, pitch, isSpeech, offset, simulateSpeedOfSound]
      + sound: [String](String "String") - classname of the sound to be played. Defined in [CfgSounds](Description.ext#CfgSounds "Description.ext") including [Description.ext](Description.ext "Description.ext")
      + maxDistance: [Number](Number "Number") - (Optional, default 100) maximum distance in meters at which the sound can be heard
      + pitch: [Number](Number "Number") - (Optional, default 1) pitch of the sound
      + [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") isSpeech: [Boolean](Boolean "Boolean") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") [Number](Number "Number") - (Optional, default [false](false "false"))
        - 0/[false](false "false") = play as sound ([fadeSound](fadeSound "fadeSound") applies)
        - 1/[true](true "true") = play as speech ([fadeSpeech](fadeSpeech "fadeSpeech") applies), filters are not applied to it (i.e. house or vehicle interior one)
        - 2 = play as sound ([fadeSound](fadeSound "fadeSound") applies) without interior/vehicle muffling
      + [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") offset: [Number](Number "Number") - (Optional, default 0) offset in seconds; ignored when *simulateSpeedOfSound* is used
      + [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") simulateSpeedOfSound: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to simulate speed of sound (see description note)

Return Value:
:   [Object](Object "Object") - the sound source (was [Nothing](Nothing "Nothing") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"))

### Examples

Example 1:
:   All possible combinations:

    helicopter1 say3D "FortunateSon";
    helicopter1 say3D ["FortunateSon", 500, 1, 0, 0, <true>];
    [helicopter1, <player>] say3D "FortunateSon";
    [helicopter1, <player>] say3D ["FortunateSon", 500, 1, 0, 0, <true>];

Example 2:
:   Workaround for dead bodies:

    <private> _dummy [=](a___b) "#particlesource" <createVehicleLocal> <ASLToAGL> <getPosWorld> _corpse;
    _dummy say3D "whatever";
    _dummy <spawn> {
    <sleep> 5; // at least the length of your sound
    <deleteVehicle> [_this](Magic_Variables#this);
    };

Example 3:
:   // Since Arma 3 v2.00, the sound source is returned and can be deleted directly
    _soundSrc [=](a___b) helicopter1 say3D "Fortunateson";
    <sleep> 5;
    <deleteVehicle> _soundSrc; // stop the sound after ~5 seconds

### Additional Information

See also:
:   [say](say "say") [say2D](say2D "say2D") [playSound](playSound "playSound") [playSound3D](playSound3D "playSound3D") [createSoundSource](createSoundSource "createSoundSource") [playSoundUI](playSoundUI "playSoundUI") [setRandomLip](setRandomLip "setRandomLip")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=say3D&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Rocket](offline_stub "User:Rocket") - [c](offline_stub "Special:Contributions/Rocket")
:   Posted on Mar 07, 2013 - 13:17 (UTC)
:   The only difference with this command and [say](say "say") is during cutscenes (when some [camera effect](Camera_Tutorial "Camera Tutorial") is active). In cutscenes, say3D is 3D, [say](say "say") is not.

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Jun 19, 2015 - 21:26 (UTC)
:   In Arma 2 1.63, the object this command is assigned to must be alive for the sound to broadcast. If the object is killed while the sound is still playing, the sound will stop immediately.   
    Here is [a link to the forum](http://forums.bistudio.com/showthread.php?146122-Making-a-dead-soldier-play-a-sound-in-3d) to get around this issue.  
    I have not tested this in Arma 3 yet.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 11, 2017 - 14:43 (UTC)
:   This command creates sound object "#soundonvehicle" which can be detected with [allMissionObjects](allMissionObjects "allMissionObjects")

    <onEachFrame> { <hintSilent> <str> <allMissionObjects> "#soundonvehicle" };
    0 <spawn> { <sleep> 1; <player> say3D "Alarm" };

Retrieved from "<https://community.bistudio.com/wiki?title=say3D&oldid=377687>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")