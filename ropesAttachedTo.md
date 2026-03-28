From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns the owners of all ropes attached to the cargo - the transports to which other entities are attached with [ropes](ropes "ropes").

Groups:
:   [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   ropesAttachedTo cargo

Parameters:
:   cargo: [Object](Object "Object") - entity attached to the ends of the ropes

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") which are transports from which the ropes originate, the ropes owners

### Examples

Example 1:
:   r1 [=](a___b) <ropeCreate> [car1, [0,0,0], car3, [0,0,0], 10];
    r2 [=](a___b) <ropeCreate> [car2, [0,0,0], car3, [0,0,0], 10];
    ropesAttachedTo car3; // [car1,car2]

### Additional Information

See also:
:   [ropeAttachedTo](ropeAttachedTo "ropeAttachedTo") [ropes](ropes "ropes") [canSlingLoad](canSlingLoad "canSlingLoad") [enableRopeAttach](enableRopeAttach "enableRopeAttach") [getSlingLoad](getSlingLoad "getSlingLoad") [ropeAttachedObjects](ropeAttachedObjects "ropeAttachedObjects") [ropeAttachTo](ropeAttachTo "ropeAttachTo") [ropeDestroy](ropeDestroy "ropeDestroy") [ropeLength](ropeLength "ropeLength") [ropeUnwound](ropeUnwound "ropeUnwound") [ropeCreate](ropeCreate "ropeCreate") [ropeDetach](ropeDetach "ropeDetach") [ropeAttachEnabled](ropeAttachEnabled "ropeAttachEnabled") [ropeCut](ropeCut "ropeCut") [ropeEndPosition](ropeEndPosition "ropeEndPosition") [ropeUnwind](ropeUnwind "ropeUnwind") [setSlingLoad](setSlingLoad "setSlingLoad") [slingLoadAssistantShown](slingLoadAssistantShown "slingLoadAssistantShown")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ropesAttachedTo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ropesAttachedTo&oldid=352477>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")