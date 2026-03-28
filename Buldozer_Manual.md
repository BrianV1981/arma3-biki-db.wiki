From Bohemia Interactive Community

Category: [Arma 3: Official Tools Manual](offline_stub "Category:Arma 3: Official Tools Manual")

# What's Buldozer

[Buldozer](Buldozer "Buldozer") is a viewer for the Real Virtuality 4 Engine. It comes on some of sub program of the main application (here, Arma 3) that’s able to load environments and models in a basic setup to show a preview of your work from Object Builder and Terrain Builder.

## Notes

You will probably need to mount the drive P after each startup of your workstation, no worry, this takes no more than 2 seconds.

# How to install

## Substitute Drive P

### What's that?

Firstly, you will need the famous P:Drive, created (mounted) and populated by Work Drive. P is not a virtual drive but a substitute drive, the concept is very simple: It associates a path (from anywhere in your file system) to a drive letter, in some kind, a shortcut, a letter for a directory. P is well known to be used even necessary to use Bulldozer.
To explain a little, most of the tools are prepared with P in mind because it’s simple for everyone, the community and us (BI developers).
The first iteration of the tools (without P: drive) was more meant for expert users who should be able to set their own working drive according to their needs in all tools (and may name it even differently than P: drive).

### Installation

1. **Acquisition**: Download Arma 3 Tools from Steam (Tools library)
2. **Installation**: Run (play say Steam) Arma 3 Tools at least once from Steam to perform the installation (registry and other additional stuff like binMakeRules)
3. **Preparation**: (optional) By default, the P drive will be located in the document folder (e.g.: C:\Users\UserNamel\Documents\Arma 3 Projects) but you may want to change it.  
   Here, two methods:
   1. Run Arma3Tools.exe, click “Preferences” >> “Edit Settings” (or CTRL+E), then, go into P Drive tab, uncheck “Use default” and define your path  
      [![a3ct settings.jpg](/wikidata/images/thumb/f/fb/a3ct_settings.jpg/300px-a3ct_settings.jpg)](offline_stub)
   2. You can also edit your file settings.ini (root directory of Arma 3 Tools) manually, the result will the same with an additional risk of error.
4. Test: Now, let’s mount P, just to be sure it’s working. Open [Arma 3: Tools Launcher](Arma_3__Tools_Launcher "Arma 3: Tools Launcher") and click on mount the Project Drive.

## Buldozer installation

If at this stage, you were able to mount your P, you’re good for the next. So, now, it’s time to install Buldozer.

1. From Arma3Tools.exe, at the bottom, there is a group called “misc”, click over “P: Drive (DevP)”
2. “default” and click “Run”   
   [![a3ct mainExe devp.jpg](/wikidata/images/1/1f/a3ct_mainExe_devp.jpg)](offline_stub)
3. This step is automatic, you just need to wait (generally, it takes from 30 seconds to 2 minutes)
4. Let’s check if it succeeded, at this step, you should have a working P: Drive containing:

   :   “p:\Bin\”
   :   “p:\Core\”
   :   “p:\Buldozer.exe”
   :   “p:\ PhysX3*.dll” (4 files)
   :   “p:\steam_api.dll”
   :   “p:\steam_appid.txt”
   :   "p:\Tobii.EyeX.Client.dll"

**Or** you can also use an alternate method

* Copy the executable of the game “Arma3.exe” to P and rename it to “buldozer.exe”
* Use BankRev -f to extract bin.pbo of the game into P:\Bin
* Use BankRev -f to extract core.pbo of the game into P:\Core
* Copy “Tobii.EyeX.Client.dll” from the Arma 3 directory to P:\
* Copy Steam_api.dll and steam_appid.txt to P:\
* Copy Steam_api.dll and steam_appid.txt to P:\

## Buldozer configuration

By default [Work Drive](Work_Drive "Work Drive") will do this step and apply the default settings (Ultra) but in case you want to change this, you just need to generate the configuration and set the path and startup parameters from Object Builder and/or Terrain Builder, depends on what you need. This step is really quick!

1. Run Buldozer Configurator
2. Select the preset you want and click apply configuration
3. Buldozer is configured!  
   [![a3ct buldozerConfigurator.jpg](/wikidata/images/thumb/c/cb/a3ct_buldozerConfigurator.jpg/300px-a3ct_buldozerConfigurator.jpg)](offline_stub)

**Or** you may want to handle the process manually, as usual, there is an additional risk of error:

* Open Object Builder, go into “File” >> “Options”
* Set the following parameters:  
  [![a3ct objectBuilder options.jpg](/wikidata/images/thumb/6/6e/a3ct_objectBuilder_options.jpg/300px-a3ct_objectBuilder_options.jpg)](offline_stub)
  + External Viewer: **P:\buldozer.exe -buldozer -name=Buldozer -window -noLand -exThreads=0 -noLogs -noAsserts -cfg=p:\buldozer.cfg**
  + DLL Folder: **<steamPath>\steamapps\common\Arma 3 Tools\ObjectBuilder**

(replace <SteamPath> with the full path to your Steam directory), in the end, this must points the root directory of Object Builder.

