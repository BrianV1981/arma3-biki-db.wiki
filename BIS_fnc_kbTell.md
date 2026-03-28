From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Play given sentence/conversation. Script terminates itself when conversation is finished.  
    Conversation must be declared in [Description.ext/CfgSentences](Description.ext#CfgSentences "Description.ext").

    ⓘ

    This function can also be executed with [call](call "call"). Doing so will make it internally [spawn](spawn "spawn") since it needs to be able suspend its execution.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Conversations](offline_stub "Category:Function Group: Conversations")

### Syntax

Syntax:
:   [topic, container, section, radioMode, code, speakers, soundVolume, radioProtocol] spawn BIS_fnc_kbTell

Parameters:
:   topic: [String](String "String") - topic name
:   container: [String](String "String") - (Optional, default [missionName](missionName "missionName")) container name ([CfgSentences](Description.ext#CfgSentences "Description.ext") sub-category)
:   section: [Array](Array "Array") or [String](String "String") - (Optional, default "") section to be played. Elements can be:

    * [String](String "String") - "variant" - play specific variant
    * [Array](Array "Array")
      + [startingSentence(, endingSentence)] - play all sentences between specific start and end
        - startingSentence and endingSentence can be in format:
          * [String](String "String") - full sentence name (example: "04_intro_team_PLA_0")
          * [Array](Array "Array") - [<actorID>(, <sentenceID>)] (example: ["PLA", 0] or just ["PLA_0"])
          * [Boolean](Boolean "Boolean") - true to play random sentence, false to play first sentence
          * default - first sentence for startingSentence, last sentence for endingSentence
    * default: play everything
:   radioMode: [Boolean](Boolean "Boolean"), [String](String "String"), [Object](Object "Object") or [Code](Code "Code") - (Optional, default: [false](false "false")) can be:

    * [Boolean](Boolean "Boolean") - true to force radio
    * [String](String "String") - name of radio channel ("DIRECT" or "VEHICLE")
    * [Number](Number "Number") - [custom](radioChannelCreate "radioChannelCreate") radio channel
    * [Object](Object "Object") - listener's channel
    * [Code](Code "Code") - returned value of code
:   code: [Code](Code "Code") or [Array](Array "Array") - (Optional, default { <true> }) can be:

    * [Code](Code "Code") - executed at the start of every sentence (arguments are same as in kbAddTopic event handler)
    * [Array](Array "Array") - code with arguments in format [code, arguments]
:   speakers: [Array](Array "Array") or [Boolean](Boolean "Boolean") - (Optional, default []) can be:

    * [Array](Array "Array") - replacement units for those defined in .bikb file (in chronological order)
    * [Boolean](Boolean "Boolean") - when true, dummy logics will be created for all actor units which doesn't exist (default: false or value of 'BIS_fnc_kbTell_createDummy' variable)
:   soundVolume: [Number](Number "Number") - (Optional, default [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/22px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") 0.2, [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") -1) music and sound volumes lowering ratio during the conversation, range 0..1 (e.g 0 = no music, 0.25 = a quarter of the current volume, 1 or out of range = no change)
:   radioProtocol: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) true to disable radio protocol message while the conversation is playing

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["01_Wave", "A_in", <nil>, "SIDE", <nil>, <nil>, 1, <false>] <spawn> BIS_fnc_kbTell;

### Additional Information

See also:
:   [Conversations](Conversations "Conversations") [kbTell](kbTell "kbTell") [BIS_fnc_kbCanSpeak](BIS_fnc_kbCanSpeak "BIS fnc kbCanSpeak") [BIS_fnc_kbCreateDummy](BIS_fnc_kbCreateDummy "BIS fnc kbCreateDummy") [BIS_fnc_kbIsSpeaking](BIS_fnc_kbIsSpeaking "BIS fnc kbIsSpeaking") [BIS_fnc_kbMenu](BIS_fnc_kbMenu "BIS fnc kbMenu") [BIS_fnc_kbPriority](BIS_fnc_kbPriority "BIS fnc kbPriority") [BIS_fnc_kbSentence](BIS_fnc_kbSentence "BIS fnc kbSentence") [BIS_fnc_kbSkip](BIS_fnc_kbSkip "BIS fnc kbSkip") [BIS_fnc_kbTellLocal](BIS_fnc_kbTellLocal "BIS fnc kbTellLocal") [BIS_fnc_kbTopicConfig](BIS_fnc_kbTopicConfig "BIS fnc kbTopicConfig")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_kbTell&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_kbTell&oldid=370523>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Conversations](offline_stub "Category:Function Group: Conversations")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")