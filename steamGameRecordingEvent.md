From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

Hover & click on the images for description

### Description

Description:
:   Triggers a [Steam Timeline](https://partner.steamgames.com/doc/features/timeline) event within the [Game Recording](https://store.steampowered.com/gamerecording) feature. Read [Arma 3: Steam Game Recording](Arma_3__Steam_Game_Recording "Arma 3: Steam Game Recording") for more information and a list of all available event icons.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   steamGameRecordingEvent parameters

Parameters:
:   parameters: [Array](Array "Array") with [eventClass, eventDuration, eventArguments, startOffset]

    * eventClass: [String](String "String") - class in [description.ext](description.ext "description.ext") >> "SteamGameRecording" or config "SteamManagerConfig" >> "GameRecording" or a special utility string
    * eventDuration: [Number](Number "Number") - 0 for an instant event, or an amount of seconds this event lasted
    * eventArguments: [Array](Array "Array") of [String](String "String") - arguments that can be used to add dynamic info to the event (texts)
    * startOffset: [Number](Number "Number") - amount of seconds relative to the even trigger time

Return Value:
:   [String](String "String") - event handle (which can be used to edit an event after it has been triggered)

### Examples

Example 1:
:   steamGameRecordingEvent ["UnitKilled", 0, ["Player1", "50"]]; //"UnitKilled" event, happening now, with arguments

Example 2:
:   steamGameRecordingEvent ["ZeusUI", 5, [], -5]; //Was in the Zeus UI during the last 5 seconds

Example 3:
:   steamGameRecordingEvent ["StartGamePhase", "ArmaInvaders"]; //Starting a game phase for [Arma 3: Invaders](Arma_3__Invaders "Arma 3: Invaders") with a unique ID

### Additional Information

See also:
:   [Arma 3: Steam Game Recording](Arma_3__Steam_Game_Recording "Arma 3: Steam Game Recording")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=steamGameRecordingEvent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=steamGameRecordingEvent&oldid=377704>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")