From Bohemia Interactive Community

Category: [Example Code](offline_stub "Category:Example Code")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

## Arma 3

ⓘ

* [units](units "units") *side* has been introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

{
[_x](Magic_Variables#x) <unlinkItem> <hmd> [_x](Magic_Variables#x); // removal of each unit's hmd
} <forEach> <units> <opfor>; // code is to be executed for each enemy

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

## Arma 3

ⓘ

* [opfor](opfor "opfor") has been introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* _array <select> _code has been introduced in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

<private> _enemySide [=](a___b) <opfor>; // definition of the enemy side
<private> _enemies [=](a___b) <allUnits> <select> { <side> [_x](Magic_Variables#x) [==](a____b) _enemySide; }; // selection of all enemy units from allUnits
{
[_x](Magic_Variables#x) <unlinkItem> <hmd> [_x](Magic_Variables#x); // removal of each unit's hmd
} <forEach> _enemies; // code is to be executed for each enemy

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

## Arma 2

ⓘ

* [allUnits](allUnits "allUnits") has been introduced in [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

<private> "_enemySide"; // private definition of the _enemySide variable
_enemySide [=](a___b) <east>; // value attribution to _enemySide
{
<if> (<side> [_x](Magic_Variables#x) [==](a____b) _enemySide) <then> // if the unit is on the _enemySide, process the next step
{
[_x](Magic_Variables#x) <removeWeapon> "NVGoggles"; // removal of the enemy unit's NVG
}
} <forEach> <allUnits>; // going through -all- units

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") [![ofpr version.gif](/wikidata/images/f/fe/ofpr_version.gif)](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85")

## Armed Assault / Operation Flashpoint: Resistance

ⓘ

* [SQF Syntax](SQF_Syntax "SQF Syntax") has been introduced in [![ofpr version.gif](/wikidata/images/f/fe/ofpr_version.gif)](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.85")

<private> "_enemySide"; // private definition of the _enemySide variable
_enemySide [=](a___b) <east>; // value attribution to _enemySide
{
<if> (<side> [_x](Magic_Variables#x) [==](a____b) _enemySide) <then> // if the unit is on the _enemySide, process the next step
{
[_x](Magic_Variables#x) <removeWeapon> "NVGoggles"; // removal of the enemy unit's NVG
}
} <forEach> _unitsArray; // going through provided units - allUnits has been introduced in Arma 2

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

## Operation Flashpoint

ⓘ

This is an [SQS Syntax](SQS_Syntax "SQS Syntax") example.

; remove its NVG for each provided enemy units
"_x removeWeapon ""NVGoggles""" <forEach> _enemyUnitsArray

Retrieved from "<https://community.bistudio.com/wiki?title=Example_Code:_Remove_NVGs_From_Enemies&oldid=364504>"

[Category](offline_stub "Special:Categories"):

* [Example Code](offline_stub "Category:Example Code")