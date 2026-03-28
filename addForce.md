From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Applies given force for one frame (essentially an impulse) to unit or given PhysX object at given position.

    ⓘ

    For more information see [NVIDIA docs](http://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/apireference/files/classPxRigidBody).

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   object addForce [force, position, setUnconscious]

Parameters:
:   object: [Object](Object "Object") - PhysX object or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") unit, in which case the unit must be local and will be [set unconscious](setUnconscious "setUnconscious")
:   force: [Vector3D](Vector3D "Vector3D") - force vector in **world** space; force is expressed in
    [newton-seconds](https://en.wikipedia.org/wiki/Newton-second) (used by [PxForceMode::eIMPULSE](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/apireference/files/structPxForceMode))
:   position: [PositionRelative](Position#PositionRelative "Position") - relative to object

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   setUnconscious: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) only applies to "CAManBase" *object*; set to [false](false "false") to keep the person conscious

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Apply force [0,1000,0] defined in world space (not factoring object actual positioning) to object position [1,0,0]:

    _object addForce [[0,1000,0], [1,0,0]];

Example 2:
:   Apply force [0,1000,0] defined in model space (relative to object) to object position [1,0,0]:

    _object addForce [_object <vectorModelToWorld> [0,1000,0], [1,0,0]];

Example 3:
:   Can be used on units since Arma 3 v2.04:

    <if> (<local> bob) <then>
    {
    0 <spawn>
    {
    bob addForce [bob <vectorModelToWorld> [0,-200,0], bob <selectionPosition> "rightfoot"];
    <sleep> 5;
    bob <setUnconscious> <false>;
    };
    };

Example 4:
:   <player> addForce [<player> <vectorModelToWorld> [0, -1, 0], [0, 1, 0], <false>]; // not unconscious

### Additional Information

See also:
:   [addTorque](addTorque "addTorque") [awake](awake "awake") [isAwake](isAwake "isAwake") [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") [selectionPosition](selectionPosition "selectionPosition") [disableBrakes](disableBrakes "disableBrakes") [brakesDisabled](brakesDisabled "brakesDisabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addForce&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addForce&oldid=377384>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")