## Alarm/Timer widget
**Features:**
- movable, floating widget with support for multiple, simultaneous alarms,countdowns, or stopwatches
***

**Setup:**
- open the `minor qol tools` section of the settings menu and enable the feature
***

**Usage:**
- this widget is inactive (invisible) by default: hold TAB to activate it

  ![image](https://github.com/user-attachments/assets/8a11a12f-64d1-4247-b971-cbf9b0b0412f)

- you can drag the small white square in the top-left corner to move the whole widget

- click the arrow button to toggle between horizontal/vertical orientation

- click ` + ` to add a new timer: type in the time (top), a name (bottom, optional), and press ENTER

  ![image](https://github.com/user-attachments/assets/350e6a96-c580-4846-8637-6fe43e72c2ec)

  - leave the name blank to create a single-use timer

  - leave the time blank to start it as a stopwatch: click XX:XX to loop

- click an existing timer to start it, right-click to stop it

  - if you stop a widget with a name/use-case, it will be moved to the end of the list and can be re-used in the future

    ![image](https://github.com/user-attachments/assets/f9777b8f-bb02-4418-a9fa-049019436161)
      
- hold right-click on a name to permanently remove a timer
<br>

- when a timer hits 0:00, it will activate, start flashing and counting up to show how much time has passed

  ![image](https://github.com/user-attachments/assets/e4dc279b-a91f-419d-a5f4-df99abc053f8)

  - if you're alt-tabbed, it will still activate and become visible on the desktop to notify you this way

  - right-click it to set it to 0:00 and hide it again
<br>

## Context-menu for items
- hovering over an item and pressing the 'omni-key' (default: middle mouse-button) will show a context-menu to quickly access related features or websites  
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8d373c79-c3f2-476a-a57d-f1cfb50b937f) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7d6042f9-52c7-43b8-9f89-ccc3c5b89ce4) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/aa57df28-d088-4a93-aa9a-7d818b290ce5) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/61be6e2e-ec20-441b-8baf-9af130c13c3a) |
  | --- | --- | --- | --- |

- requires the ` inventory ` pixel-check to be set up correctly in the screen-checks section of the settings menu

- accessing websites this way will also copy relevant item-information into the clipboard and have it ready for pasting
  - poe.db: the item's ilvl can be pasted into search-fields

  - craft of exile: the item's advanced item-info can be pasted into the import-window

  - vilsol's timeless jewel calculator: the necessary information will be copied and filled in automatically

  - chromatics calculator: socket and attribute information will be copied and filled in automatically
<br>

## Lab-layout overlay and tracker
**Features:**
- overlays an image of the lab-layout onto the client

- optional: tracks your current position and marks visited/completed rooms
***

**Setup:**
- open the `minor qol tools` section of the settings menu and enable the feature

- this feature is accessible in two ways:
  - hold TAB while you are in the Aspirants' Plaza, then click the small icon in the top-left corner of the overlay

  - use the context-menu of a lab offering

- either way will open poelab.com in your browser

| how to import layout data | screenshot |
|---|---|
| - choose the desired layout, right-click the image, and click `copy image`<br><br>- a notification tooltip will pop up if the import was successful | ![image](https://user-images.githubusercontent.com/61888437/219871473-72915348-e309-485d-993d-f32d1c087f04.png) |
| - optional: right-click the `lab compass file` link underneath the image and click `copy link address`<br><br>- a notification tooltip will pop up if the import was successful | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/47cb83b8-8b16-4783-8e73-fbc2edfbf83e) |
| - if the step above doesn't complete, a new tab will open<br><br>- press `CTRL + A`, then `CTRL + C` to manually copy the compass data | ![image](https://github.com/user-attachments/assets/c6c14929-71b4-47a0-9709-f5cefae1f41a) |

***

**Usage:**
- the overlay is displayed while holding down TAB in the lab or Aspirants' Plaza

- if the compass-file was imported, colored squares will be placed on the overlay as you progress through the lab  
  ![image](https://user-images.githubusercontent.com/61888437/219871866-98460a45-06c0-4103-8898-44882052face.png)
  - the purple square shows your current location, the green ones show the rooms you have previously entered

  - the overlay also shows abbreviations of the neighboring rooms, which may be helpful in specific, obscure layouts
  
- the small icon in the top-left corner of the overlay changes its color depending on which features are available
  - red: neither image- nor compass-file have been imported, or the imported data is outdated

  - yellow: only the image-file has been imported, tracking is unavailable
  - green: both image and tracking are available
***

**Potential Tracking Issues:**
- hovering over rooms shows a tooltip with its name (highlighted in green if it's the same type of room you're currently in)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b06e1046-8d24-4600-aabe-bd5d4cb7f851)
  - in case the purple marker is placed on an incorrect room, you can long-click a room with green name to place the purple marker there instead

