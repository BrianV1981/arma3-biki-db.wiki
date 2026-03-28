From Bohemia Interactive Community

Categories: [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")[Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")

### Basic information

Author:
:   [Bohemia Interactive](offline_stub "Category:Projects")

Compatibility:
:   [Armed Assault](offline_stub "Category:ArmA: Armed Assault")
    [Arma 3](offline_stub "Category:Arma 3")

Download:
:   Included in [BI Tools](BI_Tools "BI Tools"),
    [Part of Arma 3 Tools package on Steam](http://store.steampowered.com/app/233800/)

### Description

Description:
:   BinMake is a tools to be used in data packing process to dispatch conversion of various file types to corresponding conversion tools. Currently its most common usage is from [Binarize](Binarize "Binarize") or [Buldozer](Buldozer "Buldozer"), it is used to control coversion of texture and material files by [Pal2PacE](Pal2PacE "Pal2PacE") or [CfgConvert](CfgConvert "CfgConvert").

### Usage

Line call:
:   BinMake.exe source_file_path destination_file_path

Options:
:   BinMake called with 2 arguments finds a right conversion tool and uses it.   
    List of tools and file extensions to convert is in binMakeRules.txt. Such list can be generated or refreshed by running BinMakeRules.exe (no arguments) from the root directory of the tools.

Examples:
:   BinMake.exe P:\addon\icon.tga P:\addon\icon.paa   
    BinMake.exe P:\addon\config.cpp P:\addon\config.bin

### Licenses

Licensing:
:   [Bohemia Interactive End User License Agreement](End_User_License_Agreement_for_BI_s_Tools "End User License Agreement for BI's Tools")

Retrieved from "<https://community.bistudio.com/wiki?title=BinMake&oldid=336643>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")
* [Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")