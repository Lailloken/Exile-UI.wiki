## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| campaign tracker and automated guide overlay | default guide originally derived from [exile-leveling](https://heartofphos.github.io/exile-leveling/) | default guide originally derived from [u/xebtria's guide](https://www.reddit.com/r/PathOfExile2/comments/1hy70wg/poe2_campaign_walkthrough_guide/) |
| quick-toggles to adapt guides for league-start and/or optional quests/loot| ✔️ | ✔️ |
| guide editor to tweak the default guide, or create new ones | ✔️ | ✔️ |
| skilltree overlays from imported PoB | ✔️ | ✔️ |
| quick-access tooltips with PoB gem setups/links | ✔️ | ✔️ |
| quick-access search-strings for gems | vendors | gem-cutting UI |
| campaign timer | ✔️ | ✔️ |
| twink-leveling features | ✔️ | coming soon™ |
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot | PoE2 |
|---|---|---|
| **toggle button on the main toolbar:**<br>- `click` to toggle the main guide-overlay<br>- `right-click` to toggle the gear tracker | ![img](https://github.com/user-attachments/assets/e9414d77-509e-4428-92f3-808d926d7076) | ❌ gear tracker |
| **guide panel:**<br>- step-by-step campaign instructions<br>- additional hints to navigate zones more efficiently | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d140d3bd-e956-45c2-a5c8-9c8278c7e1fb) | ✔️ |
| **campaign timer (optional):**<br>- shows total time \| act # \| act time<br>- `click act #` to pause/resume<br>- `long-right-click act #` to reset the timer & guide | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e7b4aace-e6db-443c-a548-969a9842e6b7) | ✔️ |
| **navigation bar:**<br>- `click < and >` to switch pages<br>- `long-click <` to reset the guide<br>- `long-click >` to fast-forward the guide to the current area<br>- `drag the white square` (top-left) to move the overlay<br>- `right-click the white square` to reset the position<br>- `long-click` the "?" to see an explanation | ![image](https://github.com/user-attachments/assets/dc16b35c-fad1-4319-9843-aa96f95301fe) | ✔️ |
| **effective exp in current area (optional):**<br>- when green: shows "min \| current \| max" area-level to receive 100% exp<br>- when red: number in parentheses shows whether the area is too low/high | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/254040c6-4cff-4ea8-a57a-84d286ad9b15)<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9652d37a-22ab-4769-81c6-44b90f457b95) | exact formula currently unknown, only shows lvl difference |
<br>

## GeForce Now Differences
- the act-tracker doesn't have access to the client.txt log-file, so it can't track your progress

  - you have to manually switch guide pages via hotkeys (default: F3 & F4)

  - some sub-features that require the log-file (e.g. timer, gear tracker) are not available
<br>

## Initial Setup
- open the settings menu by clicking the cogwheel icon on the menu-widget and go to the `act-tracker` section

