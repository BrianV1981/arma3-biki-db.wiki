From Bohemia Interactive Community

Category: [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")

Actions are engine operations used by [Menu Bar](Eden_Editor__Menu_Bar "Eden Editor: Menu Bar") and are available for scripting.

Perform an action:

<do3DENAction> "actionName"

Get action state, can be 0 or 1. Available only for selected actions (see the **State** column below); when an action doesn't have any state, -1 is returned.

<get3DENActionState> "actionName"

Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") some actions can also have an argument. See syntax 2 of [do3DENAction](do3DENAction "do3DENAction").

| Action | Description | State | Argument |
| --- | --- | --- | --- |
| AddCustomConnection | No implemented. Can only happen through context menu. | Unchecked |  |
| AddRandomStart | Initializes the *Set Random Start* action. Same as if selecting the option in the context menu. At least one marker must be selected. | Unchecked |  |
| AddUnitToSel | Add entity under cursor to selection, the same as when you press `Ctrl` + Left Mouse Button on an entity |  |  |
| AddWaypoint | Add quick waypoint to currently selected entities / groups. The same as when you press `⇧ Shift` + Right Mouse Button. |  |  |
| CenterCameraOnPlayer | Move camera to player's position. |  |  |
| ChangeSeat | No implemented. Can only happen through context menu. | Unchecked |  |
| ClearSelections | Cancel the current selection. |  |  |
| CopyUnit | Copy all selected entities. The same as when you press `Ctrl` + `C`. |  |  |
| CreateAndChangeComment | Create a [comment](Eden_Editor__Comment "Eden Editor: Comment") under cursor and open its attributes window. |  |  |
| CreateComment | Create a [comment](Eden_Editor__Comment "Eden Editor: Comment") under cursor. |  |  |
| CreateCustomComposition | Create a [composition](Eden_Editor__Custom_Composition "Eden Editor: Custom Composition") from selected objects. |  |  |
| CreateTextFile | Creates a text file in the scenario folder. | Unchecked | [HashMap](HashMap "HashMap") with the following keys:   * name: [String](String "String") - name of the file. Maximum length 64 characters. Can only contain A-z0-9_- characters. Name is force-prefixed with generated_ * folder: [String](String "String") - (optional, default "") - name of the subfolder. Only one level is supported. Maximum allowed characters 16. Can only contain A-z0-9_- characters * content: [String](String "String") - content of the file     <private> _par [=](a___b) <createHashMap>; _par <set> ["name", "testfile"]; _par <set> ["folder", "subfolder"]; _par <set> ["content", "R3voing"]; <do3DENAction> ["CreateTextFile", _par]; |
| CutUnit | Cut all selected entities. The same as when you press `Ctrl` + `X`. |  |  |
| DeleteCustomComposition | Delete a [composition](Eden_Editor__Custom_Composition "Eden Editor: Custom Composition"). |  |  |
| DeleteUnits | Delete all selected entities. The same as when you press `Del`. |  |  |
| EditCustomComposition | Edit a [composition](Eden_Editor__Custom_Composition "Eden Editor: Custom Composition"). |  |  |
| Exit3DEN | Exit the Eden Editor, with a prompt asking for confirmation being displayed first. The same as when you press `Esc`. |  |  |
| ForceToFormation | Move all selected group members to their default formation positions. |  |  |
| GroupWith | Initializes the *Group With* action. Same as if selecting the option in the context menu. At least one group must be selected. | Unchecked |  |
| LevelOutObjects | Orient all selected entities to sea normal. |  |  |
| LevelWithSurface | Orient all selected entities to terrain normal. |  |  |
| MissionExportMP | Export the scenario to multiplayer scenarios. |  |  |
| MissionExportSP | Export the scenario to scenario scenarios. |  |  |
| MissionLoad | Show "Open Scenario" window. |  |  |
| MissionMerge | Opens the merge UI. | Unchecked |  |
| MissionNew | Show "New Scenario" window. |  |  |
| MissionPartIntro | Select *Intro* [phase](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases"). | Checked |  |
| MissionPartMission | Select *Scenario* [phase](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases"). | Checked |  |
| MissionPartOutroLoose | Select *Outro - Lose* [phase](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases"). | Checked |  |
| MissionPartOutroWin | Select *Outro - Win* [phase](Eden_Editor__Scenario_Phases "Eden Editor: Scenario Phases"). | Checked |  |
| MissionPreview | Preview the scenario in singleplayer. |  |  |
| MissionPreviewBriefing | Preview the scenario in singleplayer with briefing. |  |  |
| MissionPreviewMP | Preview the scenario in multiplayer. |  |  |
| MissionSave | Save the scenario. If it has not been saved yet, open "Save Scenario" window. |  |  |
| MissionSaveAs | Open "Save Scenario" window. |  |  |
| MoveGridDecrease | Decreases the move grid by 0.25 m. If this grid doesn't exist a new entry is added to the drop down menu in the toolbar (3.75 m (Custom)). Also triggers OnMoveGridDecrease event. | Unchecked |  |
| MoveGridIncrease | Increases the move grid by 0.25 m. If this grid doesn't exist a new entry is added to the drop down menu in the toolbar (3.75 m (Custom)). Also triggers OnMoveGridIncrease event. | Unchecked |  |
| MoveGridToggle | Toggle translation grid. | Checked |  |
| OpenAttributes | Open [attributes](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes") of selected entities. |  |  |
| OpenIntelDisplay | Opens the Edit: Environment UI. | Unchecked |  |
| OpenRequiredAddons | Opens the required addons UI. | Unchecked |  |
| OpenSteamPublishDialog | Open Steam Publish Options window. |  |  |
| OptionsAudio | Open Audio Options window. |  |  |
| OptionsControls | Open Controls Options window. |  |  |
| OptionsGame | Open Game Options window. |  |  |
| OptionsVideo | Open Video Options window. |  |  |
| PasteUnit | Paste copied entities. The same as when you press `Ctrl` + `V`. |  |  |
| PasteUnitOrig | Paste copied entities on their original positions. The same as when you press `Ctrl` + `⇧ Shift` + `V`.  ⚠  Keep in mind that *Surface Snapping* and the selected *Vertical Mode* will influence the positioning when pasting! |  |  |
| PublishCustomComposition | Opens the Workshop Composition Management UI. At least one custom composition has to be selected in the asset browser (right panel). | Unchecked |  |
| Redo | Redo the undone operation. |  |  |
| RestoreEditTreeExpansion | Restores previous state of the nodes in the entity browser (left panel). | Unchecked |  |
| RotateGridDecrease | Decreases the rotation grid by 5°. If this grid doesn't exist a new entry is added to the drop down menu in the toolbar (15 ° (Custom)). Also triggers OnRotateGridDecrease event. | Unchecked |  |
| RotateGridIncrease | Decreases the rotation grid by 5°. If this grid doesn't exist a new entry is added to the drop down menu in the toolbar (15 ° (Custom)). Also triggers OnRotateGridIncrease event. | Unchecked |  |
| RotateGridToggle | Toggle rotation grid. | Checked |  |
| ScaleGridToggle | Toggle area scaling grid. | Checked |  |
| SearchCreate | Switch focus to [asset browser](Eden_Editor__Asset_Browser "Eden Editor: Asset Browser") search field. |  |  |
| SearchEdit | Switch focus to entity list search field. |  |  |
| SelectAllOnScreen | Select all entities currently visible on the screen. |  |  |
| SelectGroupMode | Select the *Compositions* mode. The same as when you press `F2`. | Checked |  |
| SelectLayerAllDescendants | Select all entities in selected layers and all sub-layers. |  |  |
| SelectLayerChildren | Select all entities directly in selected layers. |  |  |
| SelectMarkerMode | Select the *Markers* mode. The same as when you press `F6`. | Checked |  |
| SelectModuleMode | Select the *Systems* mode. The same as when you press `F5`. | Checked |  |
| SelectObjectMode | Select the *Objects* mode. The same as when you press `F1`. | Checked |  |
| SelectSubmode1 | Select the first sub-mode. Based on the selected mode; for example it is *BLUFOR* when *Objects* mode is selected. | Checked |  |
| SelectSubmode2 | Select the second submode. Based on the selected mode; for example it is *OPFOR* when *Objects* mode is selected. | Checked |  |
| SelectSubmode3 | Select the third sub-mode. Based on the selected mode; for example it is *Independent* when *Objects* mode is selected. | Checked |  |
| SelectSubmode4 | Select the fourth sub-mode. Based on the selected mode; for example it is *Civilian* when *Objects* mode is selected. | Checked |  |
| SelectSubmode5 | Select the fifth sub-mode. Based on the selected mode; for example it is *Props* when *Objects* mode is selected. | Checked |  |
| SelectSubmode6 | Select the sixth sub-mode. Based on the selected mode; for example it is *Custom* when *Compositions* mode is selected. | Checked |  |
| SelectTriggerMode | Select the *Triggers* mode. The same as when you press `F3`. | Checked |  |
| SelectUnit | Select the entity under cursor. |  |  |
| SelectWaypointMode | Select the *Waypoints* mode. The same as when you press `F4`. | Checked |  |
| SetFlyingHeight | Move selected entities to default flying height. Only available for flying objects, i.e., planes and helicopters. |  |  |
| SetTriggerOwner | Initializes the *Set Trigger Owner* action. Same as if selecting the option in the context menu. At least one trigger must be selected. | Unchecked |  |
| SetWaypointActivation | Initializes the *Set Waypoint Activation* action. Same as if selecting the option in the context menu. At least one waypoint must be selected. | Unchecked |  |
| SnapToSurface | Snap selected entities to the ground. |  |  |
| SubmodeToggle | Toggle sub-mode (browse through all available ones). |  |  |
| SurfaceSnapDisable | Toggle surface snap off. |  |  |
| SurfaceSnapEnable | Toggle surface snap on. |  |  |
| SurfaceSnapToggle | Toggle surface snap on/off. | Checked |  |
| SyncWith | Initializes the *Synch With* action. Same as if selecting the option in the context menu. At least syncable entity must be selected. | Unchecked |  |
| ToggleMap | Toggle map on/off. | Checked |  |
| ToggleMapIDs | Toggle map IDs on/off. | Checked |  |
| ToggleMapTextures | Toggle map textures on/off. | Checked |  |
| TogglePlaceEmptyVehicle | Toggle place empty vehicles on/off. | Checked |  |
| ToggleUnitSel | Toggle entity selection on/off. |  |  |
| ToggleVegetion | Toggles vegetation on/off. |  |  |
| Undo | Undo the last operation. |  |  |
| Unknown | Engine placeholder. Not implemented. | Unchecked |  |
| VerticalASL | Set vertical mode to ASL (Above Sea Level). | Checked |  |
| VerticalATL | Set vertical mode to ATL (Above Terrain Level). | Checked |  |
| VerticalToggle | Toggle vertical mode. | Checked |  |
| WidgetArea | Toggle [area widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") on. | Checked |  |
| WidgetCoord | Toggle [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") coordinate space between global and local. | Checked |  |
| WidgetNone | Toggle [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") off. | Checked |  |
| WidgetRotation | Toggle [rotation widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") on. | Checked |  |
| WidgetScale | Toggle [scaling widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") on. | Checked |  |
| WidgetSpaceLocal | Set [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") coordinate space to local. |  |  |
| WidgetSpaceWorld | Set [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") coordinate space to global. |  |  |
| WidgetToggle | Toggle [widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") (browse through all available widget types). |  |  |
| WidgetTranslation | Toggle [translation widget](Eden_Editor__Transformation_Widget "Eden Editor: Transformation Widget") on. | Checked |

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Actions&oldid=378239>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")