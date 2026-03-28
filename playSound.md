From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays a sound from CfgSounds. Sound can be defined in [missionConfigFile](missionConfigFile "missionConfigFile"), [configFile](configFile "configFile") or [campaignConfigFile](campaignConfigFile "campaignConfigFile").

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   playSound soundName

Parameters:
:   soundName: [String](String "String")

Return Value:
:   [Object](Object "Object") - the speaker object ([Nothing](Nothing "Nothing") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"))

### Alternative Syntax

Syntax:
:   playSound [soundName, isSpeech, offset]

Parameters:
:   soundName: [String](String "String")
:   isSpeech: [Boolean](Boolean "Boolean") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") [Number](Number "Number") - (Optional, default [false](false "false"))

    * 0/[false](false "false") = play as sound ([fadeSound](fadeSound "fadeSound") applies)
    * 1/[true](true "true") = play as speech ([fadeSpeech](fadeSpeech "fadeSpeech") applies), filters are not applied to it (i.e. house or vehicle interior one)
    * 2 = play as sound ([fadeSound](fadeSound "fadeSound") applies) without interior/vehicle muffling

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
:   offset: [Number](Number "Number") - (Optional, default 0) offset in seconds. Same as [playMusic](playMusic "playMusic")

Return Value:
:   [Object](Object "Object") - the speaker object ([Nothing](Nothing "Nothing") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"))

### Examples

Example 1:
:   playSound "soundname";

Example 2:
:   Start a sound and then stop it after 1.2 second:

    playSound "AlarmCar";
    0 <spawn>
    {
    _sound [=](a___b) <ASLToAGL> [0,0,0] <nearestObject> "#soundonvehicle";
    <sleep> 1.2;
    <deleteVehicle> _sound;
    };
    // since Arma 3 v2.00
    _source [=](a___b) playSound "AlarmCar";
    _source <spawn>
    {
    <sleep> 1.2;
    <deleteVehicle> [_this](Magic_Variables#this);
    };

Example 3:
:   Start a sound and wait until it is finished:

    playSound "Alarm";
    <hint> "Started!";
    0 <spawn>
    {
    _sound [=](a___b) <ASLToAGL> [0,0,0] <nearestObject> "#soundonvehicle";
    <waitUntil> {<isNull> _sound};
    <hint> "Finished!";
    };
    // since Arma 3 v2.00
    <private> _source [=](a___b) playSound "Alarm";
    _source <spawn>
    {
    <waitUntil> { <isNull> [_this](Magic_Variables#this) };
    <hint> "Finished!";
    };

### Additional Information

See also:
:   [playSound3D](playSound3D "playSound3D") [sideRadio](sideRadio "sideRadio") [say](say "say") [playMusic](playMusic "playMusic") [say2D](say2D "say2D") [say3D](say3D "say3D") [createSoundSource](createSoundSource "createSoundSource") [playSoundUI](playSoundUI "playSoundUI")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playSound&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 10:57 (UTC)
:   *Notes from before the conversion:*
    For dialogue involving living units it is better to use [say](say "say"),
    playSound will play a sound at the location of the player,
    [say](say "say") will play a sound at the location of the unit that is speaking, and it will only play that sound if the unit is alive.

[PiZZADOX](offline_stub "User:PiZZADOX") - [c](offline_stub "Special:Contributions/PiZZADOX")
:   Posted on Dec 28, 2014 - 08:22 (UTC)
:   As you may have noticed, the parameter for playsound/say3d that deals with the "volume" of the sound played has little to do with the effective loudness heard in game. What it is alters is the drop off for fading the sound at a distance. A higher decibel or integer value will increase the distance before any sort of fading will take place. The actual volume of the sound file played will factor in to this, as it does throughout the playing action.

    #### Amplifying the Sound

    Modifying the effective volume of sounds played by the engine is possible by "spamming" the sounds. By quickly playing the sounds overtop of one another, you can effectively amplify the volume
      
    This example

    playSound "soundname";
    playSound "soundname";

    Will effectively amplify the sound by a sensed 2x. The volume of the sound file itself will still affect the sound volume as it appears as though the arma engine has no normalization for sound files added to it.

    ⓘ

    This technique may cause issues in sound quality in large multiplayer servers. I observed multiple instances when a triggered sound amplified with this method was out of sync with each other. Timing of the individual commands sent over the network is probably the issue. Recommend you compile your amplification code into a single finished function for better syncing for clients not activating the action/far away from the activation position.

Retrieved from "<https://community.bistudio.com/wiki?title=playSound&oldid=349659>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")