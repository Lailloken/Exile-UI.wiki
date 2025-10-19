## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| customizable overlay with basic campaign layouts | ✔️ | ✔️ |
| support for layout mirroring and rotating | ✔️ | ✔️ |
| advanced, flow-chart based overlay with more accurate layouts | ✔️ | ✔️ |

advanced layouts currently implemented:  
- PoE1

  - act 1: the coast, mud flats, flooded depths, the climb, lower & upper prison, ship graveyard

  - act 2: crypt level 1, chamber of sins level 2

- PoE2

  - act 1: clearfell, the red vale, mausoleum of the praetor, ogham village, manor ramparts, ogham manor

  - act 3: apex of filth

**`NOTE: accuracy of layout images can vary from patch to patch, so use them as rough guides -- not mini-map replacements`**
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction`  | screenshot |
|---|---|
| `hold down the widget-key` in supported areas to activate the overlay | ![image](https://github.com/user-attachments/assets/809025b4-d6fb-4d11-85ef-b26ddc6ea2c2) |
| `right-click` images to hide them and free up space<br>(e.g. layouts that don't match, or the info box at the end) | |
| hover over the help-icon to see more options | ![image](https://github.com/Lailloken/Exile-UI/blob/main/img/GUI/help.png)
<br>

## Initial Setup
- open the settings menu by clicking the cogwheel icon on the menu-widget and go to the `act-decoder` section

- after enabling the feature, enter a campaign zone outside of towns and hold down the `widget-key` to activate the overlay

- press `SPACE` (while holding down the `widget-key`) to lock the overlay so it doesn't hide when releasing the `widget-key`

- there are transparency and zoom options specifically for locked mode: adjust them to your liking

  - this lets you have a small, transparent version on screen permanently and a zoomed version while holding down the `widget-key`
<br>

## General Usage
- the overlay can be used in different ways:

  - sub-layouts (default, only in supported areas): use very accurate layout images, compare the mini-map with different possible layouts and pick matching ones

  - zero input: only use generic/basic layout images, have the overlay on screen permanently

  - on demand: only activate the overlay when you need to, either with generic or accurate layouts
***
**sub-layouts (default, only works in supported areas):**  
![image](https://github.com/user-attachments/assets/2d5296cc-cb56-48e6-bca4-2da78f3cafb0)

- the overlay will show you images with white borders, which indicates that you can pick specific sub-layouts

- specific mini-map clues are highlighted in green

- compare the current mini-map with those images and find whichever layout matches your area

  - right-click images that don't match in order to discard and hide them (process of elimination): only two picks will be displayed at a time, so make sure to discard in order to see all of them

  - click images that match in order to display the full layout image

- clicking a matching sub-layout will load the full layout, discarding every sub-layout will load generic/basic layouts as a fallback (or fully reset the selection if none are available):

  | full layout | generic fallback |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/ab9f7b65-1a5d-477a-8488-c16a33f66bbf) | ![image](https://github.com/user-attachments/assets/f324d418-e042-4528-a47a-d681f112b86f) |
***
**zero input:**  
![image](https://github.com/user-attachments/assets/20fe47ff-e17d-4e6a-9ab3-c05c369d7a17)

- enable the option `only show generic layouts` in the settings menu

- exit town, hold down the `widget-key` and then press `SPACE` to lock the overlay
***
**on demand:**
- if you don't want to have the overlay on screen all the time, simply hold down the `widget-key` when entering a new zone or when you don't know where to go

- can be used with either generic layouts or accurate sub-layout selection
<br>

## General Usage: Mirroring & Rotating
- while holding down the `widget-key`, you have the option to mirror and rotate individual images to make it easier to compare and follow the displayed layouts

- this is especially important when using the overlay in the default "sub-layout" mode, where you have to compare and match specific mini-map clues