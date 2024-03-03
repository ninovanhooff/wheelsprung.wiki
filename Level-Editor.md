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

> Tip: objects are shown in the color of the layer they belong to. These colors do not affect how the game is played. They can be useful to organise yor work and tell different objects apart.

### Add terrain
The following tools are supported to create terrain:
1. Polygon (P) 
  
    ![Polygon tool icon](images/editor_polygon.png)
1. Rectangle (R)
   
    ![Rectangle tool icon](images/editor_rectangle.png)

> Tip: Even tough Ellipses / circles are not supported in the game, you can use them as templates and trace them with the polygon tool to create sloping ramps etc. It might create a layer to hold these reference shapes and give them their own distinct color. 

### Add game objects
First, select the game object you want to place in the `Tilesets` view. Then, click the `Insert Tile(T)` icon in the toolbar to place it. Only one player and finish-trophy can be placed in a level. If you place more, the last one you place will be used.

> Tip: If you want to skip part of your level while testing, you can place an additional player character at your desired starting point. Just make sure to delete them before finishing your level.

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

For additional help with using Tiled, head over to the [Tiled User Manual](https://doc.mapeditor.org/en/latest/manual/objects/#). But keep in mind that only Object layers and the tools mentioned here are supported.

### Unsupported tools
Note that the flip and rotation tools are not supported yet. The editor will show their effect, but the game will ignore the flip and rotation. If you have a need for it, contact me. They should be easy to implement. The ellipse tool could be used to create circles in the future.

## Play on Playdate Simulator
For now, only Windows and Mac with Apple silicon are supprted. For Linux and Mac with Intel processors, contact me to see what we can do.

1. Get the [Playdate SDK](https://play.date/dev/), which includes the Simulator, and install it.
2. Get the latest version of [wheelsprung/pdx.zip](https://github.com/ninovanhooff/wheelsprung/releases/latest/download/wheelsprung.pdx.zip) and unzip it.
3. Open the wheelsprung.pdx in simulator. This will create the user data folder where you can place your level files
4. Locate the data folder by pressing `cmd/ctrl-B` in the simulator, or use the menu option. Inside it, look for a folder that has wheelsprung in the name, like `com.ninovanhooff.wheelsprung`. It should have a `levels` folder inside it, which may be empty.
5. Back in Tiled, choose `File > Export as..` and save your level as a JSON map `.tmj` file in the `levels` folder you just found
6. In the simulator, re-open `wheelsprung.pdx` using the restart icon or `cmd/ctrl-R`. Your level should now be listed and playable.

For quick development, you can make your changes in Tiled and use the option `File > Export`. When you restart wheelsprung in the simulator (`cmd/ctrl-R`), the level should be updated.

> Tip: The in-game menu option "restart level" does not reload the changes to the level. For that, you will have to go back to the level select screen and then open the level again.
A quicker way is to restart the game entirely with `cmd/ctrl-R`

## Play on a Playdate device
First, develop your level in the simulator as detailed above. Then, you can test it on a real device.

1. Connect your Playdate to your computer using USB, and make sure it is unlocked. When successfully connected, the device menu becomes available. The device indicator also becomes visible underneath the A button.

    ![Device indicator icon](images/device_indicator.png)
2. Install Wheelsprung to the device if you haven't already, using the `Device > Upload Game to Device (cmd/ctrl-U)` menu option. This should create the data folder
3. Open the device's data folder on your computer using the `Device > Boot to Data Disk` menu option
4. Your Playdate now shows up like a usb-storage device called `PLAYDATE`. Save your `.tmj` level file in the `Data > <wheelsprung> > levels` folder.
5. "Eject" the storage medium from your computer, and your Playdate will restart. When you run Wheelsprung now, your level should be listed in the level selector screen.
