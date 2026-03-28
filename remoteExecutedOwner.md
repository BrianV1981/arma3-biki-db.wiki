From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   Returns the  [machine network ID](Multiplayer_Scripting#Machine_network_ID "Multiplayer Scripting") of the client that initiated [Remote Execution](Remote_Execution "Remote Execution").

    ⚠

    Running this command

    * in a Single Player environment
    * outside of a remote-executed context
    * in a remote-executed context received from a [Headless Client](Arma_3__Headless_Client "Arma 3: Headless Client")

    will return **0** by design. To check if the context is remote executed, use [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") or [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP").

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   remoteExecutedOwner

Return Value:
:   [Number](Number "Number") - returns zero in the specific cases listed in the [Description](#Description)

### Examples

Example 1:
:   <private> _callerRE [=](a___b) remoteExecutedOwner;

Example 2:
:   Send request to the server and get immediate response:

    {
    // in this scope, the remoteExecutedOwner equals clientOwner of the sender
    // so using it as target in remoteExec will send response right back at him
    [
    <time>, // mission time value on the server
    {
    <hint> <format>
    [
    "Request received!\nMission time value on the server is: %1",
    [_this](Magic_Variables#this)
    ];
    }
    ]
    <remoteExec> ["call", remoteExecutedOwner]; // server response to the sender
    }
    <remoteExec> ["call", 2]; // send request to server

### Additional Information

See also:
:   [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [remoteExecutedJIPID](remoteExecutedJIPID "remoteExecutedJIPID") [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall") [canSuspend](canSuspend "canSuspend") [publicVariableClient](publicVariableClient "publicVariableClient") [admin](admin "admin") [owner](owner "owner") [clientOwner](clientOwner "clientOwner") [groupOwner](groupOwner "groupOwner") [didJIPOwner](didJIPOwner "didJIPOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=remoteExecutedOwner&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 11, 2017 - 09:31 (UTC)
:   Always be sure to check if the remoteExecutedOwner is not equal to 0 when sending a [remoteExec](remoteExec "remoteExec")/[remoteExecCall](remoteExecCall "remoteExecCall") packet back, as this will result in sending packet to ANYONE (0):

    <if> (remoteExecutedOwner <isEqualTo> 0) <exitWith> {}; // invalid RE owner
    _gearArray <remoteExecCall> ['someGearFunction', remoteExecutedOwner];

    Will prevent from code being accidentally sent to everyone on the server.

Retrieved from "<https://community.bistudio.com/wiki?title=remoteExecutedOwner&oldid=365035>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")