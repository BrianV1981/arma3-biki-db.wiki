From Bohemia Interactive Community

(Redirected from [Functions Library (Arma 3)](index "Functions Library (Arma 3)"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Functions Library](offline_stub "Category:Functions Library")

Arma 3's **Functions Library** is the way to declare mission, campaign or addon's [Functions](Function "Function"). The main difference from older [Function Libraries](offline_stub "Category:Functions Library") is that it runs automatically and does not require a Functions module.

The advantages of using the Functions Library over e.g [execVM](execVM "execVM") an [SQF](SQF_Syntax "SQF Syntax") file are as follow:

1. **Automatic compilation upon mission start** into a global variable - no need to remember direct paths to files.
2. **Anti-hack protection** using [compileFinal](compileFinal "compileFinal") (see [Arma 3: Writing a Function - Recompiling](Arma_3__Writing_a_Function#Recompiling "Arma 3: Writing a Function") and [BIS_fnc_recompile](BIS_fnc_recompile "BIS fnc recompile"))
3. **Listing in the [Functions Viewer](Arma_3__Functions_Viewer "Arma 3: Functions Viewer")**
4. **Advanced debugging options**
5. **Optional immediate execution upon mission start**, without need for manual call
6. **Potential performance improvements**

⚠

This page is about Arma 3 Functions Library.

* For Arma 2/Arma 2:OA, see [Arma 2: Functions Library](Arma_2__Functions_Library "Arma 2: Functions Library").
* For Take On Helicopters, see [Take On Helicopters: Functions Library](Take_On_Helicopters__Functions_Library "Take On Helicopters: Functions Library").

## Function Declaration

Functions are configured within the CfgFunctions class.

Mission and campaign specific functions can be configured in [Description.ext](Description.ext "Description.ext")/[Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext"), while addon functions are defined in [Config.cpp](Config.cpp "Config.cpp").
Configuration structure is the same in both cases.

ⓘ

The root directory (noted as **<ROOT>** on this page) is the origin from which the game will try to load function files. It depends on CfgFunctions' location:

* if [Description.ext](Description.ext "Description.ext"), **<ROOT>** means the [mission's root](Mission_Editor__External#Mission_Folder "Mission Editor: External") directory
* if [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext"), **<ROOT>** means the campaign's root directory
* if in config, **<ROOT>** means the **game**'s root directory. The addon path needs to be set manually.

See a basic example config:

```
class CfgFunctions
{
	class TAG
	{
		class Category
		{
			class functionName {};
		};
	};
};
```

* The function's name will be **TAG**_fnc_**functionName**
* The function will be loaded:
  + from config: **<ROOT>**\Category\**fn_**functionName**.sqf**
  + from description.ext: **<ROOT>**\**Functions**\Category\**fn_**functionName**.sqf**

⚠

**config.cpp only**:

* <ROOT> in mods is defined by the file mandatory attribute - see the [file](#file) section below.
* Anywhere outside of running mission, refer to the functions stored in [uiNamespace](uiNamespace "uiNamespace"). e.g:

  arguments <call> (<uiNamespace> <getVariable> "TAG_fnc_functionName");

### Config Levels

A **CfgFunctions** config is made of three levels: Tag, Category, and Function.

#### Tag

To prevent duplicates, every author must create a subclass with a unique [tag](Scripting_Tags "Scripting Tags") and create functions under it.
The tag name will be used when composing a function name (e.g [**BIS**_fnc_spawnGroup](BIS_fnc_spawnGroup "BIS fnc spawnGroup")).

```
class CfgFunctions
{
	class TAG
	{
		class Category
		{
			class myFunction {};
		};
	};

	class TAG_WeaponManagement
	{
		tag = "TAG"; // the function will be named TAG_fnc_myOtherFunction
		class Category
		{
			class myOtherFunction {};
		};
	};
};
```

##### Attributes

###### tag

The tag attribute can override the config tag set differently.

#### Category

The category name changes the function's category in the [Functions Viewer](Arma_3__Functions_Viewer "Arma 3: Functions Viewer"). It does not change the function's name, only the loading path.

```
class CfgFunctions
{
	class TAG
	{
		class Category
		{
			class myFunction {};
		};

		class OtherCategory
		{
			file = "My\Category\Path";
			class myFunction {}; // file path will be <ROOT>\My\Category\Path\fn_myFunction.sqf";
		};

		class DataCategory
		{
			requiredAddons[] = { "A3_Data_F" }; // Optional requirements of CfgPatches classes. If some addons are missing, category functions will not be compiled.
			class myDataFunction {};
		};
	};
};
```

##### Attributes

###### file

The file attribute can override the category's loading path segment - it is required for mods.

###### requiredAddons

The category can skip loading if a required addon is missing by setting its dependency with the requiredAddons attribute.

#### Function

ⓘ

By convention, the function class should be named in **camelCase** and not have its first letter capitalised (e.g PascalCase):

* ![Checked](/wikidata/images/thumb/c/c0/Ico_ok.png/24px-Ico_ok.png "Checked") TAG_fnc_myFunction
* ![Unchecked](/wikidata/images/thumb/f/f6/Ico_none.png/24px-Ico_none.png "Unchecked") TAG_fnc_MyFunction
* ![Checked](/wikidata/images/thumb/c/c0/Ico_ok.png/24px-Ico_ok.png "Checked") TAG_fnc_POWRescue

```
class CfgFunctions
{
	class TAG
	{
		class Category1
		{
			class myFunction {};
		};

		class Category2
		{
			file = "Path\To\Category";
			class myFunction
			{
				file = "My\Function\Filepath.sqf"; // file path will be <ROOT>\My\Function\Filepath.sqf", ignoring "Path\To\Category"
			};

			class myFSMFunction
			{
				preInit		= 1;
				postInit	= 1;
				ext			= ".fsm";
				preStart	= 1;
				recompile	= 1;
			};
		};
	};
};
```

##### Attributes

| Attribute | Description | Available in | |
| --- | --- | --- | --- |
| [Description.ext](Description.ext "Description.ext") | [config.cpp](config.cpp "config.cpp") |
| file | the file attribute can be used to manually set the file path. ⚠  The **file** entry **overrides** Category's set path and ignores it entirely (they are not merged). | Checked | Checked |
| preInit | the preInit attribute (formerly known as "forced") can be set to 1 to call the function upon mission start, before objects are initialized. Passed arguments are ["preInit"]. The function is run in an **[unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler")**. | Checked | Checked |
| postInit | the postInit attribute can be set to 1 to call the function upon mission start, after objects are initialized. Passed arguments are ["postInit", <didJIP>]. The function is run in a **[scheduled environment](Scheduler#Scheduled_Environment "Scheduler")** so suspension is allowed, but **any long term suspension will halt the mission loading until suspension is done**. | Checked | Checked |
| ext | the ext attribute can be used to set function file's type; it can be one of:  * ".sqf" (default) * ".fsm" (see [FSM](FSM "FSM")) | Checked | Checked |
| preStart | the preStart attribute can be set to 1 to call the function upon game start, before title screen, but after all addons are loaded. | Unchecked | Checked |
| recompile | the recompile attribute can be set to 1 to recompile the function upon mission start (functions in [Description.ext](Description.ext "Description.ext") are always compiled upon mission (re)start) | Unchecked | Checked |
| headerType | the headerType adds code to the beginning of functions that can:  * Set up the [Meta Variables](#Meta_Variables) _fnc_scriptParent and _fnc_scriptName * Name the current scope via the command [scriptName](scriptName "scriptName") * Adds debug information by saving the current execution order in the [Array](Array "Array") _fnc_scriptMap.   Possible values are:   * -1: No header - Adds nothing, literally adds a blank [String](String "String") to the beginning of functions. The functions will have no debug or [Meta Variables](#Meta_Variables) assigned for it and the scope will not be named. Useful to reduce the performance overhead or if custom debug system is used. * 0: Default header - The default header changes based on the current [Debug Mode](#Debug_Modes) * 1: System header - Incorporates the [Meta Variables](#Meta_Variables) _fnc_scriptParent. Also names the current scope. <private> [_fnc_scriptNameParent](Magic_Variables#fnc_scriptNameParent) [=](a___b) <if> (<isNil> '_fnc_scriptName') <then> { '%1' } <else> { [_fnc_scriptName](Magic_Variables#fnc_scriptName) };   <scriptName> '%1';   See the following section for more information. | Checked | Checked |

⚠

Notes about preInit and postInit defined in **config.cpp**:

* these attributes will make the function run **on each, every and any mission start**
* Any scripting error will prevent the mission from being loaded correctly
* Server admins might blacklist the whole addon if they find out the function is used for hacking

## Advanced Knowledge

### Meta Variables

* **_fnc_scriptName**: [String](String "String") - Name of the script
* **_fnc_scriptNameParent**: [String](String "String") - Name of the parent script
* **_fnc_scriptMap**: [Array](Array "Array") - List of all parent scripts

### Debug Modes

Developers can access several debug modes using *[BIS_fnc_functionsDebug](BIS_fnc_functionsDebug "BIS fnc functionsDebug")* function. **For this to work [function recompiling](Description.ext#allowFunctionsRecompile "Description.ext") has to be allowed!**

#### Debug Mode 0

default - incorporates the [Meta Variables](#Meta_Variables) _fnc_scriptParent and _fnc_scriptName and names the current scope.

<private> [_fnc_scriptNameParent](Magic_Variables#fnc_scriptNameParent) [=](a___b) <if> (<isNil> "_fnc_scriptName") <then> { "%1" } <else> { [_fnc_scriptName](Magic_Variables#fnc_scriptName) };
<private> [_fnc_scriptName](Magic_Variables#fnc_scriptName) [=](a___b) "%1";
<scriptName> [_fnc_scriptName](Magic_Variables#fnc_scriptName);

#### Debug Mode 1

As per *Debug Mode 0* and also saves the current execution order in the [Array](Array "Array") _fnc_scriptMap.

<private> [_fnc_scriptNameParent](Magic_Variables#fnc_scriptNameParent) [=](a___b) <if> (<isNil> "_fnc_scriptName") <then> { "%1" } <else> { [_fnc_scriptName](Magic_Variables#fnc_scriptName) };
<private> [_fnc_scriptName](Magic_Variables#fnc_scriptName) [=](a___b) "%1";
<scriptName> [_fnc_scriptName](Magic_Variables#fnc_scriptName);
<private> _fnc_scriptMap [=](a___b) <if> (<isNil> "_fnc_scriptMap") <then> { [[_fnc_scriptName](Magic_Variables#fnc_scriptName)] } <else> { _fnc_scriptMap [+](_) [[_fnc_scriptName](Magic_Variables#fnc_scriptName)] };

#### Debug Mode 2

As per *Debug Mode 1* and also outputs execution order using [textLogFormat](textLogFormat "textLogFormat") ( textLogFormat is not available in the retail version of Arma3 ) is it available in Diagnostics exe?

<private> [_fnc_scriptNameParent](Magic_Variables#fnc_scriptNameParent) [=](a___b) <if> (<isNil> "_fnc_scriptName") <then> { "%1" } <else> { [_fnc_scriptName](Magic_Variables#fnc_scriptName) };
<private> [_fnc_scriptName](Magic_Variables#fnc_scriptName) [=](a___b) "%1";
<scriptName> [_fnc_scriptName](Magic_Variables#fnc_scriptName);
<private> _fnc_scriptMap [=](a___b) <if> (<isNil> "_fnc_scriptMap") <then> { [[_fnc_scriptName](Magic_Variables#fnc_scriptName)] } <else> { _fnc_scriptMap [+](_) [[_fnc_scriptName](Magic_Variables#fnc_scriptName)] };
<textLogFormat> ["%1 : %2", _fnc_scriptMap <joinString> " >> ", [_this](Magic_Variables#this)];

## See Also

* [Initialisation Order](Initialisation_Order "Initialisation Order")
* [Arma 3: Functions Viewer](Arma_3__Functions_Viewer "Arma 3: Functions Viewer")
* [Arma 3 Functions](offline_stub "Category:Arma 3: Functions")
* [Writing a Function Tutorial](Arma_3__Writing_a_Function "Arma 3: Writing a Function")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Functions_Library&oldid=369667>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Functions Library](offline_stub "Category:Functions Library")