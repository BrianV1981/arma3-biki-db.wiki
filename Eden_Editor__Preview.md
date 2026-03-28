From Bohemia Interactive Community

Category: [Eden Editor: Scenario](offline_stub "Category:Eden Editor: Scenario")

When designing a scenario, it is important to periodically preview it from the player's point of view. This will give you a better picture about what the scenario looks like, how difficult it is and if it is actually fun.

When you return from the preview, the scenario will be in the same state in which you started it. Anything that happened during the preview (e.g. you moving or killing enemies) is reverted.

## Preview Types

### Singleplayer

The most basic type of preview is **Play In Singleplayer**. It starts the scenario from the beginning, starting where the player is placed in the editor. By default, this preview starts after pressing `Return ↵`.

[![3den previewSP.gif](/wikidata/images/9/9e/3den_previewSP.gif)](offline_stub)

### Singleplayer with Briefing

**Play In SP with Briefing** is a variant of singleplayer preview which will show the briefing before the scenario starts, the same as when you start a scenario from the main menu. Please note that the briefing will not appear when you restart the preview from the pause menu.

[![3den previewBriefing.gif](/wikidata/images/1/1d/3den_previewBriefing.gif)](offline_stub)

### Multiplayer

**Play In Multiplayer** allows you to try the scenario on the hosted server, and the other players will be able to join you. If no server exists as yet, you will be prompted to host one before continuing.
After the first use, the `Return ↵` key will be assigned to the multiplayer preview instead.

When you return to the editor from the multiplayer preview, the server will keep running and already connected players will not be kicked out. However, running a singleplayer preview afterwards will terminate the server.

### Singleplayer at Camera Position

**Play In SP at Camera Position** is a debugging option which will start the preview in singleplayer, but teleport the player to the position of the editor camera. If the player is not in a flying vehicle (i.e., a plane or helicopter), the position on the ground below the camera will be picked instead.

[![3den previewCamera.gif](/wikidata/images/c/c0/3den_previewCamera.gif)](offline_stub)

## Preview from the context menu

Context menu available after clicking the **right mouse button** in the scene offers additional debugging preview options.

### Empty Space

When clicked on an empty space, **Play from Here** will start the singleplayer preview and move the player on the selected position on the ground.

:   [![3den previewPosition.gif](/wikidata/images/6/60/3den_previewPosition.gif)](offline_stub)

### Character

When clicked on a character, **Play as the Character** will also trigger the singleplayer preview, but allow the player to control the selected entity instead of his default one.

[![3den previewCharacter.gif](/wikidata/images/6/68/3den_previewCharacter.gif)](offline_stub)

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Preview&oldid=296497>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Scenario](offline_stub "Category:Eden Editor: Scenario")