# Archnemesis: Recipe Scanner
## User Interface
![Archnemesis UI](https://user-images.githubusercontent.com/61888437/165942652-07ff9ee1-3108-44ce-8291-5a1afff5720f.jpg)<br>
The tool's UI consists of a letter bar and a recipe panel that shows lists of chase and burn recipes, as well as burn mods.
<br>
<br>

## Features
Using image recognition, this tool scans the contents of your archnemesis inventory, which enables a multitude of features not found in the game:
- creating a user-configurable list of favorite/chase recipes
- monitoring the progress of chase recipes by breaking them down in a tree-view schematic
- highlighting recipes connected to your list that are ready to be assembled
- highlighting irrelevant mods and recipes that can be safely 'burned' without interfering with your list
- calculating which and how many base mods you need in order to complete your recipe list
- calculating your surplus in archnemesis mods for easy inventory management
- showing where the required base mods commonly drop, and suggesting optimal drop locations where multiple mods drop ([data source](https://www.reddit.com/r/pathofexile/comments/srtuug/i_made_a_sheet_for_archnemesis_drop_locations/), creator: [u/Rymse](https://www.reddit.com/user/Rymse/))
- automatic recipe selection for a 1-click-0-attention interaction with the league mechanic
- blacklisting certain recipes that you want to avoid running
<br>

## Initial scanner setup
![training_new](https://user-images.githubusercontent.com/61888437/154835584-2d432a0e-82ac-4181-9d4c-73ac31a1ea7b.jpg)<br>
Rather than using universal image recognition, the tool has to be 'trained' manually. This means it has a longer set-up time (around 5 to 8 minutes cumulatively for the whole league-period, or 7 to 10 seconds per icon), but this should provide higher scanning speeds and accuracy in the long run – think of it as 'tailored' to your system and settings.

The tool scans your archnemesis inventory slot by slot, starting from the top left and working its way down the columns. Whenever it finds a new icon, it asks you to specify which archnemesis mod this icon belongs to. This has to be done only once per icon for the vast majority of users (see 'known issues' at the end of this page).
<br>
<br>

## Navigating the UI
![Archnemesis Letter Bar](https://user-images.githubusercontent.com/61888437/165943024-c0aa4419-f342-4831-913c-4a8d80b3f53a.jpg)<br>
The letter bar is used to navigate a sort of glossary of the available archnemesis mods. Clicking an entry will highlight it in yellow and add it to the priority list, right-clicking it will highlight it in red and add it to the blacklist. The PREV button restores the in-game search to a previously selected recipe, B-LIST shows your blacklisted recipes, and the SCAN button initiates a scan of your inventory.
<br>
<br>

## The priority list
![Untitled 6](https://user-images.githubusercontent.com/61888437/156738702-80a38462-5f9e-446f-bda7-771b31eca683.png)
The priority list is the center-piece of the tool and contains the set of archnemesis mods that you want to run as the endgame of the league-mechanic, i.e. the money-maker, the big wombo-combo. As such, this is where you set your goal for the archnemesis mechanic, and the tool accompanies you there and supplies recipe suggestions based on your inventory state and overall progression. Long-clicking the (?) icon will show UI navigation tips.

Green highlighting indicates that your inventory contains at least one assembled version of the recipe, and the quantity is shown in brackets. Indented entries show available recipes that are connected to your chase archnemesis mods. The panel also shows how close you are to completing the current set of the prio-list (X bases missing).

Long-right-click an entry on the list to remove it, long-right-click the 'prio-list' label to clear the whole list. You can right-click an entry to pause its tracking. This will highlight it in purple and stop suggestions for this specific recipe, freeing up the components so that these may be used elsewhere. This is different from removing a recipe in that its components stay prioritized and don't go into the burn pool. Pausing a recipe is useful if it's pulling ahead of others, or if you feel you have assembled enough of it for now.

**_What to put in_**: You only need to add the end-point of a recipe chain to the list (e.g. Innocence-touched), the tool will calculate everything leading up to that. So there is no need to put the whole chain into the list (I specify this here because there had been some confusion in the past).

**_How it calculates_**: By default, the system cross-checks every entry of your prio-list with your inventory state and calculates the required **remaining** pieces. That means it will only suggest assembling each sub-component once to complete the entry. As an example: Innocence-touched requires Lunaris-, Solaris-touched, Mirror Image, and Mana Siphoner. You can blindly follow the suggestions without the fear of assembling multiples of these **until Innocence-touched is assembled**. Then the next round of suggestions will start and, again, one set of its sub-components will be worked on. Starting with v1.22.4, this behavior can be changed by the user to make the tool suggest recipes regardless of whether demand for this recipe is met. To do so, click the 'prio-list' panel and the checkbox 'produce oversupply'.
<br>
<br>

![tree_new](https://user-images.githubusercontent.com/61888437/154804804-330a8914-f626-459e-bbf7-cbf326440bb0.png)<br>
Long-clicking a prio-list entry will show a tree-view schematic and breaks the recipe down. Use this to have a more detailed view on your progress.
<br>
<br>

![Untitled 8](https://user-images.githubusercontent.com/61888437/156736481-01f5cd9c-63ff-4ef0-be52-5f55b2d798f0.png)<br>
Clicking the 'prio-list' label gives you an overview of your surplus in archnemesis mods that are connected to the priority set. Additionally, you can set a threshold above which your surplus will be suggested as a burnable recipe or mod (these entries will be highlighted in yellow). Use this panel as a last resort to make room in your inventory in case nothing else can be burned.
<br>
<br>

## Optimal drop locations
([data source](https://www.reddit.com/r/pathofexile/comments/srtuug/i_made_a_sheet_for_archnemesis_drop_locations/), creator: [u/Rymse](https://www.reddit.com/user/Rymse/))
<br>

![optimal_maps](https://user-images.githubusercontent.com/61888437/155491602-946470ef-403e-4da4-b574-cb50e43f7959.png)<br>
You can click the 'missing' label to open a movable window with a list of locations that commonly drop the missing mod bases. With it open, you can acces your map tab and search for these maps by clicking them in the list.
<br>
<br>

## Cheat sheet: Archnemesis bases
![Untitled 9](https://user-images.githubusercontent.com/61888437/156737068-8bd7a1c3-0712-4b91-b95c-0d85924ab413.jpg)<br>
Right-clicking the 'missing'-label opens a movable popout window with the list of missing bases that can be placed anywhere on the screen. You can use this as a cheat sheet if you only want to loot missing bases.
<br>
<br>

## On-the-fly recipe suggestions
![Untitled 1](https://user-images.githubusercontent.com/61888437/158548256-4d2607b3-a094-44ed-b344-ea4b22e0388d.jpg)<br>
The lower part of the prio-list panel shows 'burn' recipes and mods, i.e. irrelevant ones that are available and do not use components from priority recipes. Clicking on an item on the list will perform an in-game search in the inventory. Clicking the 'available burn mods' label will highlight as many burn mods as possible at once (the in-game search field has a character limit) and choose the ones you have the most of.

You can also change the sorting settings for the available burn mods by clicking the sorting label ("- / Q" by default): clicking it will toggle between descending (-) and ascending (+), right-clicking will toggle between quantity (Q) and tiering (T).
<br>
<br>

## Automation of the league mechanic
Starting with v1.22.1, you can right-click the scan button to have the script automatically fill the slots in the current encounter. The tool will automatically check how many free slots are available and also avoid duplicates. This is primarily for convenience and a one-click solution that doesn't require any attention: you can use it to automate the whole archnemesis mechanic or to automatically fill the remaining slots in an encounter. This feature uses the current contents of the in-game search field as an orientation as to which and how many mods have already been used in the current encounter.
<br>

My initial plan was for this feature to work without any user input, like an auto pilot, but there are too many variables that prevent this from working reliably.
<br>
<br>

![Untitled 7](https://user-images.githubusercontent.com/61888437/158019686-9d6574aa-6e1f-4f7a-9b0d-39df8bd27c98.png)<br>
example 1 (3+1 slots): the first right-click highlights the invulnerable recipe, the second adds soul conduit as a burner
<br>
<br>

![Untitled 1](https://user-images.githubusercontent.com/61888437/158019706-1d86be54-3313-4408-b214-0f6e050c679c.png)<br>
example 2 (2+2 slots): the first right-click highlights the ice prison recipe, the second adds the storm strider recipe
<br>
<br>

![Untitled 2](https://user-images.githubusercontent.com/61888437/157716056-2d1fbcfe-e399-4406-a55f-61296bfcb84e.png)<br>
example 3 (2+1+1 slots): the first right-click highlights the drought bringer recipe, the second skips malediction (because it's already in use) and instead adds soul conduit as a burner, the third skips deadeye (again, it's already in use) and instead adds berserker as a burner
<br>
<br>

Auto-highlighting will stop as soon as four mods are reached, and the script will merely refresh these four when right-clicking scan again. When re-entering a map, make sure you don't accidentally right-click 'scan' when the search field is blank, otherwise a new auto-highlight set of four mods will be started. Instead, click the 'prev' button to go back to the previous highlighting state. Inversely, you have to make sure the search field is blank when you want to start a new set of four (it is blank at the start of the map, but it still doesn't hurt to check).
<br>

**CAUTION**: This feature has to be used while actively doing archnemesis encounters, i.e. you must not queue up recipes at the start of the map. So, as with normal scanning, only right-click the scan button after finishing a recipe. This is what can happen if you use this feature incorrectly: Queueing recipes AB and burners C and D at the start of the map may result in assembling AC and BD if you don't pay attention and the recipe constellation allows it.
<br>
<br>

## Blacklisting recipes
![blacklist](https://user-images.githubusercontent.com/61888437/158016417-ac80cb77-4e31-47a6-9ecd-5b022d166e6a.png)![burn mods](https://user-images.githubusercontent.com/61888437/158015460-b462ae84-d57d-405b-ba80-31dd62d93649.jpg)<br>
Starting with v1.22.2, you can right-click mods in the letter-bar glossary to add them to the blacklist. These blacklisted recipes will then not be suggested for assembly when ready, and they will be highlighted in red on the burn-mod list in case you already have assembled versions in your inventory. Use this feature to avoid archnemesis mods that you hate or can't run with your build, which becomes even more useful if you use the automation feature described above.
<br>
<br>

![blacklist button](https://user-images.githubusercontent.com/61888437/158017145-f60b10f0-c23f-4119-afed-00394706603b.jpg)<br>
Clicking the 'BL' button on the letter bar will show the current blacklist, and entries can be removed by clicking them.
<br>
<br>

# Delve-Helper
## Feature Overview
- **NOTE: this is an experimental/proof-of-concept feature, but still fully usable**

- helps you find hidden delve-passages by suggesting which checkpoint is the most likely to be connected to hidden nodes
- normal mode: user marks the hidden nodes and surrounding checkpoints on a grid-map, and the tool suggests possible solutions
- advanced mode: user marks the hidden nodes, and the tool reads the in-game delve-map and suggests possible solutions
<br>

## User Interface & Settings
- main UI-elements:
  - delve button ![delve](https://user-images.githubusercontent.com/61888437/180956978-8854c2f9-cbc0-426a-961b-2d27ba62a590.jpg) that can be placed anywhere within the client-window by dragging

  - grid-map overlay: needs to be resized in the settings menu to match the in-game delve-map

- general inputs:
  - clicking the delve button will show/hide the grid

  - pressing TAB will reset the grid, ESC will hide it
  - pressing the omni-key will scan the in-game delve map (advanced mode)

- this feature has its own section in the settings menu, with UI and sub-feature options
<br>

## Initial Setup
- open the delve-map and find a large area with chambers

  ![image](https://user-images.githubusercontent.com/61888437/180729649-fb35b00b-17aa-4f18-ad1a-cee9f3b9a1cf.png)  

- max-zoom into the delve-map, and open the LLK settings menu (by clicking the LLK-UI panel or typing .llk into chat)

- go to the delve-helper section and enable the feature

- a sample grid will open with which to calibrate the grid size

  - it's NOT click-through, so you have to get used to moving the map underneath by clicking the side-edges that are not covered

- align the borders of the chamber-area with the grid and resize it until they match more or less (also use the borders of biomes/tiles to double-check)

  ![image](https://user-images.githubusercontent.com/61888437/180730606-ba306517-5d7c-42f5-b71b-b311a44088f0.png)

- close the grid by pressing ESC

- optional settings:

  - the delve button ![delve](https://user-images.githubusercontent.com/61888437/180956978-8854c2f9-cbc0-426a-961b-2d27ba62a590.jpg) can be resized in this menu as well

  - 'only show button while delving': enables scanning the client.txt-file generated by the game (may impact performance) to only show the button while you're in the azurite mine

- once everything is configured, close the settings menu
<br>

## Normal-mode: inputs
- important: only mark paths in sections (squares) that contain a node/checkpoint

  ![image](https://user-images.githubusercontent.com/61888437/180960037-0fa4b63b-7f93-41ae-894f-a18394e35893.png)

- marking paths: each square in the grid has an invisible 'd-pad'

  ![image](https://user-images.githubusercontent.com/61888437/180962556-8f6ff320-1279-4a3d-a2f6-8d0cd4ae210d.png)

  - click a direction to set a path leading to the node/checkpoint

  - click the center to toggle between all paths and zero paths (this also saves a click when setting three-way nodes: click center to make it four-way, then remove one path)

- marking a node/checkpoint as hidden: right-click the center of a section to mark it as a hidden node/checkpoint

  ![image](https://user-images.githubusercontent.com/61888437/180963735-0bc61b0c-ef68-4bac-98d7-7db7894ab1db.png)
<br>

## Normal mode: limitation
- this mode has one limitation: it cannot account for pathing because it's not provided with all the information

  - this means it may highlight certain nodes green even though there's no possible way for it to connect to the hidden node:

    ![post](https://user-images.githubusercontent.com/61888437/181087601-39903c7b-671e-49ed-adc8-ff8b52603db0.jpg)

  - C is marked green, which is incorrect because the node is 'boxed in' by the surrounding paths

- so the only delve-rule one has to keep in mind in this mode is: the hidden path cannot pass through squares that already have a path

  - the script should be able to handle the rest (unless it's a very rare edge-case)
<br>

## Normal mode: general usage
- align the map with the grid so that the hidden node/checkpoint is near the center

- set the paths for the nodes around the hidden one

- right-click the center of the section with the hidden node/checkpoint

- the most plausible nodes will be marked green, the next-best yellow, unlikely/impossible ones red

- make sure to only hide the grid (instead of resetting right away) as you might need this layout again

- in case the only green node doesn't lead to the hidden one (which should be rare if pathing was set correctly):

  - sometimes a fractured wall is right on the edge of the loaded chunk and therefore has not been loaded yet:

    - use the delve map to trigger a loading screen by traveling to a distant node

    - go back to the node that was marked green and check if the wall is there this time

  - if loading was not the problem:

    - click the green node to override its highlighting with red

    - this will recalculate the grid and highlight the next-best node green

    - repeat until you find the hidden passage

    - in case you override green highlighting by accident, you can toggle the hidden node off/on to restore the initial calculation
<br>

## Recognition mode: setup & (re)calibration
- image recognition can be enabled in the delve-helper section of the settings menu

- once enabled, there will be additional options and information underneath the grid:

  ![image](https://user-images.githubusercontent.com/61888437/181917237-6d5e5d16-6596-4915-a0f2-5860279c0078.png)

- once set up correctly, the delve-helper will essentially become a delve-solver

  - it can detect if it's physically possible for a node to connect to the hidden one

  - since in this mode it has all the pathing information, it can also detect pathing collisions

- **NOTE: at this moment, there is no way to calibrate it on Windows versions older than 10 (I may implement one if there's enough demand -- steam survey suggests the user base is lower than 4%)**

- as preparation, you'll need to find a long vertical straight path on the delve map:

  ![image](https://user-images.githubusercontent.com/61888437/181917498-e991474e-3143-47df-a140-5b16871dd380.png)  
  (this shows an example, but don't use the main-shaft that is automatically generated as you level up)

- then open the grid and click the 'calibrate' button underneath it to trigger the Windows snipping tool

  - you have to screen-cap the middle part of the passage by clicking and dragging:

    ![image](https://user-images.githubusercontent.com/61888437/181917630-f3fba84b-0188-4e71-bc5b-f7eba3a88cf7.png)

  - a tooltip will show to indicate that the image recognition is being calibrated, and when it's finished

- the grid will refresh and, if calibration was successful, will show the total pixel-sample count
<br>

## Recognition mode: general usage
- in this mode, you simply scan the grid and mark hidden nodes by right-clicking them

- then check all green highlights and override empty sections/squares by clicking them (as shown in the video at the top)

  - this step is important since the scanner cannot check (yet) if nodes are empty or not

  - the hidden passage cannot start in an empty node, so override it immediately before you search there in vain

- to scan the grid, press the omni-key (default: middle mouse-button)

  - make sure the cursor is positioned over the map, otherwise your character will do whatever action is bound to the middle mouse-button (or the custom key)

  - but make sure not to hover over a node (this will show a tooltip over it which blocks the delve map) and keep an eye on the bottom-left of the map, where biome information is displayed:

  ![image](https://user-images.githubusercontent.com/61888437/181917799-599c0c45-48a5-4967-8629-342f818f79f7.png)

  - it's also very important to adjust the grid and its size correctly because this will affect scanning accuracy

- in case the only green node doesn't lead to the hidden one:

  - sometimes a fractured wall is right on the edge of the loaded chunk and therefore has not been loaded yet:

    - use the delve map to trigger a loading screen by traveling to a distant node

    - go back to the node that was marked green and check if the wall is there this time

  - if loading was not the problem:

    - click the green node to override its highlighting with red

    - this will recalculate the grid and highlight the next-best node green

    - repeat until you find the hidden passage

    - in case you override green highlighting by accident, you can toggle the hidden node off/on to restore the initial calculation
<br>

## Recognition mode: troubleshooting
- if the scanner misses a few paths, try re-aligning the map and grid to see if that fixes it

- if that doesn't work, you can feed more pixel-data to the calibration by repeating it with additional paths

  - it often helps to take the biome into account, i.e. if the scanner doesn't scan a path in a lava biome correctly, try screen-capping pixels from a vertical straight passage in that biome

  - it may help to screen-cap a path with a yellow line (the one that indicates a path has been cleared)

- if the scanner starts detecting many paths in an empty section/square, you should delete the calibration data by clicking the delete-button because too much bad data has been captured, and start from scratch
<br>

## Remarks
- I started working on this after seeing [this reddit thread](https://www.reddit.com/r/pathofexile/comments/w4kwvw/need_help_to_find_the_redblade_node_way/) and the general confusion about delving in the comments

- this started as an experiment out of curiosity about whether something like this would be possible and how difficult conceptualizing it would be

- creating the GUI took most of the work because it has so many segments (up to 64 squares, each with a 'd-pad' made up of five individual squares), and I also had to make sure it scales correctly across all resolutions

- considering delve and its rules are quite straight-forward, creating this feature was not really worth it by itself, but the things I found out while working on it made up for that

- v1.27.3 added an optional recognition mode as proof-of-concept (for a proof-of-concept delve-helper -- talk about double-dipping) and to test the limits of doing ridiculous shenanigans with screen-reading
<br>
<br>

# Overlayke: Lake of Kalandra Planner/Preview Overlay
## General Info
- shout-outs to u/surle on Reddit for suggesting the name and winning the popular vote

- categories: QoL, planning, proof-of-concept

- description: planner/previewer for the Lake of Kalandra league mechanic

- general inputs:

  - user-defined toggle hotkey

  - arrow keys: resize overlay

  - scan (omni-key), reset (TAB), close (ESC) mirrored tablet
<br>

## Requirements
- none
<br>

## Initial Setup
![image](https://user-images.githubusercontent.com/61888437/185734846-15b66752-92f8-4d92-ae87-69e2b330fdbb.png)

- this feature has a section in the settings menu with UI, hotkey, and calibration settings

  - hotkey: modifier-keys are enabled this time, but that means the hotkey is not changeable on-the-fly and the script has to be restarted

  - tile statistics: an optional list of the top-X tile difficulties on the chosen configuration, as well as average for the whole board

- when accessing this section, the board will automatically show, and it's best to set it up with a tablet already on screen

  - click calibrate recognition to start screen-capping

  - the Windows snipping tool will open with which to screen-cap the larger part of a water tile (50~80%)

    ![image](https://user-images.githubusercontent.com/61888437/187268283-23fc1abb-2ef0-42c3-b96e-5efcdc896ff7.png)


    - ***IMPORTANT***: there's currently no way to calibrate on Windows systems older than 10 (or at least versions that don't have that specific snipping tool), and I don't know how many users are affected (Steam survey suggests a 3% user-base). If you are affected, let me know and I'll implement an alternative.

  - move the board on top of the tablet by dragging it into the correct position, and press the omni-key (default: middle mouse-button)

  - if some water tiles aren't being recognized, do additional calibration ***with a different water tile***

  - if the tool starts misrecognizing normal tiles as water tiles, there's too much recognition data, and you will have to reset it and start over

- the board is resized by pressing the left/right arrow keys (to make it wider), and the up/down arrow keys (to make it taller)
<br>

## General Usage
- press the toggle-hotkey to access the overlay, and use the arrow-keys to set it to the current tablet's size

- drag it into the correct position, then press the omni-key to scan the tablet

- right-click tiles to place the entrance, left-click them to manually place water tiles

- try out different layouts to maximize tile difficulties with minimal tile swaps

  ![Overlayke](https://user-images.githubusercontent.com/61888437/186435575-4b67b189-25de-426f-a045-24fef5d725ed.png)
<br>

## Remarks
- this is based on a user-request, and I pursued it out of curiosity and as proof of concept

- to be honest, I expected the tablet-manipulations to be more impactful in the mechanic, so this turned out to be less useful than I had anticipated
<br>
<br>

# Sentinel: Recombinator Calculator
## Feature Overview
- in-client calculator for recombinator probabilities

- import items with only a few clicks, then choose the preferred affixes
- imported items can be edited in order to see how probabilities change when adding/removing affixes
<br>

## User Interface
![image](https://user-images.githubusercontent.com/61888437/172839566-ea8295aa-b252-4889-93db-be5eca284a04.png)  

The recombinator calculator is divided into three parts:
- top half: item 1 on the left and item 2 on the right, with six edit fields for prefixes and suffixes

- bottom half: checkboxes for the shared affix pools to select the desired affixes of the recombination result
- bottom edge: approximate probability of the recombination process achieving the desired result
<br>

## Usage: Regular Mode (load items)
- omni-click (default: middle mouse-button) an item to open the context-menu, then click 'recombinator'

- load additional items: while the calculator is open, omni-clicking supported items will add them to calculator
  - the new item will be loaded into the left item-slot

  - a previously-loaded item will move into the right item-slot
- the calculator does not check item-classes when adding items, so it's possible to load differing classes into the same window
  - this is by design because, this way, it's easier to load multiple pairs of items in quick succession (without having to close and open the calculator in between)
<br>

## Usage: Blank Calculator & Editing
- omni-click a recombinator or power core to open a blank calculator

- whenever edit fields receive inputs, the 'chance of success' label changes to 'refresh' which has to be clicked to apply the changes that have been made
  - it's important to click this because adding/removing mods from the pool significantly affects the calculations

  - checkboxes for newly-added mods only appear after clicking refresh
<br>

## Remarks
- thanks to [u/TheDiabeetusKing](https://www.reddit.com/user/TheDiabeetusKing/) for [The Complete Guide to Recombinators](https://www.reddit.com/r/pathofexile/comments/v0nm0c/the_complete_guide_to_recombinators/)

- thanks to [u/myrahz](https://www.reddit.com/user/myrahz/) for this [google doc](https://docs.google.com/spreadsheets/d/1-LO-sgiyMGLE_E7AdaeG7OB-bOoJV6c4XO0kAX8OTG0/edit#gid=1569410662) that helped me wrap my head around the required calculations and cross-check results
- as with most features, this is my attempt to integrate something league-/mechanic-related into the game-client
- this feature helped me understand parsing item information better, which may come in handy in the future
- this also improved my UI coding a bit, as I found some more efficient methods along the way
<br>
<br>

# Necropolis Lantern Highlighting
## Feature Overview
- scans the necropolis lantern UI and overlays customizable colored panels onto the individual mods  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/bdec5e77-b065-404e-9f1d-eb178f15084e)
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & **`user interaction`** | screenshot |
|---|---|
| **highlight panels:**<br>- `hover` over these and `press SPACE or number-keys` to apply customizable colors<br><br>- `drag` to rearrange them (just like in the game, but single clicks are not supported)<br><br><br>**enter button:**<br>- `click` to enter the zone and close the overlay | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c29a9539-5657-4c23-a862-52061a0760e7) |
<br>

## Initial Setup: Compatibility Test
- this is an OCR-based feature that requires a compatibility test first
  - OCR-features share this test, so if you have already completed it for a different feature, you can skip this section

- open the character-stats screen in game (default: C)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/302ae495-3476-43be-a1d9-a5bbb4d21e31)

- open the settings menu by clicking the cogwheel icon on the toolbar and go to the ` necropolis ` section

- the checkbox to enable the feature will be highlighted in red because the test has to be done first
  - click the checkbox to open the snipping tool

  - use it to screen-cap 4 to 7 lines of text from the character-stats screen

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7ec22702-9bf9-45f2-acd5-ff795d937c3b)

  - a new window will open, asking you to transcribe a certain number of unique words on the image

  - if this compatibility test succeeds, the checkbox can be ticked to enable the feature
<br>

## Initial Setup: Screen-Checks
- this feature requires setting up a screencheck so the tool can find the lantern UI on screen:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/cabae436-915f-4304-9d94-33bf329704b9)

- open the settings menu by clicking the cogwheel icon on the toolbar and go to the ` screen-checks ` section

- click the ` cal ` button next to ` necro: lantern `, and the snipping tool will open

  - screen-cap the plaque as shown above

  - click the ` test ` button to confirm that the screen-check works correctly
<br>

## General Usage
- whenever the in-game lantern UI is on screen, you can press the omni-key (default: middle mouse-button) to activate this feature

- recognized lantern mods will be highlighted white by default, empty boxes black

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/524a3e4c-012c-4608-a639-180d3ce0ae31)

  - if a text-box is covered by black highlighting, the scan failed and you may have to rescan

  - there is a debugging option in the settings for situations where scans repeatedly fail: use it to find out what's wrong

- hover over a mod and press number-keys 1 to 5 to apply customizable colors, or press space to reset to default

- the overlay also tracks mods if you re-arrange them

  - however, it only supports dragging them, and single clicks will be completely ignored

  - there is a very short delay between clicking and the game registering the drag, but I don't think you have be super careful, just make sure you don't flick your mouse immediately after clicking
<br>

## Fine-Tuning the Overlay's Position on Screen
- since the overlay's position is based on its ` lantern ` screen-check, more precision than usual is required

- if you're unable to fully align the screen-cap with the in-game UI, you can fine-tune the overlay's position manually in the settings menu

- open the in-game lantern UI, the overlay, and then the settings menu

  - under ` overlay offsets `, adjust the values for ` x-axis ` and/or ` y-axis ` until the overlay aligns with the in-game UI

    | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f62c3b0f-ffab-45d4-8a42-cdb40d5aacce) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/aca400be-b902-4eaa-a32b-cc996205746f) |
    |---|---|
<br>
<br>

# Seed-Explorer: in-client UI for Timeless Jewels
## Feature Overview
- load a jewel from the game or trade-site and see its effects across the whole skill-tree

- mark specific skill-tree and legion notables as desired, and the interface will show occurrences and overlaps for each socket on the tree
- quickly jump from socket to socket and see resulting notable modifications around them at a glance
- check legion mod descriptions and highlight the notables around the socket that have these mods
- save different configurations in up to five separate profiles and switch between them seamlessly
<br>

## Requirements
- the ` inventory ` pixel-check to be set up correctly in the screen-checks section of the settings menu
<br>

## User Interface
![Untitled 17](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d96916c5-37b4-4b2c-9067-2db25a28c2ac)  
- the seed-explorer interface is divided into three parts:
  - top left: information on the jewel currently loaded

  - bottom left: overview-image of the passive tree
  - right side: a list of every modification of the current jewel type (when no socket is selected), or a list of the notables around a selected socket
<br>

## Usage
- this feature is accessed via the context-menu when omni-clicking (default: middle mouse-button) timeless jewels

  - if the explorer is already open, new jewels can be loaded by omni-clicking them, or by clicking 'import' to load one from the clipboard (e.g. trade-site)

- the jewel sockets on the skill-tree overview can be clicked to show a list of resulting modifications to the notables around it

- hovering over legion notables and keystones shows tooltips with their descriptions  
![image](https://user-images.githubusercontent.com/61888437/178155055-0c4ac7c6-04e4-492a-b9dc-31b2d77bd23c.png)  

- when a socket is selected, clicking legion notables will highlight the affected notable(s) on the in-game passive tree (make sure it's open)

- right-clicking legion notables will apply teal highlighting to mark them as 'desired'

  - it is recommended to do that in the list on the right side (when no socket is selected) since it shows all modifications of a jewel type at once

  - marking mods as desired adds teal numbers to jewel sockets on to the passive-tree overview which indicate how many notables around them will be affected by (or turned into) these mods with the current seed

- right-clicking skill-tree notables in the right list will mark them as prioritized and highlight them in green

  - marking notables as prioritized adds yellow numbers to jewels sockets on the passive-tree overview which indicate how many prioritized notables will be affected by desired/prioritized legion notables with the current seed

- it's possible to save different configurations of highlighting in up to five different profiles

  - switch profiles by clicking the number labels in the top left: the profile currently active is marked in purple

  - reset a profile to the default configuration by long-right-clicking it