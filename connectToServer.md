From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Connects the client to the provided server.

    ⓘ

    * only works on the [Main Menu](Arma_3__Main_Menu "Arma 3: Main Menu").
    * must be executed from  [UI context](isUIContext "isUIContext"), such as *onButtonDown* or similar events (see [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers")).

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

    If port is 0, the IP will be resolved as a SRV DNS Record.  

    ["domain.com", 0, "password"] will be resolved as "_arma3._udp.domain.com".

    Only the first found record will be used, there is no support for multiple records with priority/weights.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   connectToServer [ip, port, password]

Parameters:
:   ip: [String](String "String") - IP in [IPv4](https://en.wikipedia.org/wiki/IPv4) format or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") domain name
:   port: [Number](Number "Number")
:   password: [String](String "String") - "" if no password

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   connectToServer ["192.168.0.2", 2302, "test"];

Example 2:
:   connectToServer ["publicserver.mydomain.com", 2302, ""];

### Additional Information

See also:
:   [serverCommand](serverCommand "serverCommand") [getSteamFriendsServers](getSteamFriendsServers "getSteamFriendsServers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=connectToServer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=connectToServer&oldid=373150>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")