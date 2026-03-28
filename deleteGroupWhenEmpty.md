From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Marks given group for auto-deletion when group is empty.
    [true](true "true") will mark the group for auto-deletion once empty, [false](false "false") will simply unmark the group that was marked previously.

    ⚠

    This command does **not** prevent group deletion (through e.g [deleteGroup](deleteGroup "deleteGroup") or any engine group management).

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   group deleteGroupWhenEmpty delete

Parameters:
:   group: [Group](Group "Group")
:   delete: [Boolean](Boolean "Boolean") - [true](true "true") to mark for auto-deletion on empty group, [false](false "false") to not use this auto-deletion system

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _group deleteGroupWhenEmpty <true>;

Example 2:
:   Executed on the server:

    <if> (<local> _group) <then>
    {
    _group deleteGroupWhenEmpty <true>;
    }
    <else> // group is local to a client
    {
    [_group, <true>] <remoteExec> ["deleteGroupWhenEmpty", <groupOwner> _group];
    };

### Additional Information

See also:
:   [deleteGroup](deleteGroup "deleteGroup") [isGroupDeletedWhenEmpty](isGroupDeletedWhenEmpty "isGroupDeletedWhenEmpty") [createGroup](createGroup "createGroup") [group](group "group") [setGroupId](setGroupId "setGroupId") [groupID](groupID "groupID") [units](units "units") [groupFromNetId](groupFromNetId "groupFromNetId") [netId](netId "netId") [leader](leader "leader") [selectLeader](selectLeader "selectLeader") [join](join "join") [createCenter](createCenter "createCenter") [createUnit](createUnit "createUnit") [createVehicle](createVehicle "createVehicle") [Side](Side "Side")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=deleteGroupWhenEmpty&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Dec 01, 2023 - 05:04 (UTC)
:   The auto-deletion of a group is not automatic. For example, if you place a group in editor, name it (grp1), and kill the units in preview, this group remains not null and is counted as group (checked by count allGroups).
    On the other hand, if you write: [this](Magic_Variables#this_2) deleteGroupWhenEmpty <true> in composition init (group init), this group will become null sometimes after the units are killed. It takes a little time for dead units to exit the group, then an extra time for the group to be deleted once all units dead. (count allGroups decreases).
    Of course, in both cases, grp1 remains a variable ("grp1" is not nil).

Retrieved from "<https://community.bistudio.com/wiki?title=deleteGroupWhenEmpty&oldid=353027>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")