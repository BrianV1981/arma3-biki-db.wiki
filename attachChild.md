From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   Attaches a child object to a parent, similar to [attachTo](attachTo "attachTo") but instead of a rigid/forced attachment its using a PhysX joint.

    ⓘ

    For more information see [NVIDIA docs](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/Manual/Joints).

    Note that the joint parameters XYZ orientations, are according to the localFrame of the joint. swingZ/swingY/twist being Yaw/Roll/Pitch, can be changed if the joint itself is rotated, because the joint rotation moves the whole axis.

    🏗

    This article is a **[work in progress](offline_stub "Category:WIP")**!

Multiplayer:
:   ⚠

    This command does NOT behave well in Multiplayer.

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   [parent, child] attachChild [jointType, localFrameParent, localFrameChild, miscFlags, jointDescription]

Parameters:
:   parent: [Object](Object "Object") - the parent object that another object is attached to. Must be a Transport vehicle like Car/Tank (Maybe helicopter/airplane works?).
:   child: [Object](Object "Object") - the object being attached onto the parent. Must be a Transport vehicle like Car/Tank (Maybe helicopter/airplane works?).
:   jointType: [String](String "String") - currently only "6DOFJoint" and "RevoluteJoint" and "FixedJoint"  

    6DOFJoint
    :   Allows to configure all axis (XYZ translation, Pitch/Yaw/Roll rotation) limits and drives.

    RevoluteJoint
    :   Only allows rotation around the X axis, a Revolute joint can also be implemented with a 6DOFJoint and the appropriate limits (internally it is implemented exactly like that)

    FixedJoint
    :   Limited in all axis, it essentially works like a PhysX based attachTo.
:   localFrameParent: [Array](Array "Array") - the Position and orientation, in parent's model-space of where the joint will be placed.  
    An Array of 3 elements [position, upPos, dirPos]  
    Each element can either be a Vector (3-element array of [Number](Number "Number")) or a Memory point name ([String](String "String")).  
      
      
    An important Caveat when using Vectors is that dir and up are not direction vectors, but positions.  
    Essentially, upPos/dirPos would be the model-space coordinates of where the memory point would be.  
    For example:

    <private> _jointPos [=](a___b) [0, 0, 0];
    <private> _vectorDir [=](a___b) [0, 1, 0];
    <private> _vectorUp [=](a___b) [0, 0, 1];
    [_jointPos, _jointPos <vectorAdd> _vectorDir, _jointPos <vectorAdd> _vectorUp];
:   localFrameChild: [Array](Array "Array") - the position and orientation, in child's model-space of where the joint will be placed.
:   miscFlags: [Array](Array "Array") - [(collisionEnabled, breakForce)]

    :   collisionEnabled: [Boolean](Boolean "Boolean") (Optional, Default: [false](false "false")) - When false, disables collision between the two joint-ed objects
    :   breakForce: [Number](Number "Number") (Optional, Default: -1)
    :   limitsAreForces?
