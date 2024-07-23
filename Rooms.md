[Home](Home) > Rooms

# Room Editor

The room editor is where the individual room maps can be viewed and edited.

## Layout

![Room Editor](assets/map1.png)

The following is a summary of each part of the room editor:
1. *[Properties](#properties)* - This is where the room properties can be seen and edited.
2. *Editor Tabs* - this is where you can switch betwen the different editor views:
    1. Room Editor (the default view)
    2. [Heightmap Editor](Heightmap)
    3. Tilemap Background (See [3D Map Editor](3DMaps))
    4. Tilemap Foreground (See [3D Map Editor](3DMaps))

    Editor tabs can be re-arranged into a side-by-side view by dragging the applicable tab to the left or right of the window. This is useful if you want a side-by-side view of a map editor and a live preview:

    ![Side-by-side](assets/map22.png)

3. *Block palette* - this is only used when the [3D Map Editor](3DMaps) is active.
4. *Layer properties* - this allows for individual layers to be hidden or made semitransparent - see [Layers](#layers).
5. *Entity view* - this lists all of the entities visible in the room, and provides controls for adding, removing and re-ordering entities. See [Editing Entities](#editing-entities).
6. *Warp view* - this lists all of the warps that are active in the room, and provides controls for adding and removing warps. See [Editing Warps](#editing-warps).
7. *Tile Swap view* - this lists all of the tile swaps and doors that are active in the room, and provides controls for adding and removing tile swaps and doors. See [Editing Tile Swaps](#editing-tile-swaps) and [Editing Doors](#editing-doors).
7. *Room Editor Toolbar* - This provides a number of useful controls for editing the room. See [Toolbar](#toolbar).

### Selectable Items

The following items can be selected in the room editor:

A. *Entities*: these are the moving objects (sprites) that the player interacts with. The entity properties window can be opened by double-clicking on the entity. See [Editing Entities](#editing-entities).

B. *Warps*: these are the floor regions that link two rooms together. Right clicking on a warp region will open up the accompanying room. See [Editing Warps](#editing-warps).

C. *Doors*: these are used to indicate tiles that should be used for the door open effect. When a player opens a door, the foreground cells of the marked region are cleared. The door open effect can be previewed by right clicking the region. See [Editing Doors](#editing-doors).

D. *Tile Swaps*: these are used to indicate tiles that should be copied from source to destination when a specific event occurs. Source regions are marked as blue, and destination regions are marked in red.  The tile swap can be previewed by right clicking either region. See [Editing Tile Swaps](#editing-tile-swaps).

## Layers

![Heightmap Overlay](assets/map2.png)

The layers pane can be used to control the visibility and opacity of individual layers. It can also be used to adjust the overall zoom level:

1. *Zoom* - adjusts the overall zoom level. For best performance, leave this set to 100%.
2. *Background 1* - These control the visibility and opacity of the first background layer. This is the layer that can be edited in the *Background* tab.
3. *Background 2* - These control the visibility and opacity of the second background layer (i.e. the background elements in the foreground tilemap). This comprises all blocks in the *Foreground* tab that do not have the priority bit set.
4. *Foreground* - These control the visibility and opacity of the foreground layer (i.e. the foreground elements in the foreground tilemap). This comprises all blocks in the *Foreground* tab that have the priority bit set.
5. *Sprites* - This controls the opacity and visibility of all entities.
6. *Heightmap* - This shows a 3D overlay of the heightmap, showing the height of each cell. The colours of each cell have a specific meaning:
    * **Green:** Can be freely travelled on by the player and NPCs.
    * **Blue:** Can be freely travelled on by the player, however, NPCs and enemies cannot travel over these cells.
    * **Purple:** Same as blue. Signifies locked doors.
    * **Red:** Cells are blocked for the player as well as NPCs.
    * **Yellow:** Used to mark predefined tracks for rafts.

    The height of each cell is also used by the game to calculate the depth perception effect - i.e. it is used to determine whether an entity should be placed in front of or behind the foreground layer.

    Cells containing a number have a special effect. These numbers are discussed in more detail in the [Heightmap](Heightmap) section.

## Toolbar

![Toolbar](assets/map3.png)

1. *Toggle Alpha Transparency* - toggles between black and grey/white checkerboard for showing transparent regions.
2. *Toggle Entities* - toggles the visibility of all entities.
3. *Toggle Entity Hitboxes* - toggles the visibility of all entity hitboxes (with the exception of the selected entity).
4. *Toggle Warps* - toggles the visibility of all warps.
5. *Toggle Tile Swaps* - toggles the visibility of all tile swaps and doors.
6. *Open Flag Editor* - opens the flag editor. See the [Flag Editor](#editing-flags) section.
7. *Open Chest Editor* - opens the chest editor. See the [Chest Editor](#editing-chests) section.
8. *Open Dialogue Editor* - opens the dialogue editor. See the [Dialogue Editor](#editing-dialogue) section.
9. *Open Tile Swap Editor* - opens the tile swap editor. See the [Tile Swap Editing](#editing-tile-swaps) and [Door Editing](#editing-doors) sections.
10. *Open Selection Properties* - opens the properties window for the currenty selected element. See the [Entity Properties](#entity-properties), [Warp Properties](#warp-properties), [Tile Swap Properties](#tile-swap-properties) and [Door Properties](#door-properties) sections.
11. *Toggle Layers Pane* - Toggles the visibility of the [Layers](#layers) pane.
12. *Toggle Entities Pane* - Toggles the visibility of the [Entities](#editing-entities) pane.
13. *Toggle Warps Pane* - Toggles the visibility of the [Warps](#editing-warps) pane.
14. *Toggle Tile Swap Pane* - Toggles the visibility of the [Tile Swaps](#editing-tile-swaps) pane.
15. *Toggle Block Palette* - Toggles the visibility of the block palette.
16. *Show Errors Window* - Shows the [Errors](#errors) dialog box.

## Editing Entities

![Entities Pane](assets/map5.png)

### Entity Properties

![Entity Properties](assets/map4.png)

## Editing Warps

![Warps Pane](assets/map6.png)

### Warp Properties

![Warps Pane](assets/map8.png)

## Editing Tile Swaps

![Warps Pane](assets/map7.png)

### Tile Swap Properties

![Warps Pane](assets/map9.png)

## Editing Doors

### Door Properties

![Warps Pane](assets/map10.png)

## Editing Flags

![Warps Pane](assets/map11.png)

## Editing Chests

![Warps Pane](assets/map12.png)

## Editing Dialogue

![Warps Pane](assets/map13.png)

## Errors

![Warps Pane](assets/map14.png)

## Properties

| Property           | Description                         |
|--------------------|-------------------------------------|
| Name               | The name of the room                |
| Room Number        | The index number for the room       |
| Tileset            | The tileset to be used for the room |
| Room Palette       | The palette to be used for the room |
| Primary Blockset   | The primary blockset to be used for the room |
| Secondary Blockset | The secondary blockset to be used for the room |
| BGM                | The background music for the room   |
| Map                | The map to be used for the room. Note that maps and rooms are independent. The same map can be used by many rooms. |
| Unknown Parameter 1 | Unknown parameter with no known effect, seems to always be zero |
| Unknown Parameter 2 | Unknown parameter with no known effect, seems to always be zero |
| Z Begin            | Floor height of the room. this affects when pits are triggered. |
| Z End              | Ceiling height of the room. this affects when elevators are triggered and where Nigel spawns after falling down a pit. |
| Heightmap Left Offset | "Left" (NW) offset of the heightmap relative to the tilemap, in cells. |
| Heightmap Top Offset | "Top" (NE) offset of the heightmap relative to the tilemap, in cells. |
| Heightmap Width | "Width" of the heightmap in the SE-NW direction, in cells. |
| Heightmap Height | "Height" of the heightmap in the SW-NE direction, in cells. |
| Tilemap Width | "Width" of the tilemap in the SE-NW direction, in blocks. |
| Tilemap Height | "Height" of the tilemap in the SW-NE direction, in blocks. |
| Fall Destination | The room that will be warped to if Nigel falls down a pit. Can be set to <NONE> to indicate no room. |
| Climb Destination | The room that will be warped to if Nigel climbs up. Can be set to <NONE> to indicate no room. |
| Visit Flag | The flag used to indicate the room has been visited. Used by the Oracle Stone as well as for activating tree warps. |
| Paired Tree | Set to the other side of the tree warp pair, in the case of a tree. |
| Tree active flag begin | The flag to check for activating the tree warp. |
| Lantern Room | Checked if the room is dark, and can be illuminated with the lantern. |
| Lantern Activate Flag | The flag to use to mark that the room has been lit with the lantern. |
| Has Tree | Ticked if the current room contains a warp tree. |
| Is Shop/Church/Inn | Ticked if the current room is a shop/church/inn and should follow the shop script routines. |
| Lifestock for sale | Ticked if the shop has a one-time lifestock available for purchase. |
| Lifestock sold flag | The flag used to indicate if the lifestock has been sold. |
| Save Location String | The string used to indicate the save game location in the file load screen. |
| Island Location String | The string used to indicate the player's position on the island map. |
| Island Position | The position on the island map that will be marked. |


## Keyboard Reference

|Key                       | Function                                             |
|---------------------------|------------------------------------------------------|
| `Esc`                     | Clear selection                                      |
| `Tab`, `.`                | Select next entity                                   |
| `Shift + Tab`, `,`        | Select previous entity                               |
| `Ctrl + Tab`, `>`         | Select next warp                                     |
| `Ctrl + Shift + Tab`, `<` | Select previous warp                                 |
| `Enter`                   | Open selection properties                            |
| `Up`, `W`                 | Move selection 'up' (NW)                             |
| `Down`, `S`               | Move selection 'down' (SE)                           |
| `Left`, `A`               | Move selection 'left' (SW)                           |
| `Right`, `D`              | Move selection 'right' (NE)                          |
| `Page Up`, `Page Down`    | Entity: Move entity up/down vertically               |
| `Page Up`, `Page Down`    | Warp: Change warp size                               |
| `+`, `-`                  | Entity: increment / decrement type                   |
| `+`, `-`                  | Warp: increment / decrement warp type                |
| `R`, `Shift + R`          | Entity: rotate clockwise / anticlockwise             |
| `P`, `Shift + P`          | Entity: change selection palette                     |
| `[`, `]`                  | Entity: change order in list                         |
| `Shift + Delete`          | Delete selected item                                 |
| `Insert`                  | Insert new entity                                    |
| `Shift + Insert`          | Insert new warp                                      |
