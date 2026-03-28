From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.02") [1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the speaker of a person.

Multiplayer:
:   The command needs to run on every computer with exactly the same arguments, otherwise the speaking unit could appear silent on other PCs.

Groups:
:   [Unit Identity](offline_stub "Category:Command Group: Unit Identity")[Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   person setSpeaker speaker

Parameters:
:   person: [Object](Object "Object")
:   speaker: [String](String "String") - the used voice type, see [Arma 3 Speakers](Arma_3__CfgIdentities#Speakers "Arma 3: CfgIdentities")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   unit1 setSpeaker "Male02GRE";

### Additional Information

See also:
:   [speaker](speaker "speaker") [disableConversation](disableConversation "disableConversation") [enableRadio](enableRadio "enableRadio") [enableSentences](enableSentences "enableSentences") [showSubtitles](showSubtitles "showSubtitles") [setIdentity](setIdentity "setIdentity") [setFace](setFace "setFace") [hasCustomFace](hasCustomFace "hasCustomFace")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setSpeaker&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-01-12 - 15:12 UTC

[Lou Montana](offline_stub "User:Lou Montana")
:   **speakers available** in Arma 3 (v1.08):

    | Gender | Profile setting | US English *(B) for EN-GB available* | Greek | Persian |
    | --- | --- | --- | --- | --- |
    | Male | Male01_F | Male01ENG(B) | Male01GRE | Male01PER |
    | Male02_F | Male02ENG(B) | Male02GRE | Male02PER |
    | Male03_F | Male03ENG(B) | Male03GRE | Male03PER |
    | Male04_F | Male04ENG(B) | Male04GRE | *Male01PER* |
    | Male05_F | Male05ENG | Male05GRE | *Male02PER* |
    | Male06_F | Male06ENG | *Male02GRE* | *Male03PER* |
    | Male07_F | Male07ENG | *Male03GRE* | *Male01PER* |
    | Male08_F | Male08ENG | *Male04GRE* | *Male02PER* |
    | Male09_F | Male09ENG | *Male01GRE* | *Male03PER* |
    | Female | - | - | - | - |
:   Posted on 2014-11-10 - 22:07 (UTC)

[Deadfast](offline_stub "User:Deadfast")
:   In order to stop a unit from talking you can use:

    _unit setSpeaker "NoVoice"

    This will have no negative effect on the ability to command the unit.

Retrieved from "<https://community.bistudio.com/wiki?title=setSpeaker&oldid=364908>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Identity](offline_stub "Category:Command Group: Unit Identity")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")