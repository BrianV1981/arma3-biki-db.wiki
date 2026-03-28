From Bohemia Interactive Community

(Redirected from [setGroupID](index "setGroupID"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the group radio callsign, how it will be displayed in radio chat. Two groups on the same side **cannot** have the same callsign (possible on different sides) - see [Example 4](#Example_4).  
    The identity setup can consist of format keywords (marked with **%**) and param keywords taken from **CfgWorlds** config.
    Formatting is almost like using the [format](format "format") command but with some special group keywords (see [Example 2](#Example_2)).
      
    Show Arma 3 values table

    | %GroupSquad | %GroupPlatoon | %GroupCompany | %GroupNames | %GroupColors |
    | --- | --- | --- | --- | --- |
    | * "Squad1" → 1 * "Squad2" → 2 * "Squad3" → 3 * "Squad4" → 4 | * "Platoon1" → 1 * "Platoon2" → 2 * "Platoon3" → 3 * "Platoon4" → 4 | * "CompanyAlpha" → Alpha * "CompanyBravo" → Bravo * "CompanyCharlie" → etc. * "CompanyDelta" * "CompanyEcho" * "CompanyFoxtrot" * "CompanyGolf" * "CompanyHotel" * "CompanyIndia" * "CompanyKilo" * "CompanyLima" * "CompanyMike" * "CompanyNovember" * "CompanyOscar" * "CompanyPapa" * "CompanyQuebec" * "CompanyRomeo" * "CompanySierra" * "CompanyTango" * "CompanyUniform" * "CompanyVictor" * "CompanyWhiskey" * "CompanyXray" → X-Ray * "CompanyYankee" * "CompanyZulu" | * "Alpha" * "Bravo" * "Charlie" * "Delta" * "Echo" * "Foxtrot" * "Golf" * "Hotel" * "November" * "Kilo" * "Yankee" * "Zulu" * "Convoy" * "Buffalo" * "Guardian" * "Two" * "Three" * "Fox" | * "GroupColor0" → (nothing) * "GroupColor1" → Black * "GroupColor2" → Red * "GroupColor3" → Green * "GroupColor4" → Blue * "GroupColor5" → Yellow * "GroupColor6" → Orange * "GroupColor7" → Pink * "Six" → Six |

    [↑ Back to spoiler's top](#bikisp69c1d1f7c1821)

    Show OFP values table

    | Letter | Colour |
    | --- | --- |
    | * "Alpha" * "Bravo" * "Charlie" * "Delta" * "Echo" * "Foxtrot" * "Golf" * "Hotel" * "Kilo" * "Yankee" * "Zulu" * "Buffalo" * "Convoy" * "Guardian" * "November" * "Two" * "Three" * "Fox" | * "GroupColor0" → (nothing) * "GroupColor1" → Black * "GroupColor2" → Red * "GroupColor3" → Green * "GroupColor4" → Blue * "GroupColor5" → Yellow * "GroupColor6" → Orange * "GroupColor7" → Pink * "Six" → Six |

    [↑ Back to spoiler's top](#bikisp69c1d1f7c35c7)

    [![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

    * In **Operation Flashpoint**, the group ID cannot be freely decided and format must be [letter, colour, picture] or [letter, colour] - *nameFormat* **cannot** be a custom text - see [Example 3](#Example_3).
    * The radio callsign strings can be overwritten in a mission by writing [Stringtable](Stringtable.csv "Stringtable.csv") entries of the same name. Some entry names: Show text

      + STR_CFG_*GRPNAMES*_**ALPHA**
      + STR_CFG_*GRPNAMES*_**FOX**
      + STR_CFG_*GRPCOL*_**BLACK**
      + STR_CFG_*GRPNAMES*_**SIX** (unlike its name suggests, this is a "group colour")
      + STR_CFG_FIREFLYBASE
      + STR_CFG_PAPABEAR
      + STR_CFG_HQ_BASE

Multiplayer:
:   For the global variant of this command see [setGroupIdGlobal](setGroupIdGlobal "setGroupIdGlobal").

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   group setGroupId [nameFormat, nameParam1, nameParam2, ...]

Parameters:
:   group: [Object](Object "Object") or [Group](Group "Group")
:   nameFormat: [String](String "String") - format template (%keyword1 - %keyword2...etc)
:   nameParamN: [String](String "String") - param keyword

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   **Arma 3**:

    <group> <player> setGroupId ["Some name for the group"];
    <hint> <groupId> <group> <player>; // "Some name for the group"
    <player> <sideChat> "lalala"; // Some name for the group (KK): "lalala"

Example 2:
:   **Arma 3**:

    <group> <player> setGroupId ["%GroupNames :=: %GroupColors", "Alpha", "GroupColor2"];
    <hint> <groupId> <group> <player>; // "Alpha :=: Red"
    <player> <sideChat> "lalala"; // Alpha :=: Red (KK): "lalala"

Example 3:
:   **Armed Assault / Arma 2 / Arma 3**:

    <group> <player> setGroupId ["First Assault Recon Team"];

    **Operation Flashpoint**:

    _group1 setGroupId ["Delta", "GroupColor4"]

Example 4:
:   When trying to apply the same callsign to two groups of the same side, the callsigns will simply be swapped, e.g:

    group1 setGroupId ["Active Group"];
    group2 setGroupId ["Inactive Group"];
    group2 setGroupId ["Active Group"]; // group1 is "Inactive Group" now

### Additional Information

See also:
:   [setGroupIdGlobal](setGroupIdGlobal "setGroupIdGlobal") [groupId](groupId "groupId") [group](group "group")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setGroupId&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 21, 2015 - 23:21 (UTC)
:   ⓘ

    Extraction script can be found on the [Biki Export Scripts](Biki_Export_Scripts#CfgWorlds/Group* "Biki Export Scripts") page.

Retrieved from "<https://community.bistudio.com/wiki?title=setGroupId&oldid=376660>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")