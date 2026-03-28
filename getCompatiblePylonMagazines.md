From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

Hover & click on the images for description

### Description

Description:
:   Get array of compatible pylon magazines

Groups:
:   [Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   vehicle getCompatiblePylonMagazines pylon

Parameters:
:   vehicle: [Object](Object "Object") or [String](String "String") - aircraft object or config class
:   pylon: [Number](Number "Number") or [String](String "String")

    * If [String](String "String") - pylon class name from TransportPylonsComponent >> pylons class
    * If [Number](Number "Number") - pylon ID
    * If an invalid pylon ID or class name is provided, such as 0 or "", all compatible magazines from all pylons are returned.

Return Value:
:   [Array](Array "Array") of [Strings](String "String"), or [Array](Array "Array") of [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   // returns array of arrays containing all compatible magazines
    <vehicle> <player> getCompatiblePylonMagazines 0;

Example 2:
:   // returns array of compatible magazines for the 3rd pylon if it exists; otherwise returns array of arrays (see above)
    jet1 getCompatiblePylonMagazines 3;

Example 3:
:   // returns array of compatible magazines for "pylon1" class, defined in
    // configFile >> "CfgVehicles" >> "B_Plane_CAS_01_dynamicLoadout_F" >> "Components" >> "TransportPylonsComponent" >> "Pylons"
    "B_Plane_CAS_01_dynamicLoadout_F" getCompatiblePylonMagazines "pylon1";

### Additional Information

See also:
:   [Arma 3: Vehicle Loadouts](Arma_3__Vehicle_Loadouts "Arma 3: Vehicle Loadouts") [getPylonMagazines](getPylonMagazines "getPylonMagazines") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [ammoOnPylon](ammoOnPylon "ammoOnPylon") [animatePylon](animatePylon "animatePylon") [animateBay](animateBay "animateBay") [setPylonsPriority](setPylonsPriority "setPylonsPriority") [setPylonLoadout](setPylonLoadout "setPylonLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getCompatiblePylonMagazines&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getCompatiblePylonMagazines&oldid=310717>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")