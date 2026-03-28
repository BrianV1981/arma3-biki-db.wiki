From Bohemia Interactive Community

Categories: [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")[Arma 2: Official Tools](offline_stub "Category:Arma 2: Official Tools")[Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")[DayZ: Official Tools](offline_stub "Category:DayZ: Official Tools")

### Basic information

Author:
:   [Bohemia Interactive](offline_stub "Category:Projects")

Compatibility:
:   [Armed Assault](offline_stub "Category:ArmA: Armed Assault"),  [Arma 2](offline_stub "Category:Arma 2"), [Arma 3](offline_stub "Category:Arma 3"), [DayZ](offline_stub "Category:DayZ")

Download:
:   Part of [Arma 3](http://store.steampowered.com/app/233800/) and [DayZ](https://store.steampowered.com/app/830640/DayZ_Tools/) Tools packages on Steam

### Description

Description:
:   CfgConvert is a command line tool for converting configs between text and binary representation.  
    If you use the interface (cfgConvertGUI), based on the input file, it detects if it needs to `binarize` or `unbinarize`.

### Usage

Line call:
:   cfgConvert.exe [-bin | -txt | -xml | -q | -test] {[-dst <destination>] <source>}  
    cfgConvertGUI.exe

Options:
:   * **-bin** - converts input to binarised config
    * **-txt** - converts input to unbinarised config
    * **-xml** - converts input to XML format
    * **-q** - quiet mode, does not display errors
    * **-test** - test mode, only loads the file and shows potential errors without writing anything
    * **-dst** - defines the output destination
    * **-pcpp** - outputs a preprocessed version of the input file

Examples:
:   `// CPP to Bin
    cfgConvert.exe -bin -dst p:\addon\config.bin p:\addon\config.cpp
    // Bin to CPP
    cfgConvert.exe -txt -dst p:\addon\config.cpp p:\addon\config.bin
    // Binarized SQM to unbinarized SQM
    cfgConvert.exe -txt -dst p:\Arma3\missions\myMission\mission_dest.sqm p:\Arma3\missions\myMission\mission_source.sqm`

### Licenses

Licensing:
:   [Bohemia Interactive End User License Agreement](End_User_License_Agreement_for_BI_s_Tools "End User License Agreement for BI's Tools")

See also:
:   [BinToCppAll.bat](https://github.com/irvnriir/ArmaEssentials) for converting all files in a folder and subfolders.

Retrieved from "<https://community.bistudio.com/wiki?title=CfgConvert&oldid=349473>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")
* [Arma 2: Official Tools](offline_stub "Category:Arma 2: Official Tools")
* [Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")
* [DayZ: Official Tools](offline_stub "Category:DayZ: Official Tools")