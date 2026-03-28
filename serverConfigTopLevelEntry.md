From Bohemia Interactive Community

[![argo-logo.png](/wikidata/images/thumb/1/1e/argo-logo.png/30px-argo-logo.png)](offline_stub "Category:Introduced with Argo version 1.00") [1.00](offline_stub "Category:Introduced with Argo version 1.00")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Get top-level entry (i.e. entry directly below config root) of the desired name from the [server config](Arma_3__Server_Config_File "Arma 3: Server Config File"), making it some kind of secured ***serverConfigFile*** command.

Multiplayer:
:   Only works on **dedicated** servers.

Groups:
:   [Argo](offline_stub "Category:Command Group: Argo")

### Syntax

Syntax:
:   serverConfigTopLevelEntry configEntry

Parameters:
:   configEntry: [String](String "String") - any [server config](Arma_3__Server_Config_File "Arma 3: Server Config File") entry but password and passwordAdmin which are ignored

Return Value:
:   [Config](Config "Config") - requested server config entry or [configNull](configNull "configNull") on error

### Examples

Example 1:
:   _kickDupes [=](a___b) <getNumber> serverConfigTopLevelEntry "kickDuplicate" [!=](a____b) 0;

### Additional Information

See also:
:   [Arma 3: Server Config File](Arma_3__Server_Config_File "Arma 3: Server Config File") [configFile](configFile "configFile") [config >> name](config_greater_greater_name "config greater greater name")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=serverConfigTopLevelEntry&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=serverConfigTopLevelEntry&oldid=364595>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Argo version 1.00](offline_stub "Category:Introduced with Argo version 1.00")
* [Argo: New Scripting Commands](offline_stub "Category:Argo: New Scripting Commands")
* [Argo: Scripting Commands](offline_stub "Category:Argo: Scripting Commands")
* [Command Group: Argo](offline_stub "Category:Command Group: Argo")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")