- once you enter an Aspirant's Trial, backwards movement to earlier rooms will no longer be tracked
- if you have to restart the script mid-run for whatever reason, tracking will be reset and the purple marker will be placed onto the earliest room with the same name as the one you're currently in
  - if it's not the correct room, manually place the purple marker onto the correct one
<br>

## Notepad and Text-widgets
**Features:**
- notepad window specifically for PoE notes

- allows creating individual tabs to better sort notes
- allows creating free-floating text-widgets that function like sticky-notes on your screen
***

**Setup:**
- open the `minor qol tools` section of the settings menu and enable the feature: this toggle button ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1a46c860-3055-4fd5-8ad0-1bc28b72bab9) will appear in the main toolbar
***

**Usage:**
- click the toggle button to open the notepad

- the notepad has individual tabs that need to be created first, so type in a name and press enter
- the size of the window always auto-adjusts to its content but can also be increased manually by dragging the bottom-right corner
  - it doesn't refresh/resize while typing: instead, you have to click a tab to refresh the whole window

- type in some text, then open the settings menu to change the font-size until you find the right size

- as long as the text in a tab is not blank, you can drag the tab out of the window to create a free-floating text-widget
  - by default, these are inactive (unclickable) and TAB needs to be held down to activate them

  - once activated, they can be dragged again, or right-clicked to be removed

  - while a widget is on screen, you can adjust color and opacity settings to your liking

- you can color-code individual text strings for widgets by highlighting/selecting text and right-clicking it
  - the color palette will open, and selecting a color will paste the RGB-code into the text  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ec139c22-b662-4849-99d5-d08984f19ce9)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c4634585-fe59-4637-ade2-436653ed3b74)

  - to remove or change a color, select the text (including §-signs), right-click it, and un-tick the previous color

- you can also create a segmented version of a widget by dividing a tab's text into paragraphs
  - insert a line with a single hash-sign (` # `) between paragraphs to divide a text:

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/a9ab2ff7-6b9b-464e-81e5-a70f1461e106)

  - drag this tab out to create a widget that only shows one paragraph at a time:

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1c5b2495-7e23-491f-b91d-f6845417d290)

  - while it's active, hover over it and scroll to switch between paragraphs:

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1c28b06c-23ed-47ce-9bb1-f4650d492ebf)

- the toggle button can be right-clicked to create a quick-note widget (i.e. a single-use reminder widget)

  - this will open a small window with a single-line edit field: type in your quick-note and press ENTER:

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e160801d-3d48-4ee4-b78a-e3d843bed8e7)

  - a separate widget with that note will be created: its position is saved across sessions, but its content is not:

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/fed578d5-ffdd-4cfd-b9c7-1f14ce16507d)
<br>

## Orb of Horizons Tooltips
- holding the omni-key while hovering over a map will show a small panel with a list of natural maps of this tier

  - if you specify your character's name in the `general` section of the settings, it will also show the effective exp you'll get from that tier of map

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ba640883-6ff0-4e1b-a2d2-11f1288450b1)

- holding the omni-key while hovering over an orb of horizons (or pressing a letter-key after opening the map-tooltip mentioned above) will show a small panel with an alphabetical list of maps and their natural tier

  - press a letter-key to show the list of maps with that initial letter

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ee5d3a39-3f17-4b7e-b971-719b5aaf5a8b)

  - **`if the Stash-Ninja feature is enabled, this tooltip can only be accessed via maps, not orbs of horizons`**
<br>

## Essence Tooltips
- holding the omni-key while hovering over an essence will show a table-tooltip with its effects on applicable gear-types

- if the next tier has additional gear-types, they will be listed with green highlighting

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ab83eb35-029a-40e0-93ab-e84fdfe05886)

- hover over individual gear-types to compare the current tier's effects with the next tier's

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/074b0542-3289-4e32-ba0b-d87e651a01d1)

- **`if the Stash-Ninja feature is enabled, this tooltip can only be accessed by holding ALT before holding the omni-key`** (you can let go of ALT after the tooltip has appeared)