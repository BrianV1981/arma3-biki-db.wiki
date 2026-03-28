From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Play given sentence, disable radio and/or lower sounds. Will use [BIS_fnc_showSubtitle](BIS_fnc_showSubtitle "BIS fnc showSubtitle") for better effects if channel is DIRECT or VEHICLE. The function calls "BIS_fnc_kbTellLocal_played" scripted Event Handler, if it returns [true], the radio item check in inventory will be overridden.

    ⚠

    This function is intended to be used by [BIS_fnc_kbTell](BIS_fnc_kbTell "BIS fnc kbTell") only.

Execution:
:   [call](call "call")

Groups:
:   [Conversations](offline_stub "Category:Function Group: Conversations")

### Syntax

Syntax:
:   [mode, parameters] call BIS_fnc_kbTellLocal

Parameters:
:   mode: [String](String "String") - can be either "sentence", "conversationStart" or "conversationEnd"
:   parameters: [Array](Array "Array") - depends on the mode:

    * "sentence": same parameters as [kbTell](kbTell "kbTell") (receiver, topicName etc.)

    * "conversationStart": [volumeCoef, disableRadio]
      + volumeCoef: [Number](Number "Number") - a volume multiplier to reduce other sounds but the chat (0.1 = environment volume set to 10%)
      + disableRadio: [Boolean](Boolean "Boolean") - should the radio chat be disabled

    * "conversationEnd": [volumeCoefUsedInStart, disableRadioUsedInStart]
      + volumeCoefUsedInStart: [Number](Number "Number") - a volume multiplier, shouldn't be used - if < 0 or >= 1, the volume won't be restored
      + disableRadioUsedInStart: [Boolean](Boolean "Boolean") - has the radio chat been disabled and should be restored

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["sentence", [<player>, [BIS_HQ, "myTopic", "playerSentence1"]]] <call> BIS_fnc_kbTellLocal;

Example 2:
:   ["conversationStart", [0.5, <true>]] <call> BIS_fnc_kbTellLocal;

Example 3:
:   ["conversationEnd", [0.5, <true>]] <call> BIS_fnc_kbTellLocal;

### Additional Information

See also:
:   [Conversations](Conversations "Conversations") [kbTell](kbTell "kbTell") [BIS_fnc_kbCanSpeak](BIS_fnc_kbCanSpeak "BIS fnc kbCanSpeak") [BIS_fnc_kbCreateDummy](BIS_fnc_kbCreateDummy "BIS fnc kbCreateDummy") [BIS_fnc_kbIsSpeaking](BIS_fnc_kbIsSpeaking "BIS fnc kbIsSpeaking") [BIS_fnc_kbMenu](BIS_fnc_kbMenu "BIS fnc kbMenu") [BIS_fnc_kbPriority](BIS_fnc_kbPriority "BIS fnc kbPriority") [BIS_fnc_kbSentence](BIS_fnc_kbSentence "BIS fnc kbSentence") [BIS_fnc_kbSkip](BIS_fnc_kbSkip "BIS fnc kbSkip") [BIS_fnc_kbTell](BIS_fnc_kbTell "BIS fnc kbTell") [BIS_fnc_kbTopicConfig](BIS_fnc_kbTopicConfig "BIS fnc kbTopicConfig")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_kbTellLocal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_kbTellLocal&oldid=376832>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Conversations](offline_stub "Category:Function Group: Conversations")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")