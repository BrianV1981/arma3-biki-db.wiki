From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Types text to the command radio channel. The text will be visible only on the PC where command was executed. If you need the message to show on all computers, you have to execute it globally (see [remoteExec](remoteExec "remoteExec")). Use [clearRadio](clearRadio "clearRadio") to clear chat history

    ⚠

    The unit must have an [assigned](assignItem "assignItem") radio item (such as ***"ItemRadio"***) to see or transmit the messages. A radio item must have the property `simulation = "ItemRadio";` in its [CfgWeapons config](CfgWeapons_Config_Reference#simulation.3D.22Weapon.22 "CfgWeapons Config Reference").

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")[Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   unit commandChat chatText

Parameters:
:   unit: [Object](Object "Object") - unit transmitting message
:   chatText: [String](String "String") - message to transmit

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   [side, identity] commandChat chatText

Parameters:
:   side: [Side](Side "Side") - side to which the message will be seen
:   identity: [String](String "String") - class name of one of the identities in CfgHQIdentities. Possible identities in Arma 3 are:

    * "Base"
    * "HQ"
    * "PAPA_BEAR"
    * "AirBase"
    * "BLU"
    * "OPF"
    * "IND"
    * "IND_G"
:   chatText: [String](String "String") - message to transmit

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldierOne commandChat "Show this text";

Example 2:
:   [<playerSide>, "HQ"] commandChat "Do this! That's an order!";

Example 3:
:   [![xChat.jpg](/wikidata/images/1/13/xChat.jpg)](offline_stub)

    <driver> <vehicle> <player> <sideChat> "sideChat";
    <driver> <vehicle> <player> <globalChat> "globalChat";
    <driver> <vehicle> <player> <groupChat> "groupChat";
    <vehicle> <player> <vehicleChat> "vehicleChat";
    <driver> <vehicle> <player> commandChat "commandChat";
    <driver> <vehicle> <player> <customChat> [1, "customChat"];
    <systemChat> "systemChat";

### Additional Information

See also:
:   [globalChat](globalChat "globalChat") [groupChat](groupChat "groupChat") [vehicleChat](vehicleChat "vehicleChat") [sideChat](sideChat "sideChat") [customChat](customChat "customChat") [systemChat](systemChat "systemChat") [commandRadio](commandRadio "commandRadio")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=commandChat&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=commandChat&oldid=376776>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")