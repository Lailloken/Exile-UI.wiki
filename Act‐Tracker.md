## Feature Overview
- tracks your campaign-progress and dynamically overlays leveling-guides generated via [exile-leveling](https://heartofphos.github.io/exile-leveling/) (by [HeartofPhos](https://github.com/HeartofPhos)) onto the game-client

- highlights gems and items from the build-guide in the vendor-window with a single keypress
- optional: zone-layout overlays for many campaign-areas, exp-penalty calculation to prevent over-leveling/pacing
- twink-leveling features:
  - generates [search-strings](https://github.com/Lailloken/Lailloken-UI/wiki/Search-strings) to quickly bulk-buy every gem in the build-guide from vendors

  - tracks your level and notifies you when gems from the guide or manually-added items are ready to be equipped
- optional: import screenshots of your PoB skilltree to access and overlay them with a single keypress
- optional: a timer can be set up to record your act and total campaign time which will also be logged in a CSV-file for statistical analysis
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction`  | screenshot |
|---|---|
| **toggle button on the main toolbar:**<br>- `click` to toggle the main guide-overlay<br>- `right-click` to toggle the gear tracker | ![img](https://github.com/Lailloken/Lailloken-UI/blob/main/img/GUI/leveltracker.png) |
| **guide panel:**<br>- step-by-step campaign instructions<br>- optional hints (indented lines) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d140d3bd-e956-45c2-a5c8-9c8278c7e1fb) |
| **campaign timer (optional):**<br>- shows total time \| act # \| act time<br>- `click act #` to pause/resume<br>- `long-right-click act #` to reset the timer & guide | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e7b4aace-e6db-443c-a548-969a9842e6b7) |
| **navigation bar:**<br>- `click < and >` to switch pages<br>- `long-click <` to reset the guide<br>- `long-click >` to fast-forward the guide to the current area<br>- `drag the white square` (top-left) to move the overlay<br>- `right-click the white square` to reset the position | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/72574253-29c0-4871-a7bc-3d886cacc76f) |
| **available zone-layouts (optional):**<br>- `hold TAB` to view available layouts for the current zone | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/23cf2aa8-94dd-4b42-a92b-ad27e02d0c80) |
| **effective exp in current area (optional):**<br>- when green: shows "min \| current \| max" area-level to receive 100% exp<br>- when red: number in parentheses shows whether the area is too low/high | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/254040c6-4cff-4ea8-a57a-84d286ad9b15)<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9652d37a-22ab-4769-81c6-44b90f457b95) |
<br>

## GeForce Now Differences
- the act-tracker doesn't have access to the client.txt log-file, so it can't track your progress

  - you have to manually switch guide pages via hotkeys (default: F3 & F4)

  - some sub-features that require the log-file (e.g. timer, gear tracker, zone-layouts) are not available
<br>

## Initial Setup
- open the settings menu by clicking the cogwheel icon on the toolbar and go to the `act-tracker` section

- after enabling the feature, the toggle button will appear in the tool's main toolbar

- UI settings can be changed once a guide has been imported and the guide overlay is on screen
<br>

## Setting up the Guide
- open [exile-leveling](https://heartofphos.github.io/exile-leveling/)

- if you want to import a PoB-build with gems, click `build` at the top of the UI, then `import build`, and paste the code

- once you're done, click the menu button and `3rd-party export`

  ![image](https://user-images.githubusercontent.com/61888437/214361526-41ea39db-9ec9-40c1-90ce-f0a366975b37.png)

- tab into the game, open the `act-tracker` menu section, and click `import` on one of three available slots  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/95bdb96c-8010-4ef8-a737-6660c17b0188)
<br>

## Leveling Guide: Usage
- after successfully importing a guide, you can left-click the toggle-button to hide/show the overlay:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e8ab6407-151c-40db-a968-2ea57cedef94)

- it generally does not block clicks, except for the `<` and `>` buttons

- most of the time, it will show multiple steps of the guide and refer to a specific location in the last line

  - once you enter that specific location the overlay will switch to the next page

  - the whole campaign can be played without having to directly interact with the overlay

- if a step includes buying gems or items from vendors, you can long-press the omni-key while the vendor-window is open to highlight them

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/247f4318-08e2-41fb-93d1-a1fe0bc33648)

- if additional hints are enabled, the overlay will also offer illustrations to visualize specific hints (highlighted with a book icon)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/799a9fa8-0fb2-43d3-8534-0437a8caa32f)  

  - hold TAB to display the hint illustration

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/406bd926-656a-4949-80f9-e6751eb24fd4)  
<br>

## Timer: Setup & Usage
- this feature needs to be enabled in the settings menu

- once enabled, the timer will show between the guide text and the control buttons  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/4bf91cdc-b003-4342-9195-212b5989791e)

- how to (re)start a run
  - create a new character and enter Twilight Strand `(this step is important for correct CSV-logging)`

  - long-right-click `act #` to reset the timer **and** the guide progress
  - click `act 1` to start the timer

- there's basic CSV-logging to a `campaign runs.csv` file in the `export` folder of the script
  - times are added as you transition between acts

  - make sure to not have the file open while running acts, as it may become read-only (depending on the app used)
<br>

## Timer: Behavior
- the timer runs independently of the guide or its progress, and instead uses your current location to transition between acts

  - **`NOTE: the timer has to be running/ticking in order to track the current act`**

  - `act #` will change to `act # + 1` whenever you enter any zone of act # + 1 (not when skipping through the guide by using the ` > ` button

