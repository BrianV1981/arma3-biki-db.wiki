From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the target of the object airplane or helicopter [pilotCamera](Arma_3__Targeting_config_reference#class_pilotCamera "Arma 3: Targeting config reference") tracking.

Groups:
:   [Pilot Camera](offline_stub "Category:Command Group: Pilot Camera")

### Syntax

Syntax:
:   getPilotCameraTarget object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [isTracking, targetPosition, targetObject]

    * isTracking: [Boolean](Boolean "Boolean") - returns whether the camera is in a tracking mode
    * targetPosition: [PositionASL](Position#PositionASL "Position") - returns the position of the tracked area or object
    * targetObject: [Object](Object "Object") - returns the tracked object, [objNull](objNull "objNull") if camera is only tracking an area

    returns [<false>, [0,0,0], <objNull>] if camera is not in a tracking mode or if object has no [pilotCamera](Arma_3__Targeting_config_reference#class_pilotCamera "Arma 3: Targeting config reference").

### Examples

Example 1:
:   getPilotCameraTarget <vehicle> <player> <params> ["_pilotCamTracking", "_pilotCamTargetPos", "_pilotCamTarget"];

### Additional Information

See also:
:   [hasPilotCamera](hasPilotCamera "hasPilotCamera") [getPilotCameraPosition](getPilotCameraPosition "getPilotCameraPosition") [getPilotCameraDirection](getPilotCameraDirection "getPilotCameraDirection") [getPilotCameraRotation](getPilotCameraRotation "getPilotCameraRotation") [setPilotCameraDirection](setPilotCameraDirection "setPilotCameraDirection") [setPilotCameraRotation](setPilotCameraRotation "setPilotCameraRotation") [setPilotCameraTarget](setPilotCameraTarget "setPilotCameraTarget")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPilotCameraTarget&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getPilotCameraTarget&oldid=377655>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Pilot Camera](offline_stub "Category:Command Group: Pilot Camera")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")