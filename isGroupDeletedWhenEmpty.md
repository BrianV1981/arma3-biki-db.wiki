From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

Hover & click on the images for description

### Description

Description:
:   Checks if the given group marked for auto-deletion when empty. See [deleteGroupWhenEmpty](deleteGroupWhenEmpty "deleteGroupWhenEmpty").

    ⓘ

    It might take up to a minute for the groups marked for auto-deletion when empty to get deleted when they become empty.

    ⚠

    This command is only a getter for the deleteWhenEmpty flag in [createGroup](createGroup "createGroup") command or [deleteGroupWhenEmpty](deleteGroupWhenEmpty "deleteGroupWhenEmpty") command. All it does is it shows what the flag was set to during group creation. [True](true "true") does not mean the group will be deleted but that it was suggested to the engine that it should be deleted. It is up to the engine how it manages groups. [False](false "false") does not mean that the group will not be deleted **at all**. It has no influence on the engine functionality whatsoever.

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   isGroupDeletedWhenEmpty group

Parameters:
:   group: [Group](Group "Group")

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") the group is marked for auto-deletion when empty

### Examples

Example 1:
:   _isMarked [=](a___b) isGroupDeletedWhenEmpty _group;

### Additional Information

See also:
:   [deleteGroup](deleteGroup "deleteGroup") [deleteGroupWhenEmpty](deleteGroupWhenEmpty "deleteGroupWhenEmpty") [createGroup](createGroup "createGroup") [group](group "group") [setGroupId](setGroupId "setGroupId") [groupID](groupID "groupID") [units](units "units") [groupFromNetId](groupFromNetId "groupFromNetId") [netId](netId "netId") [leader](leader "leader") [selectLeader](selectLeader "selectLeader") [join](join "join") [createCenter](createCenter "createCenter") [createUnit](createUnit "createUnit") [createVehicle](createVehicle "createVehicle") [Side](Side "Side")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isGroupDeletedWhenEmpty&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isGroupDeletedWhenEmpty&oldid=364533>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")