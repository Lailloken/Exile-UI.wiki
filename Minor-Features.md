# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Alarm-timer widget
Features:
- movable, floating widget with alarm/countdown or stopwatch functionality

Setup:
- open the `minor qol tools` section of the settings menu and enable the feature

- pick a font size and color you like

Usage:
- this widget is inactive (invisible) by default: hold TAB to activate it

- while active, you can drag it with the mouse, or click it to open the text-field and enter a desired countdown time
- there are many formats you can use:
  - two minutes can be entered as `120`, `02:00`, `2:00`, or `2:0`
  - one hour as `3600`, `01:00:00`, `1:00:00`, or `1:0:0`
- press enter to start the countdown
- to stop and reset the timer, right-click it while it's active
  - it can only be stopped, there is no pause feature
<br>

- when the timer hits 0:00, it will start counting up to show how much time has passed, and the widget will activate itself
  - if you're alt-tabbed, it will still activate and become visible on the desktop to notify you this way

  - right-click it to set it to 0:00 and hide it

- since it counts up after 0:00, it also has stopwatch functionality if you leave the text-field blank and just press enter
  - if you left-click it while counting up it will restart at 0:00 (like the lap-feature on a traditional stopwatch)
***
<br>

## Context-menu for items
- hovering over an item and pressing the 'omni-key' (default: middle mouse-button) will show a context-menu to quickly access related features or websites  
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8d373c79-c3f2-476a-a57d-f1cfb50b937f) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7d6042f9-52c7-43b8-9f89-ccc3c5b89ce4) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/aa57df28-d088-4a93-aa9a-7d818b290ce5) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/61be6e2e-ec20-441b-8baf-9af130c13c3a) |
  | --- | --- | --- | --- |


- accessing websites this way will also copy relevant item-information into the clipboard and have it ready for pasting
  - poe.db: the item's ilvl can be pasted into search-fields

  - craft of exile: the item's advanced item-info can be pasted into the import-window
  - vilsol's timeless jewel calculator: the necessary information will be copied and filled in automatically
***
<br>

## Lab-layout overlay and tracker
Features:
- overlays an image of the lab-layout onto the client

- optional: tracks your current position and marks completed rooms
<br>

Setup:
- this feature is accessible in two ways:
  - hold TAB while you are in the Aspirants' Plaza, then click the small icon in the top-left corner of the overlay

  - use the context menu of a lab offering

- either way will open poelab.com in your browser
  - choose the desired layout, right-click the image, and click "copy image" (a notification tooltip will pop up if the import was successful)  
![image](https://user-images.githubusercontent.com/61888437/219871473-72915348-e309-485d-993d-f32d1c087f04.png)

  - optional: right-click the 'lab compass file' link underneath the image and click 'copy link address' (a notification tooltip will pop up if the import was successful)  
  ![image](https://user-images.githubusercontent.com/61888437/219876488-bfb3b52f-54da-489f-b20c-c91ca8229fbc.png)
<br>

Usage:
- the overlay is displayed while holding down TAB while being in the lab or Aspirants' Plaza

- if the compass-file was imported, colored squares will be placed on the overlay as you progress through the lab  
  ![image](https://user-images.githubusercontent.com/61888437/219871866-98460a45-06c0-4103-8898-44882052face.png)
  - the purple square shows your current location, the green ones show the rooms you have previously entered

  - the overlay also shows abbreviations of the neighboring rooms, which may be helpful in specific, obscure layouts
  
- the small icon in the top-left corner of the overlay changes its color depending on which features are available
  - red: neither image- nor compass-file have been imported, or the imported data is outdated

  - yellow: only the image-file has been imported, tracking is unavailable
  - green: both image and tracking are available

Tracking:
- hovering over rooms shows a tooltip with its name (highlighted in green if it's the same type of room you're currently in)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b06e1046-8d24-4600-aabe-bd5d4cb7f851)
  - in case the purple marker is placed on an incorrect room, you can long-click a room with green name to place the purple marker there instead

- once you enter an Aspirant's Trial, backwards movement to earlier rooms will no longer be tracked
- if you have to restart the script mid-run for whatever reason, tracking will be reset and the purple marker will be placed onto the earliest room with the same name as the one you're currently in
  - if it's not the correct room, manually place the purple marker onto the correct one
***
<br>

## Notepad and Text-widgets
Features:
- notepad window specifically for PoE notes

- allows creating individual tabs to better sort notes
- allows creating free-floating text-widgets that function like sticky-notes on your screen

Setup:
- open the `minor qol tools` section of the settings menu and enable the feature
  - this toggle button ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1a46c860-3055-4fd5-8ad0-1bc28b72bab9), which can be resized and dragged, will appear in the game-client's top-left corner

- pick a font size, color, and widget-opacity you like

Usage:
- click the toggle button to open the notepad

- the notepad has individual tabs that need to be created first, so type in a name and press enter
- the size of the text-box always auto-adjusts to its content but can also be increased manually by dragging the bottom-right corner
  - it doesn't refresh while typing, instead you have to click a tab to refresh the whole window


- as long as a tab is not empty, you can drag it out of the window to create a free-floating text-widget
  - once placed, these widgets will be inactive (unclickable) until TAB is held down

  - once activated, they can be dragged again, or right-clicked to be removed

- if there are at least two tabs with text, a new `grouped widget` tab will appear
  - drag this tab out to create a widget containing the texts of every tab

  - while it's active, hover over it and scroll to switch between tabs
***
<br>

## Orb of Horizons Tooltips
- holding the omni-key while hovering over an orb of horizons will show a small panel with a list of maps and their natural tier
  - press a letter to show the list of maps that start with that letter

- holding the omni-key while hovering over a map will show a small panel with a list of maps this one can change into
  - if specify your character's name in the `general` section of the settings, it will also show the effective exp you'll get from that tier of map
***
<br>

## Essence Tooltips
- holding the omni-key while hovering over an essence will show a table-tooltip with its effects on applicable gear-types

- if the next tier has additional gear-types, they will be listed with green highlighting
- hover over individual gear-types to compare the current tier's effects with the next tier's