From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Shows loading screen with the given text, using the given resource.
    While loading screen is shown, simulation and scene drawing is disabled, user control is disabled, mouse cursor is hidden, scripts run at full speed (50ms per frame instead of 3ms per frame for [Scheduled Scripts](Scheduler "Scheduler")).

    ⓘ

    By default, startLoadingScreen will use "RscDisplayNotFreeze" resource.  

    A custom resource can be defined in [Description.ext](Description.ext "Description.ext"), and a full black background will be used by default - the following controls are supported by the engine:

    * idc = 101 - text (type = 0) or picture (type = 48). The text will be set to the value provided by the command argument.
    * idc = 103 - progress (type = 8) or animated texture (type = 45). This control indicates global hardcoded mission loading progress and is useless after the mission is loaded.
    * idc = 104 - progress (type = 8). This control's progress is initially set to 0 and can be manipulated with [progressLoadingScreen](progressLoadingScreen "progressLoadingScreen") command.

    Resource can be defined in [Description.ext](Description.ext "Description.ext"); it must NOT be defined as RscTitles!

    See config example

    ```
    // basic defines - pre "import" keyword in v2.02
    class RscText
    {
    	type = 0;
    	idc = -1;
    	x = 0;
    	y = 0;
    	h = 0.037;
    	w = 0.3;
    	style = 0x100;
    	font = Zeppelin32;
    	SizeEx = 0.03921;
    	colorText[] = { 1, 1, 1, 1 };
    	colorBackground[] = { 0, 0, 0, 0 };
    	linespacing = 1;
    };

    class RscPicture
    {
    	access = 0;
    	type = 0;
    	idc = -1;
    	style = 48;
    	colorBackground[] = { 0, 0, 0, 0 };
    	colorText[] = { 1, 1, 1, 1 };
    	font = "TahomaB";
    	sizeEx = 0;
    	lineSpacing = 0;
    	text = "";
    };

    class RscLoadingText : RscText
    {
    	style = 2;
    	x = 0.323532;
    	y = 0.666672;
    	w = 0.352944;
    	h = 0.039216;
    	sizeEx = 0.03921;
    	colorText[] = { 0.543, 0.5742, 0.4102, 1.0 };
    };

    class RscProgress
    {
    	x = 0.344;
    	y = 0.619;
    	w = 0.313726;
    	h = 0.0261438;
    	texture = "\ca\ui\data\loadscreen_progressbar_ca.paa";
    	colorFrame[] = { 0, 0, 0, 0 };
    	colorBar[] = { 1, 1, 1, 1 };
    };

    class RscProgressNotFreeze
    {
    	idc = -1;
    	type = 45;
    	style = 0;
    	x = 0.022059;
    	y = 0.911772;
    	w = 0.029412;
    	h = 0.039216;
    	texture = "#(argb,8,8,3)color(0,0,0,0)";
    };

    // end of basic defines

    class WIKI_loadingScreen
    { 
    	idd = -1;
    	duration = 10e10;
    	fadein = 0;
    	fadeout = 0;
    	name = "loading screen";
    	class controlsBackground
    	{
    		class blueBackground : RscText // covers the black screen
    		{
    			x = safezoneXAbs;
    			y = safezoneY;
    			w = safezoneWAbs;
    			h = safezoneH;
    			text = "";
    			colorText[] = { 0, 0, 0, 0 };
    			colorBackground[] = { 0, 0, 1, 1 };
    		};

    		class nicePic : RscPicture
    		{
    			style = 48 + 0x800; // ST_PICTURE + ST_KEEP_ASPECT_RATIO
    			x = safezoneX + safezoneW/2 - 0.25;
    			y = safezoneY + safezoneH/2 - 0.2;
    			w = 0.5;
    			h = 0.4;
    			text = "img\nicePic.paa";
    		};
    	};

    	class controls
    	{
    		class Title1 : RscLoadingText
    		{
    			text = "$STR_LOADING"; // "Loading" text in the middle of the screen
    		};

    		class CA_Progress : RscProgress // progress bar, has to have idc 104
    		{
    			idc = 104;
    			type = 8; // CT_PROGRESS
    			style = 0; // ST_SINGLE
    			texture = "\ca\ui\data\loadscreen_progressbar_ca.paa";
    		};

    		class CA_Progress2 : RscProgressNotFreeze // progress bar that will go reverse
    		{
    			idc = 103;
    		};

    		class Name2 : RscText // the text on the top-left
    		{
    			idc = 101;
    			x = 0.05;
    			y = 0.029412;
    			w = 0.9;
    			h = 0.04902;
    			text = "";
    			sizeEx = 0.05;
    			colorText[] = { 0.543, 0.5742, 0.4102, 1.0 };
    		};
    	};
    };
    ```

    [↑ Back to spoiler's top](#bikisp69c262cc1dbb7)

    ⚠

    * The loading screen does **not** end by itself and absolutely needs a call to [endLoadingScreen](endLoadingScreen "endLoadingScreen") command
    * Game simulation is disabled during Loading Screen operation (at least in single player):
      + do **not** use the [sleep](sleep "sleep") command between startLoadingScreen and [endLoadingScreen](endLoadingScreen "endLoadingScreen") as **it may freeze the game** - use [uiSleep](uiSleep "uiSleep") instead
      + [waitUntil](waitUntil "waitUntil") *can* be used to wait for variable initialisation or script loading

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    * Use [BIS_fnc_startLoadingScreen](BIS_fnc_startLoadingScreen "BIS fnc startLoadingScreen") to prevent potential usage conflicts.
    * The loading screen can be force-ended with the [ENDLOAD cheat code](Arma_3__Cheats#ENDLOAD "Arma 3: Cheats").

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   startLoadingScreen [text, resource]

Parameters:
:   text: [String](String "String")
:   resource: [String](String "String") - (Optional)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   startLoadingScreen ["Loading My Mission, please wait..."];

Example 2:
:   startLoadingScreen ["Can't skip loading time...", "MyLoadingRsc"];

Example 3:
:   startLoadingScreen ["Loading My Mission"];
    // code
    <progressLoadingScreen> 0.5;
    // code
    <endLoadingScreen>;

Example 4:
:   // this structure prevents error-prone or lengthy code to miss endLoadingScreen.
    <private> _maxTime [=](a___b) <diag_tickTime> [+](_) 30; // max 30s of loading
    startLoadingScreen ["Loading"];
    <private> _handle [=](a___b) 0 <spawn> {
    // code that may crash or take too long
    };
    <waitUntil> { <uiSleep> .1; <scriptDone> _handle [||](a_or_b) <diag_tickTime> [>](a_greater_b) _maxTime };
    <endLoadingScreen>;

### Additional Information

See also:
:   [endLoadingScreen](endLoadingScreen "endLoadingScreen") [progressLoadingScreen](progressLoadingScreen "progressLoadingScreen") [BIS_fnc_startLoadingScreen](BIS_fnc_startLoadingScreen "BIS fnc startLoadingScreen") [import (Config)](import__Config_ "import (Config)")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=startLoadingScreen&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 21, 2015 - 18:38 (UTC)
:   The default Arma 3 loading screen has no control to display text.

Retrieved from "<https://community.bistudio.com/wiki?title=startLoadingScreen&oldid=369458>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")