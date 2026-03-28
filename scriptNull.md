From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

Hover & click on the images for description

### Description

Description:
:   A non-existing or [completed](scriptDone "scriptDone") [Script Handle](Script_Handle "Script Handle"). To compare non-existent scripts use [isNull](isNull "isNull") or [isEqualTo](isEqualTo "isEqualTo"):

    scriptNull [==](a____b) scriptNull; // ERROR! == cannot be used with script object
    <isNull> scriptNull; // true
    scriptNull <isEqualTo> scriptNull; // true

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   scriptNull

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - NULL script

### Examples

Example 1:
:   Wait until previous script is finished before starting a new one:

    0 <spawn>
    {
    _script [=](a___b) scriptNull;
    <for> "_i" <from> 1 <to> 10 <do>
    {
    <waitUntil> { <isNull> _script };
    _script [=](a___b) _i <spawn>
    {
    <hint> <format> ["script %1 started", [_this](Magic_Variables#this)];
    <sleep> 1;
    <hint> <format> ["script %1 finished", [_this](Magic_Variables#this)];
    <sleep> 0.2;
    };
    };
    };

Example 2:
:   <if> (<scriptDone> (_obj <getVariable> ["TAG_objScript", scriptNull])) <then>
    {
    _scriptHandle [=](a___b) _obj <spawn> { <waitUntil> { <damage> [_this](Magic_Variables#this) [>](a_greater_b) 0.9 }; <hint> "Critical Damage!"; };
    _obj <setVariable> ["TAG_objScript", _scriptHandle];
    };

Example 3:
:   <str> scriptNull; // <NULL-script>

### Additional Information

See also:
:   [controlNull](controlNull "controlNull") [displayNull](displayNull "displayNull") [grpNull](grpNull "grpNull") [locationNull](locationNull "locationNull") [objNull](objNull "objNull") [taskNull](taskNull "taskNull") [teamMemberNull](teamMemberNull "teamMemberNull") [configNull](configNull "configNull") [typeName](typeName "typeName") [isNull](isNull "isNull") [scriptDone](scriptDone "scriptDone") [spawn](spawn "spawn") [execVM](execVM "execVM")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=scriptNull&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=scriptNull&oldid=363804>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")