From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Send the variable value to the client computer - same limitations regarding variable type as [publicVariable](publicVariable#Description "publicVariable").
    The Client ID is the temporary ID given to a connected client for that session. You can find out this ID with the [owner](owner "owner") command (using it on a player's character, for example, will give you that players client ID).  
      

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In Arma 3 it is possible to broadcast [nil](nil "nil") value

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   clientID publicVariableClient varName

Parameters:
:   clientID: [Number](Number "Number")
:   varName: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   3 publicVariableClient "CTFscoreOne";

### Additional Information

See also:
:   [clientOwner](clientOwner "clientOwner") [owner](owner "owner") [publicVariable](publicVariable "publicVariable") [publicVariableServer](publicVariableServer "publicVariableServer") [addPublicVariableEventHandler](addPublicVariableEventHandler "addPublicVariableEventHandler") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=publicVariableClient&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 24 Aug, 2012

[Kylania](offline_stub "User:Kylania")
:   publicVariableServer (run on client)  
    publicVariableClient (run on server)  
    Publishes a variable (name as STRING) to a specific client, from the server. This is useful where you want to synchronize a variable with only a specific client.  
    This is a useful way to cut down on network traffic, as publicVariable commands are issued as a priority message. So use publicVariable sparingly, and these commands where they apply. - [Rocket](http://forums.bistudio.com/showthread.php?136494-ARMA-2-OA-beta-build-94209-(1-60-MP-compatible-build-post-1-60-release)&p=2179795&viewfull=1#post2179795)

:   Posted on 21 Sep, 2013

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   While [publicVariable](publicVariable "publicVariable") is JIP compatible and persistent, publicVariableClient is not. If you log out then log in with the same owner id the public variable sent to your client prior will be [nil](nil "nil").

    //server
    pv [=](a___b) 123;
    3 publicVariableClient "pv";
    //connected client with id 3
    <hint> <str> pv; //123
    //
    //client log out/log in
    //
    //client id is still 3
    <hint> <str> pv; //error, undefined variable pv
:   Posted on 2015-04-12 - 09:27 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   Tested in Arma 3 v1.43, publicVariableClient works client-to-client if [owner](owner "owner") id of the targeted client is known.

Retrieved from "<https://community.bistudio.com/wiki?title=publicVariableClient&oldid=369283>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")