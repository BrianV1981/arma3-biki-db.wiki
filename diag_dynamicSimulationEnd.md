From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") branch(es).

### Description

Description:
:   Ends dynamic simulation data gathering and writes collected data into given (txt) file. The file is saved in the Arma 3 installation folder.

    ```
    // Example output
    Enabled time (in % of collection time)       Subject name
      1.$                                          O Bravo 1-5
      1.$                                          O Bravo 1-6
      1.$                                          extraction_bike (B_Quadbike_01_F) - [3151,9662,59]
      .....                                          ..................................
      -1.$                                         O Bravo 1-4
      -1.$                                         target_1 (O_SAM_System_04_F) - [3571,9878,70]
      -1.$                                         O Alpha 3-4
    Collection took 0.0s
    ```

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")

### Syntax

Syntax:
:   diag_dynamicSimulationEnd file

Parameters:
:   file: [String](String "String") - file name without extension

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   diag_dynamicSimulationEnd "dynSimDebugData"; // creates a file called "dynSimDebugData_runtimelog.txt"

### Additional Information

See also:
:   [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") [diag_dynamicSimulationStart](diag_dynamicSimulationStart "diag dynamicSimulationStart")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_dynamicSimulationEnd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_dynamicSimulationEnd&oldid=347048>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")