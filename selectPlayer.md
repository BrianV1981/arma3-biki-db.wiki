From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Move player into given unit. Some usage advices:

    * Avoid using selectPlayer on editor-placed units in multiplayer, as it may, on occasion, lead to some undefined behaviour.
    * If you need to selectPlayer into another unit, consider [creating a unit](createUnit "createUnit") dynamically.

      ⓘ

      Before Arma 3 it was possible to selectPlayer another player-controlled unit, leading to control issues.

    ⚠

    Creating and immediately selecting player into newly created unit could cause all sort of problems due to possible delay in unit initialisation.
    Give the unit some time to propagate properly on the network before using this command on it.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   selectPlayer unitName

Parameters:
:   unitName: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   selectPlayer bob;

### Additional Information

See also:
:   [selectNoPlayer](selectNoPlayer "selectNoPlayer") [remoteControl](remoteControl "remoteControl") [Team Switch](Team_Switch "Team Switch") [switchCamera](switchCamera "switchCamera") [teamSwitch](teamSwitch "teamSwitch") [enableTeamSwitch](enableTeamSwitch "enableTeamSwitch")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectPlayer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 24, 2015 - 23:34 (UTC)
:   ⚠

    Most of the notes below do not apply to Arma 3 anymore.

[SnowSky](offline_stub "User:SnowSky") - [c](offline_stub "Special:Contributions/SnowSky")
:   Posted on Mar 02, 2010 - 23:09 (UTC)
:   **This command has significant effects on [locality](Multiplayer_Scripting#Locality "Multiplayer Scripting")**!  
    Notes on locality issues with selectPlayer in multiplayer environments:
      
      
    1) If you switch to a unit that's not local, control over movement will not be given to you immediately. For example, if you switch to an AI unit whose leader is a player, you will not be able to control the movement of your new avatar, as its control remains with the leader unit. You will however be able to look around while the unit walks automatically.
      
      
    2) The identity of units are not transferred properly: If your old unit dies, this will count for your stats. Your old unit might remain identifiable as you (if you aim at the unit you see your own name). Your new unit will keep it is name, face and voice (face can be set dynamically, but name, voice and glasses have to be defined before mission start in the description.ext). When chatting, not the name of your original identity, but the identity of the transferred to person will show.  
      
    Those 2 Points were for ArmA I, I am currently analyzing the behaviour in Arma 2 with version 1.08 + OA 1.57  
    So with Arma 2, you still have to keep an eye on locality (otherwise the AI will controll the unit you are), but there are cool possibilities now: if you do a "selectPlayer unitVarName",the unit takes your identity (with name, voice, face and glasses) - and your identity is also visible on other clients!  
      
    But you have to remember that your old unit will stay with your Identity. Dies the old unit, the stats count it. An other thing you have to pay attention is the Death for your new unit - you have to register an EventHandler, otherwise you will stay in your dead unit, and also the MenuOption Respawn won't help you out! 3.Jan. 2011
      
      
    3) If you do a selectPlayer call, join,joinSilent,joinAs,joinAsSilent wont work anymore correctly. Means: Your unit joins the other group AND your unit will be local to the other group. so at the moment you can use selectPlayer only as a single human player in a group. In the later day I will try what happens if both human players are units by selectPlayer, and both join the same group (till yet tried with one selectPlayer unit and one originUnit)
    14.May 2011
      
      
    Tried to create ingame a group with a selectPlayer Unit (on both clients), and joint the new squad. The result was, the group was local to the client who created the group, so after that, all other units that join that Group are - as you may think already, local to that single client. 18.May 2011

[Besselinksjm](offline_stub "User:Besselinksjm") - [c](offline_stub "Special:Contributions/Besselinksjm")
:   Posted on Jun 17, 2010 - 16:19 (UTC)
:   4) After switching to a unit that's not local, the unit will remain local to you after switching back. For example, if we have units A and B, and a client starts as unit A and unit B is AI under server control. If you switch to unit B, it will take some time, but eventually you can control the movement of unit B (see (1) above). Now if you switch back to unit A, unit B will remain [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") to you, the player. Any server-side scripts which try to execute local arguments – such as [doMove](doMove "doMove") – will fail.

[Kju](offline_stub "User:Kju") - [c](offline_stub "Special:Contributions/Kju")
:   Posted on Jun 17, 2010 - 17:20 (UTC)
:   A working implementation can be found at *A&S ProMode dev-heaven repo* (dead link), acc guest, pw guest or at *pastebin* (dead link).  
    Be careful to learn all the pitfalls and things you need to take into consideration to have this working in MP.

[EUTWtrnapster](offline_stub "User:EUTWtrnapster") - [c](offline_stub "Special:Contributions/EUTWtrnapster")
:   Posted on Mar 09, 2014 - 19:06 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.13") [1.13](offline_stub "Category:Introduced with Arma 3 version 1.13 (page does not exist)")

    Arma 3 (v1.13): In MP the Identity and the name carries over to the new Unit but not in SP. Use [setName](setName "setName")+[profileName](profileName "profileName") to set the name in SP.

Retrieved from "<https://community.bistudio.com/wiki?title=selectPlayer&oldid=363391>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")