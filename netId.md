From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63") [1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")

Hover & click on the images for description

### Description

Description:
:   Get the unique ID of an object or a group.

Multiplayer:
:   * In singleplayer: [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") returns a net ID (different from [BIS_fnc_netId](BIS_fnc_netId "BIS fnc netId")'s output), before that it returned an empty string in single player (see [BIS_fnc_netId](BIS_fnc_netId "BIS fnc netId") and [BIS_fnc_objectVar](BIS_fnc_objectVar "BIS fnc objectVar"))
    * In multiplayer: works as described

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   netId objOrGroup

Parameters:
:   objOrGroup: [Object](Object "Object") or [Group](Group "Group")

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   _playerNetId [=](a___b) netId <player>;

### Additional Information

See also:
:   [objectFromNetId](objectFromNetId "objectFromNetId") [groupFromNetId](groupFromNetId "groupFromNetId") [BIS_fnc_objectFromNetId](BIS_fnc_objectFromNetId "BIS fnc objectFromNetId") [BIS_fnc_netId](BIS_fnc_netId "BIS fnc netId") [BIS_fnc_groupFromNetId](BIS_fnc_groupFromNetId "BIS fnc groupFromNetId") [BIS_fnc_objectVar](BIS_fnc_objectVar "BIS fnc objectVar")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=netId&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Oct 19, 2018 - 13:40 (UTC)
:   Even if the returned value is in format of **owner:uniqueid**, it doesn't follow the current ownership of an object ([owner](owner "owner") for example).  
    This command keeps the **original owner** of a created object.

Retrieved from "<https://community.bistudio.com/wiki?title=netId&oldid=364973>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")