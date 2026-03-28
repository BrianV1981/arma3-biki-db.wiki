From Bohemia Interactive Community

(Redirected from [Arma 3 Utilities](index "Arma 3 Utilities"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[![Utilities.jpg](/wikidata/images/thumb/3/32/Utilities.jpg/500px-Utilities.jpg)](offline_stub)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
In order to access the Utilities list, type utils in [debug console](Arma_3__Debug_Console "Arma 3: Debug Console") and click on LOCAL EXEC or execute <execVM> "A3\Functions_F\Debug\Utilities\lib\index.sqf".

ⓘ

To find out how to access a tool directly, see description of the tools below.

[![](/wikidata/images/thumb/6/6e/CfgDisabledCommands.jpg/500px-CfgDisabledCommands.jpg)](offline_stub)

[CfgDisabledCommands](CfgDisabledCommands "CfgDisabledCommands") Template Generator

## CfgDisabledCommands Template Generator

Auto-generates template to be used with [CfgDisabledCommands](CfgDisabledCommands "CfgDisabledCommands").

|  |  |
| --- | --- |
| Shortcut: | utils 1 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_cfgDisabledCommands.sqf" |

[![](/wikidata/images/thumb/2/26/PrintConfig.jpg/500px-PrintConfig.jpg)](offline_stub)

Print Config

## Print Config

Prepares formatted config. There is a limit on how much of the config information can be retrieved and is limited by the [Array](Array "Array") maximum capacity.

|  |  |
| --- | --- |
| Shortcut: | utils 2 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_printConfig.sqf" |

[![](/wikidata/images/thumb/a/ae/MoonPhases.jpg/500px-MoonPhases.jpg)](offline_stub)

Moon Phases Tool

## Moon Phases

Finds moon phases throughout given year. The longer the bar the brighter the night.

|  |  |
| --- | --- |
| Shortcut: | utils 3 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_moonPhases.sqf" |

[![](/wikidata/images/thumb/d/d5/Jukebox.jpg/500px-Jukebox.jpg)](offline_stub)

Jukebox

## Jukebox

Plays music from CfgMusic. One can navigate through the track by dragging the progress bar left or right and pause/resume by clicking again on the song in the list. The track information for played track in window shows the actual track duration, while the track duration in the list comes from config and could be inaccurate.

|  |  |
| --- | --- |
| Shortcut: | utils 4 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_jukebox.sqf" |

[![](/wikidata/images/thumb/3/33/ScriptCommands.jpg/500px-ScriptCommands.jpg)](offline_stub)

Script Commands

## Script Commands

Lists all available script commands and their arguments.

|  |  |
| --- | --- |
| Shortcut: | utils 5 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_scriptCommands.sqf" |

Limited modifiers can be used with search:

|  |  |  |
| --- | --- | --- |
| ``` "<word>" ``` | Searches for exact word, for example: | ``` "addmagazine" ``` |
| ``` * ``` | Replaces asterisk with anything, for example: | ``` add*global ``` |
| ``` - ``` | Ignores given word, for example: | ``` addMagazine-cargo ``` |

[![](/wikidata/images/thumb/d/d7/template.jpg/500px-template.jpg)](offline_stub)

Notepad++ language highlight template export

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Notepad++ Export

All script commands can be exported in Notepad++ syntax highlight template format (light and dark).

Follow the instructions on the export page, here is a short transcript:

1. Copy this content to clipboard with `Ctrl` + `A`/`Ctrl` + `C`
2. Open Notepad++ and open a new file
3. Paste the copied content into the new file with `Ctrl` + `V`
4. Save the file as arma3sqf.xml
5. Open Notepad++ template directory via Notepad++ menu: Language → User Defined Language → Open User Defined Language folder...
6. Move arma3sqf.xml in this directory and restart Notepad++
7. From the Language menu, select:
   * ARMA 3 SQF (Default) - for Default style
   * ARMA 3 SQF (DarkModeDefault) - for DarkModeDefault style

The style can be chosen in: Settings → Style Configurator...

* [![Light mode syntax highlight example](/wikidata/images/thumb/e/e8/NPP_light.jpg/562px-NPP_light.jpg)](offline_stub "Light mode syntax highlight example")

  Light mode syntax highlight example
* [![Dark mode syntax highlight example](/wikidata/images/thumb/b/bb/NPP_dark.jpg/616px-NPP_dark.jpg)](offline_stub "Dark mode syntax highlight example")

  Dark mode syntax highlight example

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Utilities&oldid=376210>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")