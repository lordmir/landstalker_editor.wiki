# The String Editor

The string editor allows you to edit any of the strings in the game.

## Sections

The string editor can be opened by navigating to the Strings section in the Browser pane. The strings are divided into N sections:

1. Compressed Strings - the main string bank. Contains all the text that you see when interacting with characters, etc.
2. Character Names - the names of the various NPCs that you encounter in the game.
3. Special Character Names - the names of some of the main characters and the various bosses.
4. Default Character Name - what string is used when a nameless character speaks (usually '*')
5. Item Names - the names of the various items.
6. Menu Strings - the strings that appear when interacting with the various in-game menus, as well as the names of the towns that appear on the load game screen / island map.
7. Intro Strings - the captions that appear during the game introduction, along with their screen position and display time.
8. End Credit Strings - The end credits for the game.
9. System Strings - The text used for the region detect code (if present).

## Editing Strings

Strings can be edited by navigating to the applicable string and doing a slow double-click or by pressing Enter.

Special Characters are denoted by a two-digit hex code enclosed in curly braces. The following special characters exist in the English versions of the ROM:

| Code | Meaning                                   |
|------|-------------------------------------------|
|`{56}`| Cursor Position                           |
|`{57}`| Newline                                   |
|`{58}`| Yes/No Prompt                             |
|`{59}`| Pause                                     |
|`{5A}`| Numeric Variable                          |
|`{5B}`| Speaker Name                              |
|`{5E}`| End String                                |
|`{5F}`| Item Name                                 |
|`{62}`| Textbox flashing down arrow.              |
|`{64}`| Script Trigger                            |

## Intro Strings

Each intro string is divided in two halves, with separate on-screen positions. Each half can have a maximum of 16 characters. The display time is reported in frames.

## Exporting / Importing Strings

The string data for the current section can be exported by navigating to File > Export Strings. Each string is separated by a newline.

In case of string sections with more data (e.g. intro strings, end credit strings), the text is stored as CSV.

The files can be imported again by navigating to File > Import Strings.
