From Bohemia Interactive Community

Category: [Particle System](offline_stub "Category:Particle System")

🕖

This information is **obsolete** as of Arma 2 v1.00. Reason: For later titles (Arma 2, Arma 3), see [Particles Tutorial - Full examples](Particles_Tutorial#Full_examples "Particles Tutorial").

Listed on this page are several basic particle effects, that can be used as they are, or as templates for further customization.

To use these examples a variable named _OBJ has to exist, which points to an in-game object (a Game Logic, for example) to define the location of the effect.

_OBJ [=](a___b) GameLogicOne;

In addition, a particle source has to be defined:

_PS [=](a___b) "#particlesource" <createVehicleLocal> <getPos> _OBJ;

After this the following commands can then be used.

## BIS Burning Vehicle Fire Look-Alike

[![PE BurningVehicleLookAlike.jpg](/wikidata/images/thumb/7/7d/PE_BurningVehicleLookAlike.jpg/100px-PE_BurningVehicleLookAlike.jpg)](offline_stub)

This one requires 3 particle sources, 1 for the fire and 2 smokes. They should all be attached to the same object.

Fire:

_PS1 <setParticleCircle> [0, [0, 0, 0]];
_PS1 <setParticleRandom> [0.2, [1, 1, 0], [0.5, 0.5, 0], 1, 0.5, [0, 0, 0, 0], 0, 0];
_PS1 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 2, 6], "", "Billboard", 1, 1, [0, 0, 0], [0, 0, 0.5], 1, 1, 0.9, 0.3, [1.5], [[1, 0.7, 0.7, 0.5]], [1], 0, 0, "", "", _obj];
_PS1 <setDropInterval> 0.03;

Smoke Part 1:

_PS2 <setParticleCircle> [0, [0, 0, 0]];
_PS2 <setParticleRandom> [0, [0, 0, 0], [0.33, 0.33, 0], 0, 0.25, [0.05, 0.05, 0.05, 0.05], 0, 0];
_PS2 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 0, 1], "", "Billboard", 1, 10, [0, 0, 0.5], [0, 0, 2.9], 1, 1.275, 1, 0.066, [4, 5, 10, 10], [[0.3, 0.3, 0.3, 0.33], [0.4, 0.4, 0.4, 0.33], [0.2, 0.2, 0, 0]], [0, 1], 1, 0, "", "", _obj];
_PS2 <setDropInterval> 0.5;

Smoke Part 2:

_PS3 <setParticleCircle> [0, [0, 0, 0]];
_PS3 <setParticleRandom> [0, [0, 0, 0], [0.5, 0.5, 0], 0, 0.25, [0.05, 0.05, 0.05, 0.05], 0, 0];
_PS3 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 15, [0, 0, 0.5], [0, 0, 2.9], 1, 1.275, 1, 0.066, [4, 5, 10, 10], [[0.1, 0.1, 0.1, 0.75], [0.4, 0.4, 0.4, 0.5], [1, 1, 1, 0.2]], [0], 1, 0, "", "", _obj];
_PS3 <setDropInterval> 0.25;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Fire

[![PE fire.jpg](/wikidata/images/thumb/f/f9/PE_fire.jpg/100px-PE_fire.jpg)](offline_stub)

_PS <setParticleCircle> [0, [0, 0, 0]];
_PS <setParticleRandom> [0.2, [1, 1, 0], [2, 2, 1], 0.2, 0.2, [0, 0, 0, 0], 0, 0];
_PS <setDropInterval> 0.05;
_PS <setParticleParams> [["\ca\data\ParticleEffects\FireAndSmokeAnim\FireAnim", 8, 2, 7], "", "Billboard", 1, 1, [<random> 0.5, <random> 0.5, 0], [0, 0, 2], 1, 1, 0.9, 0.3, [4,6],[[1,1,1,0.7],[1,1,1,0.5],[1,1,1,0]], [0,1], 1, 1, "", "", _obj];

