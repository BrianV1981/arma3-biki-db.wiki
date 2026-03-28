Category: [GUI Topics](offline_stub "Category:GUI Topics")

[![](_wikidata_images_thumb_1_19_UI_Size.jpg_200px-UI_Size.jpg)](offline_stub)

Safezone and Absolute proportions (16:10 / Normal)

In [Arma: Cold War Assault](Arma__Cold_War_Assault "Arma: Cold War Assault"), user interface [Displays](Display "Display") were drawn always in 4:3 aspect ratio. Since then, many other aspect ratios became common and interface has to be compatible with them. Currently, interface is base on following variables:

* **Aspect Ratio** - change screen width to fit user's monitor
* **Interface Size** - resize size of interface [Controls](Control "Control"), like menus, hints, cursors, etc. Introduced in [Arma 2](offline_stub "Category:Arma 2").

## Coordinate Systems

Games now contains following two coordinate systems, both of them starting in their top left corner and going bottom right (see picture on right).

* **Absolute** *(red frame)* - based on CWA system. Its always 4:3 and changes together with Interface Size.
  + As absolute area is always centered, [0.5,0.5] is always center a of screen.
* **Safezone** *(black frame)* - actual monitor size. Uses following commands:
  + [safeZoneX](safeZoneX "safeZoneX"), [safeZoneY](safeZoneY "safeZoneY"), [safeZoneW](safeZoneW "safeZoneW") and [safeZoneH](safeZoneH "safeZoneH"), with additional [safeZoneXAbs](safeZoneXAbs "safeZoneXAbs") and [safeZoneWAbs](safeZoneWAbs "safeZoneWAbs") to work with multi-screen size.
  + In case game is running only on one monitor, safeZoneXAbs equals to safezoneX and safezoneWAbs is same as safezoneW.
  + Safezones serves only as references to absolute positions. Result of safezoneX can for example be -0.452381, which means it is left from absolute area.

## Sample configs

Control with following size will cover whole screen (middle screen in case of TripleHead):

```
x = safeZoneX;
y = safeZoneY;
w = safeZoneW;
h = safeZoneH;
```

Following proportions will cover all screens in TripleHead:

```
x = safeZoneXAbs;
y = safeZoneY;
w = safeZoneWAbs;
h = safeZoneH;
```

Creates centered control with 80% width and height:

```
x = safeZoneX + 0.1 * safeZoneW;
y = safeZoneY + 0.1 * safeZoneH;
w = safeZoneW * 0.8;
h = safeZoneH * 0.8;
```

Creates control with absolute width and height, moved 10% from top left screen corner:

```
x = safeZoneX + 0.1 * safeZoneW;
y = safeZoneY + 0.1 * safeZoneH;
w = 0.2;
h = 0.3;
```

Creates the same as above, but aligned to bottom right corner:

```
x = safeZoneX + safeZoneW - 0.2;
y = safeZoneY + safeZoneH - 0.3;
w = 0.2;
h = 0.3;
```

Creates a control that spans the horizontal and is centered on the vertical according to the control's aspect ratio (useful for fullscreen images that shouldn't be stretched but letterboxed). **2** is the aspect ratio:

```
x = safeZoneX;
y = safeZoneY + ((safeZoneH - (safeZoneW / 2 * (4/3))) / 2);
w = safeZoneW;
h = safeZoneH / 2 * (4/3);
```

## User Interface Editor

[User Interface Editor](User_Interface_Editor "User Interface Editor") helps with display creation, enabling designer to place controls in simple WYSIWYG editor and export it afterwards to config format.

## Image gallery

### Aspect Ratio and Interface Size combinations

* [![All aspect ratios / All UI sizes](_wikidata_images_thumb_2_2c_UI_all.jpg_120px-UI_all.jpg)](offline_stub "All aspect ratios / All UI sizes")

  All aspect ratios / All UI sizes
* [![16:10 / Normal](_wikidata_images_thumb_7_76_UI_16-10_Normal.jpg_120px-UI_16-10_Normal.jpg)](offline_stub "16:10 / Normal")

  16:10 / Normal
* [![16:9 / Very Small](_wikidata_images_thumb_e_e9_UI_16-9_VerySmall.jpg_120px-UI_16-9_VerySmall.jpg)](offline_stub "16:9 / Very Small")

  16:9 / Very Small
* [![4:3 / Very Large (Arma:CWA's default)](_wikidata_images_thumb_6_64_UI_4-3_VeryLarge.jpg_120px-UI_4-3_VeryLarge.jpg)](offline_stub "4:3 / Very Large (Arma:CWA's default)")

  4:3 / Very Large ([Arma:CWA](offline_stub "Category:Operation Flashpoint")'s default)
* [![12:3 (TripleHead)](_wikidata_images_thumb_6_6b_UI_12-3.jpg_120px-UI_12-3.jpg)](offline_stub "12:3 (TripleHead)")

  12:3 (TripleHead)

### Video Options

* [![Arma 2 - Interface Size](_wikidata_images_thumb_4_47_UI_options_size_Arma2.jpg_120px-UI_options_size_Arma2.jpg)](offline_stub "Arma 2 - Interface Size")

  Arma 2 - Interface Size
* [![Arma 2 - Aspect Ratio](_wikidata_images_thumb_b_b0_UI_options_aspect_Arma2.jpg_120px-UI_options_aspect_Arma2.jpg)](offline_stub "Arma 2 - Aspect Ratio")

  Arma 2 - Aspect Ratio
* [![Take On Helicopters - Interface Size](_wikidata_images_thumb_6_62_UI_options_size_TakeOn.jpg_120px-UI_options_size_TakeOn.jpg)](offline_stub "Take On Helicopters - Interface Size")

  Take On Helicopters - Interface Size
* [![Take On Helicopters - Aspect Ratio](_wikidata_images_thumb_3_32_UI_options_aspect_TakeOn.jpg_120px-UI_options_aspect_TakeOn.jpg)](offline_stub "Take On Helicopters - Aspect Ratio")

  Take On Helicopters - Aspect Ratio

Retrieved from "<https://community.bistudio.com/wiki?title=SafeZone&oldid=353567>"

[Category](offline_stub "Special:Categories"):

* [GUI Topics](offline_stub "Category:GUI Topics")