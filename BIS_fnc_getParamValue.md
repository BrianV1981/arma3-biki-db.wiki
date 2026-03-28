From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns the value of the named [mission parameter](Mission_Parameters "Mission Parameters").
    This function is global and will return selected param value on any PC including JIP. For backward compatibility it also supports "param1" and "param2".

Execution:
:   [call](call "call")

Groups:
:   [Mission Parameters](offline_stub "Category:Function Group: Mission Parameters")

### Syntax

Syntax:
:   paramClass call BIS_fnc_getParamValue

Parameters:
:   paramClass: [String](String "String") - class name of one of [Mission Parameters](Mission_Parameters "Mission Parameters")
:   defalutValue: [Number](Number "Number") - (Optional, default 0) default value to return if *paramClass does not exist*

*Return Value:*
:   [Number](Number "Number") - param value

### Examples

Example 1:
:   scoreToWin [=](a___b) "ScoreToWin" <call> BIS_fnc_getParamValue;

Example 2:
:   _viewDistance [=](a___b) ["TAG_viewDistance", 500] <call> BIS_fnc_getParamValue;

Example 3:
:   <if> (param1 [==](a____b) ("param1" <call> BIS_fnc_getParamValue)) <then>
    {
    <hint> "Old timer";
    };

### Additional Information

See also:
:   [Mission Parameters](Mission_Parameters "Mission Parameters") [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue") [getMissionConfig](getMissionConfig "getMissionConfig") [BIS_fnc_storeParamsValues](BIS_fnc_storeParamsValues "BIS fnc storeParamsValues")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_getParamValue&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_getParamValue&oldid=378105>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Mission Parameters](offline_stub "Category:Function Group: Mission Parameters")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")