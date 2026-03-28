From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.18") [1.18](offline_stub "Category:Introduced with Arma 3 version 1.18")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns data about squad of given unit loaded from [squad.xml](squad.xml "squad.xml") as well as the unit itself.

    ⓘ

    This command returns an empty array in single player.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   squadParams unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [squadInfo, memberInfo, squadId, a3unitsId]

    * squadInfo: [Array](Array "Array") with [nick, name, email, web, picture, title]
      + nick: [String](String "String") - squad nickname
      + name: [String](String "String") - squad full name
      + email: [String](String "String") - squad contact email
      + web: [String](String "String") - squad website URL
      + picture: [String](String "String") - squad picture URL
      + title: [String](String "String") - squad title
    * memberInfo: [Array](Array "Array") with [uid, name, fullname, email, icq, remark]
      + uid: [String](String "String") - member unique ID
      + name: [String](String "String") - member name
      + fullname: [String](String "String") - member full name
      + email: [String](String "String") - member email
      + icq: [String](String "String") - member ICQ number
      + remark: [String](String "String") - member remark
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") squadId: [String](String "String") - unique squad ID
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") a3unitsId: [String](String "String") - unique Arma 3 Units ID

### Examples

Example 1:
:   _info [=](a___b) squadParams <player>;

Example 2:
:   squadParams <player> <params> ["_squadInfo", "_memberInfo", "_squadID", "_a3unitsID"];

### Additional Information

See also:
:   [squad.xml](squad.xml "squad.xml")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=squadParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=squadParams&oldid=377683>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.18](offline_stub "Category:Introduced with Arma 3 version 1.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")