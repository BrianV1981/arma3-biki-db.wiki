From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create a custom radio channel with the given color, label, call sign and registered characters.
    The **[custom channel ID](Channel_IDs "Channel IDs")** returned can be used to manipulate the created channel later.
    There are **50** slots (10 slots before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")) for custom radio channels which would correspond to channels 6..15 and 26..65 (see [getPlayerChannel](getPlayerChannel "getPlayerChannel")).
    The command will find an unused index in this range and create it when found.

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")[Custom Radio and Chat](offline_stub "Category:Command Group: Custom Radio and Chat")

### Syntax

Syntax:
:   radioChannelCreate [color, label, callSign, units, sentenceType]

Parameters:
:   color: [Array](Array "Array") - [RGBA color](Color "Color") values
:   label: [String](String "String") - label
:   callSign: [String](String "String") - chat call sign (or since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") [Array](Array "Array") - [callSign, callSignVoN]) see [radioChannelSetCallSign](radioChannelSetCallSign "radioChannelSetCallSign")
:   units: [Array](Array "Array") of [Objects](Object "Object") - units in the channel
:   sentenceType: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true"))

    * [true](true "true") - use *Protocol* message color from <getArray> (<configFile> [>>](config_greater_greater_name) "RscChatListDefault" [>>](config_greater_greater_name) "colorMessageProtocol")
    * [false](false "false") - use *Normal* message color from <getArray> (<configFile> [>>](config_greater_greater_name) "RscChatListDefault" [>>](config_greater_greater_name) "colorMessage")

Return Value:
:   [Number](Number "Number") - created **[custom channel ID](Channel_IDs "Channel IDs")** (used in [customChat](customChat "customChat") command), 0 if failed. (see [BIS_fnc_channelNumToRadioChannelID](BIS_fnc_channelNumToRadioChannelID "BIS fnc channelNumToRadioChannelID"), [BIS_fnc_radioChannelIDToChannelNum](BIS_fnc_radioChannelIDToChannelNum "BIS fnc radioChannelIDToChannelNum"))

### Examples

Example 1:
:   _channelID [=](a___b) radioChannelCreate [[0.96, 0.34, 0.13, 0.8], "Q-dance Radio", "%UNIT_NAME", [player1, player2]];

Example 2:
:   _channelID [=](a___b) radioChannelCreate [[0.96, 0.34, 0.13, 0.8], "Q-dance Radio", "%UNIT_NAME", [player1, player2], <true>];
    // using true also disables automatic quotes for chat in channel (Arma 3)

Example 3:
:   Create custom channel and add all players to it, present and JIP:

    <if> (<isServer>) <then>
    {
    <private> _channelName [=](a___b) "Q-dance Radio";
    <private> _channelID [=](a___b) radioChannelCreate [[0.96, 0.34, 0.13, 0.8], _channelName, "%UNIT_NAME", []];
    <if> (_channelID [==](a____b) 0) <exitWith> {<diag_log> <format> ["Custom channel '%1' creation failed!", _channelName]};
    [_channelID, {[_this](Magic_Variables#this) <radioChannelAdd> [<player>]}] <remoteExec> ["call", [0, -2] <select> <isDedicated>, _channelName];
    };

### Additional Information

See also:
:   [radioChannelAdd](radioChannelAdd "radioChannelAdd") [radioChannelRemove](radioChannelRemove "radioChannelRemove") [radioChannelSetCallSign](radioChannelSetCallSign "radioChannelSetCallSign") [radioChannelSetLabel](radioChannelSetLabel "radioChannelSetLabel") [customChat](customChat "customChat") [customRadio](customRadio "customRadio") [setCurrentChannel](setCurrentChannel "setCurrentChannel") [currentChannel](currentChannel "currentChannel") [enableChannel](enableChannel "enableChannel") [channelEnabled](channelEnabled "channelEnabled") [getPlayerChannel](getPlayerChannel "getPlayerChannel") [radioChannelInfo](radioChannelInfo "radioChannelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=radioChannelCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jan 21, 2016 - 13:30 (UTC)
:   Make sure you add all units you intend to speak or receive messages on created custom channel to the channel.

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Nov 01, 2022 - 06:38 (UTC)
:   Units are removed from the chat channel on RESPAWN. Be sure to add units back to their custom chat channels upon respawn via [onPlayerRespawn.sqf](Event_Scripts#onPlayerRespawn.sqf "Event Scripts") or [Respawn Event Handler](Arma_3__Event_Handlers#Respawn "Arma 3: Event Handlers").

Retrieved from "<https://community.bistudio.com/wiki?title=radioChannelCreate&oldid=377812>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")
* [Command Group: Custom Radio and Chat](offline_stub "Category:Command Group: Custom Radio and Chat")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")