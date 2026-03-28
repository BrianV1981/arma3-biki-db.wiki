From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Defines the different sound effects for a trigger or a waypoint. To stop any sound, deactivate the trigger (might take up to 0.5 seconds to stop) or delete the trigger/waypoint (immediate).

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")[Triggers](offline_stub "Category:Command Group: Triggers")[Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   trigger setSoundEffect [sound, voice, soundEnv, soundDet]

Parameters:
:   trigger: [Object](Object "Object")
:   sound: [String](String "String") - plays a 2D sound as if [playSound](playSound "playSound") was used from CfgSounds (mission or main config). Use "$NONE$" for an empty sound
:   voice: [String](String "String") - attaches a 3D sound from CfgSounds (mission or main config) to the object that activated the trigger and plays it as if [say3D](say3D "say3D") was used
:   soundEnv: [String](String "String") - plays an environmental sound from CfgEnvSounds (mission or main config)
:   soundDet: [String](String "String") - creates a dynamic sound object attached to a trigger defined in [CfgSFX](CfgSFX "CfgSFX") (mission or main config)

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   waypoint setSoundEffect [sound, voice]

Parameters:
:   waypoint: [Waypoint](Waypoint "Waypoint")
:   sound: [String](String "String") - plays a 2D sound as if [playSound](playSound "playSound") was used from CfgSounds (mission or main config)
:   voice: [String](String "String") - attaches a 3D sound from CfgSounds (mission or main config) to the object that activated the trigger and plays it as if [say3D](say3D "say3D") was used

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _trigger setSoundEffect ["Alarm", "", "", ""];

Example 2:
:   [_group1, 2] setSoundEffect ["Alarm", ""];

Example 3:
:   _trigger setSoundEffect ["$NONE$", "Alarm", "", ""];

Example 4:
:   _trigger setSoundEffect ["$NONE$", "", "BattlefieldExplosions3", ""];

Example 5:
:   _trigger setSoundEffect ["$NONE$", "", "", "Owl"];

### Additional Information

See also:
:   [createTrigger](createTrigger "createTrigger") [setMusicEffect](setMusicEffect "setMusicEffect") [setTitleEffect](setTitleEffect "setTitleEffect")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setSoundEffect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setSoundEffect&oldid=377738>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Command Group: Waypoints](offline_stub "Category:Command Group: Waypoints")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")