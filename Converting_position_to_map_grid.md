From Bohemia Interactive Community

(Redirected from [Converting position to map grid](index "Converting position to map grid"))  

Category: [Example Code](offline_stub "Category:Example Code")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 2 version 1.04")

## Arma 3

ⓘ

* [mapGridPosition](mapGridPosition "mapGridPosition") has been introduced in [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 2 version 1.04")

<private> _mapGridPosition [=](a___b) <mapGridPosition> <player>;

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

## Arma 2

ⓘ

* [BIS_fnc_posToGrid](BIS_fnc_posToGrid "BIS fnc posToGrid") has been introduced in [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

<local> _mapGridPosition [=](a___b) <player> <call> <BIS_fnc_posToGrid>;

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

## Armed Assault

ⓘ

* [floor](floor "floor") has been introduced in [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

<private> ["_gridSize", "_yOffset", "_xPos", "_yPos"]
<private> ["_letter1Index", "_letter2Index", "_letter1Choice", "_letter2Choice", "_letter1", "_letter2"]
<private> ["_numbers", "_mapGridPosition"]
_gridSize [=](a___b) 200; // given grid squares are 200 × 200
_yOffset [=](a___b) -280; // position [0,0,0] is somewhere in the middle of second big grid on Y axis
_xPos [=](a___b) <floor> (([_this](Magic_Variables#this) <select> 0) [/](a___b) _gridSize);
_yPos [=](a___b) <floor> ((([_this](Magic_Variables#this) <select> 1) [+](_) _yOffset) [/](a___b) _gridSize);
_letter1Index [=](a___b) <floor> (_xPos [/](a___b) 10);
_letter2Index [=](a___b) <floor> (_xPos [%](a___b) 10);
_letter1Choice [=](a___b) ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J"];
_letter2Choice [=](a___b) ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j"];
_letter1 [=](a___b) _letter1Choice <select> _letter1Index;
_letter2 [=](a___b) _letter2Choice <select> _letter2Index;
_numbers [=](a___b) 100 <-> _yPos; // coordinate numbers start from top-left of the map
_mapGridPosition [=](a___b) <format> ["%1%2%3", _letter1, _letter2, _numbers];

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")

## Operation Flashpoint

<private> ["_gridSize", "_yOffset", "_xPos", "_yPos"]
<private> ["_letter1Index", "_letter2Index", "_letter1Choice", "_letter2Choice", "_letter1", "_letter2"]
<private> ["_numbers", "_mapGridPosition"]
; given grid squares are 200 × 200
_gridSize [=](a___b) 200
; position [0,0,0] is somewhere in the middle of second big grid on Y axis
_yOffset [=](a___b) -280
_xPos [=](a___b) ([_this](Magic_Variables#this) <select> 0) [/](a___b) _gridSize
_yPos [=](a___b) (([_this](Magic_Variables#this) <select> 1) [+](_) _yOffset) [/](a___b) _gridSize
_xPos [=](a___b) _xPos <-> (_xPos <mod> 1)
_yPos [=](a___b) _yPos <-> (_yPos <mod> 1)
_letter1Index [=](a___b) _xPos [/](a___b) 10
_letter2Index [=](a___b) _xPos [%](a___b) 10
_letter1Index [=](a___b) _letter1Index <-> (_letter1Index <mod> 1)
_letter2Index [=](a___b) _letter2Index <-> (_letter2Index <mod> 1)
_letter1Choice [=](a___b) ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J"]
_letter2Choice [=](a___b) ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j"]
_letter1 [=](a___b) _letter1Choice <select> _letter1Index
_letter2 [=](a___b) _letter2Choice <select> _letter2Index
; coordinate numbers start from top-left of the map
_numbers [=](a___b) 100 <-> _yPos
_mapGridPosition [=](a___b) <format> ["%1%2%3", _letter1, _letter2, _numbers]

Retrieved from "<https://community.bistudio.com/wiki?title=Example_Code:_Convert_Position_To_Map_Grid&oldid=378162>"

[Category](offline_stub "Special:Categories"):

* [Example Code](offline_stub "Category:Example Code")