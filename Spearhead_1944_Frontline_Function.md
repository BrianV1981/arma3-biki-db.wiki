From Bohemia Interactive Community

Category: [Spearhead 1944](offline_stub "Category:Spearhead 1944")

[![SPE Frontline Ingame.png](/wikidata/images/thumb/7/76/SPE_Frontline_Ingame.png/500px-SPE_Frontline_Ingame.png)](offline_stub)

## Tutorial

This page explains how to draw a frontline on the map similar to how it is done in the Operation Cobra campaign of the [Spearhead 1944](Spearhead_1944 "Spearhead 1944") CDLC.

ⓘ

As this system is used on the offical Operation Cobra campaign it might undergo changes!

### 1. Create Layer

Create a layer in Eden Editor called Frontline Control Points. This layer is referenced by the function to generate the frontline data points.

### 2. Start Preview

Execute the following code in the [Arma 3: Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") from within [Eden Editor](Eden_Editor "Eden Editor") to create a real-time preview of the frontline. Close the window that shows up for now. We will need it later.

[[], <nil>, "preview"] <call> SPE_MISSIONUTILITYFUNCTIONS_fnc_generateFrontline;

[![SPE Frontline CodeExecution.png](/wikidata/images/thumb/5/53/SPE_Frontline_CodeExecution.png/400px-SPE_Frontline_CodeExecution.png)](offline_stub)

### 3. Create Markers

Inside the layer Frontline Control Points, create as many markers as needed to shape the frontline (The wavy black line).
These markers act as control points for Bézier interpolation and their position will influence the curvature.
The markers will automatically be hidden at mission start.

⚠

The more markers you place, the more accurate your frontline will be, but the calculation will be more expensive and generating the data will take longer.

### 4. Shape Frontline

Now drag the previously placed markers to shape the frontline. You can also add new markers by copy and pasting an existing one.

ⓘ

Don't forget the undo/redo feature of [Eden Editor](Eden_Editor "Eden Editor")!

### 5. Generate Data

Once you are happy with the shape of the frontline, execute the following code again in the [Arma 3: Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") from within [Eden Editor](Eden_Editor "Eden Editor"). Instead of "preview" quality, use "high", "very high" or "ultra" instead.

⚠

Data generation can take several minutes depending on your hardware. It is recommended to not go above "high" quality!

[[], <nil>, "high"] <call> SPE_MISSIONUTILITYFUNCTIONS_fnc_generateFrontline;

### 6. Create Data File

Once the data was generated a window will show. Copy the content of the window and paste it into a script file. Place this script file into your mission folder.
In our case we call it *frontline_data.sqf* and place it into the root of our test scenario.

[![SPE Frontline Data.png](/wikidata/images/thumb/4/4e/SPE_Frontline_Data.png/400px-SPE_Frontline_Data.png)](offline_stub)

### 7. Add Code

Add code that creates frontline for every client to the [init.sqf](init.sqf "init.sqf"). The script has local effect and thus needs to be run on every connecting client.
Clients without [interface](hasInterface "hasInterface") are automatically excluded ([headless clients](Arma_3__Headless_Client "Arma 3: Headless Client"), [dedicated server](isDedicated "isDedicated")).

**init.sqf**

[
<call> <compile> <preprocessFileLineNumbers> "frontline_data.sqf",
<false>, // Don't draw axis area (outside area)
<nil>, // Preview mode is not needed so we ignore it
"ColorRed", // Fill area color
"ColorBlue", // Outside area color (if enabled)
0.5, // Alpha of inside fill markers
0.3 // Alpha of ourside fill markers
] <call> SPE_MISSIONUTILITYFUNCTIONS_fnc_generateFrontline;

ⓘ

If you wanna change the frontline later on you have to repeat step 2 to step 6.

## Function Syntax

### Description

Previews a frontline in Eden Editor, or depending on parameter, generates data for it so it can be created during runtime.

### Syntax

[
data,
drawOutsideArea,
frontlineQuality,
insideMarkerColor,
outsideMarkerColor,
insideMarkerAlpha,
outsideMarkerAlpha,
interpolationQuality
] <call> SPE_MISSIONUTILITYFUNCTIONS_fnc_generateFrontline;

### Parameters

| Parameter Name | Index | Data type | Description | Default value |
| --- | --- | --- | --- | --- |
| data | 0 | [Array](Array "Array") | Data for placing the fill markers inside frontline. If this data is provided the function assumes that the frontline should be created during mission runtime. Leave this empty for previewing in the Editor | [] |
| drawOutsideArea | 1 | [Boolean](Boolean "Boolean") | True to draw axis area, false to not | false |
| frontlineQuality | 2 | [String](String "String") | Quality setting of the exported data  * "preview" - Used for preview, resolution is 500 m * "very low" - Resolution 32 m * "low" - Resolution 16 m * "normal" - Resolution 8 m * "high" - Resolution 4 m - WARNING: Generating data can take several minutes! * "very high" - Resolution 2 m - WARNING: Generating data can take several minutes! * "ultra" - Resolution 1 m - WARNING: Generating data can take several minutes! | "preview" |
| insideMarkerColor | 3 | [String](String "String") | CfgMarker color of the inside fill | "SPE_ColorAllies" |
| outsideMarkerColor | 4 | [String](String "String") | CfgMarker color of the outside fill | "SPE_ColorAxis" |
| insideMarkerAlpha | 5 | [Number](Number "Number") | Alpha of inside marker | 0.6 |
| outsideMarkerAlpha | 6 | [Number](Number "Number") | Alpha of outside marker | 0.6 |
| interpolationQuality | 7 | [Number](Number "Number") | Interpolation quality of the border. Lower value means it is smoother, but generates more data | 0.002 |

## Example Scenario

* [Download](https://drive.google.com/drive/folders/1A0gSMkaNi7Xx7FadH8D9TKrIbFC3UTaz)

## Limitatons

As of [Spearhead 1944](Spearhead_1944 "Spearhead 1944") v1 there are some limitations:

* Only one frontline can be drawn

## Example Frontlines

* [![SPE Frontline Example 1.png](/wikidata/images/thumb/e/ea/SPE_Frontline_Example_1.png/120px-SPE_Frontline_Example_1.png)](offline_stub)
* [![SPE Frontline Example 2.png](/wikidata/images/thumb/a/a9/SPE_Frontline_Example_2.png/120px-SPE_Frontline_Example_2.png)](offline_stub)
* [![SPE Frontline Example 3.png](/wikidata/images/thumb/e/e8/SPE_Frontline_Example_3.png/120px-SPE_Frontline_Example_3.png)](offline_stub)
* [![SPE Frontline Example 4.png](/wikidata/images/thumb/6/6e/SPE_Frontline_Example_4.png/120px-SPE_Frontline_Example_4.png)](offline_stub)

Retrieved from "<https://community.bistudio.com/wiki?title=Spearhead_1944_Frontline_Function&oldid=373504>"

[Category](offline_stub "Special:Categories"):

* [Spearhead 1944](offline_stub "Category:Spearhead 1944")