# under construction for v1.50, which will soon release as beta
# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Initial Setup
- if you're using 3rd-party apps to change the game client's window, disable these (this script can also apply custom resolutions, or remove window borders)

- set the game client to `windowed fullscreen` or `windowed` with a vertical resolution of 720p, 900p, 1080p, 1200p, 1440p, 1600p, 1800p, or 2160p **`and click save`**
  - it's not so important which resolution you pick, but instead that you pick a standardized one (you can force a custom one later on, if preferred)
<br>

- launch `Lailloken UI.ahk`
- a small `LLK-UI` panel will appear in the top-left corner of the client
  - this can be placed anywhere on the screen by dragging it with the mouse

  - click the panel to open the settings menu, right-click it to restart the script
  - subtle update notifications will be sent through this panel: it will change its color to signal that the script has to be restarted to apply updates
<br>

- in the `general` section of the settings menu, there are options to modify the client window with regards to resolution and/or window-mode
  - it's important to set these up at the very beginning and to stick with them

  - changing the resolution in the future may reset the settings of certain features and may require re-doing everything
<br>

- open the `screen-checks` section of the settings menu and go through the help tooltips on the book icon and the buttons in order to familiarize yourself with the concept of screen-checks (the script uses them here and there)
  - set up the `gamescreen` pixel-check by following the instructions
<br>

- open the `hotkeys` section of the settings menu and go through the necessary steps (depending on your in-game settings)
  - in the broadest sense, the script only requires two hotkeys (default: middle mouse-button, TAB) by making use of advanced context-sensitivity
<br>