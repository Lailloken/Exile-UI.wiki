# under construction for v1.50, which will soon release as beta
# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Alarm-timer widget
Setup:
- open the `minor qol tools` section of the settings menu and enable the feature

- choose a font size and color you like

Usage:
- this widget is inactive (invisible) by default: hold TAB to activate it

- while active, you can drag it with the mouse, or click it to open the text-field and enter a desired countdown time
- there are many formats you can use:
  - two minutes can be entered as `120`, `02:00`, `2:00`, or `2:0`
  - one hour as `3600`, `01:00:00`, `1:00:00`, or `1:0:0`
- press enter to start the countdown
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

## Orb of Horizons Tooltips
- long-pressing the omni-key while hovering over an orb of horizons will show a small panel with a list of maps and their natural tier
  - while holding the omni-key, press a letter to show the list of maps that start with that letter

- long-pressing the omni-key while hovering over a map will show a small panel with a list of maps this one can change into

- Remarks
  - before horizon-ing a map I don't like, I use this to check if that map can change into something worse and how probable that would be
***
## Improved Beastcrafting Search
- requires 'bestiary' image-check to be set up
- pressing the omni-key while the beastcrafting window is open will show a context menu with shortcuts for clearer flask-mod searching