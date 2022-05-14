## User Interface
![image](https://user-images.githubusercontent.com/61888437/167264955-51311629-53b6-4252-be98-90a3edcdaf5d.png)<br>

The clone-frames feature has its own section in the settings menu and contains the following settings/information:
* checkbox to link the clone-frames to a pixel-check trigger:
  * if enabled, clone-frames will only be on screen if the user is on the main 'game-screen' (where you control your character)
  * this option prevents the overlays from covering full-screen menus (e.g. atlas, syndicate board, etc.), without having to toggle them manually

* a list of configured & saved clone-frames:
  * clone-frames can be enabled/disabled individually
  * long-clicking an item on the list will show a preview of the frame
  * right-clicking an item will show options to edit or delete a frame
* click the 'add frame' button to create a new clone-frame<br>
<br>

## Feature Overview
* set up pixel-precise frames to 'project' the enclosed screen-area onto a different part of the screen
* setting up frames can be both precise and quick (three button-presses)
* clone-frames can be customized individually with regards to size, aspect ratio, and opacity
* these frames are click-through, i.e. clicks will not be blocked
  * this means you can also place them closer to the middle of the screen, without fear of misclicking while moving your character<br>
<br>

## Setup
* click 'add frame' in the settings menu to open the clone-frame configuration window
![clone-frame setup](https://user-images.githubusercontent.com/61888437/167267061-0b6e04f5-9fc5-4d71-92a9-172b0d731af0.jpg)<br>
1. move your cursor to the top-left corner of an area you want to clone (example-image: flask area), then press F1 to snapshot that position
2. move your cursor to the bot-right corner of said area, then press F2 to snapshot that position (a thin frame will appear to represent the selected boundaries)
3. move your cursor to the top-left corner of the desired target-area, i.e. the area to project the frame to (example-image: right next to flask area), then press F3 to snapshot that position
4. optionally, you can change the individual coordinates in single-pixel increments for fine-tuning
5. scale the clone-frame according to your needs and set the desired opacity, then click save<br>
<br>

things to consider:
* always choose unique frame names because using the same name will just result in overwriting previous settings saved under that specific name
* theoretically, you can create as many frames as you want, but that will obviously have performance implications
* optimize your layouts in the game first before cloning stuff
  * for example: if you only need to clone two flasks, put them next to each other in game and clone them with a single frame, instead of using two separate ones<br>
<br>

## Management
![image](https://user-images.githubusercontent.com/61888437/167267142-3dab0a11-4fb4-45df-a19b-0f862776e635.png)<br>
created frames are listed in the clone-frames section of the settings menu
<br>

* frames can be individually enabled/disabled when different setups are required, e.g. when switching between characters
* this list is sorted alphabetically, so keep that in mind if you want to group certain frames together
* long-clicking the underlined label will show a preview of the clone-frame
* right-clicking the label will open a context-menu with options to edit or delete the frame
* renaming a frame: click edit -> set a new name -> click save -> there are now two frames with the same settings but different names -> delete the old one<br>
<br>

## Automatic Toggling
* by default, clone-frames will be on screen permanently, potentially covering full-screen menus (e.g. atlas, syndicate board, etc.)
* there is an option to have clone-frames be triggered by a pixel-check, i.e. only showing them when certain screen-criteria are met
  * the only way to reliably check whether the player is on the main 'game-screen' is by scanning the screen for this panel in the top-right corner of the screen:<br>
![image](https://user-images.githubusercontent.com/61888437/167265310-bac363ea-ae00-43df-baf3-6a8fb08eda82.png)<br>
  * as a result, this particular pixel-check is only available while playing with the mini-map in overlay-mode<br>
<br>

## Remarks
* this feature mainly targets PoE's rigidity when it comes to UI-element placement and the fact that vital information is spread quite far across the whole screen
* clone-frames can be used to 'move' UI elements with vital information into more favorable positions