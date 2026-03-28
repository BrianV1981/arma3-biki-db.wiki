From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   Returns all ropes attached to a ropes owner transport vehicle.

Groups:
:   [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   ropes ropesOwner

Parameters:
:   ropesOwner: [Object](Object "Object") - a transport from which the ropes originate

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - array of the actual rope objects

### Examples

Example 1:
:   <hint> <str> (ropes <vehicle> <player>);

Example 2:
:   _rope1 [=](a___b) (ropes heli1) <select> 0;

### Additional Information

See also:
:   [canSlingLoad](canSlingLoad "canSlingLoad") [enableRopeAttach](enableRopeAttach "enableRopeAttach") [getSlingLoad](getSlingLoad "getSlingLoad") [ropeAttachedObjects](ropeAttachedObjects "ropeAttachedObjects") [ropeAttachTo](ropeAttachTo "ropeAttachTo") [ropeDestroy](ropeDestroy "ropeDestroy") [ropeLength](ropeLength "ropeLength") [ropeUnwound](ropeUnwound "ropeUnwound") [ropeAttachedTo](ropeAttachedTo "ropeAttachedTo") [ropeCreate](ropeCreate "ropeCreate") [ropeDetach](ropeDetach "ropeDetach") [ropeAttachEnabled](ropeAttachEnabled "ropeAttachEnabled") [ropeCut](ropeCut "ropeCut") [ropeEndPosition](ropeEndPosition "ropeEndPosition") [ropeUnwind](ropeUnwind "ropeUnwind") [setSlingLoad](setSlingLoad "setSlingLoad") [slingLoadAssistantShown](slingLoadAssistantShown "slingLoadAssistantShown")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ropes&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Oct 13, 2014 - 02:05 (UTC)
:   The ropes command seems to return each individual sling load rope.
    ropes will return an empty [Array](Array "Array") if the sling load ropes are not deployed.
    Ropes as of A3 1.33 have a cfgVehicles classname of "Rope".

Retrieved from "<https://community.bistudio.com/wiki?title=ropes&oldid=340878>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")