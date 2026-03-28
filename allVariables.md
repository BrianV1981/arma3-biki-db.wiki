From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.38") [1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")

Hover & click on the images for description

### Description

Description:
:   Returns a list of all variables from the desired namespace.

Multiplayer:
:   ⚠

    Using [profileNamespace](profileNamespace "profileNamespace") and [uiNamespace](uiNamespace "uiNamespace") with this command has been disabled in multiplayer in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.40") [1.40](offline_stub "Category:Introduced with Arma 3 version 1.40") - see [Changelog](https://forums.bohemia.net/forums/topic/140837-development-branch-changelog/?do=findComment&comment=2869646).

Groups:
:   [Namespaces](offline_stub "Category:Command Group: Namespaces")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   allVariables namespace

Parameters:
:   namespace: [Namespace](Namespace "Namespace"), [Object](Object "Object"), [Group](Group "Group"), [Task](Task "Task"), [Location](Location "Location"), [Team Member](Team_Member "Team Member"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") [Control](Control "Control"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") [Display](Display "Display")

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - array of variable names. All names are in lower case (see [toLower](toLower "toLower"))

### Examples

Example 1:
:   _allVarsUINamespace [=](a___b) allVariables <uiNamespace>;

Example 2:
:   _allVarsTrigger [=](a___b) allVariables trigger1;

### Additional Information

See also:
:   [allControls](allControls "allControls") [allDisplays](allDisplays "allDisplays") [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [allDeadMen](allDeadMen "allDeadMen")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allVariables&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[longbow](offline_stub "User:Longbow") - [c](offline_stub "Special:Contributions/longbow")
:   Posted on Oct 01, 2016 - 23:54 (UTC)
:   One still can use allVariables in Multiplayer against [profileNamespace](profileNamespace "profileNamespace") and [uiNamespace](uiNamespace "uiNamespace") using config parser. In [Description.ext](Description.ext "Description.ext")

    _EXEC(someVar [=](a___b) allVariables <profileNamespace>)

    in code

    _allProfileVars [=](a___b) <parsingNamespace> <getVariable> "someVar"

    but this list will be valid only at the moment of config parsing.

Retrieved from "<https://community.bistudio.com/wiki?title=allVariables&oldid=338534>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")