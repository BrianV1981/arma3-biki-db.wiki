From Bohemia Interactive Community

(Redirected from [Functions Library](index "Functions Library"))  

Categories: [Functions Library](offline_stub "Category:Functions Library")[Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

**Function Library** is pack of script functions available from anywhere in game.

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

This page is mainly **Arma 2** related, for **Arma 3** visit [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library")

## Initialization

### Paths

Editor:

```
Modules (F7) > Function Library
```

Data:

```
ca\modules\functions
ca\modules_e\functions
ca\modules_pmc\functions
```

### Startup

Place Function manager on map. No additional synchronizing needed.

### Usage

First, you need to check if Functions were already initialized:

<waitUntil> { [!](__a)<isNil> "BIS_fnc_init" };

⚠

Always check for 'BIS_fnc_init', not specific functions (e.g. 'BIS_fnc_setpitchbank')!
Never set value of 'BIS_fnc_init' in any part of mission! It may lead to breakdown of some modules!

After that, you can call any function using following syntax:

_fnc [=](a___b) [<params>] <call> TAG_fnc_functionName;

## In-game functions viewer

*See [BIS_fnc_help](BIS_fnc_help "BIS fnc help")*

## Adding new functions

List of functions is defined in config - CfgFunctions. New ones can be also added in [Description.ext](Description.ext "Description.ext") file of mission or campaign.

```
class cfgFunctions
{
	class BIS
	{
		class category1
		{
			class Test1 		{ description = "Testing file 1" };
		};
	};

	class TAG
	{
		class category1
		{
			class Test2
			{
				description = "Testing file 2";
				file = "test.sqf";
			};
		};
	};
};
```

If 'file' path is not set, system will search for file 'functions\category\fn_function.sqf" (if CfgFunctions is defined in [Description.ext](Description.ext "Description.ext")) or 'ca\modules\functions\category\fn_function.sqf" (if CfgFunctions is defined in config.cpp).

Result is:

* BIS_fnc_Test1 - will load script \functions\category1\test1.sqf from mission or campaign directory
* TAG_fnc_Test2 - will load script test.sqf

## List of official functions

* [Category:Arma 2: Functions](offline_stub "Category:Arma 2: Functions")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Functions_Library&oldid=329087>"

[Categories](offline_stub "Special:Categories"):

* [Functions Library](offline_stub "Category:Functions Library")
* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")