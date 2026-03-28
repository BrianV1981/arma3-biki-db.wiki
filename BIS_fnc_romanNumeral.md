From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Convert integer to roman numerals (e.g. 42 becomes "XLII").

Execution:
:   [call](call "call")

Groups:
:   [Strings](offline_stub "Category:Function Group: Strings")[Math](offline_stub "Category:Function Group: Math")

### Syntax

Syntax:
:   integer call BIS_fnc_romanNumeral

Parameters:
:   integer: [Number](Number "Number"), [String](String "String"), [Code](Code "Code") or [Config](Config "Config"), same as [BIS_fnc_parseNumber](BIS_fnc_parseNumber "BIS fnc parseNumber") (used in this function) - any **integer** between 1 and 3999

Return Value:
:   [String](String "String") - roman numerals

### Examples

Example 1:
:   1 <call> BIS_fnc_romanNumeral; // returns "I"
    2035 <call> BIS_fnc_romanNumeral; // returns "MMXXXV"
    3999 <call> BIS_fnc_romanNumeral; // returns "MMMCMXCIX"

### Additional Information

See also:
:   [BIS_fnc_ordinalNumber](BIS_fnc_ordinalNumber "BIS fnc ordinalNumber") [BIS_fnc_phoneticalWord](BIS_fnc_phoneticalWord "BIS fnc phoneticalWord")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_romanNumeral&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Oct 01, 2019 - 01:46 (UTC)
:   A Roman numeral is read like this:

    |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | Numeral | I | V | X | L | C | D | M |
    | Value | 1 | 5 | 10 | 50 | 100 | 500 | 1000 |

    * It is read from left to right from the biggest numeral to the lowest*, adding up:  
      * not entirely true, see subtractions below
      + DCLVII = D → C → L → V → I → I = 500 + 100 + 50 + 5 + 1 + 1 = 657
    * A subtraction is done by writing **one** smaller numeral before a big one:
      + 9 could be written VIIII, or IX: 1 and 10, meaning 10 - 1 = 9 / but IIX for 8 does not exist, only VIII
    * The same numeral can be put together multiple times, but *usually* (there is no standard, but the shorter version is usually preferred) up to the point where it can be subtracted from the numeral above the used one (subtraction still done with only **one** numeral):
      + IIII = IV, CCCC = CD

    Now let's see if you can translate this one: MCMLXXXV. Tip: where it all started ;-) MCMLXXXII for the purists!  
    To learn more: **[Roman numerals on wikipedia](https://en.wikipedia.org/wiki/Roman_numerals)**

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_romanNumeral&oldid=340860>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")
* [Function Group: Math](offline_stub "Category:Function Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")