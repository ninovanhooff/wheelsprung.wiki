You can create your own Wheelsprung levels using the Tiled level editor.
A template is provided here that contains all game objects for Wheelsprung. For example: the player character, collectibles and the finish-trophy.

![Editor screenshot](images/editor_screenshot.png)

## Installation
1. Download the Tiled level editor for
   - [Windows 10+](https://github.com/mapeditor/tiled/releases/download/v1.11.0/Tiled-1.11.0_Windows-10+_x86_64.msi)
   - [Mac OS 11+](https://github.com/mapeditor/tiled/releases/download/v1.11.0/Tiled-1.11.0_macOS-11+.zip)
   - Or visit [Itch.io](https://thorbjorn.itch.io/tiled) for older OS versions or to donate to the Tiled project ❤️

2. Get the [Wheelsprung Editor Package](https://github.com/ninovanhooff/wheelsprung/releases/latest/download/wheelsprung_editor.zip) and unzip it somewhere. 
3. Inside the `editor` folder, open the `wheelsprung_template.tiled-project` file. Make sure you enable Extensions. This will allow you to save levels in the `wmj` Wheelsprung level format.
   
   ![Extensions Permission banner](images/extensions-permission-banner.png)

4. Open the `sample_level.wmj` file. If Tiled complains about an unrecognized file format, make sure you have enabled extensions (previous step).
5. You should see something similar to the screenshot at the top of this page. Make sure the menu option `View > Views and Toolbars > Tilesets` is enabled. It should show the player character, peanut etc in the bottom-right corner of the editor.

> Note: The sample level is a good starting point that has a bunch of properties pre-set. Use it as a starting point for your own level instead of creating a new level from scratch. Use `File > Save As` to create a copy of the sample level.

## Usage
Wheelsprung uses polygons to build levels. These can only be added to `Object Layers`. Object Layers can be recognized by the purple icon in the `Layers` View in the top-right. If the layers View is not showing, enable the menu option `View > Views and Toolbars > Layers`

### Add terrain
The following tools are supported to create terrain:
1. Polygon (P) 
  
    ![Polygon tool icon](images/editor_polygon.png)
1. Rectangle (R)
   
    ![Rectangle tool icon](images/editor_rectangle.png)

> Tip: Even tough Ellipses are not supported in the game, you can use them as templates and trace them with the polygon tool to create sloping ramps etc. You might create a layer to hold these reference shapes and give them their own distinct color. 

### Add game objects
First, select the game object you want to place in the `Tilesets` view. Then, click the `Insert Tile(T)` icon in the toolbar to place it. Only one player and finish-trophy can be placed in a level. If you place more, the last one you place will be used.

> Tip: If you want to skip part of your level while testing, you can place an additional player character at your desired starting point. Just make sure to delete it before finishing your level.

### Add dynamic objects
Dynamic Objects are objects that are affected by gravity and can be moved around by the player.
Some of the [game objects](#Add-game-objects) are dynamic objects and can be added in the regular way, with the `Insert Tile(T)` icon.

To create your own Dynamic Objects, use the Rectangle or Ellipse tool to add a shape. Then, in the object properties pane, select `DynamicObject` as the value for the `Class` property.

> Note: Only circles and rectangles are supported. Polygons are ignored, and Ellipses that have the `DynamicObject` class applied are converted to circles. 

![Dynamic Objects](images/editor_dynamic_object.png)

Under `Custom properties` You can adjust how the object behaves. Setting low friction is useful for slippery materials like ice. The weight (mass) of the object depends on its size, but can be adjusted with the `massMultiplier` property. A value lower than 1 would suitable for objects made out of cardboard, while higher values could be suitable for steel.

> Note: Adding dynamic objects has a strong impact on performance. Test your level on a playdate device to see how many objects you can add. Typically, this number is 5 or less.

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

### Unsupported tools
Note that the flip and rotation tools are not supported yet for all object types. The editor will show their effect, but the game will ignore the flip and rotation. If you have a need for it, contact me. They should be easy to implement. The ellipse tool could be used to create circles in the future, but currently they are only supported for [Dynamic objects](#add-dynamic-objects).

### Using Tiled
For additional help with using Tiled, head over to the [Tiled User Manual](https://doc.mapeditor.org/en/stable/manual/objects/). But keep in mind that only Object layers and the tools mentioned here are supported.

## Play on Playdate Simulator

1. Get the [Playdate SDK](https://play.date/dev/), which includes the Simulator, and install it.
2. The [Wheelsprung Editor Package][1] you downloaded earlier also contains a version of the game that can run in the simulator. Open `wheelsprung_nolevels.pdx` in simulator. This will create the user data folder where you can place your level files
3. Locate the data folder by pressing `cmd/ctrl-B` in the simulator, or use the menu option. Inside it, look for a folder that has wheelsprung in the name, like `com.ninovanhooff.wheelsprung`. It should have a `levels` folder inside it, which may be empty.
4. Back in Tiled, choose `File > Save as..` and save your level as a Wheelsprung `.wmj` file in the `levels` folder you just found.
   
   > Note: Always use Save or Save As instead of Export. Some Wheelsprung-specific modifications are only applied when saving, not when exporting.
5. In the simulator, re-open `wheelsprung_nolevels.pdx` using the restart icon or `cmd/ctrl-R`. Your level should now be listed and playable.

For quick development, you can make your changes in Tiled and use the option `File > Save`. When you restart wheelsprung in the simulator (`cmd/ctrl-R`), the level should be updated.

> Tip: The in-game menu option "restart level" does not reload the changes to the level. For that, you will have to go back to the level select screen and then open the level again.
A quicker way is to restart the game entirely with `cmd/ctrl-R`

## Play on a Playdate device
First, develop your level in the simulator as detailed above. Then, you can test it on a real device.

1. Connect your Playdate to your computer using USB, and make sure it is unlocked. When successfully connected, the device menu becomes available. The device indicator also becomes visible underneath the A button.

    ![Device indicator icon](images/device_indicator.png)
2. Install Wheelsprung to the device if you haven't already, using the `Device > Upload Game to Device (cmd/ctrl-U)` menu option. This should create the data folder
3. Open the device's data folder on your computer using the `Device > Boot to Data Disk` menu option
4. Your Playdate now shows up like a usb-storage device called `PLAYDATE`. Save your `.wmj` level file in the `Data > com.ninovanhooff.wheelsprung > levels` folder.
5. "Eject" the storage medium from your computer, and your Playdate will restart. When you run Wheelsprung now, your level should be listed in the level selector screen.

## Advanced: Use a background image
If you want complete freedom of what your level looks like, it's possible to add a background image. **When adding a background image, all shapes will become invisible in-game and will only be used for collision detection.**

The image you use must have the same dimensions as the level and should not have transparent pixels. The image must be available in `png` format (for use in the editor) and `pdi` format (for use in the game). 

To convert your `png` images to `pdi`, look in the `tools` folder inside of the editor folder.
- Windows: Place `convert_assets.bat` in the same folder as the image you want to convert and double-click it.
- Mac: Use the `Playdate Asset Converter` app

The workflow for creating levels using a background image is as follows:


1. First, create a regular level with shapes as detailed above. Test it to make sure the level is completable and enjoyable.
2. In Tiled, select `File > Save as Image`. This image can be used as a template in your drawing program of choice. Remember that this image should not have any transparent pixels. Save it as `.png`
3. Convert your image into Playdate image format (.pdi) using one of the tools mentioned above and save it in the `levels` folder inside Wheelsprung's data folder. This is the same folder as where your `.wmj` level file should be located. See [Simulator](#play-on-playdate-simulator) to find the data folder.
4. Back in Tiled, In the layers panel on the right, add an `Image Layer`
5. In the layer properties panel to the left, select your `.png` image
6. When you save your level as .wmj and restart the simulator, your level should now be playable with background image.

![Adding an image layer](images/editor_image_layer.png)

> Performance tip: For collision detection, shapes are not required; a line is enough. After adding a background image, you can keep the "road surface" of your level while removing the parts of the shape that the player will never touch. To convert a polygon shape to a line, use the Edit Polygon tool (O) and right-click on a line segment. Select `Delete segment` to break up the shape in two lines.

To help you get started with drawing your background image, we have added a folder called `asset-packs` to the editor folder, where you will find objects and characters that were used to illustrate the official levels, like the ones below:

![Asset pack image sample](images/asset_pack_sample.png)

## Advanced: Add optional hints
It is possible to provide an alternative background image to be used for when players get stuck and require some help.
This background image replaces the regular background image when players select "Show hints" from the Game Over screen.

The hints image should be based on the regular background image, but with some hints (arrows, text, ...) painted over it.

1. Before creating a hints image, first make sure you have a [regular background image](#advanced-use-a-background-image)
2. Create your hints image as a png, and convert it to pdi. Save the pdi image to the `levels` folder
3. Add an image layer, and give it the class `HintsBackgroundLayer` in the Properties panel
4. Change the layer order to be above the background image layer
5. Set the `image` property of the image layer to your hint `.png` image
6. You should now have both a background image layer and hints layer

## Advanced: Add Animations

Adding animations works in much the same way as adding images. Please read [the above](#advanced-use-a-background-image) first. Both still images and animations are added using an Image Layer.

### Preparing Assets
The animation you use must be available in the Playdate Image Table format (`.pdt`). Read more about the format [in the Playdate documentation](https://sdk.play.date/2.5.0/Inside%20Playdate.html#C-graphics.imagetable). We support both "sequential"(`-table-<sequenceNumber>`) and "matrix"(`-table-<w>-<h>`) pdt files.

To convert png table format files to `.pdt`, use the same conversion tools as for [images](#advanced-use-a-background-image).

You should also export The first frame of the animation as a `.png` image, for display in the editor. **This file _must_ have a file name ending in `-table-1.png`, even when you use the matrix pdt format.** This is what Wheelsprung uses to differentiate between still images and animations.

Transparency is supported in animations, at the cost of performance and file size. 
Animations without transparency are preferred.

### Usage

Animations are displayed in front of background images and behind all other objects in the level, including the player.

1. Convert your animation into Playdate table format (.pdt) and save it in the `levels` folder inside Wheelsprung's data folder. This is the same folder as where your `.wmj` level file should be located. See [Simulator](#play-on-playdate-simulator) to find the data folder.
1. In Tiled, In the layers panel on the right, add an `Image Layer`
1. In the layer properties panel to the left, select the `.png` image representing the first frame of the animation. Remember that the image name must end in `-table-1.png` to be recognized as an animation. Note this image should not be stored in the `levels` folder, as it is only used by the editor.
2. Move the layer to the desired position with the Offset Layer (M) tool.
   
   ![Offset layer tool](images/editor_offset_layer.png)
3. When you save your level as .wmj and restart the simulator, the first frame of the animation is shown in the level. The animation starts playing when the level is started. The animation will loop indefinitely.

### Control animation parameters

By default, animations start at the first frame and are played back at 25 fps (half the framerate of the game).

To change this, make sure the layer containing your animation has the `AnimationLayer` class applied. At the bottom of the properties panel, extra properties will be added to the `Custom Properties` section.

![Animation Layer properties](images/editor_animation_layer.png)

1. **startFrame** (default: 1)
   The initially displayed frame of the animation. Both 0 and 1 can be used for the first frame, 2 means the second frame and so forth. Use -1 to let the game choose a random startFrame whenever the level is reloaded. This can make your animation look more organic. Consider grass waving in the wind. If all patches of grass are perfectly in sync, it won't look natural.
2. **frameRepeat** (default: 2)
   How many times a frame is repeated before the animation moves onto the next frame.
   You can also look at this as the inverse of the framerate. The game runs at 50 fps. A value of 1
   effectively means 50 fps, 2 means 50/2 = 25 fps, 3 means 50/3 = 16.67 fps etc.<br/>
   A value of 0 means no animation. This can be used to efficiently store a set of still images and pick one of them to display permanently. When used in combination with `startFrame = -1`, this can be used to pick a random flower from an animation containing several flowers, for example.

### Send me your levels!
Did you make a fun level? I'd love to try it. Reach out to me (Nino) in the Playdate Squad Discord, or send an email to wheelsprung [at] gmail.com

[1]: https://github.com/ninovanhooff/wheelsprung/releases/latest/download/wheelsprung_editor.zip