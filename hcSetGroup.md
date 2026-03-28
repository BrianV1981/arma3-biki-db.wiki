From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Add group to unit's [high command](High_Command "High Command") bar.

    ⓘ

    The previous HC leader should be [removed](hcRemoveGroup "hcRemoveGroup") before adding the new one (see **[Example 3](#Example_3)**).

Groups:
:   [High Command](offline_stub "Category:Command Group: High Command")

### Syntax

Syntax:
:   unit hcSetGroup [group, groupName, team]

Parameters:
:   unit: [Object](Object "Object") - the leader
:   group: [Group](Group "Group")
:   groupName: [String](String "String") - (Optional)
:   team: [String](String "String") - (Optional, default "teamMain") can be one of:

    * "teamMain"
    * "teamRed"
    * "teamGreen"
    * "teamBlue"
    * "teamYellow"

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   unit hcSetGroup [_group, "HQ", "teamred"];

Example 2:
:   <player> hcSetGroup [_group];

Example 3:
:   <if> (<player> [!=](a____b) <hcLeader> _group) <then>
    {
    <hcLeader> _group <hcRemoveGroup> _group;
    <player> hcSetGroup [_group];
    };

### Additional Information

See also:
:   [High Command](High_Command "High Command") [hcAllGroups](hcAllGroups "hcAllGroups") [hcGroupParams](hcGroupParams "hcGroupParams") [hcLeader](hcLeader "hcLeader") [hcRemoveAllGroups](hcRemoveAllGroups "hcRemoveAllGroups") [hcRemoveGroup](hcRemoveGroup "hcRemoveGroup") [hcSelected](hcSelected "hcSelected") [hcSelectGroup](hcSelectGroup "hcSelectGroup") [hcShowBar](hcShowBar "hcShowBar") [hcShownBar](hcShownBar "hcShownBar") [onHCGroupSelectionChanged](onHCGroupSelectionChanged "onHCGroupSelectionChanged")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hcSetGroup&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=hcSetGroup&oldid=376359>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: High Command](offline_stub "Category:Command Group: High Command")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")