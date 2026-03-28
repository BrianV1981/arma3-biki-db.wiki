From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the global namespace attached to the active user profile. Use [setVariable](setVariable "setVariable") and [getVariable](getVariable "getVariable") to save and load data to and from this [Namespace](Namespace "Namespace"). A variable can be deleted by setting its value to [nil](nil "nil"). By default the variables set in this namespace will exist while the game is running, and variables are saved persistently when the game is closed. Saving can also be forced by using [saveProfileNamespace](saveProfileNamespace "saveProfileNamespace") to prevent data loss on e.g game crash.  
    The variables are stored next to the user profile in a file named myUsername.vars.GAMENAME.

Groups:
:   [Namespaces](offline_stub "Category:Command Group: Namespaces")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   profileNamespace

Return Value:
:   [Namespace](Namespace "Namespace")

### Examples

Example 1:
:   profileNamespace <setVariable> ["TAG_kills", 10000];
    // somewhere else in the code
    _kills [=](a___b) profileNamespace <getVariable> ["TAG_kills", 0];

### Additional Information

See also:
:   [saveProfileNamespace](saveProfileNamespace "saveProfileNamespace") [missionNamespace](missionNamespace "missionNamespace") [uiNamespace](uiNamespace "uiNamespace") [parsingNamespace](parsingNamespace "parsingNamespace") [currentNamespace](currentNamespace "currentNamespace") [localNamespace](localNamespace "localNamespace") [allVariables](allVariables "allVariables") [with](with "with") [Forward Compatibility](ArmA__Editing#Forward_Compatibility "ArmA: Editing")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=profileNamespace&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Joris](offline_stub "User:Joris") - [c](offline_stub "Special:Contributions/Joris")
:   Posted on Nov 25, 2011 - 17:33 (UTC)
:   The variables are loaded when the user profile is loaded or changed.

Retrieved from "<https://community.bistudio.com/wiki?title=profileNamespace&oldid=369330>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")