From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | CT_WEBBROWSER (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Web browser control features an embedded Chromium window.  
The URL is subject to allowedHTMLLoadURIs[] whitelisting in [Description.ext - CfgCommands](Description.ext#CfgCommands "Description.ext").  
[ctrlSetURL](ctrlSetURL "ctrlSetURL") can be used to change the URL after creation of the control.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_WEBBROWSER 106
```

### A

#### allowExternalURL

Type
:   [Boolean](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Whether this browser will allow external URLs, as opposed to local content.

⚠

This is an experimental feature currently available for testing on Development Branch.
It is not yet decided whether this will ever become available in Stable branch.

```
allowExternalURL = 1;
```

### U

#### url

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   An external (if [allowExternalURL](#allowExternalURL) is enabled) URL to be opened, or a path to a local file to load. Local files are subject to [allowedHTMLLoadURIs[]](Description.ext#CfgCommands "Description.ext").

```
url = "https://arma3.com";
```

## Scripting

ⓘ

See [ctrlWebBrowserAction](ctrlWebBrowserAction "ctrlWebBrowserAction").

### Control Event Handlers

The following event handlers can only be added to CT_WEBBROWSER controls.

#### JSDialog

* **Use on:** Control (CT_WEBBROWSER)
* **Fired on:** Fires when JavaScript triggers an alert() or confirm() dialog.

<params> ["_control", "_isConfirmDialog", "_message"];

The code handling this event can return a [Boolean](Boolean "Boolean") true/false. Which will stop the next Eventhandlers from being triggered, and will be interpreted as a reply to the dialog.  
If the code does not immediately provide a reply, it should return [Nothing](Nothing "Nothing").  
If the code does not return bool, then the script must call [ctrlWebBrowserAction](ctrlWebBrowserAction "ctrlWebBrowserAction") with the "JSDialog" action to reply to the dialog, the WebBrowser will be unresponsive until a reply has been sent.

#### Draw

* **Use on:** Control (CT_WEBBROWSER)
* **Fired on:** Fires when the WebBrowser has drawn a new frame (NOT when the game control displays a new frame)

<params> ["_control"];

#### PageLoaded

* **Use on:** Control (CT_WEBBROWSER)
* **Fired on:** Fires when the current page has finished loading. This only contains the main page, the page may contain content (scripts, images) that will load asynchronously and may not be ready. This fires multiple times, when the current page (URL) was changed or when the browser is Resumed.

<params> ["_control"];

Once PageLoaded is triggered, it is safe to execute JavaScript on the page. Before PageLoaded, the page might not be ready to receive JavaScript and may drop ExecJS requests.

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscWebBrowser

Baseline RscWebBrowser example

```
class RscWebBrowser
{
	type = CT_WEBBROWSER; // 106
	idc = -1;
	deletable = 0;
	style = 0;
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
	allowExternalURL = 1;
	url = "https://arma3.com";
};
```

## Browser Content

The browser is separated into two modes:

* Remote content (i.e. loading external resources using a URL), which can be enabled with the [allowExternalURL](#allowExternalURL) attribute.
* Local content (i.e. loading local HTML files from within a PBO or mission).

### Remote Content

Remote content is considered unsafe. Any browser that uses [allowExternalURL](#allowExternalURL) will prompt the player to allow it being opened.
URLs are limited by the [allowedHTMLLoadURIs[]](Description.ext#CfgCommands "Description.ext") configuration.

### Local Content

Loading Local Content forces the browser into a sandbox mode.  
Players will not receive a permission popup for Local Content.  
Local Content offers a JavaScript API to interact with the game without having to go through SQF.  
Local files are subject to [allowedHTMLLoadURIs[]](Description.ext#CfgCommands "Description.ext").

#### Sandbox

The content is loaded into a [sandboxed](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#sandbox) <iframe> with a [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP).  
  
Any external communication via [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) or [XMLHttpRequest](https://developer.mozilla.org/de/docs/Web/API/XMLHttpRequest) is unavailable.  
Access to [Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) and [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) is unvailable.  
[alert()](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert) and [confirm()](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm) are not directly accessible, but the JavaScript API provides a wrapper.

Content like images, styles, fonts, scripts and media can only be specified inline (in case of scripts and styles) or via [Data URLs](https://developer.mozilla.org/en-US/docs/Web/URI/Schemes/data).

#### JavaScript API

This API is injected into every local content page automatically.

The API offers the following functions (here expressed as TypeScript to clarify argument and return types):

```
class A3API
{
	/**
	 * Loads file from game filesystem.
	 *
	 * @param filePath - Path in game filesystem, without leading backslash
	 * @param maxSize - maximum texture width (used to select Mip)
	 * @returns The image as a data-url
	 */
	static RequestTexture(texturePath: string, maxSize: number): Promise<string>;

	/**
	 * Loads file from game filesystem.
	 *
	 * @param filePath - same as loadFile SQF command
	 * @returns The file content
	 */
	static RequestFile(filePath: string): Promise<string>;

	/**
	 * Loads and preprocesses file from game filesystem.
	 *
	 * @param filePath - same as preprocessFile SQF command
	 * @returns The file content
	 */
	static RequestPreprocessedFile(filePath: string): Promise<string>;

	// Triggers a alert() (Needs to be piped due to https://chromestatus.com/feature/5148698084376576)
	static SendAlert(content: string): void;

	static SendConfirm(content: string): Promise<bool>;
}
```

Example, this is how to load a image out of the game, into JavaScript, and insert it into the page

```
const eWeaponImage = document.createElement('img');
A3API.RequestTexture("A3\\weapons_F\\Rifles\\MX\\data\\UI\\gear_mx_rifle_X_CA.paa", 512).then(imageContent => eWeaponImage.src = imageContent);
document.body.appendChild(eWeaponImage);
```

#### Example HUD

Here is an example of how to create a basic WebBrowser based HUD overlay purely inside a mission file.

Create a basic mission, and place the following files next to the mission.sqm

description.ext:

```
import RscText;
class RscTitles
{
	class HudOverlayUI
	{
		idd = 13371337;
		fadein = 0; // Required parameters for RscTitles
		fadeout = 0;
		duration = 1e+011;

		onLoad = "GHUDOverlay = _this"; // Store our Display in a variable so we can access it from script

		class controls
		{
			class Texture: RscText
			{
				type = 106; // CT_WEBBROWSER
				idc = 1337;
				x = safeZoneX; // Full screen from corner to corner
				y = safeZoneY;
				w = safeZoneW;
				h = safeZoneH;
				url = "file://hudOverlay.html"; // Reference to a file inside our mission
			};
		};
	};
};
```

init.sqf

("MyHudLayer" <call> <BIS_fnc_rscLayer>) <cutRsc> ["HudOverlayUI", "PLAIN"]; // Add our Display to the HUD
<private> _ctrl [=](a___b) ((GHUDOverlay[#](a_hash_b)0) <displayCtrl> 1337);
_ctrl <ctrlAddEventHandler> ["JSDialog", {
<params> ["_control", "_isConfirmDialog", "_message"];
// Insert message as text into the page, by assembling JavaScript code to insert a new element and set its text.
_control <ctrlWebBrowserAction> [
"ExecJS",
<format> ["const eSpan = document.createElement('span'); eSpan.textContent = 'Script says %1!'; document.body.appendChild(eSpan);", _message]
];
<true>; // We need to tell it that we handled the "dialog", by returning true or false.
}];
//_ctrl ctrlWebBrowserAction ["OpenDevConsole"]; // Can open developer console here
//_ctrl ctrlWebBrowserAction ["LoadFile", "hudOverlay.html"]; // Instead of using url= in description.ext, we could also load the file here,
// that way we can open dev console before the page is loaded

hudOverlay.html

```
<!DOCTYPE html>
<html lang="en">
<body>

<script>
// Load the MX Rifle inventory image and add it to the page
const eWeaponImage = document.createElement('img');
A3API.RequestTexture("A3\\weapons_F\\Rifles\\MX\\data\\UI\\gear_mx_rifle_X_CA.paa", 512).then(imageContent => eWeaponImage.src = imageContent);
document.body.appendChild(eWeaponImage);

// Send a message to script
A3API.SendAlert("JavaScript is sending an alert"); // This alert will trigger a JSDialog (Alert Dialog) eventhandler
</script>

</body>
</html>
```

#### Seamless Stop / Resume

When you stop a browser, and resume it again, the browser will have to reload the last page which might take a couple frames. During the reload, the browser might display a few empty.
Inside a ui2texture containing a browser, it is possible to skip/hide these empty frames by also pausing the ui2texture updates.

This code assumes that the displayUpdate calls on the ui2texture, are done with a EachFrame Mission EH.
And also the WebBrowser control is directly inside the ui2texture display.

_ctrl <ctrlWebBrowserAction> ["StopBrowser"];
// Remove the EachFrame handler doing displayUpdate. So our ui2tex will also be frozen
<removeMissionEventHandler> ["EachFrame", (<ctrlParent> _ctrl) <getVariable> "displayUpdateHandler"];

// Resume the browser, it will now start loading the page
<private> _display [=](a___b) <ctrlParent> _ctrl;
_ctrl <ctrlWebBrowserAction> ["ResumeBrowser"];
// Remember when the last browser draw happened, so we can wait for it to become stable (once it stops drawing for a while)
_ctrl <setVariable> ["lastDraw", <diag_frameNo>];
<private> _drawHandlerIndex [=](a___b) _ctrl <ctrlAddEventHandler> ["Draw", {
<params> ["_ctrl"];
_ctrl <setVariable> ["lastDraw", <diag_frameNo>]; // Remember when the last draw happened
}];
// Note that this will not serialize into savegames, and will probably cause errors if Save/Load is involved.
<waitUntil> { ((_ctrl <getVariable> "lastDraw") [+](_) 60) [<](a_less_b) <diag_frameNo> };
//#TODO handle the control becoming null because the UI was closed
// No draw for 60 frames, its probably stable, so we resume updating the ui2tex
// Note that this will not serialize into savegames, and will probably cause errors if Save/Load is involved.
<private> _handlerID [=](a___b) <addMissionEventHandler> ["EachFrame", {<displayUpdate> ([_thisArgs](Magic_Variables#thisArgs)[#](a_hash_b)0)}, [_display]];
_display <setVariable> ["displayUpdateHandler", _handlerID];
_ctrl <ctrlRemoveEventHandler> ["Draw", _drawHandlerIndex]; // Stop listening for draw events

#### Redirecting links into Arma files

You can build a "normal" web page, with "normal" `<a href="..">` links on it and have the links navigate to files that are inside Arma 3.
This JavaScript will redirect all links to the A3API which will make it load the file from the game filesystem.
Just like using "LoadFile" ctrlWebBrowserAction.

```
<script>
document.addEventListener("DOMContentLoaded", () => {
	var allLinks = document.getElementsByTagName("a");
	[...allLinks].forEach((link) => {
		link.onclick = function (e) {
			e.preventDefault();
			var targetUrl = e.currentTarget.getAttribute('href');
			A3API.NavigateTo(targetUrl);
		};
	});
});
</script>

<body>
<a href="arma://MissionSubFolder/index.html">Click me to get to page</a>
</body>
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_WEBBROWSER&oldid=377953>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")