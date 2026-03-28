From Bohemia Interactive Community

Categories: [Scripting Topics](offline_stub "Category:Scripting Topics")[Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
The import keyword **can only be used** in [mission config](Description.ext "Description.ext"), pretty much like class keyword, in order to import a class from main config into mission config.
Useful for UI creation as UI controls have a lot of properties which are already defined in main config, so if only some tweaks are required, it could be easily done after importing the class.

The keyword tells parser to copy given class during parsing of the mission config so the imported class will be placed where the keyword import was placed.
For example if one needs to inherit from RscText, the import RscText; should precede the inheritance:

```
import RscText;
class MyText : RscText
{
	// ...
};
```

The import keyword tells the engine to look for the base class in main config, which means classes in base directory. However, it is also possible to look in other dirs using from keyword.

## Modifiers

### from

The from keyword is used to indicate specific config path from where the class should be imported. For example, one can do things like this, not that one will even need this particular usage:

```
import Default from CfgTasks;
class CfgTasks
{
	class MyAwesomeTask : Default
	{
		name = "My Awesome Task";
	};
};
```

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### as

The as keyword is used to import a class from main config as another name, for example:

```
import CfgRemoteExec as CfgRemoteExecMod;

class CfgRemoteExec : CfgRemoteExecMod
{
	class Server : Server
	{
		class Functions : Functions
		{
			jip = 0;
			class BIS_fnc_effectKilledSecondaries
			{
				allowedTargets = 0;
				jip = 0;
			};
		};
	};
};
```

## Properties Override

The properties override is done in the same way it is done for modding.

```
import RscText;
class MyText : RscText
{
	style = 2;
};
```

When the property is inside another class, this is how it can be done:

```
import RscStructuredText;
class MyText : RscStructuredText
{
	class Attributes : Attributes
	{
		align = "right";
	};
};
```

Here is example of overriding the color of vignette:

```
import RscDisplayEmpty;
class MyRscDisplayEmpty : RscDisplayEmpty
{
	class controls : controls
	{
		class CA_Vignette : CA_Vignette
		{
			colorText[] = { 1, 0, 0, 1 };
		};
	};
};
```

And the result, after executing <findDisplay> 46 <createDisplay> "MyRscDisplayEmpty"; in debug console:

[![vignette modified.jpg](/wikidata/images/thumb/d/d5/vignette_modified.jpg/600px-vignette_modified.jpg)](offline_stub)

## Check Imported Classes

In debug console type [utils 2](Arma_3__Utilities#Print_Config "Arma 3: Utilities"), LOCAL EXEC, and select mission config from drop down menu. The mission config will be displayed including imported classes

Retrieved from "<https://community.bistudio.com/wiki?title=import_(Config)&oldid=352475>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")