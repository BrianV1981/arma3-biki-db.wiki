From Bohemia Interactive Community

Category: [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")

### Basic information

Author:
:   [Bohemia Interactive](offline_stub "Category:Projects")

Compatibility:
:   [Armed Assault](offline_stub "Category:ArmA: Armed Assault")

Download:
:   included in [TexView 2](TexView_2 "TexView 2") release

### Description

Description:
:   Pal2PacE is a command line tool for texture conversion. The conversion engine is identical to [TexView 2](TexView_2 "TexView 2"). See [Arma: Texture Naming Rules](Arma__Texture_Naming_Rules "Arma: Texture Naming Rules") for more information about the conversion process.

### Usage

Line call:
:   pal2pace [saveoptions] source [<destination>]

Options:
:   Size of the texture output

    * -size=<n>

Examples:
:   Pal2PacE x:\Test\*.tga

### Licenses

Licensing:
:   [Bohemia Interactive End User License Agreement](End_User_License_Agreement_for_BI_s_Tools "End User License Agreement for BI's Tools")

See also:
:   [TexView 2](TexView_2 "TexView 2"), [ImageToPAA](ImageToPAA "ImageToPAA")

### Additional information

#### Supported formats

Input:

* JPG
* TGA (24 bit / 32 bit with alpha channel )
* PNG (with or without alpha channel)
* PAA
* PAC

**Important note**: All input textures must have resolution 2^x / 2^y (e.g. 16 / 16, 32 / 32, 64 / 64, 256 /256). The largest texture size commonly supported by graphics cards and RV engine is 2048x2048, in future graphics textures 4096x4096 or even larger could be possible and it is already supported in Pal2PacE.

Output:

* PAA/PAC
* TGA (32 bit with alpha channel)
* PNG (with alpha channel)

Retrieved from "<https://community.bistudio.com/wiki?title=Pal2PacE&oldid=364108>"

[Category](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")