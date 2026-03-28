From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns array with all [Diary](Diary "Diary") subjects available to the given person. See [Diary](Diary "Diary") for the explanation on the available subjects and their structure.

Groups:
:   [Briefing](offline_stub "Category:Command Group: Briefing")

### Syntax

Syntax:
:   allDiarySubjects person

Parameters:
:   person: [Object](Object "Object") - unit

Return Value:
:   [Array](Array "Array") with [name, displayName, picture, countRecords, isReadOnly, isSelected]

    * name: [String](String "String") - internal subject reference
    * displayName: [String](String "String") - visible name
    * picture: [String](String "String") - subject icon
    * countRecords: [Number](Number "Number") - number of records in this subject
    * isReadOnly: [Boolean](Boolean "Boolean") - whether or not the records could be added
    * isSelected: [Boolean](Boolean "Boolean") - [true](true "true") if subject is currently selected

### Examples

Example 1:
:   allDiarySubjects <player>;

### Additional Information

See also:
:   [createDiarySubject](createDiarySubject "createDiarySubject") [removeDiarySubject](removeDiarySubject "removeDiarySubject") [diarySubjectExists](diarySubjectExists "diarySubjectExists") [selectDiarySubject](selectDiarySubject "selectDiarySubject") [setDiarySubjectPicture](setDiarySubjectPicture "setDiarySubjectPicture") [allDiaryRecords](allDiaryRecords "allDiaryRecords") [Diary](Diary "Diary")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allDiarySubjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allDiarySubjects&oldid=377670>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Briefing](offline_stub "Category:Command Group: Briefing")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")