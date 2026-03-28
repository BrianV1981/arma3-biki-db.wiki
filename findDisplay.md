From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Finds a display by its IDD which can either be defined in [missionConfigFile](missionConfigFile "missionConfigFile") ([description.ext](Description.ext "Description.ext")) or [configFile](configFile "configFile") ([config.cpp](config.cpp "config.cpp")) or by its [UI On Texture](Procedural_Textures#UI_On_Texture "Procedural Textures")'s unique name (see [displayUniqueName](displayUniqueName "displayUniqueName")).  
    If the specified display cannot be found, [displayNull](displayNull "displayNull") is returned.

    ⚠

    Dedicated servers and [headless clients](Arma_3__Headless_Client "Arma 3: Headless Client") do not have a primary display (e.g findDisplay 46 will return [displayNull](displayNull "displayNull")).  
    Detect both with the [hasInterface](hasInterface "hasInterface") command.

    ⓘ

    For a list of (almost) all Arma 3's IDDs, see [Arma 3: IDD List](Arma_3__IDD_List "Arma 3: IDD List").

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   findDisplay idd

Parameters:
:   idd: [Number](Number "Number")

Return Value:
:   [Display](Display "Display")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

### Alternative Syntax

Syntax:
:   findDisplay displayName

Parameters:
:   displayName: [String](String "String")

Return Value:
:   [Display](Display "Display")

### Examples

Example 1:
:   0 <spawn>
    {
    <waitUntil> { [!](__a)<isNull> findDisplay 46 };
    <hint> "Mission Display is now available!";
    };

Example 2:
:   _display [=](a___b) findDisplay 1;

Example 3:
:   <private> _display [=](a___b) findDisplay "RscDisplayRenderTest";

### Additional Information

See also:
:   [allDisplays](allDisplays "allDisplays") [displayCtrl](displayCtrl "displayCtrl") [createDisplay](createDisplay "createDisplay") [createDialog](createDialog "createDialog") [dialog](dialog "dialog") [displayNull](displayNull "displayNull") [controlNull](controlNull "controlNull") [isNull](isNull "isNull") [createDisplay](createDisplay "createDisplay") [ctrlCreate](ctrlCreate "ctrlCreate") [displayParent](displayParent "displayParent") [displayUniqueName](displayUniqueName "displayUniqueName")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=findDisplay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jul 07, 2019 - 12:20 (UTC)
:   Common IDDs:

    * 46: Mission display
    * 312: Zeus display
    * 49: Pause menu
    * 602: Inventory
    * 24: Chat box
    * 300: Weapon state
    * 12: Map
    * 160: UAV Terminal

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Jun 15, 2009 - 19:10 (UTC)
:   findDisplay does *not* find displays defined under RscTitles (even when they are visible).  
    To access those types of displays, either assign the resource to a global variable, or pass its [this](Magic_Variables#this_2 "Magic Variables") value to a script, during the onLoad event:
    e.g.

    ```
    class RscTitles
    {
    	class MyRsc
    	{
    		onLoad = "myDisplay = (_this select 0)";
    		// or
    		// onLoad = "_this execVM 'myDialog.sqf'";
    		// ...
    	};
    };
    ```

    You can then use the stored value as you would for regular dialogs:

    (myDisplay <displayCtrl> 1111) <ctrlSetText> "hello there");

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on Jun 25, 2017 - 09:32 (UTC)
:   I have tested the behavior of this command and I found out that findDisplay appears to only return the display AFTER any [onLoad](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") event handler of that display is done.  
    Meaning: using findDisplay inside the code of an onLoad event handler is useless.

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Aug 14, 2017 - 12:22 (UTC)
:   There are some specific cases, where findDisplay will not be able to find an existing display. Here's the cases and how to act on them:  

    ```
    // Your display has IDD= -1.
    class RscDisplayNew
    {
    	idd = -1;
    	scriptName = "RscDisplayNew";
    	// ...
    };
    ```

    ```
    // Your display doesn't have IDD
    class RscDisplayNew
    {
    	scriptName = "RscDisplayNew";
    	// ...
    };
    ```

    ```
    // Your display doesn't have scriptname with IDD = -1
    class RscDisplayNew
    {
    	idd = -1;
    	// ...
    };
    ```

    ```
    // Your display doesn't have scriptname, neither IDD
    class RscDisplayNew
    {
    	// ...
    };
    ```

    1. You actually can find a -1 display, but this means finding a display with this IDD might be a problem, when there are a few displays marked as -1.So as you can see, theres an entry called **scriptName**. You can get a reference to this display by using [uiNamespace](uiNamespace "uiNamespace"):

       (<uiNamespace> <getVariable> "RscDisplayNew")

       **NOTE**: Variables are overwritten with a reference of the last declared display under the same scriptName entry. Take a look at case 3 for solution.
    2. Displays without IDDs can actually exist. They can be manipulated only in a way described in the first case using [uiNamespace](uiNamespace "uiNamespace").
    3. You can really have this display seeking it manually in a [allDisplays](allDisplays "allDisplays") return. This is experimental, but working option.
    4. You will have a problem finding this display, since this display doesn't exist even in [allDisplays](allDisplays "allDisplays")(?) return. Behaviour unknown.

[AVespade](offline_stub "User:AVespade") - [c](offline_stub "Special:Contributions/AVespade")
:   Posted on May 07, 2023 - 02:55 (UTC)
:   Since findDisplay is case-sensitive, and any [UI On Texture](Procedural_Textures#UI_On_Texture "Procedural Textures") unique names defined inside a p3d file will always be forced to lowercase, the unique name you search for with findDisplay will need to be lowercase.

    <private> _display [=](a___b) findDisplay "rscdisplayrendertest";

    Use of [toLower](toLower "toLower") may be useful to improve legibility or flow, especially in cases where a UI On Texture's unique name is the same as the class name.

    <private> _display [=](a___b) findDisplay (<toLower> "RscDisplayRenderTest");

Retrieved from "<https://community.bistudio.com/wiki?title=findDisplay&oldid=369048>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")