From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns vehicle sensors' potential targets.

Groups:
:   [Sensors](offline_stub "Category:Command Group: Sensors")

### Syntax

Syntax:
:   getSensorTargets vehicle

Parameters:
:   vehicle: [Object](Object "Object") - the sensors-equipped vehicle

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") format [[target, type, relationship, sensor], ...]:

    * target: [Object](Object "Object")
    * type: [String](String "String") - can be one of:
      + "unknown"
      + "footmobile"
      + "air"
      + "ground"
      + "laserTarget"
      + "irTarget"
      + "radarTarget"
    * relationship: [String](String "String") - can be one of:
      + "friendly"
      + "enemy"
      + "destroyed"
      + "unknown"
    * sensor: [Array](Array "Array") of [Strings](String "String") - among the following values:
      + "ir"
      + "nv"
      + "laser"
      + "activeradar"
      + "passiveradar"
      + "man"
      + "visual"
      + "datalink"

### Examples

Example 1:
:   <private> _radarTargets [=](a___b) getSensorTargets <vehicle> <player>;
    /*
    returns e.g
    [
    [O Alpha 1-3:1, "air", "unknown", ["ir", "activeradar", "visual"]],
    [17750112040# 163957: apc_tracked_01_aa_f.p3d, "ground", "unknown", ["datalink"]]
    ]
    */

### Additional Information

See also:
:   [getSensorThreats](getSensorThreats "getSensorThreats") [listVehicleSensors](listVehicleSensors "listVehicleSensors") [listRemoteTargets](listRemoteTargets "listRemoteTargets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getSensorTargets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getSensorTargets&oldid=310341>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sensors](offline_stub "Category:Command Group: Sensors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")