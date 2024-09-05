You can create your own Wheelsprung levels using the Tiled level editor.
A template is provided here that contains all game objects for Wheelsprung. For example: the player character, coins and the finish-trophy.

![Editor screenshot](images/editor_screenshot.png)

## Installation
1. Download Tiled from https://thorbjorn.itch.io/tiled. The latest version is fine. (version 1.10 or later)
2. Get the Wheelsprung [project template](https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2Fninovanhooff%2Fwheelsprung%2Ftree%2Fmain%2Fsupport%2Feditor) and unzip it somewhere
3. Open The `wheelsprung_template.tiled-project` file.
4. Open the `sample_level.wmj` file. If Tiled complains about an unrecognized file format, make sure you have opened the project (previous step).
5. You should see something similar to the screenshot at the top of this page. Make sure the menu option `View > Views and Toolbars > Tilesets` is enabled. It should show the player character, coin etc in the bottom-right corner of the editor.

## Usage
Wheelsprung uses polygons to build levels. These can only be added to `Object Layers`. Object Layers can be recognized by the purple icon in the `Layers` View in the top-right. If the layers View is not showing, enable the menu option `View > Views and Toolbars > Layers`

> Tip: objects are shown in the color of the layer they belong to. These colors do not affect how the game is played. They can be useful to organize yor work and tell different objects apart.

### Add terrain
The following tools are supported to create terrain:
1. Polygon (P) 
  
    ![Polygon tool icon](images/editor_polygon.png)
1. Rectangle (R)
   
    ![Rectangle tool icon](images/editor_rectangle.png)

> Tip: Even tough Ellipses are not supported in the game, you can use them as templates and trace them with the polygon tool to create sloping ramps etc. It might create a layer to hold these reference shapes and give them their own distinct color. 

### Add game objects
First, select the game object you want to place in the `Tilesets` view. Then, click the `Insert Tile(T)` icon in the toolbar to place it. Only one player and finish-trophy can be placed in a level. If you place more, the last one you place will be used.

> Tip: If you want to skip part of your level while testing, you can place an additional player character at your desired starting point. Just make sure to delete them before finishing your level.

