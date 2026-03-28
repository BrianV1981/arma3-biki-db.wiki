From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds [playMusic](playMusic "playMusic") event handler. Returns id of the handler or -1 when failed. Like [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler"), the music event handler is attached to the mission.
    See [Arma 3: Event Handlers - Music Event Handlers](Arma_3__Event_Handlers#Music_Event_Handlers "Arma 3: Event Handlers").

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")[Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   addMusicEventHandler [type, function]

Parameters:
:   type: [String](String "String") - "MusicStart" or "MusicStop"
:   function: [String](String "String") or [Code](Code "Code") - passed params array is [musicClassname, eventHandlerId] where:

    <params> ["_musicClassname", "_eventHandlerId", "_currentPosition", "_totalLength"];

    * musicClassName: [String](String "String") - [CfgMusic](Description.ext#Music "Description.ext") class name of the music that started
    * eventHandlerId: [Number](Number "Number") - event handler id (same as returned by addMusicEventHandler usage)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") currentPosition: [Number](Number "Number") - current playback position in 0..1 range (see [getMusicPlayedTime](getMusicPlayedTime "getMusicPlayedTime"))
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") totalLength: [Number](Number "Number") - track total length in seconds

Return Value:
:   [Number](Number "Number") - event handler id

### Examples

Example 1:
:   <private> _ehID [=](a___b) addMusicEventHandler ["MusicStart", { <hint> <str> [_this](Magic_Variables#this) }];

Example 2:
:   <private> _ehID [=](a___b) addMusicEventHandler ["MusicStop", { <hint> <str> [_this](Magic_Variables#this) }];

### Additional Information

See also:
:   [removeMusicEventHandler](removeMusicEventHandler "removeMusicEventHandler") [playMusic](playMusic "playMusic") [Arma 3: Event Handlers - Music Event Handlers](Arma_3__Event_Handlers#Music_Event_Handlers "Arma 3: Event Handlers") [removeAllMusicEventHandlers](removeAllMusicEventHandlers "removeAllMusicEventHandlers") [getEventHandlerInfo](getEventHandlerInfo "getEventHandlerInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMusicEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Druid](offline_stub "User:Druid") - [c](offline_stub "Special:Contributions/Druid")
:   Posted on Mar 04, 2013 - 13:30 (UTC)
:   There are these two types at this time:

    * **MusicStart** - It is triggered when the music is started (command [playMusic](playMusic "playMusic")). In variable _this is stored class name from [CfgMusic](Description.ext#Music "Description.ext").
    * **MusicStop** - It is triggered when the music is ended (command [playMusic](playMusic "playMusic")). In variable _this is stored class name from [CfgMusic](Description.ext#Music "Description.ext").

Retrieved from "<https://community.bistudio.com/wiki?title=addMusicEventHandler&oldid=370195>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")