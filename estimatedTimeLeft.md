[![Logo A0.png](_wikidata_images_thumb_0_04_Logo_A0.png_30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.35") [1.35](offline_stub "Category:Introduced with Operation Flashpoint version 1.35")[![ofpe logo.png](_wikidata_images_thumb_b_b3_ofpe_logo.png_30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](_wikidata_images_thumb_e_ef_Logo_A1_black.png_30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](_wikidata_images_thumb_9_97_Logo_A2.png_30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](_wikidata_images_thumb_5_5b_A2_OA_Logo.png_30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](_wikidata_images_thumb_d_db_tkoh_logo_small.png_30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](_wikidata_images_thumb_8_80_Arma_3_logo_black.png_30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#locality-multiplayer-scripting)[SEServer](Multiplayer_Scripting#locality-multiplayer-scripting)

Hover & click on the images for description

### Description

Description:
:   Sets the estimated time left in the game that is shown in the "Game in progress" screen or in the master browser.

    ⓘ

    This command will force the server to broadcast [serverTime](serverTime "serverTime") to all clients without waiting for the next broadcast window (usually every 5 minutes).

Groups:
:   [Time](offline_stub "Category:Command Group: Time")[Mission Information](offline_stub "Category:Command Group: Mission Information")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   estimatedTimeLeft seconds

Parameters:
:   seconds: [Number](Number "Number") - estimated time in seconds, max 36000 (10 hours), 7200 (2 hours) before [![Arma 3 logo black.png](_wikidata_images_thumb_8_80_Arma_3_logo_black.png_22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   estimatedTimeLeft 600; // 10 min

Example 2:
:   **Operation Flashpoint:** for missions with a hard set limit adjusted via [param1](Description.ext#param1param2-descriptionext), the following example can be used in the [init.sqs](Event_Scripts#initsqs-event-scripts) file:

    estimatedTimeLeft param1

### Additional Information

See also:
:   [estimatedEndServerTime](estimatedEndServerTime "estimatedEndServerTime") [serverTime](serverTime "serverTime")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=estimatedTimeLeft&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=estimatedTimeLeft&oldid=370869>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.35](offline_stub "Category:Introduced with Operation Flashpoint version 1.35")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Time](offline_stub "Category:Command Group: Time")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")