You can create your own Wheelsprung levels using the Tiled level editor.
A template is provided here that contains all game objects for Wheelsprung. For example: the player character, coins and the finish-trophy.

![Editor screenshot](images/editor_screenshot.png)

## Installation
1. Download Tiled from https://thorbjorn.itch.io/tiled. The latest version is fine. (version 1.10 or later)
2. Get the Wheelsprung [project template](https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2Fninovanhooff%2Fwheelsprung%2Ftree%2Fmain%2Fsupport%2Feditor) and unzip it somewhere
3. Open The `wheelsprung_template.tiled-project` file.
4. You see something similar to the screenshot at the top of this page. Make sure the menu option `View > Views and Toolbars > Tilesets` is enabled. It should show the player character, coin etc in the bottom-right corner of the editor.

## Usage
Wheelsprung uses polygons to build levels. These can only be added to `Object Layers`. These can be recognised by the purple icon in the `Layers` View in the top-right. If the layers View is not showing, enable the menu option `View > Views and Toolbars > Layers`

### Add terrain
The following tools are supported to create terrain:
1. Polygon (P) 
  
    ![Polygon tool icon](images/editor_polygon.png)
1. Rectangle (R)
   
    ![Rectangle tool icon](images/editor_rectangle.png)

### Add game objects
First, select the game object you want to place in the `Tilesets` view. Then, click the `Insert Tile(T)` icon in the toolbar to place it. Only one player and finish-trophy can be placed in a level. If you place more, the last one you place will be used.

### Modify objects
The following icons can be used to modify objects

1. Select and Move (S)
  
    ![Select tool icon](images/editor_select_objects.png)
2. Edit Polygons (O)
  
    ![Edit polygon tool icon](images/editor_edit_polygons.png)
3. Flip Player character (X)
  
    ![Flip horizontal tool icon](images/editor_flip_horizontal.png)

### Changing level size
The area of the level that is visible in game can be visiualized by the `Grid`. Enable `View > Show Grid` to see it.

To change the map size, use the menu option `Map > Resize map...`

> Careful! Beware of the option `Remove objects outside of the map` in the dialog that opens. You might want to uncheck that.

For additional help with using Tiled, had over to the [Tiled User Manual](https://doc.mapeditor.org/en/latest/manual/objects/#). But keep in mind thhat only Object layers and the tools mentioned here are supported.

### Unsupported tools
Note that the flip and rotation tools are not supported yet. The editor will show their effect, but the game will ignore the flip and rotation. If you have a need for it, contact me. They should be easy to implement. The ellipse tool could be used to create circles in the future.

## Play in Simulator


> Tip: If you want to skip part of your level while testing, you can place an additional player character at your desired starting point. Just make sure to delete them before finishing your level
## Play on device


and open the provided template
**When using the editor, turn on View > Snapping > Snap to pixels**
The game will crash if you try to load a file that has fractional numbers for coordinates

You can save the levels inside the pdx (inside _levels_) or create a data folder and create a levels folder inside that. That might be a bit tedious, so I'll do a small update to auto-create the data folder before sharing it more broadly