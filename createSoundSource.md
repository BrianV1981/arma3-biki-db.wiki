From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a sound source of the given type (type is the name of the subclass of [CfgVehicles](ArmA__CfgVehicles "ArmA: CfgVehicles") which is pointing to the sound defined in [CfgSFX](CfgSFX "CfgSFX")).
    The actual sound object created is of type "#dynamicsound" and could be detected with [allMissionObjects](allMissionObjects "allMissionObjects").
    If the markers array contains several marker names, the position of a random one is used, otherwise, the given position is used.
    The sound source is placed inside a circle with this position as its center and placement as its radius. Some of the vanilla classes pre-configured in Arma 3:

    * "Sound_Alarm"
    * "Sound_Alarm2"
    * "Sound_BattlefieldExplosions"
    * "Sound_BattlefieldFirefight"
    * "Sound_Fire"
    * "Sound_SmokeWreck1"
    * "Sound_SparklesWreck1"
    * "Sound_SparklesWreck2"
    * "Sound_Stream"

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70") it is possible to define sounds for use with createSoundSource in [Description.ext](Description.ext "Description.ext").
    As mentioned earlier, the sounds needed for this command should be defined inside [CfgVehicles](CfgVehicles "CfgVehicles") class, which itself references [CfgSFX](CfgSFX "CfgSFX") class.
    If given class searched in main config and is not found, the search will continue in [description.ext](Description.ext "Description.ext") - see [Example 3](#Example_3).

    ⓘ

    A sound created by createSoundSource will always be looping.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In earlier Arma 3 versions, the sound created was greatly attenuated if the player was in first person view inside a vehicle at the moment of execution.

Multiplayer:
:   When a [CfgSFX](CfgSFX "CfgSFX") sound definition contains more than 1 sound, there is no guarantee that the sound played will be the same on every PC in Multiplayer.

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   createSoundSource [type, position, markers, placement]

Parameters:
:   type: [String](String "String") - [CfgVehicles](CfgVehicles "CfgVehicles") class
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - desired placement position
:   markers: [Array](Array "Array") - if the markers array contains any markers, the position is randomly picked from array of given markers plus desired placement position.
    If any of the markers were given a Z coordinate with [setMarkerPos](setMarkerPos "setMarkerPos"), the sound will also be created at the given Z coordinate
:   placement: [Number](Number "Number") - the sound is placed inside a circle with given position as center and placement as its radius

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   _soundSource [=](a___b) createSoundSource ["LittleDog", <position> <player>, [], 0];

Example 2:
:   0 <spawn>
    {
    _alarm [=](a___b) createSoundSource ["Sound_Alarm", <position> <player>, [], 0]; // starts alarm
    <sleep> 10;
    <deleteVehicle> _alarm; // stops alarm
    };

Example 3:
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70") Here is an example of suitable mission config definition:

    ```
    // description.ext
    class CfgSFX
    {
    	class MyOwl
    	{
    		sound0[] = { "@A3\Sounds_F\environment\animals\birds\owl1", db-10, 1.0, 1000, 0.2, 0, 15, 30 };	// path to addon sound
    		sound1[] = { "@A3\Sounds_F\environment\animals\birds\owl2", db-10, 1.0, 1000, 0.2, 0, 15, 30 };	// path to addon sound
    		sound2[] = { "@A3\Sounds_F\environment\animals\birds\owl3", db-10, 1.0, 1000, 0.2, 0, 15, 30 };	// path to addon sound
    		sounds[] = { "sound0", "sound1", "sound2" };
    		empty[] = { "", 0, 0, 0, 0, 0, 0, 0 };
    	};
    };

    class CfgVehicles
    {
    	class MyOwlSound // class name to be used with createSoundSource
    	{
    		sound = "MyOwl"; // reference to CfgSFX class
    	};
    };
    ```

    <private> _owl [=](a___b) createSoundSource ["MyOwlSound", <position> <player>, [], 0];

### Additional Information

See also:
:   [createSoundSourceLocal](createSoundSourceLocal "createSoundSourceLocal") [playSound](playSound "playSound") [playSound3D](playSound3D "playSound3D") [sideRadio](sideRadio "sideRadio") [say](say "say") [say2D](say2D "say2D") [say3D](say3D "say3D") [playMusic](playMusic "playMusic") [playSoundUI](playSoundUI "playSoundUI")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createSoundSource&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=createSoundSource&oldid=377426>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")