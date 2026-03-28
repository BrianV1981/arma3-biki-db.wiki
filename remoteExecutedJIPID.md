From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Returns JIP ID of the persistent call generated from JIP queue for the joining player (see [remoteExec](remoteExec "remoteExec")).

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   remoteExecutedJIPID

Return Value:
:   [String](String "String") - JIP ID

### Examples

Example 1:
:   _jipid [=](a___b) remoteExecutedJIPID;

Example 2:
:   /*
    Have mission with 2 players.
    First player starts local server and executes given code
    Second player joins the server and sees the 'all good' message
    Second player logs out
    First player kills 'bob'
    Second player joins back and sees 'removing JIP call' message
    Second player logs out then joins back in, no message as call was removed
    */
    <private> _fnc [=](a___b)
    {
    <if> (<isRemoteExecutedJIP>) <then>
    {
    remoteExecutedJIPID <splitString> "|" <params> ["_myID", "_netID"];
    <private> _obj [=](a___b) <objectFromNetId> _netID;
    <if> ([!](__a)<alive> _obj) <then>
    {
    <hint> "object is dead or deleted, removing JIP call";
    <remoteExec> ["", remoteExecutedJIPID];
    }
    <else>
    {
    <hint> "JIP call, all good, doing something";
    };
    };
    };
    <private> _bob [=](a___b) <group> <player> <createUnit> [<typeOf> <player>, <position> <player>, [], 0, "NONE"];
    <private> _myID [=](a___b) "lalala";
    <private> _jipID [=](a___b) [_myID, <netId> _bob] <joinString> "|";
    [[], _fnc] <remoteExec> ["call", 0, _jipId];

### Additional Information

See also:
:   [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall") [canSuspend](canSuspend "canSuspend") [publicVariableClient](publicVariableClient "publicVariableClient") [admin](admin "admin") [owner](owner "owner") [clientOwner](clientOwner "clientOwner") [groupOwner](groupOwner "groupOwner") [didJIPOwner](didJIPOwner "didJIPOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=remoteExecutedJIPID&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=remoteExecutedJIPID&oldid=369745>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")