_PS1 [=](a___b) "#particlesource" <createVehicleLocal> getpos _obj;
_PS1 <setParticleCircle> [0, [0, 0, 0]];
_PS1 <setParticleRandom> [0.5, [1, 1, 0.4], [0, 0, 4], 0, 0.5, [0, 0, 0, 0], 0, 0];
_PS1 <setDropInterval> 0.01;
_PS1 <setParticleParams> [["\ca\data\ParticleEffects\FireAndSmokeAnim\FireAnim", 8, 2, 1], "", "Billboard", 1, 2, [0, <random> 0.5, <random> 1], [0, 0, 1], 10, 1, 0.9, 0.3, [1],[[1,1,1,0.5],[1,1,1,0.2],[1,1,1,0]], [0.5,0.5,0], 1, 1, "", "", _obj];

Contributor: **Lost [OTK]** (simplified, full version [here](http://www.flashpoint.ru/forum/archive/index.php/t-43552))

## Floating orb

[![PE FloatingOrb.jpg](/wikidata/images/thumb/6/6c/PE_FloatingOrb.jpg/100px-PE_FloatingOrb.jpg)](offline_stub)

(this one is actually pretty useful for figuring out the shapename and associated numbers you want)

_PS <setParticleCircle> [0, [0, 0, 0]];
_PS <setParticleRandom> [0, [0, 0, 0], [0, 0, 0], 0, 0, [0, 0, 0, 0], 0, 0];
_PS <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 3.0141, [0, 0, 2], [0, 0, 0], 1, 1.275, 1, 0, [6, 6], [[1, 1, 1, 1], [1, 1, 1, 1], [1, 1, 1, 1]], [1], 1, 0, "", "", _OBJ];
_PS <setDropInterval> 3.0;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Heavy Oily Smoke Small

[![PE HeavyOilySmokeSmall.jpg](/wikidata/images/thumb/6/64/PE_HeavyOilySmokeSmall.jpg/100px-PE_HeavyOilySmokeSmall.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 1, 8], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6], [[0.1, 0.1, 0.1, 1], [0.25, 0.25, 0.25, 0.5], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.05;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Heavy Oily Smoke Medium

[![PE HeavyOilySmokeMedium.jpg](/wikidata/images/thumb/0/06/PE_HeavyOilySmokeMedium.jpg/100px-PE_HeavyOilySmokeMedium.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 1, 8], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12], [[0.1, 0.1, 0.1, 1], [0.25, 0.25, 0.25, 0.5], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.1;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Heavy Oily Smoke Large

[![PE HeavyOilySmokeLarge.jpg](/wikidata/images/thumb/b/b1/PE_HeavyOilySmokeLarge.jpg/100px-PE_HeavyOilySmokeLarge.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.5, 0.5, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 1, 6], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20], [[0.1, 0.1, 0.1, 0.8], [0.25, 0.25, 0.25, 0.5], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.1;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Light Wood Smoke Small

[![PE LightWoodSmokeSmall.jpg](/wikidata/images/thumb/f/fe/PE_LightWoodSmokeSmall.jpg/100px-PE_LightWoodSmokeSmall.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6], [[0.5, 0.5, 0.5, 0.15], [0.75, 0.75, 0.75, 0.075], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.05;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Light Wood Smoke Medium

[![PE LightWoodSmokeMedium.jpg](/wikidata/images/thumb/4/44/PE_LightWoodSmokeMedium.jpg/100px-PE_LightWoodSmokeMedium.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12], [[0.5, 0.5, 0.5, 0.3], [0.75, 0.75, 0.75, 0.15], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.1;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Light Wood Smoke Large

[![PE LightWoodSmokeLarge.jpg](/wikidata/images/thumb/b/b3/PE_LightWoodSmokeLarge.jpg/100px-PE_LightWoodSmokeLarge.jpg)](offline_stub)

_ps <setParticleCircle> [0, [0, 0, 0]];
_ps <setParticleRandom> [0, [0.5, 0.5, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20], [[0.5, 0.5, 0.5, 0.5], [0.75, 0.75, 0.75, 0.25], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps <setDropInterval> 0.1;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Mixed Smoke Small

[![PE MixedSmokeSmall.jpg](/wikidata/images/thumb/b/b7/PE_MixedSmokeSmall.jpg/100px-PE_MixedSmokeSmall.jpg)](offline_stub)

This one requires 2 particle sources, both smokes. They should both be attached to the same object.

_ps1 <setParticleCircle> [0, [0, 0, 0]];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 1, 8], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6], [[0.2, 0.2, 0.2, 0.45], [0.35, 0.35, 0.35, 0.225], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps1 <setDropInterval> 0.1;

_ps2 <setParticleCircle> [0, [0, 0, 0]];
_ps2 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6], [[0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps2 <setDropInterval> 0.1;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Mixed Smoke Medium

[![PE MixedSmokeMedium.jpg](/wikidata/images/thumb/9/95/PE_MixedSmokeMedium.jpg/100px-PE_MixedSmokeMedium.jpg)](offline_stub)

This one requires 2 particle sources, both smokes. They should both be attached to the same object.

_ps1 <setParticleCircle> [0, [0, 0, 0]];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 1, 8], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12], [[0.2, 0.2, 0.2, 0.3], [0.35, 0.35, 0.35, 0.2], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps1 <setDropInterval> 0.2;

_ps2 <setParticleCircle> [0, [0, 0, 0]];
_ps2 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setParticleParams> [["\Ca\Data\ParticleEffects\FireAndSmokeAnim\SmokeAnim.p3d", 8, 3, 1], "", "Billboard", 1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12], [[0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps2 <setDropInterval> 0.2;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Mixed Smoke Large

[![PE MixedSmokeLarge.jpg](/wikidata/images/thumb/6/60/PE_MixedSmokeLarge.jpg/100px-PE_MixedSmokeLarge.jpg)](offline_stub)

This one requires 2 particle sources, both smokes. They should both be attached to the same object.

_ps1 <setParticleCircle> [0, [0, 0, 0]];
_ps1 <setParticleRandom> [0, [0.4, 0.4, 0], [0.4, 0.4, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setParticleParams> [["\ca\data\particleeffects\fireandsmokeanim\smokeanim.p3d", 8, 1, 6], "", "billboard", 1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20], [[0.2, 0.2, 0.2, 0.3], [0.35, 0.35, 0.35, 0.2], [0.5, 0.5, 0.5, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps1 <setDropInterval> 0.2;

_ps2 <setParticleCircle> [0, [0, 0, 0]];
_ps2 <setParticleRandom> [0, [0.4, 0.4, 0], [0.4, 0.4, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setParticleParams> [["\ca\data\particleeffects\fireandsmokeanim\smokeanim.p3d", 8, 3, 1], "", "billboard", 1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20], [[0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]], [0.125], 1, 0, "", "", _OBJ];
_ps2 <setDropInterval> 0.2;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

## Rock Shower

[![PE RockShower.jpg](/wikidata/images/thumb/0/02/PE_RockShower.jpg/100px-PE_RockShower.jpg)](offline_stub)

_PS <setParticleCircle> [0, [0, 0, 0]];
_PS <setParticleRandom> [0, [10, 10, 0], [0.25, 0.25, 0], 0, 1.5, [0, 0, 0, 0], 0, 0];
_PS <setParticleParams> [["\Ca\Data\ParticleEffects\Pstone\Pstone.p3d", 8, 3, 1], "", "SpaceObject", 1, 10, [0, 0, 30], [0, 0, -2], 1, 10, 1, 0.2, [2, 2], [[1, 1, 1 ,1], [1, 1, 1, 1], [1, 1, 1, 1]], [0, 1], 1, 0, "", "", _OBJ];
_PS <setDropInterval> 0.04;

Contributor: [ColonelSandersLite](offline_stub "User:ColonelSandersLite")

Retrieved from "<https://community.bistudio.com/wiki?title=ParticleTemplates&oldid=349730>"

[Category](offline_stub "Special:Categories"):

* [Particle System](offline_stub "Category:Particle System")