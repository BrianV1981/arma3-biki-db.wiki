From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [missionProfileNamespace](missionProfileNamespace "missionProfileNamespace") provides long-term storage solution for mission variables.
    When this namespace has variables set with [setVariable](setVariable "setVariable") and is saved, the variables are saved into *[missionName](missionName "missionName")*.vars file into the current player's [profileName](profileName "profileName") folder.
    Next time when the same mission is loaded by the client with the same player profile, the saved variables can be read normally with [getVariable](getVariable "getVariable") command.
    This way each mission maker can create persistent data that is both mission and player profile specific. The file is only created when the save operation is invoked with this command.  
      
    It is also possible to share the same mission profile variables between several missions.
    To override the default behaviour, create a missionGroup entry in [Description.ext](Description.ext#missionGroup "Description.ext"), for example `missionGroup = "TAG_MyMissionCollectionName";`.
    This will create TAG_MyMissionCollectionName.vars file instead of the default-named one, which would be loaded into every mission with a matching missionGroup entry.

Groups:
:   [Namespaces](offline_stub "Category:Command Group: Namespaces")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   saveMissionProfileNamespace

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") in case of success, [false](false "false") otherwise (e.g trying to save in [Eden Editor](offline_stub "Category:Eden Editor") or trying to save into existing save file but the file wasn't loaded yet)

### Examples

Example 1:
:   saveMissionProfileNamespace;

### Additional Information

See also:
:   [missionProfileNamespace](missionProfileNamespace "missionProfileNamespace") [isMissionProfileNamespaceLoaded](isMissionProfileNamespaceLoaded "isMissionProfileNamespaceLoaded") [saveProfileNamespace](saveProfileNamespace "saveProfileNamespace") [save3DENPreferences](save3DENPreferences "save3DENPreferences")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=saveMissionProfileNamespace&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=saveMissionProfileNamespace&oldid=353417>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")