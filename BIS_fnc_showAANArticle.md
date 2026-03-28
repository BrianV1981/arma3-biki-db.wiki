From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Show an AAN article.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")[Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [arrayOfArrays, display, fade] call BIS_fnc_showAANArticle

Parameters:
:   arrayOfArrays: [array](Array "Array") of [arrays](Array "Array"); each subarray defines part of an article, can be:

    * Article title: ["title", <text:string>]
    * Article author and date: ["meta", [<author:string>, <date:array Y,M,D,H,M>, <timezoneName:string>]]
    * Paragraph: ["text",<text:string>]
    * Bold paragraph: ["textbold",<text:string>]
    * Locked paragraph: ["textlocked",[<text:string>,<prompt:string>]] - *Locked paragraph with subscriber prompt. There should be no paragraph after it.*
    * Image with description: ["image", [<path:string>, <description:string>, <source:string>]] - *The image should have 2:1 ratio.*
    * Link to another "fake" article displayed on left: ["box",[<path:string>, <description:string>]] - *The image should have 2:1 ratio.*
    * Author's bio: ["author",[<path:string>, <description:string>]] - *The image should have 1:1 ratio.*
    * Draft notification: ["draft",[<text:string>, <color:arrayRGB>]] - *Text and color are optional, default notification will be shown when they're undefined.*
:   display: [Display](Display "Display") - a display to make the AAN article a child of it
:   fade: [Boolean](Boolean "Boolean") - (Optional, default false) true to fade from black

Return Value:
:   [Display](Display "Display") - the AAN article display

### Examples

Example 1:
:   [![](/wikidata/images/thumb/7/77/a3_orange_aan.jpg/480px-a3_orange_aan.jpg)](offline_stub)

    Result

    [
    [
    ["title","My Title"],
    ["meta",["Katherine Bishop",[2035,2,24,11,38],"CET"]],
    ["textbold","This is a bold text"],
    ["image",["\a3\Missions_F_Orange\Data\Img\orange_overview_ca.paa","Some image description"]],
    ["box",["\a3\Missions_F_Orange\Data\Img\Faction_IDAP_overview_CA.paa","You won't believe how playing Showcase Laws of War can change your life!"]],
    ["text","Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi tincidunt pretium ultricies. Etiam ac ornare est, quis posuere nisl. Mauris facilisis lectus eu turpis maximus consequat. Donec ut metus nec risus tristique mattis. Ut posuere rutrum tellus, ut molestie orci mattis id. Cras ultrices euismod diam, in venenatis nunc commodo eget. Interdum et malesuada fames ac ante ipsum primis in faucibus. Morbi congue dolor rutrum lectus euismod, ac faucibus magna molestie. Aliquam in libero sit amet eros sagittis tristique. Nam pellentesque dignissim aliquam."],
    ["textlocked",["Sed non est risus. Nulla condimentum at leo sed bibendum. Phasellus laoreet sit amet leo tincidunt consequat. Curabitur nec hendrerit purus. Nam massa nisi, mattis in aliquet consectetur, ornare eget nibh. Nunc dignissim, nibh sit amet ultrices tincidunt, mi nulla fermentum quam, non condimentum dolor eros vulputate massa.","SUBSCRIBE PLZ"]],
    ["author",["\a3\Missions_F_Orange\Data\Img\avatar_journalist_ca.paa","Katherine Bishop is a journalist"]]
    ]
    ] <call> BIS_fnc_showAANArticle;

### Additional Information

See also:
:   [BIS_fnc_AAN](BIS_fnc_AAN "BIS fnc AAN")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_showAANArticle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Freddo3000](offline_stub "User:Freddo3000") - [c](offline_stub "Special:Contributions/Freddo3000")
:   Posted on Jun 12, 2021 - 23:42 (UTC)
:   Can be added to [diary records](Diary_Record "Diary Record") using an <expression> tag, with a clickable link leading to the article.

    TAG_fnc_myArticle [=](a___b) {
    [
    [
    ["title", "My Article"],
    ["text", "Flavour text"]
    ]
    ] <call> BIS_fnc_showAANArticle
    };
    <player> <createDiaryRecord> ["diary", ["articles", "<execute expression='[] call TAG_fnc_myArticle'>My Article 1</execute>"]];

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_showAANArticle&oldid=349535>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")