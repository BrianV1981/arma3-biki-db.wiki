From Bohemia Interactive Community

(Redirected from [directRadio](index "directRadio"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sends given audio message to the direct channel. Command operates just like xxxxRadio commands, but the sound is played over direct channel and is independent of [fadeSound](fadeSound "fadeSound"). The message is defined in CfgRadio in the [description.ext](Description.ext "Description.ext") file or config radio protocol or a kbAddTopic. The transmission will play only on the PC where command was executed. If you need the transmission to play on all computers, you have to execute it globally (see [remoteExec](remoteExec "remoteExec")). Use [clearRadio](clearRadio "clearRadio") to clear chat history

    ⓘ

    When transmitting unit gets killed, transmission will be interrupted. However when receiving unit gets killed, the transmission continues to play.

Groups:
:   [Radio and Chat](offline_stub "Category:Command Group: Radio and Chat")[Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   unit directSay radioName

Parameters:
:   unit: [Object](Object "Object") - unit to transmit
:   radioName: [String](String "String") - class name from CfgRadio

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> directSay <configName> <selectRandom> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgRadio"));

Example 2:
:   An equivalent of a ***directChat*** command:

    [<player>, "Hello there", 30] <call> {
    <params> ["_unit", "_text", "_distance"];
    [_unit, _text] <remoteExec> ["globalChat", <call> <BIS_fnc_listPlayers> <select> { [_x](Magic_Variables#x) <distance> _unit [<](a_less_b) _distance }];
    };

    A [function](offline_stub "Category:Functions Library") can be made for [localisation](localize "localize") purpose:

    /* TAG_fnc_globalChat */
    <params> [
    ["_unit", <objNull>, [<objNull>]],
    ["_text", "", [""]]
    ];
    _unit <globalChat> (_text <call> <BIS_fnc_localize>);

    // usage
    [<player>, "STR_HelloThere"] <remoteExec> ["TAG_fnc_globalChat", <call> <BIS_fnc_listPlayers> <select> { [_x](Magic_Variables#x) <distance> _unit [<](a_less_b) 30 }];

### Additional Information

See also:
:   [sideRadio](sideRadio "sideRadio") [groupRadio](groupRadio "groupRadio") [customRadio](customRadio "customRadio") [vehicleRadio](vehicleRadio "vehicleRadio") [globalRadio](globalRadio "globalRadio") [commandRadio](commandRadio "commandRadio")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=directSay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 03, 2016 - 21:32 (UTC)
:   To transmit user custom sounds (see [Multiplayer_Custom_Sounds_Tutorial](Multiplayer_Custom_Sounds_Tutorial "Multiplayer Custom Sounds Tutorial")), prefix the full filename including file extension with #.
    For example if there is a custom user sound file called MySound.ogg, to play it on the radio use:

    <player> directSay "#MySound.ogg";

Retrieved from "<https://community.bistudio.com/wiki?title=directSay&oldid=376774>"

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