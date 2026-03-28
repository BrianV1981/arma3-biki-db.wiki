From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the given effect on the given camera. If you want to switch the screen directly to the first-person, aiming, third-person or group view of an object, use [switchCamera](switchCamera "switchCamera") instead. The effect type "Terminate" is used to exit the current camera view and switch back to the player's view. Does not need [camCommit](camCommit "camCommit").
      
      
    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74"), it is possible to terminate individual r2t source. For example:

    cam cameraEffect ["terminate", "back", "rtt1"]; // would terminate "rtt1" r2t source
    cam cameraEffect ["terminate", "back"]; // would terminate all r2t sources

    ⚠

    One cannot mix and match cameraEffect and can either have multiple [r2t](r2t "r2t") cameras or a single camera for the whole screen.
    If one needs a background stream overlayed with [r2t](r2t "r2t") streams, this could be achieved by creating an object and using [switchCamera](switchCamera "switchCamera") to switch to it for background image, while using cameraEffect for [r2t](r2t "r2t") overlay (see [Example 4](#Example_4)).

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   camera cameraEffect [effectName, effectPosition, r2tName]

Parameters:
:   camera: [Object](Object "Object") - object of type "camera"
:   effectName: [String](String "String") - the effect type (defined in main config or [CfgCameraEffects](Description.ext#CfgCameraEffects "Description.ext") >> Array). Defaults are: "Internal", "External", "Fixed", "FixedWithZoom", "Terminate"
:   effectPosition: [String](String "String") - position of the effect. Can be one of:

    * "TOP"
    * "LEFT"
    * "RIGHT"
    * "FRONT"
    * "BACK"
    * "LEFT FRONT"
    * "RIGHT FRONT"
    * "LEFT BACK"
    * "RIGHT BACK"
    * "LEFT TOP"
    * "RIGHT TOP"
    * "FRONT TOP"
    * "BACK TOP"
    * "BOTTOM"

    These are usually used with "Fixed" and "FixedWithZoom" effect types. If not sure which position to use, set it to "BACK".
:   r2tName: [String](String "String") - (Optional) [Render To Texture](Procedural_Textures#Render_To_Texture "Procedural Textures") surface reference

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _cam cameraEffect ["internal", "BACK"];

Example 2:
:   _cam cameraEffect ["internal", "back", "rendersurface"];

Example 3:
:   cam [=](a___b) "seagull" <camCreate> (<player> <modelToWorld> [0,0,100]);
    cam cameraEffect ["FIXED", "LEFT TOP"];
    cam <camCommand> "MANUAL ON";

Example 4:
:   _ctrl [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty" <ctrlCreate> ["RscPicture", -1];
    _ctrl <ctrlSetPosition> [0.5, 0, 0.5, 0.5];
    _ctrl <ctrlSetText> "#(argb,512,512,1)r2t(rtt1,1.0)";
    _ctrl <ctrlCommit> 0;
    _cam1 [=](a___b) "camera" <camCreate> (<ASLToAGL> <eyePos> <player> <vectorAdd> [0, -10, 0]);
    _cam1 cameraEffect ["Internal", "Back", "rtt1"];
    _cam2 [=](a___b) "Land_HandyCam_F" <createVehicle> [0,0,0];
    _cam2 <enableSimulation> <false>;
    _cam2 <setPos> (<ASLToAGL> <eyePos> <player> <vectorAdd> [0, 10, 0]);
    _cam2 <setDir> (_cam2 <getDir> <player>);
    <switchCamera> _cam2;

### Additional Information

See also:
:   [switchCamera](switchCamera "switchCamera") [cameraView](cameraView "cameraView") [cameraOn](cameraOn "cameraOn") [setPiPEffect](setPiPEffect "setPiPEffect") [camCreate](camCreate "camCreate") [cameraEffectEnableHUD](cameraEffectEnableHUD "cameraEffectEnableHUD") [camUseNVG](camUseNVG "camUseNVG") [setCamUseTI](setCamUseTI "setCamUseTI")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=cameraEffect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 30, 2016 - 16:40 (UTC)
:   Types of camera for [CfgCameraEffects](Description.ext#CfgCameraEffects "Description.ext") config:

    * CamExternal (CamInterpolated) type = 0; // linked directly with object
    * CamStatic type = 1; // fixed point in space
    * CamStaticWithZoom type = 2; // fixed point in space
    * CamChained type = 3; // chained
    * CamTerminate type = 4; // terminate
    * CamInternal type = 5; // internal view

Retrieved from "<https://community.bistudio.com/wiki?title=cameraEffect&oldid=336915>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")