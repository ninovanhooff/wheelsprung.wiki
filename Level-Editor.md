You can create your own Wheelsprung levels using the Tiled level editor.
A template is provided here that contains all game objects for Wheelsprung. For example: the player character, coins and the finish-trophy.

![Edotor screenshot](images/editor_screenshot.png)

### Installation
1. Download Tiled from https://thorbjorn.itch.io/tiled. The latest version is fine. (version 1.10 or later)
2. Get the Wheelsprung [project template](https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2Fninovanhooff%2Fwheelsprung%2Ftree%2Fmain%2Fsupport%2Feditor) and unzip it somewhere
3. Open The `wheelsprung_template.tiled-project` file.

### Usage
Wheelsprung uses polygons to build levels.

The following tools are supported to create terrain:
1. Polygon (P)
2. Rectangle (R)


and open the provided template
**When using the editor, turn on View > Snapping > Snap to pixels**
The game will crash if you try to load a file that has fractional numbers for coordinates

You can save the levels inside the pdx (inside _levels_) or create a data folder and create a levels folder inside that. That might be a bit tedious, so I'll do a small update to auto-create the data folder before sharing it more broadly