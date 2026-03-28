From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   A non-existent [Diary Record](Diary_Record "Diary Record"). To compare non-existent objects use [isNull](isNull "isNull") or [isEqualTo](isEqualTo "isEqualTo"):

    diaryRecordNull [==](a____b) diaryRecordNull; // false
    <isNull> diaryRecordNull; // true
    diaryRecordNull <isEqualTo> diaryRecordNull; // true

    ⓘ

    Before Arma 3 v2.00, [isNull](isNull "isNull") did not work with the diary record type and diaryRecordNull did not exist.

    In order to verify a null record, it is possible to create a variable and compare against it:

    <private> _diaryRecordNull [=](a___b) <objNull> <createDiaryRecord> [];
    <private> _createdRecord [=](a___b) <player> <createDiaryRecord> ["Diary", ["Title", "Description"]];
    <if> (_createdRecord <isEqualTo> _diaryRecordNull) <then> { <hint> "Failed"; };

Groups:
:   [Briefing](offline_stub "Category:Command Group: Briefing")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   diaryRecordNull

Return Value:
:   [Diary Record](Diary_Record "Diary Record")

### Examples

Example 1:
:   <isNull> diaryRecordNull; // true

Example 2:
:   <isNull> (<objNull> <createDiaryRecord> ["Diary", ["Title", "Text"]]); // true - objNull cannot take diary records

Example 3:
:   <str> diaryRecordNull; // "No diary record"

Example 4:
:   <private> _diaryRecord [=](a___b) diaryRecordNull;
    <if> (<damage> <player> [>](a_greater_b) 0.5) <then>
    {
    _diaryRecord [=](a___b) <player> <createDiaryRecord> ["Diary", ["Heal yourself", "Ask a medic"]];
    };
    <if> (<not> <isNull> _diaryRecord) <then> { <hint> "Diary record added."; };

### Additional Information

See also:
:   [objNull](objNull "objNull") [controlNull](controlNull "controlNull") [displayNull](displayNull "displayNull") [grpNull](grpNull "grpNull") [locationNull](locationNull "locationNull") [taskNull](taskNull "taskNull") [teamMemberNull](teamMemberNull "teamMemberNull") [scriptNull](scriptNull "scriptNull") [configNull](configNull "configNull") [typeName](typeName "typeName") [isNull](isNull "isNull")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diaryRecordNull&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diaryRecordNull&oldid=340843>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Briefing](offline_stub "Category:Command Group: Briefing")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")