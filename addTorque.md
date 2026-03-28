From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![addTorque correct.jpg](/wikidata/images/thumb/3/39/addTorque_correct.jpg/400px-addTorque_correct.jpg)](offline_stub)

    Applies torque (rotation momentum) to the  [center of mass](getCenterOfMass "getCenterOfMass") of the given object. Torque force is defined as vector [x, y, z] applied in world space. If you need to define torque in model space, convert the torque vector first by [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") or [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") command. The torque applied as impulse. Diagram below explain which way the object would rotate. For more information see [NVIDIA docs](http://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/apireference/files/classPxRigidBody#acb04ffc816d45afff2d04e93d7446e79)

    ⓘ

    A single application of torque would produce one impulse, which may not be enough. In this case consider applying a series of continuous impulses, for example to make a quad bike to roll forward:

    <onEachFrame> { quad addTorque (quad <vectorModelToWorld> [100,0,0]) };

    ⚠

    This command doesn't follow convention for torque direction, which obeys right-hand rule. To comply, negate all values in the vector.

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   object addTorque torque

Parameters:
:   object: [Object](Object "Object") - PhysX object
:   torque: [Vector3D](Vector3D "Vector3D") - world vector in format [x,y,z]

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Apply torque [1000,0,0] to object not factoring object positioning:

    _wheel addTorque [1000,0,0];

Example 2:
:   Apply torque [1000,0,0] relative to object:

    _wheel addTorque (_wheel <vectorModelToWorld> [1000,0,0]);

### Additional Information

See also:
:   [addForce](addForce "addForce") [awake](awake "awake") [isAwake](isAwake "isAwake") [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") [disableBrakes](disableBrakes "disableBrakes") [brakesDisabled](brakesDisabled "brakesDisabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addTorque&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addTorque&oldid=377433>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")