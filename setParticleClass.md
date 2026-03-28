From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets particle source parameters using existing particle config from CfgCloudlets class. Use [setParticleParams](setParticleParams "setParticleParams") subsequently if you need to overwrite some values.

    ⚠

    If CfgCloudlets class contains  [simple expressions](Simple_Expression "Simple Expression"), they will not be evaluated by this command, which might make the whole class unusable in script.

Groups:
:   [Particles](offline_stub "Category:Command Group: Particles")

### Syntax

Syntax:
:   source setParticleClass className

Parameters:
:   source: [Object](Object "Object") - particle source
:   className: [String](String "String") - CfgCloudlets class

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _source01 [=](a___b) "#particlesource" <createVehicleLocal> _pos01;
    _source01 setParticleClass "ObjectDestructionFire1Smallx";
    _source01 <attachTo> [_object,[0,0,0]];

### Additional Information

See also:
:   [Arma 3: Particle Effects](Arma_3__Particle_Effects "Arma 3: Particle Effects") [ParticleArray](ParticleArray "ParticleArray") [setParticleParams](setParticleParams "setParticleParams") [setParticleRandom](setParticleRandom "setParticleRandom") [setParticleCircle](setParticleCircle "setParticleCircle") [setParticleFire](setParticleFire "setParticleFire") [setDropInterval](setDropInterval "setDropInterval") [drop](drop "drop")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setParticleClass&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-06-28 - 21:17 (UTC)

[Waffle SS.](offline_stub "User:Waffle SS.")
:   This can be very useful for getting features that can't normally be added with commands, such as AI view blocking and particles that can only be above/underwater.

Retrieved from "<https://community.bistudio.com/wiki?title=setParticleClass&oldid=369209>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Particles](offline_stub "Category:Command Group: Particles")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")