* + Path for textures: **P:\**
* Open Terrain Builder, go into “Tools” >> “Preferences”
* Set the following parameters:  
  [![a3ct terrainBuilder options.jpg](/wikidata/images/thumb/e/e5/a3ct_terrainBuilder_options.jpg/300px-a3ct_terrainBuilder_options.jpg)](offline_stub)
  + .exe file path: **P:\Buldozer.exe**
  + Launch parameters: **-buldozer -name=Buldozer -window -exThreads=0 -disableSteam -noAsserts -cfg=p:\buldozer.cfg**
  + Data Directory: **P:\**

## Notes

Here some details about the startup (launch) parameters for buldozer:

:   **-buldozer** Force to run the subprogram “Buldozer”, otherwise, it will run in normal mode (Arma3 game)
:   **-window** we want to run windowed
:   **-noLand** (Object Builder Only) Load the program without world entry (a grey world is generated)
:   **-exThreads=0** When omitted Buldozer loads 20 times slower
:   **-noLogs** we don't want to log events and slowdown Buldozer
:   **-noAsserts** we don't want to be bothered with asserts in Buldozer
:   **-cfg=p:\buldozer.cfg** alternative placement for per-user .cfg

# How to use it?

## From Object Builder

### Run Buldozer and basics

You need to have a loaded model (p3d), then, just click on the “red icon” (this is the icon of the very first game of the series: Arma: Cold War Assault) and click “Start/Restart”.

[![a3ct objectBuilder toolbar.jpg](/wikidata/images/thumb/b/bb/a3ct_objectBuilder_toolbar.jpg/300px-a3ct_objectBuilder_toolbar.jpg)](offline_stub)

From this red icon, you can refine what Buldozer shows, here an example with hidden textures & materials and shown wireframe & shadow:

[![a3ct samples House01.jpg](/wikidata/images/thumb/1/16/a3ct_samples_House01.jpg/400px-a3ct_samples_House01.jpg)](offline_stub)

### Use Buldozer

You can use keyboard and mouse to perform actions:
Take note that you can define have a look at the controls from the game (Configure >> Controls >> Keyboard >> “Show” development)

**A, W** Change height

**Z, Q, S, D** Move the camera

**E** Move the camera forward (faster than Z)

**X, C** Lateral move of the camera

**(Num. pad) 5** Reset camera and object rotation

**(Num. pad) 2,4,6,8** Rotate the object (the camera won't move)

**(Num. pad) +** Zoom in

**(Num. pad) –** Zoom out

**ENTER** Select next animation

**BACKSPACE** Select previous animation

**Mouse wheel** (animate the selection)

Square brackets **[** and **]** Animate the selection (slow) (on german keyboard it is ü and + keys)

**SHIFT+[** and **SHIFT+]** Animate the selection (very slow)

**Keys may differ from a keyboard map to another*

[![a3ct samples house01 FrontDoor.jpg](/wikidata/images/thumb/5/5a/a3ct_samples_house01_FrontDoor.jpg/400px-a3ct_samples_house01_FrontDoor.jpg)](offline_stub)

## From Terrain Builder

### Run Buldozer and basics

You need a loaded project with at least a configured map frame, click Tools, then “Connect to Buldozer”.

[![a3ct terrainBuilder toolbar.jpg](/wikidata/images/thumb/0/04/a3ct_terrainBuilder_toolbar.jpg/400px-a3ct_terrainBuilder_toolbar.jpg)](offline_stub)

You can use the menu item “Connect to Buldozer”, or run a “steamed” instance, also, you can start Buldozer with the “clap” icon located in tools bar.

[![a3ct terrainBuilder buldozer.jpg](/wikidata/images/thumb/1/15/a3ct_terrainBuilder_buldozer.jpg/400px-a3ct_terrainBuilder_buldozer.jpg)](offline_stub)

### Use Buldozer

**Soon**

# Conclusion

For some of you, Buldozer will be a bit difficult to take in hand but in the end, it is a really powerful asset for your creations, and after all, it is always better to see a creation in live! If you have any question, feedback or request, we invite you to give a look at [our forums](http://forums.bistudio.com/forumdisplay.php?169-ARMA-3-EDITING).

**Contextual ressources**:

* [Arma 3 editing forums](http://forums.bistudio.com/forumdisplay.php?169-ARMA-3-EDITING)
* [Object Builder on the Biki](Object_Builder "Object Builder")
* [Terrain Builder on the Biki](Terrain_Builder "Terrain Builder")
* [Buldozer on the Biki](Buldozer "Buldozer")
* [Buldozer Configurator on the Biki](Buldozer_Configurator "Buldozer Configurator")
* [Go Deeper about the P Drive](http://tom4897.info/blog/2014/06/arma-3-tools-p-drive-devp/)
* [Get intel on updates to the Arma 3 Tools](http://dev.arma3.com/techrep)

Retrieved from "<https://community.bistudio.com/wiki?title=Buldozer_Manual&oldid=364243>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Official Tools Manual](offline_stub "Category:Arma 3: Official Tools Manual")