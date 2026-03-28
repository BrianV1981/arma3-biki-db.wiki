From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   Return array of magazines on pylons.

Groups:
:   [Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   getPylonMagazines vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - magazine names

### Examples

Example 1:
:   getPylonMagazines <vehicle> <player>;

### Additional Information

See also:
:   [Arma 3: Vehicle Loadouts](Arma_3__Vehicle_Loadouts "Arma 3: Vehicle Loadouts") [getCompatiblePylonMagazines](getCompatiblePylonMagazines "getCompatiblePylonMagazines") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [ammoOnPylon](ammoOnPylon "ammoOnPylon") [animatePylon](animatePylon "animatePylon") [animateBay](animateBay "animateBay") [setPylonsPriority](setPylonsPriority "setPylonsPriority") [setPylonLoadout](setPylonLoadout "setPylonLoadout") [magazinesAllTurrets](magazinesAllTurrets "magazinesAllTurrets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPylonMagazines&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2017-05-12 - 19:58 (UTC)

[AgentRev](offline_stub "User:AgentRev")
:   The indexes of the returned array's elements are relative to the pylon indexes, such that element 0 is pylon 1, element 1 is pylon 2, etc.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on May 04, 2024 - 05:13 (UTC)
:   Just like [getAllPylonsInfo](getAllPylonsInfo "getAllPylonsInfo") this command returns last pylon state which can include non-existent magazine that was deleted with [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret")

Retrieved from "<https://community.bistudio.com/wiki?title=getPylonMagazines&oldid=364988>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")