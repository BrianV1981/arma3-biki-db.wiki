From Bohemia Interactive Community

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

The Functions Viewer allows you to view all functions, modded or default that are defined in CfgFunctions.

[![](/wikidata/images/thumb/a/ad/A3_FunctionViewer_Overview.png/300px-A3_FunctionViewer_Overview.png)](offline_stub)

The Functions Viewer UI in Arma 3.

## Access

The Functions Viewer can be opened via

* the [Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console")
* executing [] <spawn> <BIS_fnc_help>
* the [Eden Editor](offline_stub "Category:Eden Editor") [Menu Bar](Eden_Editor__Menu_Bar "Eden Editor: Menu Bar")

## Interface

### Config Source Combobox

Choose which config file should be used, can be:

* [campaignConfigFile](campaignConfigFile "campaignConfigFile")
* [missionConfigFile](missionConfigFile "missionConfigFile")
* [configFile](configFile "configFile")

### TAG Combobox

Select the TAG the function uses. The TAG usually indicates for which project, mod or addon a function was created for.
To learn more visit [Functions Library](Arma_3__Functions_Library#Adding_a_Function "Arma 3: Functions Library").

### Category Combobox

Select the category of the function. Categories can for example be: Actions, Math or Modules.
To learn more visit [Functions Library](Arma_3__Functions_Library#Adding_a_Function "Arma 3: Functions Library").

### Functions List

The functions list contains all functions of given TAG and category and is sorted alphabetically.

### Name Text Field

Shows the name of the function. It can be selected and copied.

### Path Text Field

Shows the path to the original function file.

### Code Text Field

This area will show the code of the function and can be scrolled left and right or up and down.
Most functions have a function header at the top of the code that shows useful information about the function, its parameters and return values.

### Recompile All Button

Pressing that button will recompile all functions. However, this button is only activated in Eden Editor or if function recompiling is [allowed](Description.ext#allowFunctionsRecompile "Description.ext") in [Description.ext](Description.ext "Description.ext").

### Recompile Selected Button

Pressing this button will recompile the selected function.

### Close Button

Closes the Functions Viewer.

## Shortcuts

The config viewer supports a very basic search functionality. If you focus either the classes list or the attributes list and start typing it will search for a match in the given list.

| Key | Effect |
| --- | --- |
| `Esc` | Closes the Functions Viewer |

### Functions List

| Key | Effect |
| --- | --- |
| `A..Z` | Quickly browse through the functions |
| `Ctrl` + `C` | Copy function name of selected function to the clipboard |

### Code Field

| Key | Effect |
| --- | --- |
| `Ctrl` + `A` | Selects all code |
| `Ctrl` + `C` | Copy selected code to clipboard |

## Alternative Tools

Listed here are some mods which improve the Functions Viewer. If you created one you can add it to the list too.

* [**Advanced Developer Tools** by Leopard20](https://steamcommunity.com/sharedfiles/filedetails/?id=2369477168)
* [**Extended Function Viewer** by Connor](https://steamcommunity.com/sharedfiles/filedetails/?id=1862880106)
* [**3den Enhanced** by R3vo](https://steamcommunity.com/sharedfiles/filedetails/?id=623475643)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Functions_Viewer&oldid=342171>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")