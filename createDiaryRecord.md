From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a [Diary](Diary "Diary") entry. Supported tags and their parameters: Show text

    | Tag | Options | Example |
    | --- | --- | --- |
    | img | * *image*: [String](String "String") - path to image. When present, any element with it will be displayed as image. * *width*: [Number](Number "Number") - image width in pixels. * *height*: [Number](Number "Number") - image height in pixels. * [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") *title*: [String](String "String") - tooltip to show on mouse over image * [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") *src*: [String](String "String") - alternative to 'image'   [Arma 3](offline_stub "Arma 3")  Maximum width supported seems to be **370** pixels as a wider image will be cut off. Height should be calculated with the aspect ratio of the image. height = 370; ratio = 16/9; height = width / ratio; | ``` <img image="picture.paa" width="128" height="64" /> ```  Since Arma 3 v2.10:  ``` <img src="picture.paa" width="128" height="64" title="this is an image" /> ``` |
    | font | * *color*: [String](String "String") - [HTML color](https://en.wikipedia.org/wiki/HTML_color) in format #aarrggbb or #rrggbb * *size*: [Number](Number "Number") - font height in pixels (default: 14) * *face*: [String](String "String") - font type (see [Fonts](FXY_File_Format#Available_Fonts "FXY File Format")) | ``` <font color="#FF00FF" size="16" face="LucidaConsoleB">Hello there</font> ``` |
    | br | N/A | ``` Line 1<br />Line 2 ``` |
    | marker | * *name*: [String](String "String") - marker name | ``` <marker name="respawn_west">Respawn point</marker> ``` |
    | execute | * *expression*: [String](String "String") - executed code | ``` <execute expression="player setDamage 1">Die!</execute> ``` |
    | executeClose | * *expression*: [String](String "String") - executed code, diary is closed afterwards | ``` <executeClose expression="player setDamage 1">Die and close</executeClose> ``` |
    | [log](createDiaryLink "createDiaryLink") | * *subject*: [String](String "String") - [subject](createDiarySubject "createDiarySubject") name. * *record*: [String](String "String") - record ID (e.g. "Record6" or "Unit1059524") | ``` <log subject="Hello">Get to the "Hello" subject</log> ```  ``` <log subject="Hello" record="Record0">Go to the first record added to "Hello"</log> ``` |
    | gear | * *unit*: [Number](Number "Number") - unit ID | ``` <gear unit="123456">Open unit 123456's gear</gear> ``` |
    | teamSwitch | * *unit*: [Number](Number "Number") - unit ID | ``` <teamSwitch unit="123456">Switch to unit 123456</teamSwitch> ``` |
    | kick | * *id*: [Number](Number "Number") - unit ID | ``` <kick unit="123456">Kick player unit 123456</kick> ``` |
    | ban | * *id*: [Number](Number "Number") - unit ID | ``` <ban unit="123456">ban player unit 123456</ban> ``` |
    | mute | * *id*: [Number](Number "Number") - unit ID | ``` <mute unit="123456">mute player unit 123456</mute> ``` |
    | voteadmin | * *id*: [Number](Number "Number") - unit ID | ``` <voteadmin unit="123456">vote admin unit 123456</voteadmin> ``` |
    | votekick | * *id*: [Number](Number "Number") - unit ID | ``` <votekick unit="123456">vote kick player unit 123456</votekick> ``` |
    | currentTask | * *id*: [Number](Number "Number") - task ID * *action*: [String](String "String") - 'n' or 's' (select) | ``` <currentTask id="my_task">get to my_task task</currentTask> ``` |

    [↑ Back to spoiler's top](#bikisp69c1451667145)

    ⓘ

    If the createDiaryRecord command fails, it returns a null record.

    Before Arma 3 v2.00, [isNull](isNull "isNull") did not work with the diary record type and [diaryRecordNull](diaryRecordNull "diaryRecordNull") did not exist.
    In order to verify a null record, it is possible to create a variable and compare against it:

    <private> _recordNull [=](a___b) <objNull> createDiaryRecord [];
    <private> _createdRecord [=](a___b) <player> createDiaryRecord ["Diary", ["Title", "Description"]];
    <if> (_createdRecord <isEqualTo> _recordNull) <then> { <hint> "Failed"; };

Groups:
:   [Briefing](offline_stub "Category:Command Group: Briefing")

### Syntax

Syntax:
:   player createDiaryRecord [subject, textInfo, task, taskState, showTitle]

Parameters:
:   player: [Object](Object "Object")
:   subject: [String](String "String")
:   textInfo: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - can be:

    * [String](String "String") - the record's content - its title will be empty
    * [Array](Array "Array") of [Strings](String "String") - format [title, text, icon]:
      + title: [String](String "String")
      + text: [String](String "String")
      + [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") icon: [String](String "String") - (Optional) icon to show next to the title
:   task: [Task](Task "Task") - (Optional, default [taskNull](taskNull "taskNull"))
:   taskState: [String](String "String") - (Optional, default "NONE") changes the state of the given task. Can be one of:

    * "NONE"
    * "CREATED"
    * "ASSIGNED"
    * "SUCCEEDED"
    * "FAILED"
    * "CANCELED"

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
:   showTitle: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) whether or not to show title in the description section as well

Return Value:
:   [Diary Record](Diary_Record "Diary Record")

### Examples

Example 1:
:   <player> createDiaryRecord ["Diary", ["Intel", "Enemy base is on grid <marker name='enemyBase'>161170</marker>"]];

Example 2:
:   <player> createDiaryRecord ["Diary", "Information gathered.<br /><img image='wellDone_ca.paa' />"];

Example 3:
:   <player> createDiaryRecord ["Diary", ["Title", "Description"], <taskNull>, "", <false>];

Example 4:
:   <player> createDiaryRecord [
    "Diary",
    ["Font tag", "<font color='#7FFF00' size='30' face='TahomaB'>This will changed text size, colour and font</font>"],
    <taskNull>,
    "",
    <false>
    ];

Example 5:
:   <player> createDiaryRecord [
    "Diary",
    ["Image", "<img image='\A3\Ui_F_Curator\Data\Logos\arma3_curator_artwork.jpg' width='500' height='800' />"],
    <taskNull>,
    "",
    <false>
    ];

Example 6:
:   <player> createDiaryRecord ["Diary", ["Linebreak", "Line1<br />Line2<br /><br />Line4"], <taskNull>, "", <false>];

Example 7:
:   <player> createDiaryRecord ["Diary", ["Execute","<execute expression='hint ""Some code"";'>Some text</execute>"], <taskNull>, "", <false>];

Example 8:
:   <player> createDiaryRecord ["Diary", ["ExecuteClose", "<executeClose expression=""hint 'Diary closed';"">Close Diary</executeClose>"], <taskNull>, "", <false>];

### Additional Information

See also:
:   [allDiaryRecords](allDiaryRecords "allDiaryRecords") [processDiaryLink](processDiaryLink "processDiaryLink") [createDiaryLink](createDiaryLink "createDiaryLink") [createDiarySubject](createDiarySubject "createDiarySubject") [diarySubjectExists](diarySubjectExists "diarySubjectExists") [setDiaryRecordText](setDiaryRecordText "setDiaryRecordText") [removeDiaryRecord](removeDiaryRecord "removeDiaryRecord")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createDiaryRecord&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Mar 24, 2017 - 20:11 (UTC)
:   When adding multiple diary records, be aware that they appear in reverse order. ie the first one you add will appear last and the last one you add will be first.

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jun 22, 2019 - 16:28 (UTC)
:   It seems that the **task** parameter has no effect in Arma 3 because the task entry in the briefing menu is created when the task itself was created.

[Honger](offline_stub "User:Honger") - [c](offline_stub "Special:Contributions/Honger")
:   Posted on Oct 18, 2022 - 17:51 (UTC)
:   <log>, as <createDiaryLink>, requires declaring **both** subject and ID of the record belonging to said subject. Otherwise generated text will not be clickable or might open a non-existing record (behaviour similar to clicking on map when viewing Diary).

Retrieved from "<https://community.bistudio.com/wiki?title=createDiaryRecord&oldid=370359>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Briefing](offline_stub "Category:Command Group: Briefing")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")