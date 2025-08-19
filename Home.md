## Initial Setup / Quick-start Guide
- switching from v1.30 or older to v1.50+ requires a clean installation
***
- first, disable apps that modify the client-window (custom resolution, borderless window): this tool can also do that

- then set the game-client to `windowed fullscreen` or `windowed` with a supported resolution, **`then click save`**

  - supported: `720p` / `900p` / `1080p` / `1200p` / `1440p` / `1600p` / `1800p` / `2160p` 
***
- make sure to install [AutoHotkey](https://www.autohotkey.com/) v1.1 (**`not v2`**) **and select 64-bit mode**

  ![image](https://github.com/user-attachments/assets/8c987f67-aac4-447b-a3d4-851e90a48bc7)
***
- download the [latest release](https://github.com/Lailloken/Exile-UI/archive/refs/heads/main.zip)

- the downloaded file is a ZIP-file **`and needs to be extracted first`**

  - open the file, and you'll see a folder `Exile-UI-main` inside

  - drag the folder onto your desktop, rename it to just `Exile-UI`

  - move the folder somewhere else (your games/apps/etc. folder): **`some people have reported issues with having the tool on the C-drive and/or having it cloud-synched via Google Drive, OneDrive, etc.`**
***
- GeForce Now users: make sure you're in game and the client-window is in the correct position
***
- launch `Exile UI.ahk` inside the tool folder, then ALT-TAB into the game

- a toolbar will appear in the top-left corner of the client  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e65289b8-78a3-438f-8a0a-b07b7af111e9)

  - `cogwheel icon`: click = settings menu, long-click = drag/move the toolbar, right-click = rotate the toolbar

  - long-click the green button to restart the tool, long-click the red button to close it
***
- in the `general` section of the settings menu, there are options to modify the client window with regards to resolution and/or window-mode

  - these settings will be automatically applied whenever the script is launched, or whenever the game-client is (re)started while the script is already running

  - it's important to set these up at the very beginning and not change them
***
- open the `screen-checks` section of the settings menu and go through the help tooltips on the book icon and the buttons in order to familiarize yourself with the concept of screen-checks (the script uses them here and there)

  - set up the `infopanel` (PoE1 only) and `inventory` pixel-checks by following the instructions

- open the `hotkeys` section of the settings menu and go through the necessary steps (depending on your in-game settings)

  - in the broadest sense, the script only requires two hotkeys (default: middle mouse-button, TAB) by making use of advanced context-sensitivity
<br>

## General Usage
- go through the settings menu and enable the features you want to use

  ![settings](https://github.com/Lailloken/Lailloken-UI/assets/61888437/90afdd1c-5ab7-489e-bc92-07852cd3c476)

- read the help tooltips in each section to get a rough idea of how to access and set up features

  - for more detailed information about the feature, use the wiki-links at the top of the section
***
- many features are activated via the ["omni-key"](https://github.com/Lailloken/Lailloken-UI/wiki/Omni-key) (default: middle mouse-button) and screen-checking

  - it is a context-sensitive hotkey that you calibrate for different situations -- instead of memorizing multiple individual hotkeys

- some features are accessed via specific buttons on the toolbar, e.g. ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8dc7b19e-6564-43bd-9353-35d10e47ae9b)