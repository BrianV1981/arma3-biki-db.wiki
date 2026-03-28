From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set parameters to particle source. Array is in format [ParticleArray](ParticleArray "ParticleArray").   
    Since Arma 3 version 1.11.114706 you can use this command to overwrite many values set by [setParticleClass](setParticleClass "setParticleClass"), particularity those defined in [ParticleArray](ParticleArray "ParticleArray"). Correspondence between CfgCloudlets class param names and command array of params:

    particleSource setParticleParams
    [
    /*
    String or Array - If string then the name of the particleShape. And following default values are used:
    particleFSNtieth = 1
    particleFSIndex = 0
    particleFSFrameCount = 1
    particleFSLoop = 1
    */
    [
    particleShape, /* String */
    particleFSNtieth, /* Number */
    particleFSIndex, /* Number */
    particleFSFrameCount, /* Number */
    particleFSLoop /* Optional - Number. Default: 1 */
    ],
    animationName, /* String */
    particleType, /* String - Enum: Billboard, SpaceObject */
    timerPeriod, /* Number */
    lifeTime, /* Number */
    pos3D, /* 3D Array of numbers as relative position to particleSource or (if object at index 18 is set) object.
    Or (if object at index 18 is set) String as memoryPoint of object. */
    moveVelocity, /* 3D Array of numbers. */
    rotationVelocity, /* Number */
    weight, /* Number */
    volume, /* Number */
    rubbing, /* Number */
    sizeOverLifetime, /* Array of Numbers */
    color, /* Array of Array of RGBA Numbers */
    animationSpeed, /* Array of Number */
    randomDirectionPeriod, /* Number */
    randomDirectionIntensity, /* Number */
    onTimerScript, /* String */
    beforeDestroyScript, /* String */
    obj, /* Object */
    angle, /* Optional Number - Default: 0 */
    onSurface, /* Optional Boolean - Default: true */
    bounceOnSurface, /* Optional Number - Default: -1 */
    emissiveColor, /* Optional Array of Array of RGBA Numbers - Default [0,0,0,0] */
    vectorDirOrVectorDirAndUp /* Optional vector dir or [vectorDir, vectorUp]
    Since Arma 3 v1.92 it is possible to set the initial direction of the SpaceObject
    Since Arma 3 v2.12 it is possible to use a [vectorDir, vectorUp] array */
    ];

Groups:
:   [Particles](offline_stub "Category:Command Group: Particles")

### Syntax

Syntax:
:   particleSource setParticleParams array

Parameters:
:   particleSource: [Object](Object "Object")
:   array: [ParticleArray](ParticleArray "ParticleArray")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   see [ParticleArray](ParticleArray "ParticleArray")

### Additional Information

See also:
:   [Arma 3: Particle Effects](Arma_3__Particle_Effects "Arma 3: Particle Effects") [ParticleArray](ParticleArray "ParticleArray") [setParticleClass](setParticleClass "setParticleClass") [setParticleRandom](setParticleRandom "setParticleRandom") [setParticleCircle](setParticleCircle "setParticleCircle") [setParticleFire](setParticleFire "setParticleFire") [setDropInterval](setDropInterval "setDropInterval") [drop](drop "drop")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setParticleParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setParticleParams&oldid=377766>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Particles](offline_stub "Category:Command Group: Particles")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")