From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Return an array with the vehicle's all pylons info.  
    Note that the podObject can only be used for very few operations. It is not a real Entity.  
    Note until [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") the relativeDir orientation was inverted.

Groups:
:   [Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   getAllPylonsInfo vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format [Pylon index, Pylon name, Assigned turret, Magazine className, Magazine ammo count, [Magazine detail](currentMagazineDetail "currentMagazineDetail"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") [relativePos, relativeDir, relativeUp], [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") podObject]

### Examples

Example 1:
:   getAllPylonsInfo <vehicle> <player>;
    /*
    Executed on an Mi-48 Kajman:
    [
    [1, "PylonLeft1", [0], "PylonRack_4Rnd_LG_scalpel", 4, "0:10000048", [[2.50423, -0.214772, -1.37952], [0, 0.997732, 0.0673187], [-0, -0.0673187, 0.997732]], NOID pylonpod_4x_missile_lg_scalpel_f.p3d],
    [2, "PylonLeft2", [0], "PylonRack_19Rnd_Rocket_Skyfire", 19, "0:10000050", [[1.8108, -0.15553, -1.32298], [0, 0.997732, 0.0673187], [-0, -0.0673187, 0.997732]], NOID pylonpod_rocket_skyfire_f.p3d],
    [3, "PylonRight2", [0], "PylonRack_19Rnd_Rocket_Skyfire", 19, "0:10000051", [[-1.81321, -0.15553, -1.32298], [0, 0.997732, 0.0673187], [-0, -0.0673187, 0.997732]], NOID pylonpod_rocket_skyfire_f.p3d],
    [4, "PylonRight1", [0], "PylonRack_4Rnd_LG_scalpel", 4, "0:10000052", [[-2.50664, -0.214772, -1.37952], [0, 0.997732, 0.0673187], [-0, -0.0673187, 0.997732]], NOID pylonpod_4x_missile_lg_scalpel_f.p3d]
    ]
    */

### Additional Information

See also:
:   [ammoOnPylon](ammoOnPylon "ammoOnPylon") [getCompatiblePylonMagazines](getCompatiblePylonMagazines "getCompatiblePylonMagazines") [getPylonMagazines](getPylonMagazines "getPylonMagazines") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [setPylonLoadout](setPylonLoadout "setPylonLoadout") [setPylonsPriority](setPylonsPriority "setPylonsPriority")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAllPylonsInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getAllPylonsInfo&oldid=378172>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")