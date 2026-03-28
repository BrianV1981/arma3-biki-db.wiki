From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sends the message to the custom radio channel. The message is defined in the [description.ext](Description.ext "Description.ext") file or radio protocol.

    ⚠

    The unit must have an [assigned](assignItem "assignItem") radio item to the radio inventory slot (such as ***"ItemRadio"***) to see or transmit the messages. A radio item must have the property `simulation = "ItemRadio";` in its [CfgWeapons config](CfgWeapons_Config_Reference#simulation.3D.22Weapon.22 "CfgWeapons Config Reference").

    ⓘ

    When transmitting unit gets killed, transmission will be interrupted. However when receiving unit gets killed, the transmission continues to play.

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")[Sounds](offline_stub "Category:Command Group: Sounds")[Custom Radio and Chat](offline_stub "Category:Command Group: Custom Radio and Chat")

### Syntax

Syntax:
:   unit customRadio [customChannelID, message]

Parameters:
:   unit: [Object](Object "Object") - sender
:   customChannelID: [Number](Number "Number") - [custom channel ID](Channel_IDs "Channel IDs") returned by [radioChannelCreate](radioChannelCreate "radioChannelCreate") command
:   message: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldierOne customRadio [1, "WordEnemy"];

### Additional Information

See also:
:   [radioChannelCreate](radioChannelCreate "radioChannelCreate") [customChat](customChat "customChat") [sideRadio](sideRadio "sideRadio") [groupRadio](groupRadio "groupRadio") [vehicleRadio](vehicleRadio "vehicleRadio") [globalRadio](globalRadio "globalRadio") [directSay](directSay "directSay")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=customRadio&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 03, 2016 - 21:35 (UTC)
:   To transmit user custom sounds (see [Multiplayer_Custom_Sounds_Tutorial](Multiplayer_Custom_Sounds_Tutorial "Multiplayer Custom Sounds Tutorial")), prefix the full filename including file extension with #. For example if there is a custom user sound file called MySound.ogg, to play it on the radio use:

    <player> customRadio [1, "#MySound.ogg"];

Retrieved from "<https://community.bistudio.com/wiki?title=customRadio&oldid=376763>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Command Group: Custom Radio and Chat](offline_stub "Category:Command Group: Custom Radio and Chat")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")