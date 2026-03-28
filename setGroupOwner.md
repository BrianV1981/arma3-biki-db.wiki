From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.40") [1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Changes the ownership of a group (and all its units) to a given client. The group leader must not be a player. This command only works when called from the server. Returns true if locality was changed. For [agents](agents "agents") use [setOwner](setOwner "setOwner") command.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   group setGroupOwner clientID

Parameters:
:   group: [Group](Group "Group")
:   clientID: [Number](Number "Number") - the  [machine network ID](Multiplayer_Scripting#Machine_network_ID "Multiplayer Scripting") of the new [owner](owner "owner").

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _localityChanged [=](a___b) _someGroup setGroupOwner (<owner> _playerObject);

### Additional Information

See also:
:   [owner](owner "owner") [setOwner](setOwner "setOwner") [groupOwner](groupOwner "groupOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setGroupOwner&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-07-30 - 12:49 (UTC)

[Nelis75733126](offline_stub "User:Nelis75733126")
:   In Arma 3 1.48, setGroupOwner only works if the group has units in it.

:   Posted on 2020-04-28 - 22:58 (UTC)

[TMZulu](https://forums.bohemia.net/profile/1117131-tmzulu/)
:   The setGroupOwner command will dismount the unit leader of a vehicle if the vehicle is stationary, likely due to the dummy waypoint used in the transfer.  
    [Locking](lock "lock") the vehicle during transfer can counter this behavior.

:   Posted on 2020-04-30 - 21:15 (UTC)

[TMZulu](offline_stub "User:TMZulu (page does not exist)")
:   Using **setGroupOwner** may cause AI to have their loadout removed. This typically occurs when transferring multiple groups in sequence without delay. This occurs on seemingly random AI in groups. The simple but finicky solution to this is to add a sufficient delay between the transfer of groups. Alternatively, one could have the units' loadouts saved and then reloaded if the unit is shown as naked. Both of these methods may be combined as well.

:   Posted on 2020-04-30 - 21:58 (UTC)

[TMZulu](offline_stub "User:TMZulu (page does not exist)")
:   Locality dependent commands such as **forceSpeed** will no longer work after transfer and must be reapplied on the owning client.

Retrieved from "<https://community.bistudio.com/wiki?title=setGroupOwner&oldid=364895>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")