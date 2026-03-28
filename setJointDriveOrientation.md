From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   🏗

    This article is a **[work in progress](offline_stub "Category:WIP")**!

    Requires that a swing+twist or SLERP "drive" has been configured in [attachChild](attachChild "attachChild").

    Sets the joints target orientation (relative to the joint's own orientation).

    The drive will then behave like a spring (springParameters are configured in the drive), trying to pull the child object to the desired orientation.

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   joint setJointDriveOrientation [angle, axis]

Parameters:
:   joint : [Object](Object "Object") or [NetObject](offline_stub "NetObject (page does not exist)") - The parent vehicle that has a joint to a child, or the joint itself to be manipulated
:   angle: [Number](Number "Number") - The angle (in radians to rotate around axis), clockwise
:   axis: [Vector3D](Vector3D "Vector3D") - The vector around which to rotate

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   joint setJointDriveOrientation [vectorDir, vectorUp]

Parameters:
:   joint : [Object](Object "Object") or [NetObject](offline_stub "NetObject (page does not exist)") - The parent vehicle that has a joint to a child, or the joint itself to be manipulated
:   vectorDir: [Vector3D](Vector3D "Vector3D") - [vectorDir](vectorDir "vectorDir")
:   vectorUp: [Vector3D](Vector3D "Vector3D") - [vectorUp](vectorUp "vectorUp")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   -no [SQF](SQF_Syntax) code provided-

Example 2:
:   -no [SQF](SQF_Syntax) code provided-

Example 3:
:   -no [SQF](SQF_Syntax) code provided-

Example 4:
:   -no [SQF](SQF_Syntax) code provided-

Example 5:
:   -no [SQF](SQF_Syntax) code provided-

### Additional Information

See also:
:   [attachChild](attachChild "attachChild") [setJointDrivePosition](setJointDrivePosition "setJointDrivePosition") [setJointDriveLinearVelocity](setJointDriveLinearVelocity "setJointDriveLinearVelocity") [setJointDriveAngularVelocity](setJointDriveAngularVelocity "setJointDriveAngularVelocity")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setJointDriveOrientation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setJointDriveOrientation&oldid=377259>"

[Categories](offline_stub "Special:Categories"):

* [WIP](offline_stub "Category:WIP")
* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")