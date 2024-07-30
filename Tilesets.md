[Home](Home) > Tilesets

# Tileset Editor

The tileset editor allows you to view and edit the tilesets used for the various room maps.

![Tileset Editor](assets/tileset1.png)

The editor is divided into five main sections:
1. *Tile editor* - this is where the individual tile pixels can be edited for the selected tile. Use the left mouse button to set the current pixel to the primary colour, and the right mouse button to set the current pixel to the secondary colour.
2. *Tileset editor* - this is where an individual tile in the tileset can be selected for editing in the *Tile editor*. Tiles can also be added, deleted and rearranged here.
3. *Palette editor* - This allows the selection of a primary (left-click) and secondary (right-click) colour for tile editing. Double clicking on a colour will allow the user to change that colour in the palette.
4. *Toolbar* - This contains various controls for viewing and editing the tiles.

## Toolbar

![Tileset Toolbar](assets/tileset2.png)

The tileset toolbar provides tools for working with tiles.

1. *Toggle Tile editor pixel grid* - this toggles the pixel grid in the tile editor.
2. *Pencil tool* - this allows for drawing of individual pixels in the tile editor.
3. *Toggle Tileset editor tile grid* - toggles the visibility of the tile grid in the tileset editor.
4. *Toggle tile numbers* - toggles the appearance of tile numbers next to each tile.
5. *Toggle alpha transparency* - toggles the transparent background colour between grey/white checkerboard and solid black.
6. *Insert tile before* - inserts a blank tile before the current selection.
7. *Insert tile after* - inserts a blank tile immediately after the current selection.
8. *Insert tile at end* - inserts a blank tile at the end of the tileset.
9. *Delete tile* - removes the currently selected tile from the tileset.
10. *Swap tile* - swaps the currently selected tile with the next selected tile.
11. *Cut* - copies the currently selected tile to the clipboard, and then erases that tile from the tileset.
12. *Copy* - copies the currently selected tile to the clipboard.
13. *Paste* - overwrites the currently selected tile with the contents of the clipboard.
14. *Zoom* - adjusts the zoom level of the tileset editor.

## Palettes

The currently enabled palette can be selected in the properties pane. Palettes marked in **bold** in the dropdown are palettes that have been used with this tileset previously.

Note that changing the tileset in the properties only affects the editor view. The mapping of palettes to tilesets is done per room in the [Room Editor](Rooms).

The individual palette colours are shown at the bottom of the screen, in the Palette Editor. Left-clicking a colour sets it as the primary colour, and right-clicking sets it as the secondary colour.

The `L` character in some palette colours indicates that the colour is "locked" - i.e. it is part of a default palette that can't be edited. Colour swatches that do not contain the `L` character can be modified by double-clicking on the colour. This brings up the standard system colour-picker dialogue window. Note that the colour may differ slightly from what was selected, as all colours are converted to one of the 512 usable Sega Megadrive/Genesis colours.

Note that any changes to the palette are permanent, and will affect any other tilesets that use the same palette.

Palettes can also be viewed and edited in the [Palette Editor](Palettes).

## Properties

There are a few properties that can be examined and set for each tileset:

| Property name     | Description                 |
|-------------------|-----------------------------|
| Name              | The name of the tileset |
| Start Address     | The start address of the tileset in ROM |
| End Address       | The end address of the tileset in ROM |
| Filename          | The filename of the tileset |
| Original size     | The compressed size of the tileset, in bytes |
| Uncompressed size | The uncompressed size of the tileset, in bytes |
| Palette           | The palette to be used for displaying the tileset. |
| Colour indicies   | This sets the mapping between the palette colours and the colours used in the tileset. This is most useful for low bitdepth tilesets - e.g. fonts. Note that this setting only affects the visualisation of the tileset and changes to this setting are not permanent. Permanently changing the colour mapping requires some assembly editing. |
| LZ77 Compressed   | Indicates whether the tileset is LZ77 compressed |
| Tile Count        | The total count of the tiles in the tileset |
| Tile Width        | The width of the tiles, in pixels |
| Tile Height       | The height of the tiles, in pixels |
| Tile bitdepth     | The number of bits per pixel used. Four is the maximum, and indicates 16 possible colours per pixel. |
| Tile Block Layout | For more complex tilesets, this indicates how individual tiles are mapped into blocks. |

## Animated Tilesets

![Animated Tileset](assets/tileset3.png)

Tilset animation (e.g. water, flames) is achieved through the use of one or more secondary uncompressed tilesets, in addition to the primary (static, compressed) tileset.

Each secondary tileset contians some additional properties that tells the game how these additional tiles relate to the main tileset:

| Property name         | Description                 |
|-----------------------|-----------------------------|
| Base Tileset          | The index of the base tileset that the animation is applied to. |
| Start from tile       | The tile index of the first tile that the animation should be applied to. |
| Number of tiles       | The total number of tiles used in each frame of the animation. Needs to be a multiple of 2. |
| Number of frames      | The total number of frames used in this animation. The total size of the tileset should equal the product of the frame count and the tiles per frame count. |
| Animation Speed (FPS) | The rate at which the animation frames are cycled. |
