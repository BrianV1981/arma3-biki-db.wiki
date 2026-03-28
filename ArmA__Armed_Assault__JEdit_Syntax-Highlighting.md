From Bohemia Interactive Community

(Redirected from [ArmA: Armed Assault: JEdit Syntax-Highlighting](index "ArmA: Armed Assault: JEdit Syntax-Highlighting"))  

Category: [Community Tools](offline_stub "Category:Community Tools")

### Basic information

Author:
:   [TomNedry](offline_stub "User:TomNedry")

Version:
:   06jan2007

Compatibility:
:   [Armed Assault](offline_stub "Category:ArmA: Armed Assault")

Download:
:   [arma_code_v_06jan07.zip](http://www.airpressuretendency.net/tools/arma_code_v_06jan07.zip)

### Description

Description:
:   [![Jedit arma highlight.jpg](/wikidata/images/thumb/d/df/Jedit_arma_highlight.jpg/300px-Jedit_arma_highlight.jpg)](offline_stub)

    jEdit is a powerful text-editor. See its [website](http://www.jedit.org) for more information.

    The following information provides you with syntax-highlighting for ArmA's SQS (obsolete), [SQF](SQF_Syntax "SQF Syntax") and SQM files.

    jEdit allows users to write and modify the XML files that define its syntax highlighting, so we're providing instructions to achieve this.

    First of all, download "[arma_code_v_06jan07.zip](http://www.airpressuretendency.net/tools/arma_code_v_06jan07.zip)" and put it in jEdit's 'modes' directory. Now we need to tell jEdit about it. Open up the 'catalog' file in the 'modes' directory. Between any two <MODE> tags insert the following:

    `<MODE NAME="armacode" FILE="arma_code.xml"
    FILE_NAME_GLOB="*.{sqs,sqf,sqm}" />`

    I put it after "applescript" to maintain alphabetical order.

    With all the files saved, jEdit should highlight ArmA-scripting functions. The appearance of the global syntax-highlighting can be changed under Utilities >> Global Options >> Syntax Highlighting.

Notes:
:   I'm pretty sure that i missed some functions ;-)

### Usage

### Licenses

Licensing:
:   [Creative Commons, Attribution-NonCommercial-ShareAlike 2.5](http://creativecommons.org/licenses/by-nc-sa/2.5/)

See also:
:   Syntax-Highlighting for UltraEdit by [Keijo Ruotsalainen](http://www.kegetys.net/arma/) (aka Kegetys)
    [Scripting Topics](offline_stub "Category:Scripting Topics").

### Notes

[+ Add Note](https://community.bistudio.com/wiki?title=JEdit_Syntax_Highlighting&action=edit&section=1)

Retrieved from "<https://community.bistudio.com/wiki?title=JEdit_Syntax_Highlighting&oldid=349741>"

[Category](offline_stub "Special:Categories"):

* [Community Tools](offline_stub "Category:Community Tools")