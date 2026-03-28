From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   This is dedicated server command, which queries the admin state of any client on the network by their client ([owner](owner "owner")) id.

    ⓘ

    To self-check the admin state of a local client, use [BIS_fnc_admin](BIS_fnc_admin "BIS fnc admin").

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   admin ownerID

Parameters:
:   ownerID: [Number](Number "Number") - [clientOwner](clientOwner "clientOwner") id

Return Value:
:   [Number](Number "Number") - admin state of given client:

    * 0 - client is not an admin
    * 1 - client is admin that is [voted in](Arma_3__Server_Config_File#Voted_In_Admin "Arma 3: Server Config File")
    * 2 - client is admin that is [logged in](Arma_3__Server_Config_File#Logged_In_Admin "Arma 3: Server Config File")

### Examples

Example 1:
:   <private> _isLoggedInAdmin [=](a___b) admin 3 [==](a____b) 2;

Example 2:
:   <private> _adminState [=](a___b) admin <owner> unit1;

### Additional Information

See also:
:   [serverCommand](serverCommand "serverCommand") [serverCommandAvailable](serverCommandAvailable "serverCommandAvailable") [owner](owner "owner") [clientOwner](clientOwner "clientOwner") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=admin&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=admin&oldid=364587>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")