### Add dynamic objects
Dynamic Objects are objects that are affected by gravity and can be moved around by the player.
Some of the [game objects](#Add-game-objects) are dynamic objects and can be added in the regular way.

To create your own Dynamic Objects, use the Rectangle or Ellipse tool to add a shape. Then, in the object properties pane, select `DynamicObject` as the value for the `Class` property.

![Dynamic Objects](images/editor_dynamic_object.png)

Under `Custom properties` You can adjust how the object behaves. Setting low friction is useful for slippery materials like ice. The weight (mass) of the object depends on its size, but can be adjusted with the `massMultiplier` property. A value lower than 1 would suitable for objects made out of cardboard, while higher values could be suitable for steel.

> Note: Adding dynamic objects has a strong impact on performance. Test your level on a playdate device to see how many objects you can add. Typically, this number is 5 or less.

> Note: Only circles and rectangles are supported. Polygons are ignored, and Ellipses that have the `DynamicObject` class applied are converted to circles. 

### Modify objects
The following icons can be used to modify objects

1. Select and Move (S)
  
    ![Select tool icon](images/editor_select_objects.png)
2. Edit Polygons (O)
  
    ![Edit polygon tool icon](images/editor_edit_polygons.png)
3. Flip Horizontal (X) and Vertical (Y)
  
    ![Flip tool icons](images/editor_flip.png)

### Align objects (snapping)
Wheelsprung requires all objects and coordinates to be aligned to the nearest pixel. Furthermore, it can be useful to automatically align objects to the level grid. To turn this on, select one of the options in `View > Snapping`.

### Change level size
The area of the level that is visible in game can be visualized by the `Grid`. Enable `View > Show Grid` to see it.

To change the map size, use the menu option `Map > Resize map...`

> Careful! Beware of the option `Remove objects outside of the map` in the dialog that opens. You might want to uncheck that.

For additional help with using Tiled, head over to the [Tiled User Manual](https://doc.mapeditor.org/en/latest/manual/objects/#). But keep in mind that only Object layers and the tools mentioned here are supported.

### Unsupported tools
Note that the flip and rotation tools are not supported yet for all object types. The editor will show their effect, but the game will ignore the flip and rotation. If you have a need for it, contact me. They should be easy to implement. The ellipse tool could be used to create circles in the future, but currently they are only supported for [Dynamic objects](#add-dynamic-objects).

## Play on Playdate Simulator

1. Get the [Playdate SDK](https://play.date/dev/), which includes the Simulator, and install it.
2. Get the latest version of [wheelsprung/pdx.zip](https://github.com/ninovanhooff/wheelsprung/releases/latest/download/wheelsprung.pdx.zip) and unzip it.
3. Open the wheelsprung.pdx in simulator. This will create the user data folder where you can place your level files
4. Locate the data folder by pressing `cmd/ctrl-B` in the simulator, or use the menu option. Inside it, look for a folder that has wheelsprung in the name, like `com.ninovanhooff.wheelsprung`. It should have a `levels` folder inside it, which may be empty.
5. Back in Tiled, choose `File > Save as..` and save your level as a Wheelsprung map `.wmj` file in the `levels` folder you just found
6. In the simulator, re-open `wheelsprung.pdx` using the restart icon or `cmd/ctrl-R`. Your level should now be listed and playable.

For quick development, you can make your changes in Tiled and use the option `File > Save`. When you restart wheelsprung in the simulator (`cmd/ctrl-R`), the level should be updated.

> Tip: The in-game menu option "restart level" does not reload the changes to the level. For that, you will have to go back to the level select screen and then open the level again.
A quicker way is to restart the game entirely with `cmd/ctrl-R`

> Note: Always use save instead of Export. Some Wheelsprung-specific modifications are only applied when saving.

## Play on a Playdate device
First, develop your level in the simulator as detailed above. Then, you can test it on a real device.

1. Connect your Playdate to your computer using USB, and make sure it is unlocked. When successfully connected, the device menu becomes available. The device indicator also becomes visible underneath the A button.

    ![Device indicator icon](images/device_indicator.png)
2. Install Wheelsprung to the device if you haven't already, using the `Device > Upload Game to Device (cmd/ctrl-U)` menu option. This should create the data folder
3. Open the device's data folder on your computer using the `Device > Boot to Data Disk` menu option
4. Your Playdate now shows up like a usb-storage device called `PLAYDATE`. Save your `.wmj` level file in the `Data > <wheelsprung> > levels` folder.
5. "Eject" the storage medium from your computer, and your Playdate will restart. When you run Wheelsprung now, your level should be listed in the level selector screen.

## Advanced: Use a background image
If you want complete freedom of what your level looks like, it's possible to add a background image. **When adding a background image, all shapes will become invisible in-game and will only be used for collision detection.**

The image you use must have the same dimensions as the level and should not have transparent pixels. The image must be available in `png` format (for use in the editor) and `pdi` format (for use in the game). The workflow for creating levels using a background image is as follows:


1. First, create a regular level with shapes as detailed above. Test it to make sure the level is completable and enjoyable.
2. In Tiled, select `File > Save as Image`.This image can be used as a template in your drawing program of choice. Remember that this image should not have any transparent pixels. Save it as `.png`
3. Convert your image into Playdate image format (.pdi) and save it in the `levels` folder inside Wheelsprung's data folder. This is the same folder as where you `.wmj` level file should be located. See [Simulator](#play-on-playdate-simulator) to find the data folder.
4. Back in Tiled, In the layers panel on the right, add an `Image Layer`
5. In the layer properties panel to the left, select your `.png` image
6. When you save your level as .wmj and restart the simulator, your level should now be playable with background image.

![Adding an image layer](images/editor_image_layer.png)

> Performance tip: For collision detection, shapes are not required; a line is enough. After adding a background image, you can keep the "road surface" of your level while removing the parts of the shape that the player will never touch. To convert a polygon shape to a line, use the Edit Polygon tool (O) and right-click on a line segment. Select `Delete segment` to break up the shape in two lines. 