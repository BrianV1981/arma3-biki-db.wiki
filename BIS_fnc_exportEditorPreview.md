From Bohemia Interactive Community

(Redirected from [BIS fnc exportEditorPreview](index "BIS fnc exportEditorPreview"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")

Hover & click on the images for description

### Description

Description:
:   Export screenshots of objects for [Eden Editor](offline_stub "Category:Eden Editor") and Community Wiki to <Arma 3 Profile>\Screenshots\EditorPreviews directory. See [Arma 3 assets](offline_stub "Category:Arma 3: Assets").

    ⓘ

    The file is saved into *Screenshots* folder in the [Profile](Profile "Profile") directory. The folder is by default limited to 250 MB to prevent abuse.  

    To increase the limit, add the following line at the end of the profile file:

    ```
    maxScreenShotFolderSizeMB = 2000; // size in MB
    ```

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [duration, type, sides, mods, addons, classes] spawn BIS_fnc_exportEditorPreviews

Parameters:
:   duration: [Number](Number "Number") - (Optional, default 1) duration in seconds for which an objects remains on the screen before its screen is captured
:   type: [String](String "String") - (Optional, default "all") can be one of:

    * "vehicles" - only characters and vehicles will be used
    * "props" - only props will be used
    * "all" - all objects will be used
:   sides: [Array](Array "Array") of [Sides](Side "Side") - (Optional, default all sides) list of sides. Only objects of these sides will be used
:   mods: [Array](Array "Array") of [String](String "String") - (Optional, default all mods) list of CfgMods classes. External mods should be prefixed with "@". Only objects belonging to these mods will be used
:   addons: [Array](Array "Array") of [String](String "String") - (Optional, default all addons) list of CfgPatches classes. Only objects belonging to these addons will be used
:   classes: [Array](Array "Array") of [String](String "String") - (Optional, default all classes) list of CfgVehicles classes. Only these objects will be used

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // All objects
    [] <spawn> BIS_fnc_exportEditorPreviews;

Example 2:
:   // All characters and vehicles. Capturing delay will be 0.5 seconds
    [0.5, "vehicles"] <spawn> BIS_fnc_exportEditorPreviews;

Example 3:
:   // BLUFOR characters and vehicles
    [<nil>, "vehicles", [<west>]] <spawn> BIS_fnc_exportEditorPreviews;

Example 4:
:   // Props in Karts DLC
    [<nil>, "props", [], ["kart"]] <spawn> BIS_fnc_exportEditorPreviews;

Example 5:
:   // All objects in specified addons
    [<nil>, "all", [], [], ["A3_Armor_F_Slammer", "A3_Air_F_Heli_Heli_Transport_03"]] <spawn> BIS_fnc_exportEditorPreviews;

Example 6:
:   // BLUFOR characters and vehicles in Marksmen DLC
    [<nil>, "vehicles", [<west>], ["mark"]] <spawn> BIS_fnc_exportEditorPreviews;

Example 7:
:   // Only the B_Soldier_F
    [<nil>, "all", [], [], [], ["B_Soldier_F"]] <spawn> BIS_fnc_exportEditorPreviews;

Example 8:
:   // Props in CBA
    [<nil>, "props", [], ["@cba_a3"]] <spawn> BIS_fnc_exportEditorPreviews;

### Additional Information

See also:
:   [screenshot](screenshot "screenshot") [Configuring Asset Previews](Eden_Editor__Configuring_Asset_Previews "Eden Editor: Configuring Asset Previews")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportEditorPreviews&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportEditorPreviews&oldid=370758>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")