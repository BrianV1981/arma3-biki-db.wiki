From Bohemia Interactive Community

Category: [Example Code](offline_stub "Category:Example Code")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

/*
Author: R3vo
Date: 2019-08-18
Description:
Returns the center position of given coordinates or objects.
Parameter(s):
0: ARRAY - Array of positions, objects, markers, groups or locations.
Returns:
ARRAY - Array of center in form [x,y,z]
*/
<params> [
["_entities", [], [[]]] // array of positions, objects, markers, groups or locations
];
<private> _sumPositions [=](a___b) [0,0,0];
<if> (_entities <isEqualTo> []) <exitWith> { _sumPositions };
{
_sumPositions [=](a___b) _sumPositions <vectorAdd> ([_x](Magic_Variables#x) <call> <BIS_fnc_position>);
} <forEach> _entities;
// return center position
_sumPositions <vectorMultiply> (1 [/](a___b) <count> _entities);

Retrieved from "<https://community.bistudio.com/wiki?title=Example_Code:_Get_Center&oldid=308807>"

[Category](offline_stub "Special:Categories"):

* [Example Code](offline_stub "Category:Example Code")