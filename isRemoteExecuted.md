From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Returns [true](true "true") if the code context is being remote executed by [remoteExec](remoteExec "remoteExec") or [remoteExecCall](remoteExecCall "remoteExecCall"). In SP always returns [false](false "false"). See also [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP"):

    :   | command | Single Player | Multiplayer | |
        | --- | --- | --- | --- |
        | Direct remoteExec | JIP remoteExec |
        | isRemoteExecuted | Unchecked | Checked | Checked |
        | [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") | Unchecked | Unchecked | Checked |

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   isRemoteExecuted

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <private> _remoteExecuted [=](a___b) isRemoteExecuted;

### Additional Information

See also:
:   [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall") [canSuspend](canSuspend "canSuspend") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") [isUIContext](isUIContext "isUIContext") [isGamePaused](isGamePaused "isGamePaused") [isGameFocused](isGameFocused "isGameFocused") [remoteExecutedJIPID](remoteExecutedJIPID "remoteExecutedJIPID")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isRemoteExecuted&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 11, 2017 - 11:16 (UTC)
:   When [remoteExec](remoteExec "remoteExec")/[remoteExecCall](remoteExecCall "remoteExecCall") is called from a headless client to client, this will always return as false.  
    This effect also occurs with [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") - it will return always return 0 from a headless client.

Retrieved from "<https://community.bistudio.com/wiki?title=isRemoteExecuted&oldid=365039>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")