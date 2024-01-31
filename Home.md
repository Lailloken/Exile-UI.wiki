## Initial Setup / Quick-start Guide
- switching from v1.30 or older to v1.50+ requires a clean installation

- if you're using 3rd-party apps to change the game client's window, disable them

  - this script can also apply custom resolutions, or remove window borders

- set the game client to `windowed fullscreen` or `windowed` with a vertical resolution of 720p, 900p, 1080p, 1200p, 1440p, 1600p, 1800p, or 2160p **`and click save`**
  - it's not so important which resolution you pick, only that you pick a standardized one (you can force a custom one later on, if preferred)
<br>

- launch `Lailloken UI.ahk`
- a toolbar will appear in the top-left corner of the client  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e65289b8-78a3-438f-8a0a-b07b7af111e9)

  - this can be placed anywhere on the screen by dragging the cogwheel icon

  - click the cogwheel icon to open the settings menu, right-click it to toggle the toolbar's orientation between horizontal and vertical
  - long-click the green button to restart the tool, long-click the red button to close it
  - subtle update notifications will be sent through this toolbar: it will turn green to signal that updates are available in the `updater` section of the settings menu (if automatic update-checks are enabled)
<br>

- in the `general` section of the settings menu, there are options to modify the client window with regards to resolution and/or window-mode
  - these settings will be automatically applied whenever the script is launched, or whenever the game-client is (re)started while the script is already running

  - it's important to set these up at the very beginning and to stick with them
  - changing the resolution in the future may reset the settings of certain features and may require re-doing everything
<br>

- open the `screen-checks` section of the settings menu and go through the help tooltips on the book icon and the buttons in order to familiarize yourself with the concept of screen-checks (the script uses them here and there)
  - set up the `gamescreen` pixel-check by following the instructions

  - **NOTE: game updates sometimes include changes in textures or interfaces, which makes calibration data outdated. If you notice the omni-key not working correctly anymore, recalibration is the first thing you should try**
<br>

- open the `hotkeys` section of the settings menu and go through the necessary steps (depending on your in-game settings)

  - in the broadest sense, the script only requires two hotkeys (default: middle mouse-button, TAB) by making use of advanced context-sensitivity
<br>

## General Usage
- go through the settings menu and enable the features you want to use

  ![settings](https://github.com/Lailloken/Lailloken-UI/assets/61888437/90afdd1c-5ab7-489e-bc92-07852cd3c476)

- the help tooltips in a feature's section of the settings menu should give you a rough idea of how to access and set it up.
  - for more detailed information about the feature, use the wiki-links at the top of the section
<br>

- many features are activated via the ["omni-key"](https://github.com/Lailloken/Lailloken-UI/wiki/Omni-key) (default: middle mouse-button)
  - it is a context-sensitive hotkey that uses data from the game-client (gathered via copying item-info, or reading the screen and/or the client-log, **not memory-reading**) to determine why it was pressed and which feature to activate

  - so instead of setting up a hotkey for every feature and having to memorize which does what, you calibrate different screen-checks and let the omni-key figure out which feature is the right one for the current situation
<br>

- some features are accessed via specific buttons on the toolbar, e.g. ![leveltracker](https://github.com/Lailloken/Lailloken-UI/blob/main/img/GUI/leveltracker.png) ![maptracker](https://github.com/Lailloken/Lailloken-UI/blob/main/img/GUI/maptracker.png) ![notepad](https://github.com/Lailloken/Lailloken-UI/blob/main/img/GUI/notepad.png)