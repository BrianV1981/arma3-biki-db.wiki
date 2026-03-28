From Bohemia Interactive Community

(Redirected from [Lightpoint Tutorial](index "Lightpoint Tutorial"))  

Categories: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")[ArmA: Armed Assault: Tutorials](offline_stub "Category:ArmA: Armed Assault: Tutorials")[Arma 2: Tutorials](offline_stub "Category:Arma 2: Tutorials")[Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

## Basics

A **light source** is a non-physical object that shines a light. Its light does not cast shadows (only the sun or the moon can) and can go through walls. It can be of one of these two types:

* A **light point** (glowing light source) is an all-directional light source, like a floating lightbulb, that emits light all around it.
* A **light reflector**, much like projectors or vehicle headlights, is a beam-shaped light that was introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") (see [this example below](#Heli_Spotlight)).

Such light source is **[local](Multiplayer_Scripting#Locality "Multiplayer Scripting")** to the computer where the script has been called; one player could see a light in the dark while another would not have such light "object" created.

[![](/wikidata/images/thumb/f/fa/lightpoint_redColor_blueAmbient.jpg/200px-lightpoint_redColor_blueAmbient.jpg)](offline_stub)

Lightpoint with red colour, and blue ambient. Note how the red and blue hues mix to create purple.

### Colour

Colour set via [setLightColor](setLightColor "setLightColor") determines the lens [flare](#Flare) effect colour, as well as light's first colour.

### Ambient

Colour set via [setLightAmbient](setLightAmbient "setLightAmbient") determines the outer colour shone by the light source.

⚠

Light colour does not affect AI spotting ability, but ambient **does**.

### Flare

The flare is the "colour point" centre that emits light. It can be visible or invisible (set by [setLightUseFlare](setLightUseFlare "setLightUseFlare")).

ⓘ

Flare is **not** visible by day, even using [setLightDayLight](setLightDayLight "setLightDayLight").

## How To

The list of all light source commands can be found in the [Lights command group](offline_stub "Category:Command Group: Lights") category.

### Create a Light Source

<private> _lightSource [=](a___b) "#lightpoint" <createVehicleLocal> <player> <modelToWorld> [0, 2, 1.5];
// alternatively, a light reflector (cone) can be created since Arma 3 v2.06
<private> _lightSource [=](a___b) "#lightreflector" <createVehicleLocal> <player> <modelToWorld> [0, 2, 1.5];

ⓘ

A light source is **local** (and all the light commands take a local argument too), hence [createVehicleLocal](createVehicleLocal "createVehicleLocal")'s usage.

### Set Light Colour

#### Colour

_lightSource <setLightColor> [0.25, 1, 1]; // also defines Flare colour

#### Ambient Colour

_lightSource <setLightAmbient> [1, 1, 1]; // sets the colour applied to the surroundings

### Set Flare

ⓘ

For the flare to be visible, all the following values (use flare, size, visibility) must be defined and light colour [set by](#Colour_2) [setLightColor](setLightColor "setLightColor") must not be [0,0,0].

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Enable Flare

_lightSource <setLightUseFlare> <true>;

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Set Flare Size

_lightSource <setLightFlareSize> 1; // in metre

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Set Flare Visibility

_lightSource <setLightFlareMaxDistance> 100; // in metre

### Set Light Brightness

#### Set Brightness

_lightSource <setLightBrightness> 8;

⚠

Does **not** work with #lightreflector - use [setLightIntensity](#Set_Intensity) instead.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Set Intensity

_lightSource <setLightIntensity> 3000;

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

#### Set Attenuation

_lightSource <setLightAttenuation> [0, 2, 4, 4, 0, 9, 10]; // [start, constant, linear, quadratic, hardLimitStart, hardLimitEnd]

ⓘ

Formula is 1 / (constant + linear × dist + quadratic × dist × dist) - see [setLightAttenuation](setLightAttenuation "setLightAttenuation") for more information.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### Make Light Visible by Day

_lightSource <setLightDayLight> <true>; // only for the light itself, not the flare

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Set IR

_lightSource <setLightIR> <true>;

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Set Reflector Angles

#### Set Cone Parameters

_lightReflector <setLightConePars> [90, 45, 1];

#### Set Reflector Volume Shape

_lightReflector <setLightVolumeShape> ["a3\data_f\VolumeLightFlashlight.p3d", [1, 1, 1]];

### Delete Light Source

<deleteVehicle> _lightSource; // as simple as that

## Examples

### Dark Souls

<skipTime> <-><dayTime>;
_lightSource [=](a___b) "#lightpoint" <createVehicleLocal> [0,0,0];
_lightSource <attachTo> [<player>, [0, 0, 1.5]];
_lightSource <setLightColor> [0,0,0];
_lightSource <setLightAmbient> [1,0.8, 0.25];
_lightSource <setLightBrightness> 0.15;

### Contact

<skipTime> <-><dayTime>;
<private> _position [=](a___b) <player> <modelToWorld> [0, 20, 1.5];
<private> _lightSource [=](a___b) "#lightpoint" <createVehicleLocal> _position;
_lightSource <setLightColor> [0,1,1];
_lightSource <setLightAmbient> [0.2,0.0,0.3];
_lightSource <setLightUseFlare> <true>;
_lightSource <setLightFlareSize> 3;
_lightSource <setLightFlareMaxDistance> 3.5;
_lightSource <setLightBrightness> 4;
_lightSource <setLightDayLight> <true>;
_lightSource <spawn> {
<while> { <sleep> 0.05; <player> <distance> [_this](Magic_Variables#this) [>](a_greater_b) 2 } <do>
{
[_this](Magic_Variables#this) <setLightBrightness> 4 <max> (40 [/](a___b) (<player> <distance> [_this](Magic_Variables#this)));
};
<deleteVehicle> [_this](Magic_Variables#this);
};

### Heli Spotlight

<private> _reflector [=](a___b) "#lightreflector" <createVehicleLocal> [0, 0, 0];
_reflector <attachTo> [myHeliVariable, [0, 0, 0], "light_l"];
_reflector <setLightColor> [1, 1, 1];
_reflector <setLightAmbient> [1, 1, 1];
_reflector <setLightIntensity> 1e6;
_reflector <setLightConePars> [60, 10, 1];
<private> _vector3D [=](a___b) [[[0, 1, 0], [0, 0, 1]], 0, -45, 0] <call> <BIS_fnc_transformVectorDirAndUp>;
_reflector <setVectorDirAndUp> _vector3D;
<private> _light [=](a___b) "#lightpoint" <createVehicleLocal> [0, 0, 0];
_light <attachTo> [myHeliVariable, [0, 0, 0], "light_l"];
_light <setLightColor> [1, 1, 1];
_light <setLightAmbient> [1, 1, 1];
_light <setLightUseFlare> <true>;
_light <setLightFlareSize> 5;
_light <setLightFlareMaxDistance> 500;
_light <setLightBrightness> 1000;
_light <setLightIntensity> 10;

## See Also

* [Command Group: Lights](offline_stub "Category:Command Group: Lights")

Retrieved from "<https://community.bistudio.com/wiki?title=Light_Source_Tutorial&oldid=370877>"

[Categories](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")
* [ArmA: Armed Assault: Tutorials](offline_stub "Category:ArmA: Armed Assault: Tutorials")
* [Arma 2: Tutorials](offline_stub "Category:Arma 2: Tutorials")
* [Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")