- after enabling the feature, this toggle button will appear on the menu-widget:

  ![img](https://github.com/user-attachments/assets/e9414d77-509e-4428-92f3-808d926d7076)

- UI settings (text-size, transparency) can be changed once a guide has been set up and the guide overlay is on screen
<br>

## Setting up the Guide
- open the `act-tracker` menu section, and click ` + ` to add a new guide-slot

  ![image](https://github.com/user-attachments/assets/4b06c954-8e96-4eb7-816f-7d81d607cd3d)

- additional options will be available once a guide-slot has been enabled

  ![image](https://github.com/user-attachments/assets/fba214a5-e530-471a-9735-5411e793cc3b)

  - ` import `: imports pobb.in-links, PoB-codes, or custom guides from clipboard into this guide-slot

  - ` edit `: opens the guide editor for this guide-slot

  - ` league-start `: this toggle changes the routing of the guide with regards to quests/objectives that only have to be done once per league

  - ` optionals `: this toggle shows/hides optional quests/bosses/loot in the guide

  - ` bandit ` (PoE1): this drop-down list changes the routing of the guide with regards to the act 2 bandit-quest

  - ` gem-quests ` (PoE1): this toggle shows/hides gem-quests in the guide (turn it off if you prefer buying gems before starting campaign)

  - ` char ` (optional): enter the name of the character you will play while using this guide -- this enables level-tracking and e-exp calculations

  - ` info ` (optional): enter the name/description of the build you will play -- this makes it easier to manage multiple guide slots
<br>

## (PoE1) Leveling Guide: Routing
- the generated guide dynamically adapts its routing to user-defined parameters such as `league-start`, `bandit`, and `gems`

- the guide will skip gem-quests that don't have relevant rewards for the imported build

  - this removes a few cases of backtracking to town and reduces unnecessary NPC-interactions, e.g. early A1 (`league-start on`):

    | before | after |
    |---|---|
    | ![image](https://github.com/user-attachments/assets/7effe385-3f18-4d70-829b-fb8f1d55dedd) | ![image](https://github.com/user-attachments/assets/6478d4ee-e186-4716-bb0d-46c976509c19) |

  - if you still want to hand in these quests, enable the `gem-quests` toggle (without imported PoB) or ` all ` toggle (with imported PoB)

- if the ` gem-quests ` toggle is set to OFF, the guide will skip gem-quests altogether, even if they have relevant rewards for the imported build

- if an NPC has multiple quests and only later ones are relevant for your build, one or more ⏩ icons will be displayed when handing in relevant quests (to avoid confusion about mismatched rewards)

  ![image](https://github.com/user-attachments/assets/2f3e057a-373c-4b19-94c1-b789a7254321)
<br>

## (PoE1) Leveling Guide: Gem-Pickup Configurator
- right-clicking the ` gem-quests ` toggle in the settings menu will open a gem-pickup configurator

  ![img](https://github.com/user-attachments/assets/0f4527e5-691b-4af5-92d4-e9fc80f5bb6a)

- this can be used to adjust when and/or whether certain gems from the imported build should be picked up during campaign

- use this to move specific gems that you only need later on so that you don't waste early currency

- gems are underlined if their first pickup is the A3 library quest

  - if you want to skip the quest, you have to move these gems to a later act

- this can also be used to skip specific gems altogether (if you are already muling them with a different character, or buying high-quality/alternate versions beforehand)
<br>

## Leveling Guide: Usage
- after enabling and selecting a guide-slot, open the menu-widget and click the guide-button to hide/show the overlay:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e8ab6407-151c-40db-a968-2ea57cedef94)

- by default, it will be placed at the bottom edge of the client

- you can reposition it by dragging the small white square, or reset it by right-clicking the square

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/72574253-29c0-4871-a7bc-3d886cacc76f)

- it generally does not block clicks, except for the `<` and `>` buttons
***
- most of the time, it will show multiple steps of the guide and refer to a specific location in the last line

  - once you enter that specific location the overlay will switch to the next page

  - the whole campaign can be played without having to directly interact with the overlay

- each line has one or more steps that need to be completed before going to the next line

  - ` PoE2 `: some steps start with "X tasks:", which means these sub-tasks can be completed simultaneously or in random order

- indented lines have a smaller font and they provide additional information/hints

  - these sometimes span multiple lines, so the previous "1 line = 1 task" statement doesn't always apply here
***
- ` PoE1 `: if a step includes buying gems or items from vendors, you can long-press the omni-key while the vendor-window is open to highlight them

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/247f4318-08e2-41fb-93d1-a1fe0bc33648)

- text may sometimes be highlighted in teal, which means additional illustrations are available (viewable by holding down the `widget-key`)

  ![image](https://github.com/user-attachments/assets/4cf6b4cc-8444-46b1-913a-3564c875c649)
<br>

## Timer: Setup & Usage
- this feature needs to be enabled in the settings menu

- once enabled, the timer will show between the guide text and the control buttons  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/4bf91cdc-b003-4342-9195-212b5989791e)

- how to (re)start a run
  - enter the first zone or first town `(this step is important for correct CSV-logging)`

  - long-right-click `A#` to reset the timer **and** the guide progress

  - click `A1` to start the timer

- there's basic CSV-logging to a `campaign runs.csv` file in the `export` folder of the tool

  - times are added as you transition between acts

  - make sure to not have the file open while running acts, as it may become read-only (depending on the app used)
<br>

## Timer: Behavior
- the timer runs independently of the guide or its progress, and instead uses your current location to measure act completion

  - **`NOTE: the timer has to be running/ticking in order to track the current act`**

  - the act-counter in the middle will increase whenever you enter the next act for the first time (not when skipping through the guide by using the ` > ` button

- there is an option to automatically pause the timer while in hideout and resume it upon leaving again

- the timer pauses while neither the PoE client nor an Exile UI window are focused, which means ALT-TAB time will not be logged

- it will also pause if you are AFK for more than 10 seconds, and it will automatically resume with the next keyboard/mouse input

- starting a new session / restarting the tool will put the timer into pause-mode (grayed out), requiring you to click `A#` whenever you wish to continue

- the timer sees a run as completed upon entering the epilogue: the timers will pause and turn green
<br>

## Effective Exp
- the bottom-right of the guide-overlay shows how much effective exp you gain in the current area and/or whether you're over/under-leveled

  | min \| current \| max area level to gain 100% e-exp | current e-exp (area is too low/high) |
  |---|---|
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/254040c6-4cff-4ea8-a57a-84d286ad9b15) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9652d37a-22ab-4769-81c6-44b90f457b95) |

  - ` PoE2 `: the exact exp-formula is currently unknown, so it will only show whether you're over/under-leveled

    - `green`: 100% exp, `yellow`: right on the edge of receiving a penalty, `orange`: under/overleveled by 1, `red`: under/overleveled by 2

  - you have to specify your character's name in the specific guide-slot first

  - keep an eye on this if you want to avoid over-leveling/pacing
<br>

## (PoE1) Gear Tracker
- this is an optional feature that has to be enabled first, and it requires specifying your character's name in the `general` section of the settings menu

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d8732c5f-dcd2-47e6-aef6-55b60afac6e0)

- it is primarily designed around twink-leveling but can be used in different ways

- you can add items to this UI, and it will notify you once you have reached their level requirements:

  - the bottom-left panel of the guide overlay will show ` gear rdy `

  - you can click the panel to open the gear tracker

- importing a PoB will automatically add all the gems in that build to the tracker, so you don't have to do it manually

- it can also be used on its own, without importing a guide/PoB-build

- right-click the toggle-button in the menu-widget to show/hide the gear-tracker panel:

  - this panel will be positioned in the center of the client-window

- while the gear tracker is open, pressing the omni-key over items will add them to the tracker

  - equippable items will be highlighted in green

  - left-click an item to highlight it in the in-game stash (make sure it's open)

  - long-right-click an item to remove it from the list

- the tracker can be closed again by pressing ESC
<br>

## PoB Gem Setups/Links
- you have to generate a build-code in PoB or get a pobb.in-link and import it into one of the guide-slots by clicking the ` import ` button in the ` act-tracker ` settings

- hold down the omni-key over a gem to display an overlay that shows every skill-set from the PoB that contains that specific gem

  ![image](https://github.com/user-attachments/assets/490f5b00-ef30-4b95-ad53-7d6f4c2e5b07)

  - ` PoE2 `: this overlay can also be accessed via uncut gems, and it will show every gem of that type included in the PoB (skill, spirit, uncut)

- there is an optional setting to set this overlay to toggle instead of hold, i.e. it stays open when you release the omni-key, until you press ESC

  - in this mode, you can drag the overlay by long-clicking a gem name (not skill-set) and you can click gem names to start an in-game search

- you can scroll the mouse-wheel to switch back and forth between skill sets and compare the gem-setups

- ` PoE1 `: use this overlay to check how to link the gems that the guide tells you to buy/take and whether the build uses specific gems more than once

- ` PoE2 `: whenever you find a lvl-X uncut gem, you can check the overlay for the optimal usage
<br>

## (PoE2) Gem-Cutting Overlay
- pressing the omni-key over an uncut gem will open the in-game gem-cutting menu and a PoB gem-setup overlay

  ![image](https://github.com/user-attachments/assets/934746a6-5700-4bf8-b4e0-b3b5598195b8)

- this overlay gives you an overview for how to set up every gem-group of the matching gem-type

  - clicking an uncut skill gem will show every group containing skill gems

  - clicking and uncut spirit gem will show every group containing spirit gems

- clicking a gem-group will paste a regex-string into the in-game search, highlighting every gem in that group
<br>

## (PoE1) Notepad Gem Reminder
- you can create a notepad tab called `gems` and quickly add gems that you cannot afford during early league-start (as a reminder to buy them later)

- while that tab is open, press the omni-key over gems to add them to the list
<br>

## (PoE1) Gem search-strings
- when importing a PoB that contains gems, a string for the [search-strings](https://github.com/Lailloken/Lailloken-UI/wiki/Search-strings) feature will be generated and saved

  - this string highlights every gem from an imported build in the vendor window

  - this is meant to be used for bulk-purchasing gems when starting a new twink-character

- the `search-strings` section of the settings menu will have a new search entry for `hideout Lilly` which has to be calibrated and tested first
***
- pressing the omni-key when Lilly's gem window is open will paste the search-string into the search-field

- this search-string will highlight as many gems as possible, starting with the first vendor-tab

- if the string is longer than 250 characters, you can scroll the mouse-wheel to switch to the next string(s)
<br>

## Skill-Tree Overlay (PoB schematics)
- importing a PoB enables rendering passive tree schematics and overlaying them on top of the in-game tree

- after setting up the ` skilltree ` image check in the ` screen-checks ` section of the settings, you can press the omni-key to toggle the overlay when the in-game skill-tree is on screen

  ![image](https://github.com/user-attachments/assets/4ac36ac1-d501-4715-b306-63b7fba1d067)

  - for the time being, the overlay has to be used while the in-game tree is fully zoomed out

  - pressing the omni-key again or ESC will close it
***
- hold right-click and drag the overlay across the screen and align it with the in-game tree

  ![image](https://github.com/user-attachments/assets/0912e6fd-faa0-4733-8171-a0c9b11f2b1f)

- after aligning, you can hold left- and right-click to drag both trees at the same time
***
- press ` Q ` and ` E ` (or equivalent keys on alternative layouts) to switch between the individual skill-trees (if the PoB has more than one)

  ![image](https://github.com/user-attachments/assets/25853f84-1d91-4b78-84df-9dfacbcd86a7)

- new nodes will be highlighted in green, respecs in red

- the name of the current tree is displayed at the top edge of the client-area

  ![image](https://github.com/user-attachments/assets/b78a5ea8-1dad-465b-8e69-14a0813da500)
***
- hold number-keys ` 1 ` through ` 4 ` to show the individual ascendancy-trees

  | 1: normal | 2: cruel | 3: merciless | 4: uber |
  |---|---|---|---|
  | ![image](https://github.com/user-attachments/assets/4eb51d84-42be-4dfb-9a12-ed531ff82fa2) | ![image](https://github.com/user-attachments/assets/ea0e1e67-0e24-4222-b80b-90bb78865b3b) | ![image](https://github.com/user-attachments/assets/43e42498-ed3e-499f-b6a1-c95276530e9b) | ![image](https://github.com/user-attachments/assets/f3ac9182-8381-48de-8e7f-58f86166ca9e) |

- the ascendancy-trees will be displayed (and the rest of the tree will be hidden) for the duration of the keypress only
***
- hold ` W ` (or equivalent keys on alternative layouts) to display an overview-schematic of the whole tree for the duration of the keypress

  ![image](https://github.com/user-attachments/assets/23524d2c-d656-4533-a2cf-73bdb38a9d6d)
***
- **`the in-game skill-tree resets its position on every relog, so the overlay has to be re-aligned every time`**

- to circumvent this inconvenience, you can press ` Middle Mouse-Button ` to center the tree's starting point (white/yellow circle) around the cursor's current position:

  | PoE 1 | PoE 2 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/3bcf77cb-bd7f-4358-8ba5-dea45ed4fdea) | ![image](https://github.com/user-attachments/assets/5a08e396-da81-4b1f-9682-77f5988f45fa) |

- when opening the skill-tree after relogging, simply move the cursor to the center of the starting-circle and press ` Middle Mouse-Button `
<br>

## Skill-Tree Overlay (manual screen-caps): Setup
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

## Skilltree Overlay (manual screen-caps): Usage
- holding the omni-key while the in-game skilltree is open will overlay screenshots onto the client, as well as an icon-group with lab icons to the right of it

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/08c61428-97b4-470e-b2ab-140c9543cb42)

- underneath the screenshot, there's the caption that you can add during import and a gray bar that represents how close this image is to the end of the sequence

  - releasing the omni-key will hide the overlay again

  - scroll the mouse-wheel to switch between images

  - the overlay will always open the image that was last viewed, and this also carries over between sessions

  - hovering over the lab-icons will display the corresponding ascendancy skilltree
<br>

## Guide Editor
- the guide editor is also usable while the game-client is in the background, so you can edit guides while using a browser, etc.

- open the `act-tracker` section in the settings

- select which guide-slot you want to edit and click the ` edit ` button

- **`NOTE: edits are tied to the guide slot`**

  - it's good practice to export your custom guide and store it in a separate text-file every time you make changes

  - if you delete the guide-slot, the custom guide in it will also be deleted

  - to re-import a custom guide, simply copy its raw text into clipboard and click ` import ` (the same way you'd import a PoB)

- the guide editor's text area is divided into multiple input-fields, and these represent the pages of the guide-overlay that will be on screen while playing:

  ![image](https://github.com/user-attachments/assets/f4df6fd6-949b-464f-bc8a-60d2ad73cac9)

- each input-field has a ` preview ` button that can be long-clicked to preview the final version on the guide-overlay:

  ![image](https://github.com/user-attachments/assets/0fb6cd8c-015e-474d-8ed2-871c791a2272)

- while the mouse-cursor is hovering over the editor window, you can scroll the mouse-wheel to go through the guide pages

- you can add conditions (league-start yes/no, bandit choice) to individual guide-pages so they only show if that condition is met in the campaign-run

- input-fields will be highlighted blue if they contain unsaved changes, or red if an areaID is missing

  ![image](https://github.com/user-attachments/assets/e26d3374-c695-4986-a36d-1c15604d6bb4)
<br>

## Guide Editor: Formatting
- each page has to contain at least one areaID so that the guide-overlay knows when to switch to the next page

  - the guide-overlay uses the last areaID of a page `that is not placed in an indented/hint line`

- text can be highlighted by selecting a string in the editor and then clicking one of the highlight-buttons in the bottom-left

  - the guide-overlay automatically highlights strings orange after "kill ", e.g. "kill the_dweller_of_the_deep"

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d140d3bd-e956-45c2-a5c8-9c8278c7e1fb)

  - this can also be done manually by using "arena:XYZ", e.g. "arena:kabala is often..."

    ![image](https://github.com/user-attachments/assets/21bec801-4bc5-4215-ba30-3bdbfc151cf5)
<br>