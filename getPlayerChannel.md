From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns channel number for given player, **provided that player is SPEAKING**, otherwise -1. Having mic on is not enough, player has to make a sound. There are several limitations to this command:

    * It does not work on dedicated server, the return is always -1, only client can detect other client talking.
    * Prior to Arma 3 v2.01.146856 did not detect when someone talked on direct chat at all anywhere.
    * The client on which command is executed has to able to receive transmission before the transmission channel can be detected. For example if a player is not in the same group as a speaker and the speaker speaks on Group Channel, the player cannot hear the speaker and therefore cannot detect what channel the speaker is on.

    In short, this command mimics the speaking icon from the UI. Correspondence between channel and number:

    | [channel ID](Channel_IDs "Channel IDs") number correspondence | | | | | | | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | N/A | Global | Side | Command | Group | Vehicle | Direct | Custom1 | .. | Custom10 | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") Custom11 | .. | Custom50 |
    | -1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 15 | 26 | 65 |

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")

### Syntax

Syntax:
:   getPlayerChannel player

Parameters:
:   player: [Object](Object "Object")

Return Value:
:   [Number](Number "Number") - [channel ID](Channel_IDs "Channel IDs")

### Examples

Example 1:
:   <private> _channelID [=](a___b) getPlayerChannel <player>;

### Additional Information

See also:
:   [setCurrentChannel](setCurrentChannel "setCurrentChannel") [currentChannel](currentChannel "currentChannel") [enableChannel](enableChannel "enableChannel") [channelEnabled](channelEnabled "channelEnabled") [radioChannelCreate](radioChannelCreate "radioChannelCreate") [radioChannelInfo](radioChannelInfo "radioChannelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPlayerChannel&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getPlayerChannel&oldid=376827>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")