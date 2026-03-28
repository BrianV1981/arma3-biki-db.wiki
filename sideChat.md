From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Types text to the side radio channel by the specified unit. Use [clearRadio](clearRadio "clearRadio") to clear chat history

    ⚠

    The unit must have an [assigned](assignItem "assignItem") radio item (such as ***"ItemRadio"***) to see or transmit the messages. A radio item must have the property

    ```
    simulation = "ItemRadio";
    ```

    in its [CfgWeapons config](CfgWeapons_Config_Reference#simulation.3D.22Weapon.22 "CfgWeapons Config Reference").

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")

### Syntax

Syntax:
:   unit sideChat chatText

Parameters:
:   unit: [Object](Object "Object") - unit transmitting message
:   chatText: [String](String "String") - message to transmit

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   [side, identity] sideChat chatText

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
:   _soldierOne sideChat "Show this text";

Example 2:
:   [<west>, "HQ"] sideChat "Hi there";

Example 3:
:   [![xChat.jpg](/wikidata/images/1/13/xChat.jpg)](offline_stub)

    <driver> <vehicle> <player> sideChat "sideChat";
    <driver> <vehicle> <player> <globalChat> "globalChat";
    <driver> <vehicle> <player> <groupChat> "groupChat";
    <vehicle> <player> <vehicleChat> "vehicleChat";
    <driver> <vehicle> <player> <commandChat> "commandChat";
    <driver> <vehicle> <player> <customChat> [1, "customChat"];
    <systemChat> "systemChat";

Example 4:
:   [[<blufor>, "BLU"], "message"] <remoteExec> ["sideChat"]; // shows the message to all players

Example 5:
:   unit <setGroupId> ["Cpt. Miller"]; // changes the group's callsign
    unit sideChat "Hello ladies!";

### Additional Information

See also:
:   [globalChat](globalChat "globalChat") [groupChat](groupChat "groupChat") [vehicleChat](vehicleChat "vehicleChat") [commandChat](commandChat "commandChat") [customChat](customChat "customChat") [systemChat](systemChat "systemChat") [sideRadio](sideRadio "sideRadio")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=sideChat&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Feb 12, 2007 - 04:31 (UTC)
:   [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.96") [1.96](offline_stub "Category:Introduced with Operation Flashpoint version 1.96 (page does not exist)")

    In **Operation Flashpoint v1.96**, sideChat messages can be sent from two abstract sources: "Papa_Bear" and "Base FireFly".  
    Use sideChat on an array in the form [SIDE, "base"], [SIDE, "HQ"], [SIDE, "Papa_bear"] or [SIDE, "airbase"], where SIDE is the [side](side "side") broadcasting. "HQ", "base" and "Papa_bear" seem to be the same object. The callsign strings can be re-defined using a stringTable.csv file, using STR_CFG_PAPABEAR and STR_CFG_FIREFLYBASE.

    Example :

    [<east>, "base"] sideChat "Return to base!"

Retrieved from "<https://community.bistudio.com/wiki?title=sideChat&oldid=376777>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")