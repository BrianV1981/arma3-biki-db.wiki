From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Performs given [Eden Editor action](Eden_Editor__Actions "Eden Editor: Actions").

    ⚠

    Prior to [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") it was possible to use this command outside of [Eden Editor](offline_stub "Category:Eden Editor").  
    For example do3DENAction "MissionSave"; would wipe the [mission.sqm](mission.sqm "mission.sqm") without a way to restore it when executed accidentally during preview.

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   do3DENAction action

Parameters:
:   action: [String](String "String") - see [Eden Editor: Actions](Eden_Editor__Actions "Eden Editor: Actions")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   do3DENAction [action, argument]

Parameters:
:   action: [String](String "String") - see [Eden Editor: Actions](Eden_Editor__Actions "Eden Editor: Actions")
:   argument: [Anything](Anything "Anything") - depends on the used [action](Eden_Editor__Actions "Eden Editor: Actions")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   do3DENAction "MissionSave";

Example 2:
:   // Since 2.22
    <private> _par [=](a___b) <createHashMap>;
    _par <set> ["name", "testfile"];
    _par <set> ["folder", "subfolder"];
    _par <set> ["content", "R3voing"];
    do3DENAction ["CreateTextFile", _par];

### Additional Information

See also:
:   [get3DENActionState](get3DENActionState "get3DENActionState")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=do3DENAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=do3DENAction&oldid=378238>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")