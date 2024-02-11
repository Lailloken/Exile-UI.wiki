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

## Requirements
- local game-client (cloud/stream services are not supported)

- skill-tree overlays require the `skilltree` image-check to be set up correctly in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements &<br>user interaction  | screenshot |
|---|---|
| **toggle button on the main toolbar:**<br>- click to toggle the main guide-overlay<br>- right-click to toggle the gear tracker | ![img](https://github.com/Lailloken/Lailloken-UI/blob/main/img/GUI/leveltracker.png) |
| **main guide-overlay:**<br>1. step-by-step guide text<br><br>2. drag to move overlay, right-click to reset overlay position<br><br>3. click: go to previous page, long-click: reset guide-progress<br><br>4. click: go to next page, long-click: fast-forward to current area<br><br>5. **optional campaign timer (`total time` \| `act #` \| `act time`):**<br>- click `act #` to pause/resume<br>- long-right-click `act #` to reset timer & guide-progress<br><br>6. **number of zone-layouts (optional):**<br>- hold TAB to view available layouts for the current zone<br><br>7. **effective exp gained in the current zone (optional)**<br>- requires your character name in the `general` settings | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/40ec9c76-28df-4024-93bd-e4db70f909ab) |
| **gear tracker (optional twink-leveling feature):** | |
- main UI-elements:
  - toggle button ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e258a6b0-dfec-44ba-8ec6-6141cfb7f59b) that can be placed anywhere on the main monitor by dragging it with the mouse

  - text-panel displaying the guide, control-bar (back and forward buttons) with zone-layout count and e-exp display
  - (optional) gear-tracker panel at the bottom edge of the screen
  - (optional) timer at the bottom edge of the screen
<br>

- general inputs:
  - clicking the toggle button will show/hide the guide overlay

  - right-clicking the toggle button will show/hide the gear tracker (if enabled)
  - optional: holding TAB in an area with available zone-layouts (ZL) will display them in an overlay
  - optional: hold TAB to display the timer (it's hidden while running)
  - optional: holding the omni-key while the skilltree is open will display the overlay with PoB-skilltree screenshots
<br>


<br>

## Initial Setup
- open the settings menu by clicking the `LLK-UI` panel and go to the `leveling tracker` section

- after enabling the feature, the toggle button will appear in the game-client's top-left corner

- UI settings can be changed once a guide has been imported and the overlay is on screen
<br>

## Setting up the Guide
- open [exile-leveling](https://heartofphos.github.io/exile-leveling/)

- if you want to import a PoB-build with gems, click `build` at the top of the UI and paste the code

- once you're done, click the menu button and `3rd-party export`

  ![image](https://user-images.githubusercontent.com/61888437/214361526-41ea39db-9ec9-40c1-90ce-f0a366975b37.png)

- tab into the game, open the `leveling tracker` menu section, and click `import guide`
<br>

## Leveling Guide: Usage
- after successfully importing a guide, you can left-click the toggle-button to hide/show the overlay:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e8ab6407-151c-40db-a968-2ea57cedef94)

- it does not block clicks (except for the `<` and `>` buttons which are used to go to the previous/next page)
  - you can long-click `<` to reset the guide and start over

  - you can long-click `>` to fast-forward to the current location (as long as there still is at least one mention of it left in the guide)

- most of the time, it will show multiple steps of the guide and refer to a specific location in the last line

  - once you enter that specific location the overlay will switch to the next page

  - the whole campaign can be played without having to directly interact with the overlay

- if a step includes buying gems or items from vendors, you can long-press the omni-key while the vendor-window is open to highlight them

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9e29442d-bff2-403a-ab2b-44d16feffc5f)

- if additional hints are enabled, the overlay will also offer illustrations to visualize specific hints (highlighted with a book icon)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/799a9fa8-0fb2-43d3-8534-0437a8caa32f)  

  - hold TAB to display the hint image above the guide-overlay

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/406bd926-656a-4949-80f9-e6751eb24fd4)  
<br>

## Timer: Setup & Usage
- this feature needs to be enabled in the settings menu

- once enabled, the timer will show at the bottom edge of the client 
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/636f2da1-9270-4a19-b004-e286d4b8de72)
  
- click `act` to start/pause the timer
  - while running, the timer-panel remains hidden and only shows while holding TAB

- how to start a run
  - create a new character and enter Twilight Strand, pause the timer (if it's running)

  - long-click `total` to reset the timer **and** the guide
  - click `act` to start the timer

- there's basic CSV-logging to a `campaign runs.csv` file in the `export` folder of the script
  - times are added as you transition between acts

  - make sure to not have the file open while running acts, as it may become read-only (depending on the app used)
<br>

## Timer: Behavior
- the timer runs independently of the guide or its progress, and instead uses your current location to transition between acts

- there is an option to automatically pause the timer while in hideout (for trades, etc.) and resume it upon leaving again
- the timer pauses while neither the PoE client nor an LLK-UI window/overlay are focused, which means ALT-TAB time will not be logged
- starting a new session / restarting the script will put the timer into pause-mode, requiring you to click `act` whenever you wish to continue
- the timer sees a run as completed upon entering the Karui Shores: the timers will pause and turn green
<br>

## Zone Layouts & Effective Exp
- the bottom-left of the leveling tracker overlay shows `# ZL`, which refers to how many zone-layouts are available for the current area

- hold TAB to display them in an overlay, during which you can:
  - scroll to change the overlay's size

  - hold middle mouse-button to show an explanation
  - click an image to toggle between horizontal/vertical arrangement
  - drag the overlay to reposition it, right-click it to reset the position

- the bottom-right of the leveling tracker overlay shows ` x% `, which refers to the effective experience gained from the current area
  - requires you to specify you character's name in the `general` section of the settings menu

  - keep an eye on this if you want to avoid overleveling and spending too much time
<br>

## Gear Tracker
- this is an optional feature that has to be enabled first, and it requires specifying your character's name in the `general` section of the settings menu

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d8732c5f-dcd2-47e6-aef6-55b60afac6e0)

- it is primarily designed around twink-leveling but can be used in different ways

- you can add items to this UI, and it will notify you once you have reached their level requirements (flashing toggle button)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/a99acf8a-1768-4487-ab1a-1bb1b7e7322f)

- importing a build via [exile-leveling](https://heartofphos.github.io/exile-leveling/) will automatically add all the gems in that build to the tracker, so you don't have to do it manually

- it can also be used on its own, without importing a guide/PoB-build

- right-click the toggle-button to show/hide the gear-tracker panel:
  - this panel will always be positioned at the bottom-edge of the client-window

- while the gear tracker is open, omni-clicking items will add them to the tracker
  - equippable items will be highlighted in green

  - left-click an item to highlight it in game (for vendors or stash)

  - hold right-click to remove it from the tracker

- the tracker can be closed again by pressing ESC or right-clicking the toggle button

- unlike the leveling-guide overlay, this panel is not meant to be on screen all the time (only open it if the indicator shows that gear is ready)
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

- go to the `leveling tracker` section in the settings menu
- import images using the `screen-cap menu`

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/bb4bf16f-182f-40df-8986-41af12bd4d02)

- images all have their own slots and they are loaded into them by pasting or screen-capping
  - click paste to insert one or more files from clipboard (copied via file explorer), or raw image data (copied from an image editor or browser)

  - click snip to open a snipping widget with which to capture images directly from your screen
  - once an image has been loaded, a slot's number can be clicked to add an optional caption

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