From Bohemia Interactive Community

(Redirected from [hash](index "hash"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")

Hover & click on the images for description

### Description

Description:
:   Selects an element from an [Array](Array "Array"), same as [select](select "select") command for arrays, but has [higher precedence](Order_of_Precedence "Order of Precedence").

    ⓘ

    **#** has higher precedence than all binary operators, but it has lower precedence than unary operators (see [Example 3](#Example_3)).

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   array # index

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   index: [Number](Number "Number")

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   [1, 2, 3, 4] # 2; // result is 3

Example 2:
:   <getPosASL> <player> # 2; // result is Z component of player's position

Example 3:
:   // 'getPosASL' is unary; '#' and '+' are binary; precedence is: 'getPosASL' > '#' > '+'
    <getPosASL> <player> # 2 [+](_) 1; // equivalent to (getPosASL player # 2) + 1, not (getPosASL player)#(2+1)

### Additional Information

See also:
:   [select](select "select") [selectRandom](selectRandom "selectRandom") [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [in](in "in") [find](find "find") [toArray](toArray "toArray") [toString](toString "toString") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [splitString](splitString "splitString") [joinString](joinString "joinString") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [apply](apply "apply")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=a_hash_b&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[KC Grimes](offline_stub "User:KC Grimes") - [c](offline_stub "Special:Contributions/KC Grimes")
:   Posted on Apr 25, 2018 - 00:51 (UTC)
:   Although not alternative syntax, the below notations work as expected:

    ["A", "B", "C"] # 1; // B
    ["A", "B", "C"] #1; // B
    ["A", "B", "C"]#1; // B
    ["A", "B", ["C", "D"]]#2#0; // C

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on May 03, 2019 - 15:41 (UTC)
:   Here is an example of what higher precedence means:

    [1, 2, 3, 4] <select> 2 [/](a___b) 2; // divides 2 with 2, therefore selects the second element at index 1, result = 2
    [1, 2, 3, 4] <select> (2 [/](a___b) 2); // same result with brackets
    [1, 2, 3, 4] # 2 [/](a___b) 2; // selects third element, then divides by 2 = 1.5
    ([1, 2, 3, 4] # 2) [/](a___b) 2; // same result with brackets

      
    This operator can not be used in conjunction with the #define preprocessor.  

    #define SEL_ERR [0,1,2]#0; // error
    #define SEL_NOERR [0,1,2] <select> 0; // works

[Fett_li](offline_stub "User:Fett li") - [c](offline_stub "Special:Contributions/Fett li")
:   Posted on Apr 02, 2021 - 16:18 (UTC)
:   Beware new-lines when using this operator. I suspect the preprocessor to fail. The following code will not compile without throwing an error:

    [0]
    # 0;

Retrieved from "<https://community.bistudio.com/wiki?title=a_hash_b&oldid=377195>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")