:   jointDescription: [Array](Array "Array") - this specifies the behavior/limits of the joint.  
    [(linearLimit, swingLimit, twistLimit, drives)]   
      
    Note that all are optional. Passing an empty array is equivalent to using a "FixedJoint" type  
      

    linearLimit
    :   [Array](Array "Array") - Linear limit specifies the joints permitted translation along the XYZ axis.  
        There are three types of linear limits, fully locked, per-axis limit and distance limit.  
          

        Fully Locked:
        :   []  
            Empty array, will completely lock the XYZ translational axes, only allowing rotational movement (If allowed in the swing/twist limits)

        Per axis:
        :   [limitX, limitY, limitZ]  

            limit*:
            :   [Array](Array "Array") - [lowerLimit, upperLimit, springParameters]

                lowerLimit:
                :   [Number](Number "Number") - The minimum permitted offset on the axis

                upperLimit:
                :   [Number](Number "Number") - The maximum permitted offset on the axis  
                     upperLimit must be larger than lowerLimit

                springParameters:
                :   [Array](Array "Array") - [(restitution, spring, damping)]  
                    All spring parameters are optional, but for the linear limits, atleast an empty array must be provided.

                    restitiution:
                    :   [Number](Number "Number") (Optional, Default: 0) - Must be between 0-1.  
                         Controls the amount of bounce when the joint hits a limit.  
                         A restitution value of 1.0 causes the joint to bounce back with the velocity which it hit the limit.  
                         A value of zero causes the joint to stop dead.  
                         [NVIDIA docs](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/apireference/files/classPxJointLimitParameters#cf208a0f1e54fb8e9219af1e0357d4a9)

                    spring:
                    :   [Number](Number "Number") (Optional, Default: 0) - Must be 0 or greater.  
                         if greater than zero, the limit is soft, i.e. a spring pulls the joint back to the limit

                    damping:
                    :   [Number](Number "Number") (Optional, Default: 0) - Must be 0 or greater. if spring is greater than zero, this is the damping of the limit spring

        Distance Limit
        :   [xLocked, yLocked, zLocked, distanceLimit, springParameters]  

            *Locked:
            :   [Boolean](Boolean "Boolean") - Whether the axis is completely locked and no translation is allowed along it

            distanceLimit:
            :   [Number](Number "Number") - Distance on meters, as a radius/sphere around the joint.

    swingLimit:
    :   [Array](Array "Array") - [(swingX, swingZ, springParameters)]  
        All parameters are optional, the default is both swing axis being locked  
        Swing limit comes in two types, cone and pyramid. Which variant is used depends on the datatype inside the swing parameter  
        Note that cone cannot be combined with pyramid, either both are cone or both are pyramid.  
        If the swing limit is [pi](pi "pi"), the rotation around that axis is fully unlocked/free.

        Cone limit:
        :   swingZ: [Number](Number "Number") (Optional, Default 0/locked) - The rotation around the Z (up) axis, thus the yaw. Rotation in radians, between [pi](pi "pi") and [pi](pi "pi").
        :   swingY: [Number](Number "Number") (Optional, Default 0/locked) - The rotation around the Y (front/dir) axis, thus the roll. Rotation in radians, between [pi](pi "pi") and [pi](pi "pi").

        Pyramid limit:
        :   swingZ: [Array](Array "Array") - [(min, max)] - Same rotation in radians as the cone limit, but it can be asymmetrical.
        :   swingY: [Array](Array "Array") - [(min, max)] - Same rotation in radians as the cone limit, but it can be asymmetrical.

    twistLimit:
    :   [Array](Array "Array") - [(twistLower, twistUpper, springParameters)]  
        Twist is rotation about the X (right) axis, thus the pitch.  
        Left and right twist limits can be configured independently.  

        twist*:
        :   [Number](Number "Number") (Optional, Default: 0) - Rotation limit in radians, between -2[pi](pi "pi") and 2[pi](pi "pi")  
             0 means twist is locked, and 2*pi means its completely unlocked

    drives:
    :   [Array](Array "Array") - [(angularSwingDrive, angularTwistDrive, angularSlerpDrive, linearXDrive, linearYDrive, linearZDrive, limitsAreForces)]  
        Drives allow to apply force into the joint on any of the axes.  
        Each drive is a spring, one end being on the joint, and the other end being on the target specified by the commands:  
        [setJointDrivePosition](setJointDrivePosition "setJointDrivePosition") [setJointDriveOrientation](setJointDriveOrientation "setJointDriveOrientation") [setJointDriveLinearVelocity](setJointDriveLinearVelocity "setJointDriveLinearVelocity") [setJointDriveAngularVelocity](setJointDriveAngularVelocity "setJointDriveAngularVelocity")  
        For rotational drives there are two variants, Swing+Twist or SLERP (Spherical Linear Interpolation)  
        See [NVIDIA docs](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/Manual/Joints#drives)

        *Drive:
        :   [Array](Array "Array") - [type, spring, damping, forceLimit]

            type:
            :   [Number](Number "Number") - MUST be 0 (#TODO acceleration drive implementation?)

            spring:
            :   [Number](Number "Number") - Same as springParameters above

            damping:
            :   [Number](Number "Number") - Same as springParameters above

            forceLimit:
            :   [Number](Number "Number") - The maximum force this drive c an apply to the joint

    limitsAreForces:
    :   [Boolean](Boolean "Boolean") (Optional, Default: true) - NOT IMPLEMENTED #TODO?

Return Value:

:   [Nothing](Nothing "Nothing") - Do NOT depend on this staying nothing, it might change to be something.

### Examples

Example 1:
:   Attach a Quad (varname towbar) to a HEMTT (varName vParent) and another HEMTT (varName vChild) to the Quad.
    Essentially using the Quad as a "towbar":

    _parentPos [=](a___b) [0, -5, 0]; // position on the hemtt
    _childPos [=](a___b) [0, 1, -0.2]; // position on the quad
    _jointDescription [=](a___b)
    [
    // Limits
    // Linear
    [], // Default is locked
    // Swing
    // [swing1 yaw, swing2 roll, springParams]
    [
    <rad> 45, // yaw
    0 // roll
    ],
    // Twist pitch
    // [twistLower, twistUpper, springParams]
    [<rad> -20, <rad> 20], // Default is locked
    // Drives
    [] // Default are none
    ];
    _params [=](a___b) [
    "6DOFJoint",
    // From [pos,dir,up]
    [_parentPos, _parentPos <vectorAdd> [0, 1, 0], _parentPos <vectorAdd> [0, 0, 1]],
    // To [pos,dir,up]
    [_childPos, _childPos <vectorAdd> [0, 1, 0], _childPos <vectorAdd> [0, 0, 1]],
    // misc [collisions enabled]
    [<false>],
    _jointDescription
    ];
    [vParent, towBar] attachChild _params;
    _parentPos [=](a___b) [0, -1, -0.2]; // Position on the quad
    _childPos [=](a___b) [0, 5, 0]; // Position on the hemtt
    _params [=](a___b) [
    "6DOFJoint",
    // From [pos,dir,up]
    [_parentPos, _parentPos <vectorAdd> [0, 1, 0], _parentPos <vectorAdd>[0, 0, 1]],
    // To [pos,dir,up]
    [_childPos, _childPos <vectorAdd> [0, 1, 0], _childPos <vectorAdd> [0, 0, 1]],
    // misc [collisions enabled]
    [<false>],
    _jointDescription
    ];
    [towBar, vChild] attachChild _params;

Example 2:
:   Attach a Quad (varname towbar) to a HEMTT (varName vParent) and another HEMTT (varName vChild) to the Quad.
    But we rotate the axis so that Swing's are Pitch/Yaw and Twist is roll

    _parentPos [=](a___b) [0, -5, 0]; // position on the hemtt
    _childPos [=](a___b) [0, 1, -0.2]; // position on the quad
    _jointDescription [=](a___b)
    [
    // Limits
    // Linear
    [], // Default is locked
    // Swing
    // [swing1 pitch, swing2 yaw, springParams]
    [
    <rad> 20, // pitch
    <rad> 45 // yaw
    ],
    // Twist roll
    // [twistLower, twistUpper, springParams]
    [], // Default is locked
    // Drives
    [] // Default are none
    ];
    _params [=](a___b) [
    "6DOFJoint",
    // From [pos,dir,up]
    [_parentPos, _parentPos <vectorAdd> [0, 0, 1], _parentPos <vectorAdd> [1, 0, 0]], // Note how the up is pointing right and forward is pointing down, we are rotating the whole joint
    // To [pos,dir,up]
    [_childPos, _childPos <vectorAdd> [0, 0, 1], _childPos <vectorAdd> [1, 0, 0]],
    // misc [collisions enabled]
    [<false>],
    _jointDescription
    ];
    [vParent, towBar] attachChild _params;
    _parentPos [=](a___b) [0, -1, -0.2]; // Position on the quad
    _childPos [=](a___b) [0, 5, 0]; // Position on the hemtt
    _params [=](a___b) [
    "6DOFJoint",
    // From [pos,dir,up]
    [_parentPos, _parentPos <vectorAdd> [0, 0, 1], _parentPos <vectorAdd> [1, 0, 0]],
    // To [pos,dir,up]
    [_childPos, _childPos <vectorAdd> [0, 0, 1], _childPos <vectorAdd> [1, 0, 0]],
    // misc [collisions enabled]
    [<false>],
    _jointDescription
    ];
    [towBar, vChild] attachChild _params;

### Additional Information

See also:
:   [detachChild](detachChild "detachChild") [setJointDrivePosition](setJointDrivePosition "setJointDrivePosition") [setJointDriveOrientation](setJointDriveOrientation "setJointDriveOrientation") [setJointDriveLinearVelocity](setJointDriveLinearVelocity "setJointDriveLinearVelocity") [setJointDriveAngularVelocity](setJointDriveAngularVelocity "setJointDriveAngularVelocity") [childAttached](childAttached "childAttached") [parentAttached](parentAttached "parentAttached")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=attachChild&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=attachChild&oldid=378128>"

[Categories](offline_stub "Special:Categories"):

* [WIP](offline_stub "Category:WIP")
* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")