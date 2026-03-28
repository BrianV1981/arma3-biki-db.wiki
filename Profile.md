From Bohemia Interactive Community

Categories: [Operation Flashpoint: Editing](offline_stub "Category:Operation Flashpoint: Editing")[ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")[Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

All [Real Virtuality](Real_Virtuality "Real Virtuality") games allow you to create multiple profiles. Personal settings like video configuration, campaign progress or controls assigments are saved in profile files.

## Directory

Path varies depending on a [project](offline_stub "Category:Projects"), see following table for specific directories.

Green text means variable based on your local settings.

| Icon | Game | Path | Extension |
| --- | --- | --- | --- |
| [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") | **[Arma: Cold War Assault](Arma__Cold_War_Assault "Arma: Cold War Assault")** | `Arma: CWA directory\Users\ProfileName\` | N/A |
| [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | **[Armed Assault](offline_stub "Category:ArmA: Armed Assault")** | `My Documents\ArmA\ My Documents\ArmA Other Profiles\ProfileName\` | *.ArmAProfile |
| [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | **[Arma 2](offline_stub "Category:Arma 2")** | `My Documents\Arma 2\ My Documents\Arma 2 Other Profiles\ProfileName\` | *.ArmA2Profile |
| [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") | **[Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead")** | *.ArmA2OAProfile |
| [tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") | **[Take On Helicopters](Take_On_Helicopters "Take On Helicopters")** | `My Documents\Take On Helicopters\ My Documents\Take On Helicopters Other Profiles\ProfileName\` | *.TakeOnHProfile |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") | **[Arma 3](offline_stub "Category:Arma 3")** | `My Documents\Arma 3\ My Documents\Arma 3 - Other Profiles\ProfileName\` | *.Arma3Profile |

## Contents

### Files

* **ProfileName.Extension** - file with all basic profile settings. Commonly referred to as a **profile file**.
* **ProfileName.vars.Extension** - file with scripted variables used by scenarios or modules. See [Scripting](#scripting) section below for more details. The file is binarized, which means it is encrypted and cannot be opened as a plain text and saved afterwards. This is to prevent cheating by editing values of certain variables.
* **ProfileName.3den.Extension** - [Eden Editor](offline_stub "Category:Eden Editor") specific settings.
* **UserInfo.cfg** - file with all basic profile settings used in Arma: CWA.

### Folders

* ***Compositions*** - [custom compositions](Eden_Editor__Custom_Composition "Eden Editor: Custom Composition") saved by the editor
* ***Missions*** - scenarios saved by [Eden Editor](offline_stub "Category:Eden Editor")
* ***MPMissions*** - scenarios saved by [Eden Editor](offline_stub "Category:Eden Editor") when it was opened on a server
* ***Saved*** - savegames of scenarios and campaigns. Also contains local versions of subscribed Steam scenarios.
* ***Screenshot*** - folder where pictures are saved by [screenshot](screenshot "screenshot") command. By default limited to 250 MB to prevent abuse, see the command page for description on how to increase the size.
* ***UserSaved*** - savegames of scenarios previewed in the editor.

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

## Scripting

You can save any variable to the profile using [profileNamespace](profileNamespace "profileNamespace") command.
This is used to preserve persistent information like character progress, resources or various mod settings.

<profileNamespace> <setVariable> ["myVariable", 1];

This will save it to namespace, but not yet to the file itself, so restarting would not preserve the variable. To mirror the namespace into the file, call:

<saveProfileNamespace>;

Once set, you can retrieve the variable using:

<private> _myVar [=](a___b) <profileNamespace> <getVariable> "myVariable";

⚠

Do not save large amount of data to the profile: the larger the profile file gets, the slower it loads!

Retrieved from "<https://community.bistudio.com/wiki?title=Profile&oldid=353531>"

[Categories](offline_stub "Special:Categories"):

* [Operation Flashpoint: Editing](offline_stub "Category:Operation Flashpoint: Editing")
* [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")
* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")