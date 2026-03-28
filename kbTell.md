From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Make the person tell to the receiver the sentence. See [Conversations](Conversations "Conversations") for more details.

Problems:
:   Two units cannot talk on the same channel at the same time, this can lead to weird effects for non-local listeners; make sure not to use the same channel at the same time in multiplayer. [Custom channels](radioChannelCreate "radioChannelCreate") are considered as one channel for this matter.

Groups:
:   [Conversations](offline_stub "Category:Command Group: Conversations")

### Syntax

Syntax:
:   person kbTell [receiver, topicName, sentenceClass, argumentArray1, argumentArray2, ..., forceRadio]

Parameters:
:   person: [Object](Object "Object")
:   receiver: [Object](Object "Object")
:   topicName: [String](String "String")
:   sentenceClass: [String](String "String")
:   argumentArrayN: [Array](Array "Array") - (Optional) format [argumentName, argumentValue, argumentText, argumentSpeech]:

    * argumentName: [String](String "String")
    * argumentValue: [Code](Code "Code")
    * argumentText: [String](String "String")
    * argumentSpeech: [Array](Array "Array") of [Strings](String "String") - each string is an already defined word in config.
:   forceRadio: [Boolean](Boolean "Boolean"), [Number](Number "Number") or [String](String "String") (*last value of the array*) - (Optional)

    * [Boolean](Boolean "Boolean") true/false to force use of radio
    * [Number](Number "Number") 1-10 to force use of custom radio channel
    * [String](String "String") name of radio channel to use, from: 'GLOBAL', 'SIDE', 'GROUP', 'VEHICLE', 'DIRECT', 'COMMAND'

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> kbTell [BIS_HQ, "myTopic", "playerSentence1"];

Example 2:
:   <player> kbTell [
    BIS_HQ, // to
    "Airstrike", // topic
    "AirstrikeRequest", // sentence
    ["Team", {}, "Anvil", ["Anvil"]], // argument 1
    ["Location", {}, "Strelka", ["Strelka"]], // argument 2
    <true>]; // use radio

    in given .bikb:

    ```
    class AirstrikeRequest 
    {
    	text = "%team requesting close air support at grid %location ";
    	speech[] = { %Team, RequestingCloseAirSupportAtGrid, %Location };
    	class Arguments 
    	{
    		class Team		{ type = "simple"; };
    		class Location	{ type = "simple"; };
    	};
    };
    ```

Example 3:
:   <player> kbTell [
    BIS_HQ, // to
    "Airstrike", // topic
    "AirstrikeRequest", // sentence
    ["argumentName", argumentValue], // argument 1
    <true>]; // use radio

### Additional Information

See also:
:   [Conversations](Conversations "Conversations") [kbAddTopic](kbAddTopic "kbAddTopic") [kbHasTopic](kbHasTopic "kbHasTopic") [kbReact](kbReact "kbReact") [kbRemoveTopic](kbRemoveTopic "kbRemoveTopic") [kbAddDatabase](kbAddDatabase "kbAddDatabase") [kbAddDatabaseTargets](kbAddDatabaseTargets "kbAddDatabaseTargets") [FSM](FSM "FSM") [FSM Editor](FSM_Editor "FSM Editor")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=kbTell&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=kbTell&oldid=369397>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Conversations](offline_stub "Category:Command Group: Conversations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")