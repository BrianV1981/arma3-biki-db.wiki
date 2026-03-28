From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   *This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=actionIDs&action=edit).*

    *[Description needed](offline_stub "Category:Maintenance/RV/Description needed")*

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   actionIDs entity

Parameters:
:   entity: [Object](Object "Object") - entity with added user actions

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - IDs of all user actions added to given entity with [addAction](addAction "addAction") command

### Examples

Example 1:
:   _actions [=](a___b) actionIDs <player>;

### Additional Information

See also:
:   [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=actionIDs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2018-04-22 - 14:19 (UTC)

[KC Grimes](offline_stub "User:KC Grimes")
:   The argument for this command can be global (ie, not local to the executing machine), however the returned array will only contain action IDs for locally executed [addAction](addAction "addAction").

Retrieved from "<https://community.bistudio.com/wiki?title=actionIDs&oldid=377718>"

[Categories](offline_stub "Special:Categories"):

* [Stubs](offline_stub "Category:Stubs")
* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")