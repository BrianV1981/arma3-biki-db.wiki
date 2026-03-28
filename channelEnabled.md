From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

Hover & click on the images for description

### Description

Description:
:   Returns [Array](Array "Array") of [Booleans](Boolean "Boolean") in format [enabledChat, enabledVoN] for the given channel.
    For more information about enabling/disabling of chat channels see [enableChannel](enableChannel "enableChannel").

    | [Channel ID](Channel_IDs "Channel IDs") number correspondence | | | | | | | | | | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Default Channels | | | | | | Custom Channels | | | | | | | | | |
    | Global | Side | Command | Group | Vehicle | Direct | CC 1 | CC 2 | CC 3 | CC 4 | CC 5 | CC 6 | CC 7 | CC 8 | CC 9 | CC 10 |
    | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")

### Syntax

Syntax:
:   channelEnabled channelID

Parameters:
:   channelID: [Number](Number "Number") - [Channel ID](Channel_IDs "Channel IDs") (see description)

Return Value:
:   [Array](Array "Array") - in format [enabledChat, enabledVoN, [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") enableMapMarkers, enableMapDrawing]

### Examples

Example 1:
:   _isGlobalChatEnabled [=](a___b) (channelEnabled 0) <select> 0; // check if user can use text on global channel

Example 2:
:   _isGlobalVoiceEnabled [=](a___b) (channelEnabled 0) <select> 1; // check if user can use the VoN on global channel

Example 3:
:   // sets all variables
    (channelEnabled 0) <params> [
    "_isGlobalChatEnabled",
    "_isGlobalVoiceEnabled",
    "_areMarkersEnabled",
    "_isMapDrawingEnabled"
    ];

### Additional Information

See also:
:   [currentChannel](currentChannel "currentChannel") [setCurrentChannel](setCurrentChannel "setCurrentChannel") [getPlayerChannel](getPlayerChannel "getPlayerChannel") [enableChannel](enableChannel "enableChannel") [radioChannelCreate](radioChannelCreate "radioChannelCreate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=channelEnabled&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=channelEnabled&oldid=376532>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")