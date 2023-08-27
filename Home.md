# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Initial Setup / Quick-start Guide
- switching from an older version to v1.50+ requires a clean installation
  - you can rename your old installation and keep it as a backup (just to be safe)

- if you're using 3rd-party apps to change the game client's window, disable them

  - this script can also apply custom resolutions, or remove window borders

- set the game client to `windowed fullscreen` or `windowed` with a vertical resolution of 720p, 900p, 1080p, 1200p, 1440p, 1600p, 1800p, or 2160p **`and click save`**
  - it's not so important which resolution you pick, only that you pick a standardized one (you can force a custom one later on, if preferred)
<br>

- launch `Lailloken UI.ahk`
- a small `LLK-UI` panel will appear in the top-left corner of the client
  - this can be placed anywhere on the screen by dragging it with the mouse

  - click the panel to open the settings menu, right-click it to restart the script
  - subtle update notifications will be sent through this panel: it will turn green to signal that updates are available in the `updater` section of the settings menu (if automatic update-checks are enabled)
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

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/17012f93-34a1-4331-aed1-6abba18a1bfa)

- the help tooltips in a feature's section of the settings menu should give you a rough idea of how to access and set it up.
  - for more detailed information about the feature, use the wiki-links at the top of the section
<br>

- many features are activated via the ["omni-key"](https://github.com/Lailloken/Lailloken-UI/wiki/Omni-key) (default: middle mouse-button)
  - it is a context-sensitive hotkey that uses data from the game-client (gathered via copying item-info, or reading the screen and/or the client-log, **not memory-reading**) to determine why it was pressed and which feature to activate

  - so instead of setting up a hotkey for every feature and having to memorize which does what, you calibrate different screen-checks and let the omni-key figure out which feature is the right one for the current situation
<br>

- some features are accessed via a button on screen, e.g. ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e258a6b0-dfec-44ba-8ec6-6141cfb7f59b) ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1a46c860-3055-4fd5-8ad0-1bc28b72bab9) ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/74fd83fe-a3a1-452f-b46c-641cb84b013f)
  - these can be resized in the settings menu, and they can also be dragged and repositioned (just like the LLK-UI panel)

  - they mostly use quest icons to blend in better with the in-game interface when placed on top of it