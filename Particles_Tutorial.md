From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

A **[particle](https://en.wikipedia.org/wiki/Particle_system)** is a (to some extent, non-physical) 2D plane that always faces the camera, or (more rarely) a 3D model.
It can be used to simulate ambient effects, such as dust, fire, water splash, wood splinters and even rock debris.

A **particle source** is a non-physical object that creates particles at a certain rate and position/velocity.

A particle (as well as a particle source) is **[local](Multiplayer_Scripting#Locality "Multiplayer Scripting")** to the computer where the script has been called; one player could see smoke while another could see through without any issue.

ⓘ

Particles exist since [Operation Flashpoint](offline_stub "Category:Operation Flashpoint"), but the first related command ([drop](drop "drop")) was only introduced in [Operation Flashpoint: Resistance](offline_stub "Category:Operation Flashpoint: Resistance").  
Particle source notions and commands were introduced in [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault"), some commands were later added in [Arma 3](offline_stub "Category:Arma 3") (e.g [setParticleFire](setParticleFire "setParticleFire"), [setParticleClass](setParticleClass "setParticleClass")).

## How To

### Create a Particle Source

<private> _particleSource [=](a___b) "#particlesource" <createVehicleLocal> <ASLToAGL> <getPosASL> <player>;

ⓘ

A particle source is **[local](Multiplayer_Scripting#Locality "Multiplayer Scripting")** (and all the particle commands take a local argument too), hence [createVehicleLocal](createVehicleLocal "createVehicleLocal") usage.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### Set Source Class

_particleSource <setParticleClass> "ObjectDestructionFire1Smallx"; // defined in configFile >> "CfgCloudlets"

ⓘ

Particle source class must be defined in game [config](configFile "configFile") and **cannot** be declared in [missionConfigFile](missionConfigFile "missionConfigFile") or [campaignConfigFile](campaignConfigFile "campaignConfigFile"). See [Arma 3: Particle Effects](Arma_3__Particle_Effects "Arma 3: Particle Effects") for more information.

### Set Source Parameters

See [ParticleArray](ParticleArray "ParticleArray") for details on the array format.

_particleSource <setParticleParams>
[
["\A3\data_f\ParticleEffects\Universal\Universal", 16, 12, 0, 8],
"", "Billboard", 1, 3, // animationName, type, timerPeriod, lifeTime
[0,1.5,0], // position relative to referenceObject
[0,0,0], // velocity
0, 0.005, 0.003925, 0.1, [0.25, 0.75], // rotation, weight, volume, rubbing, size
[[1,0,0,0.5], [0,1,0,1], [0,0,01,0.25]], // colors
[1], // animationPhase
0, 0, // randomDirectionPeriod, randomDirectionIntensity
"", "", // onTimer, beforeDestroy
<player>, // referenceObject
0, <false>, // angle, bounces
-1, [], // bounceOnSurface, emissiveColor
[0,1,0] // vectorDir - CANNOT be [0,0,0]
];

### Set Source Drop Interval

_particleSource <setDropInterval> 0.0625; // duration between drops

### Set Source Drop Circle

_particleSource <setParticleCircle> [3, [0,1,0]]; // [circle radius, velocity]

### Set Source Random Values

/*
lifeTime,
position,
moveVelocity,
rotationVelocity,
size,
color,
directionPeriod,
directionIntensity,
angle,
bounceOnSurface
*/
_particleSource <setParticleRandom> [0, [0.1, 0.1, 0.1], [0, 0, 0.5], 0, 0.1, [0, 0, 0, 0], 0, 0];

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.08") [1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")

### Set Source Fire Properties

_particleSource <setParticleFire> [0.1, 0.5, 2]; // [coreIntensity, coreDistance, damageTime]

### Delete Source

<deleteVehicle> _particleSource; // as simple as that

### Use the [drop](drop "drop") Command

The [drop](drop "drop") command only drops one particle. If multiple ones are needed, a loop ([for](for "for"), [while](while "while")) must be used.

See [ParticleArray](ParticleArray "ParticleArray") for details on the array format.

<drop> [
["\A3\data_f\ParticleEffects\Universal\Universal", 16, 12, 0, 8],
"", "Billboard", 1, 3, // animationName, type, timerPeriod, lifeTime
[0,1.5,0], // position relative to referenceObject
[0,0,0], // velocity
0, 0.005, 0.003925, 0.1, [0.25, 0.75], // rotation, weight, volume, rubbing, size
[[1,0,0,0.5], [0,1,0,1], [0,0,01,0.25]], // colors
[1], // animationPhase
0, 0, // randomDirectionPeriod, randomDirectionIntensity
"", "", // onTimer, beforeDestroy
<player> // referenceObject
];

## Design Workflow

In order to determine *one* particle behaviour, a simple [drop](drop "drop") usage in the [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") can do;
but seeing the complete end result can be another task at hand.

### Using a Script

One way to design your effect is to have an [SQF](SQF_Syntax "SQF Syntax") file, named e.g "particles.sqf", filled with your code:

{ <deleteVehicle> [_x](Magic_Variables#x) } <forEach> <allMissionObjects> "#particlesource";
<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
ps1 <setParticleParams> [/* ... */];
ps1 <setDropInterval> 0.2;
ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
ps2 <setParticleParams> [/* ... */];
ps2 <setDropInterval> 0.2;

and run with

<execVM> "particles.sqf";

This format deletes all previous effects and still allows you to use the [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") in order to adjust particle source settings thanks to the usage of global variables (here, ps1 and ps2).

### Using a Mod

**Emitter 3Ditor** (a real-time WYSIWYG particle source editor) adds and uses particle and light emitters in your scenarios **without any scripting nor mod dependency**.  
[Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=1613905318) - [Forums post](https://forums.bohemia.net/forums/topic/221163-emitter-3ditor/)

## Examples

ⓘ

The following examples are for Arma 2 and later titles. For Armed Assault examples, see [ParticleTemplates](ParticleTemplates "ParticleTemplates").

⚠

For games other than Arma 3:

* remove [private](private "private") usage
* replace \A3\Data_F\ with:

:   |  |  |
    | --- | --- |
    | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | \Ca\Data\ |
    | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") | \Ca\Ca_e\Data\ |
    | [tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") | \hsim\Data_h\Data\ |

### Burning Vehicle Fire Look-Alike

[![](/wikidata/images/thumb/7/7d/PE_BurningVehicleLookAlike.jpg/100px-PE_BurningVehicleLookAlike.jpg)](offline_stub)

Burning vehicle fire look-alike

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
// Fire
<private> _ps0 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps0 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 10, 32], "", "Billboard",
0, 1, [0, 0, 0.25], [0, 0, 0.5], 1, 1, 0.9, 0.3, [1.5],
[[1,1,1, 0.0], [1,1,1, 0.3], [1,1,1, 0.0]],
[0.75], 0, 0, "", "", _ps0, <rad> -45];
_ps0 <setParticleRandom> [0.2, [1, 1, 0], [0.5, 0.5, 0], 0, 0.5, [0, 0, 0, 0], 0, 0];
_ps0 <setDropInterval> 0.03;
// Smoke part 1
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 1], "", "Billboard",
1, 10, [0, 0, 0.5], [0, 0, 2.9], 1, 1.275, 1, 0.066, [4, 5, 10, 10],
[[0.3, 0.3, 0.3, 0.33], [0.4, 0.4, 0.4, 0.33], [0.2, 0.2, 0, 0]],
[0, 1], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0, 0, 0], [0.33, 0.33, 0], 0, 0.25, [0.05, 0.05, 0.05, 0.05], 0, 0];
_ps1 <setDropInterval> 0.5;
// Smoke part 2
<private> _ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps2 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 1], "", "Billboard",
1, 15, [0, 0, 0.5], [0, 0, 2.9], 1, 1.275, 1, 0.066, [4, 5, 10, 10],
[[0.1, 0.1, 0.1, 0.75], [0.4, 0.4, 0.4, 0.5], [1, 1, 1, 0.2]],
[0], 1, 0, "", "", _ps2];
_ps2 <setParticleRandom> [0, [0, 0, 0], [0.5, 0.5, 0], 0, 0.25, [0.05, 0.05, 0.05, 0.05], 0, 0];
_ps2 <setDropInterval> 0.25;

### Fire

[![](/wikidata/images/thumb/f/f9/PE_fire.jpg/100px-PE_fire.jpg)](offline_stub)

Fire

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
// Fire
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 10, 32], "", "Billboard",
1, 1, [0, 0, 0], [0, 0, 0.5], 0, 1, 1, 3, [0.5,1.5],
[[1,1,1,0.4], [1,1,1,0.2], [1,1,1,0]],
[0.25,1], 1, 1, "", "", _ps1];
_ps1 <setParticleRandom> [0.2, [0.5, 0.5, 0.25], [0.125, 0.125, 0.125], 0.2, 0.2, [0, 0, 0, 0], 0, 0];
_ps1 <setDropInterval> 0.05;
// Smoke
<private> _ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps2 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 1, 1], "", "Billboard",
1, 5, [0, 0, 1], [0, 0, 1.5], 0, 1, 1, 0.5, [1.75,2,3,4.5], // timerPeriod → size
[[1,1,1,0], [1,1,1,0.5], [1,1,1,0.4], [1,1,1,0.2], [1,1,1,0]],
[0.5,0.5], 0, 0, "", "", _ps2];
_ps2 <setParticleRandom> [0.5, [1, 1, 0.4], [0, 0, 0.5], 0, 0.125, [0, 0, 0, 0], <rad> 30, 0];
_ps2 <setDropInterval> 0.1;