- there is an option to automatically pause the timer while in hideout (for trades, etc.) and resume it upon leaving again
- the timer pauses while neither the PoE client nor an LLK-UI window/overlay are focused, which means ALT-TAB time will not be logged
- starting a new session / restarting the tool will put the timer into pause-mode (grayed out), requiring you to click `act #` whenever you wish to continue
- the timer sees a run as completed upon entering the Karui Shores: the timers will pause and turn green
<br>

## Zone Layouts & Effective Exp
- zone-layout images are taken from [this guide](https://docs.google.com/document/d/1sExA-AnTbroJ-HN2neZiij5G4X9u2ENlC7m_zf1tqP8/edit#heading=h.oqu4tsgfzxr9)

  | random example 1 | random example 2 | explanation |
  |---|---|---|
  | ![image](https://github.com/user-attachments/assets/bd89db71-70a9-4b83-9c16-1da02e116470) | ![image](https://github.com/user-attachments/assets/0e7a6898-0c44-451f-b4e7-7f7df8383211) | ![image](https://github.com/user-attachments/assets/d383dfb6-0f64-44c0-a30f-2d1168bb0d98) |

- the bottom-left of the act-tracker overlay shows `# ZL`, which refers to how many zone-layouts are available for the current area

- hold TAB to display them in an overlay, during which you can:
  - scroll to change the overlay's size

  - hold middle mouse-button to show an explanation
  - click an image to toggle between horizontal/vertical arrangement
  - drag the overlay to reposition it, right-click it to reset the position

- the bottom-right of the act-tracker overlay shows how much effective exp you gain in the current area

  | min \| current \| max area level to gain 100% e-exp | current e-exp (area is too low/high) |
  |---|---|
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/254040c6-4cff-4ea8-a57a-84d286ad9b15) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9652d37a-22ab-4769-81c6-44b90f457b95) |

  - you have to specify your character's name in the `general` section of the settings menu first

  - keep an eye on this if you want to avoid over-leveling/pacing
<br>

## Gear Tracker
- this is an optional feature that has to be enabled first, and it requires specifying your character's name in the `general` section of the settings menu

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d8732c5f-dcd2-47e6-aef6-55b60afac6e0)

- it is primarily designed around twink-leveling but can be used in different ways

- you can add items to this UI, and it will notify you once you have reached their level requirements: the toggle button in the toolbar will show a green number

- importing a build via [exile-leveling](https://heartofphos.github.io/exile-leveling/) will automatically add all the gems in that build to the tracker, so you don't have to do it manually

- it can also be used on its own, without importing a guide/PoB-build

- right-click the toggle-button to show/hide the gear-tracker panel:
  - this panel will be positioned in the center of the client-window

- while the gear tracker is open, omni-clicking items will add them to the tracker
  - equippable items will be highlighted in green

  - left-click an item to highlight it in game (for vendors or stash)

  - hold right-click to remove it from the tracker

- the tracker can be closed again by pressing ESC or right-clicking the toggle button
<br>

## PoB Gem Notes
- importing a guide with gems from exile-leveling will also import available notes on specific gems

  ![image](https://user-images.githubusercontent.com/61888437/206694951-de524bc2-d575-468e-be2f-d3c8547b1df9.png)

- long-pressing the omni-key while hovering over a gem will open a tooltip displaying the note
  - while the tooltip is open, a regular omni-click is enough to open the next tooltip for another gem

  - press ESC to close the tooltip
<br>

## Notepad Gem Reminder
- you can create a notepad tab called `gems` and quickly add gems that you cannot afford during early league-start (as a reminder to buy them later)

- while that tab is open, omni-click gems to add them to the list
<br>

## Gem search-strings
- when importing a guide that contains gems, a string for the [search-strings](https://github.com/Lailloken/Lailloken-UI/wiki/Search-strings) feature will be generated and saved

  - this string highlights every gem from an imported build in the vendor window

  - this is meant to be used for bulk-purchasing gems when starting a new character

- the `search-strings` section of the settings menu will have a new search entry for `hideout Lilly` which has to be calibrated and tested first
<br>

- pressing the omni-key when Lilly's gem window is open will paste the search-string into the search-field

- this search-string will highlight gems for each individual gem-tab in the vendor window in sequence
  - open the first vendor-tab and press the omni-key

  - if gems are highlighted, buy them; if none are highlighted, switch vendor-tabs until you find highlighted gems and buy them
  - scroll down once: if gems are highlighted, buy them; if not, switch tabs again
  - repeat until every required gem has been bought
<br>

## Skilltree Overlay: Setup
- requires the `skilltree` image-check to be set up correctly in the `screen-checks` section of the settings menu

- go to the `act-tracker` section in the settings menu
- import images using the `screen-cap menu`

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/bb4bf16f-182f-40df-8986-41af12bd4d02)

- images all have their own slots into which they are loaded via pasting or screen-capping
  - click paste to insert one or more files from clipboard (copied via file explorer), or raw image data (copied from an image editor or browser)

  - OR click snip to open a snipping widget with which to capture images directly from your screen

  - once an image has been loaded, the slot-number number can be clicked to add an optional caption

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/875b4cbb-674a-4d2a-8e0a-a9477978a249)
<br>

## Skilltree Overlay: Usage
- holding the omni-key while the in-game skilltree is open will overlay screenshots onto the client, as well as an icon-group with lab icons to the right of it  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/08c61428-97b4-470e-b2ab-140c9543cb42)
  - underneath the screenshot, there's the caption that you can add during import and a gray bar that represents how close this image is to the end of the sequence

  - releasing the omni-key will hide the overlay again
  - right-clicks switch to the next image, long right-clicks to the previous one
  - the overlay will always open the image that was last viewed, and this also carries over between sessions
  - hovering over the lab-icons will display the corresponding ascendancy skilltree