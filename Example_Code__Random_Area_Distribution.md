From Bohemia Interactive Community

Category: [Example Code](offline_stub "Category:Example Code")

[![](/wikidata/images/thumb/c/ce/ExampleCode_RandomDiscDistribution.png/300px-ExampleCode_RandomDiscDistribution.png)](offline_stub)

From left to right:

1. random radius
2. random position in a circle
3. Gaussian normal distribution

Originally from [Commy2](offline_stub "User:Commy2")'s [sqf.ovh post](https://sqf.ovh/sqf%20math/2018/05/05/generate-a-random-position).

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

## Arma 3

ⓘ

* _object <getPos> [_distance, _direction] has been introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* Gaussian <random> [_min, _mid, _max] has been introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

<private> _center [=](a___b) <getPosATL> <player>; // disc center definition
<private> _radius [=](a___b) 50; // radius definition
// random radius
<private> _angle [=](a___b) <random> 360; // angle definition (0..360)
<private> _distance [=](a___b) <random> _radius; // distance from the center definition (0..radius)
<private> _position [=](a___b) _center <getPos> [_distance, _angle];
// random position
<private> _angle [=](a___b) <random> 360; // angle definition (0..360)
<private> _randomSquareRoot [=](a___b) <sqrt> <random> 1; // random square-root to obtain a non-linear 0..1 value
<private> _distance [=](a___b) _radius [*](a___b) _randomSquareRoot; // distance from the center definition (0..radius)
<private> _position [=](a___b) _center <getPos> [_distance, _angle];
// Gaussian normal distribution
<private> _angleHalf [=](a___b) <random> 180;
<private> _randomGauss [=](a___b) <random> [-1, 0, 1];
<private> _distance [=](a___b) _radius [*](a___b) _randomGauss;
<private> _position [=](a___b) _center <getPos> [_distance, _angleHalf];

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.03") [1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")

## Arma 2

ⓘ

* [getPosATL](getPosATL "getPosATL") has been introduced in [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.03") [1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")

<private> ["_center", "_radius", "_angle", "_distance", "_offset", "_position"]; // private definitions
_center [=](a___b) <getPosATL> <player>; // disc center definition
_radius [=](a___b) 50; // radius definition
// random radius
_angle [=](a___b) <random> 360;
_distance [=](a___b) <random> _radius;
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance, 0];
_position [=](a___b) [_center, _offset] <call> <BIS_fnc_vectorAdd>;
// random position
_angle [=](a___b) <random> 360;
_distance [=](a___b) _radius [*](a___b) <sqrt> <random> 1;
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance, 0];
_position [=](a___b) [_center, _offset] <call> <BIS_fnc_vectorAdd>;

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") [![ofpr version.gif](/wikidata/images/f/fe/ofpr_version.gif)](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85")

## Armed Assault / Operation Flashpoint: Resistance

ⓘ

* [getPosASL](getPosASL "getPosASL") has been introduced in [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

<private> ["_center", "_radius", "_angle", "_distance", "_offset", "_position"]; // private definitions
_center [=](a___b) <getPos> <player>; // disc center definition - getPosASL can be used in Armed Assault
_radius [=](a___b) 50; // radius definition
// random radius
_angle [=](a___b) <random> 360;
_distance [=](a___b) <random> _radius;
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance];
_position [=](a___b) [(_center <select> 0) [+](_) (_offset <select> 0), (_center <select> 1) [+](_) (_offset <select> 1)];
// random position
_angle [=](a___b) <random> 360;
_distance [=](a___b) _radius [*](a___b) <sqrt> <random> 1;
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance, 0];
_position [=](a___b) [(_center <select> 0) [+](_) (_offset <select> 0), (_center <select> 1) [+](_) (_offset <select> 1)];

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

## Operation Flashpoint

ⓘ

This is an [SQS Syntax](SQS_Syntax "SQS Syntax") example.

; private definitions
<private> ["_center", "_radius", "_angle", "_distance", "_offset", "_position"]
_center [=](a___b) <getPos> <player>; "disc center definition"
_radius [=](a___b) 50; "radius definition"
; random radius
_angle [=](a___b) <random> 360
_distance [=](a___b) <random> _radius
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance]
_position [=](a___b) [(_center <select> 0) [+](_) (_offset <select> 0), (_center <select> 1) [+](_) (_offset <select> 1)]
; random position
_angle [=](a___b) <random> 360
_distance [=](a___b) _radius [*](a___b) <sqrt> <random> 1
_offset [=](a___b) [<sin> _angle [*](a___b) _distance, <cos> _angle [*](a___b) _distance, 0]
_position [=](a___b) [(_center <select> 0) [+](_) (_offset <select> 0), (_center <select> 1) [+](_) (_offset <select> 1)]

Retrieved from "<https://community.bistudio.com/wiki?title=Example_Code:_Random_Area_Distribution&oldid=378182>"

[Category](offline_stub "Special:Categories"):

* [Example Code](offline_stub "Category:Example Code")