### Floating Orb

[![](/wikidata/images/thumb/6/6c/PE_FloatingOrb.jpg/100px-PE_FloatingOrb.jpg)](offline_stub)

Floating Orb

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 12, 16, 0], "", "Billboard",
1, 3.0141, [0, 0, 2], [0, 0, 0], 1, 1.275, 1, 0, [4],
[[1, 1, 1, 1]],
[1000], 1, 0, "", "", _ps1];
_ps1 <setDropInterval> 3;

### Heavy Oily Smoke (Small)

[![](/wikidata/images/thumb/6/64/PE_HeavyOilySmokeSmall.jpg/100px-PE_HeavyOilySmokeSmall.jpg)](offline_stub)

Heavy Oily Smoke (Small)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6],
[[0, 0, 0, 0], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.1, 0.1, 0.1, 0.5], [0.125, 0.125, 0.125, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.05;

### Heavy Oily Smoke (Medium)

[![](/wikidata/images/thumb/0/06/PE_HeavyOilySmokeMedium.jpg/100px-PE_HeavyOilySmokeMedium.jpg)](offline_stub)

Heavy Oily Smoke (Medium)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12],
[[0, 0, 0, 0], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.1, 0.1, 0.1, 0.5], [0.125, 0.125, 0.125, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.1;

### Heavy Oily Smoke (Large)

[![](/wikidata/images/thumb/b/b1/PE_HeavyOilySmokeLarge.jpg/100px-PE_HeavyOilySmokeLarge.jpg)](offline_stub)

Heavy Oily Smoke (Large)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [4, 12, 20],
[[0, 0, 0, 0], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.05, 0.05, 0.05, 1], [0.1, 0.1, 0.1, 0.5], [0.125, 0.125, 0.125, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.2;

### Light Wood Smoke (Small)

[![](/wikidata/images/thumb/f/fe/PE_LightWoodSmokeSmall.jpg/100px-PE_LightWoodSmokeSmall.jpg)](offline_stub)

Light Wood Smoke (Small)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6],
[[0.5, 0.5, 0.5, 0], [0.5, 0.5, 0.5, 0.15], [0.5, 0.5, 0.5, 0.15], [0.5, 0.5, 0.5, 0.1], [0.75, 0.75, 0.75, 0.075], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.05;

### Light Wood Smoke (Medium)

[![](/wikidata/images/thumb/4/44/PE_LightWoodSmokeMedium.jpg/100px-PE_LightWoodSmokeMedium.jpg)](offline_stub)

Light Wood Smoke (Medium)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [2, 6, 12],
[[0.5, 0.5, 0.5, 0], [0.5, 0.5, 0.5, 0.3], [0.5, 0.5, 0.5, 0.2], [0.5, 0.5, 0.5, 0.1], [0.75, 0.75, 0.75, 0.075], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.1;

### Light Wood Smoke (Large)

[![](/wikidata/images/thumb/b/b3/PE_LightWoodSmokeLarge.jpg/100px-PE_LightWoodSmokeLarge.jpg)](offline_stub)

Light Wood Smoke (Large)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20],
[[0.5, 0.5, 0.5, 0], [0.5, 0.5, 0.5, 0.5], [0.66, 0.66, 0.66, 0.33], [0.75, 0.75, 0.75, 0.25], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.5, 0.5, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.2;

### Mixed Smoke (Small)

[![](/wikidata/images/thumb/b/b7/PE_MixedSmokeSmall.jpg/100px-PE_MixedSmokeSmall.jpg)](offline_stub)

Mixed Smoke (Small)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6],
[[0.2, 0.2, 0.2, 0], [0.2, 0.2, 0.2, 0.45], [0.2, 0.2, 0.2, 0.45], [0.35, 0.35, 0.35, 0.225], [0.5, 0.5, 0.5, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.1;
<private> _ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps2 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 1.5], 0, 10, 7.9, 0.066, [1, 3, 6],
[[0.33, 0.33, 0.33, 0], [0.33, 0.33, 0.33, 0.8], [0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps2];
_ps2 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setDropInterval> 0.1;

### Mixed Smoke (Medium)

[![](/wikidata/images/thumb/9/95/PE_MixedSmokeMedium.jpg/100px-PE_MixedSmokeMedium.jpg)](offline_stub)

Mixed Smoke (Medium)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12],
[[0.2, 0.2, 0.2, 0], [0.2, 0.2, 0.2, 0.3], [0.2, 0.2, 0.2, 0.3], [0.35, 0.35, 0.35, 0.2], [0.5, 0.5, 0.5, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.2;
<private> _ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps2 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 2.5], 0, 10, 7.9, 0.066, [2, 6, 12],
[[0.33, 0.33, 0.33, 0], [0.33, 0.33, 0.33, 0.8], [0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps2];
_ps2 <setParticleRandom> [0, [0.25, 0.25, 0], [0.2, 0.2, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setDropInterval> 0.2;

### Mixed Smoke (Large)

[![](/wikidata/images/thumb/6/60/PE_MixedSmokeLarge.jpg/100px-PE_MixedSmokeLarge.jpg)](offline_stub)

Mixed Smoke (Large)

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 7, 16, 1], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20],
[[0.2, 0.2, 0.2, 0], [0.2, 0.2, 0.2, 0.3], [0.2, 0.2, 0.2, 0.3], [0.35, 0.35, 0.35, 0.2], [0.5, 0.5, 0.5, 0]],
[0.25], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [0.4, 0.4, 0], [0.4, 0.4, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps1 <setDropInterval> 0.2;
<private> _ps2 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps2 <setParticleParams> [
["\A3\Data_F\ParticleEffects\Universal\Universal", 16, 9, 16, 0], "", "Billboard",
1, 8, [0, 0, 0], [0, 0, 4.5], 0, 10, 7.9, 0.5, [4, 12, 20],
[[0.33, 0.33, 0.33, 0], [0.33, 0.33, 0.33, 0.8], [0.33, 0.33, 0.33, 0.8], [0.66, 0.66, 0.66, 0.4], [1, 1, 1, 0]],
[0.25], 1, 0, "", "", _ps2];
_ps2 <setParticleRandom> [0, [0.4, 0.4, 0], [0.4, 0.4, 0], 0, 0.25, [0, 0, 0, 0.1], 0, 0];
_ps2 <setDropInterval> 0.2;

### Rock Shower

[![](/wikidata/images/thumb/0/02/PE_RockShower.jpg/100px-PE_RockShower.jpg)](offline_stub)

Rock Shower

<private> _posATL [=](a___b) <player> <modelToWorld> [0,10,0];
<private> _ps1 [=](a___b) "#particlesource" <createVehicleLocal> _posATL;
_ps1 <setParticleParams> [
"\A3\Data_F\ParticleEffects\Pstone\Pstone", "", "SpaceObject",
1, 10, [0, 0, 30], [0, 0, -2], 1, 10, 1, 0.2, [2, 2],
[[1, 1, 1 ,1]],
[0, 1], 1, 0, "", "", _ps1];
_ps1 <setParticleRandom> [0, [10, 10, 0], [0.25, 0.25, 0], 0, 1.5, [0, 0, 0, 0], 0, 0];
_ps1 <setDropInterval> 0.04;

## See Also

* [Particle System category](offline_stub "Category:Particle System")
* [ParticleArray](ParticleArray "ParticleArray") - particle array format

Retrieved from "<https://community.bistudio.com/wiki?title=Particles_Tutorial&oldid=369856>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")