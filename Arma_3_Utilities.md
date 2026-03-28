(Redirected from [Arma 3 Utilities](index "Arma 3 Utilities"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[![Utilities.jpg](_wikidata_images_thumb_3_32_Utilities.jpg_500px-Utilities.jpg)](offline_stub)

[![Arma 3 logo black.png](_wikidata_images_thumb_8_80_Arma_3_logo_black.png_30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
In order to access the Utilities list, type utils in [debug console](Arma_3__Debug_Console "Arma 3: Debug Console") and click on LOCAL EXEC or execute <execVM> "A3\Functions_F\Debug\Utilities\lib\index.sqf".

ⓘ

To find out how to access a tool directly, see description of the tools below.

[![](_wikidata_images_thumb_6_6e_CfgDisabledCommands.jpg_500px-CfgDisabledCommands.jpg)](offline_stub)

[CfgDisabledCommands](CfgDisabledCommands "CfgDisabledCommands") Template Generator

## CfgDisabledCommands Template Generator

Auto-generates template to be used with [CfgDisabledCommands](CfgDisabledCommands "CfgDisabledCommands").

|  |  |
| --- | --- |
| Shortcut: | utils 1 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_cfgDisabledCommands.sqf" |

[![](_wikidata_images_thumb_2_26_PrintConfig.jpg_500px-PrintConfig.jpg)](offline_stub)

Print Config

## Print Config

Prepares formatted config. There is a limit on how much of the config information can be retrieved and is limited by the [Array](Array "Array") maximum capacity.

|  |  |
| --- | --- |
| Shortcut: | utils 2 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_printConfig.sqf" |

[![](_wikidata_images_thumb_a_ae_MoonPhases.jpg_500px-MoonPhases.jpg)](offline_stub)

Moon Phases Tool

## Moon Phases

Finds moon phases throughout given year. The longer the bar the brighter the night.

|  |  |
| --- | --- |
| Shortcut: | utils 3 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_moonPhases.sqf" |

[![](_wikidata_images_thumb_d_d5_Jukebox.jpg_500px-Jukebox.jpg)](offline_stub)

Jukebox

## Jukebox

Plays music from CfgMusic. One can navigate through the track by dragging the progress bar left or right and pause/resume by clicking again on the song in the list. The track information for played track in window shows the actual track duration, while the track duration in the list comes from config and could be inaccurate.

|  |  |
| --- | --- |
| Shortcut: | utils 4 |
| Script: | <execVM> "A3\Functions_F\Debug\Utilities\utility_jukebox.sqf" |

[![](_wikidata_images_thumb_3_33_ScriptCommands.jpg_500px-ScriptCommands.jpg)](offline_stub)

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

[![](_wikidata_images_thumb_d_d7_template.jpg_500px-template.jpg)](offline_stub)

Notepad++ language highlight template export

[![Arma 3 logo black.png](_wikidata_images_thumb_8_80_Arma_3_logo_black.png_30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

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

* [![Light mode syntax highlight example](_wikidata_images_thumb_e_e8_NPP_light.jpg_562px-NPP_light.jpg)](offline_stub "Light mode syntax highlight example")

  Light mode syntax highlight example
* [![Dark mode syntax highlight example](_wikidata_images_thumb_b_bb_NPP_dark.jpg_616px-NPP_dark.jpg)](offline_stub "Dark mode syntax highlight example")

  Dark mode syntax highlight example

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Utilities&oldid=376210>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")