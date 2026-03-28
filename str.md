From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts any value into a string, depending on its type. If an [Object](Object "Object") has a [vehicleVarName](vehicleVarName "vehicleVarName"), it is returned (see [Example 4](#Example_4)).

Problems:
:   Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64") this command did not escape a [String](String "String")'s double quotes "" properly.

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   str value

Parameters:
:   value: [Anything](Anything "Anything")

Return Value:
:   [String](String "String") - if *value* is a [String](String "String"), double quotes "" will surround it (see [Example 3](#Example_3))

### Examples

Example 1:
:   _s [=](a___b) str (5 [+](_) 2); // The value of _s is the string "7"

Example 2:
:   a [=](a___b) [];
    ac [=](a___b) 0;
    <while> { ac [<](a_less_b) 5 } <do>
    {
    ac [=](a___b) <count> a;
    a <set> [ac, <format> ["Index %1", ac]];
    };
    <hintSilent> str a; // hints all of ["Index 0","Index 1","Index 2","Index 3","Index 4"] including brackets, quotes and commas

Example 3:
:   str [0, 0, 0] [==](a____b) "[0, 0, 0]"; // false
    str [0, 0, 0] [==](a____b) "[0,0,0]"; // true
    str "a"; // """a"""
    <count> str "a"; // 3
    str <text> "a"; // "a"
    <count> str <text> "a"; // 1

Example 4:
:   str <objNull>; // "<NULL-object>"
    str <player>; // e.g "B Alpha 1-1:1 (PlayerName)"
    <player> <setVehicleVarName> "PlayerUnit";
    str <player>; // "PlayerUnit"

### Additional Information

See also:
:   [toArray](toArray "toArray") [toString](toString "toString") [isText](isText "isText") [select](select "select") [count](count "count") [find](find "find") [endl](endl "endl") [format](format "format") [formatText](formatText "formatText")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=str&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sbsmac](offline_stub "User:Sbsmac") - [c](offline_stub "Special:Contributions/Sbsmac")
:   Posted on Sep 29, 2009 - 20:17 (UTC)
:   When applied to a unit, this returns the variable name that was assigned to the unit in the editor (see also [vehicleVarName](vehicleVarName "vehicleVarName")).
    For example, if you have created a playable unit with the name 'thePlayer' then you can use 'str player' to return "thePlayer".

Retrieved from "<https://community.bistudio.com/wiki?title=str&oldid=347635>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")