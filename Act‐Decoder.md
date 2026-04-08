## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| customizable overlay with campaign layouts | ✔️ | ✔️ |
| support for layout mirroring and rotating | ✔️ | ✔️ |
| advanced, flow-chart based overlay with more accurate layouts (for specific zones) | ✔️ | ✔️ |
| sample layouts for every zone | ✔️ | ✔️ |

**`NOTE: PoE2 league-launches sometimes introduce new layouts, so keep that in mind when you cannot match indicators the overlay is displaying`**
<br>
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction`  | screenshot |
|---|---|
| - `hold down the widget-key` in supported areas to activate the overlay<br><br>- press ` ALT ` to lock the overlay so it doesn't hide when you release the widget-key | ![img](https://github.com/user-attachments/assets/5698a4ed-51a9-4445-b8e5-31dc687266cf) |
| `hold down ALT` to temporarily hide the locked overlay | |
| hover over the help-icon to see more information | ![image](https://github.com/Lailloken/Exile-UI/blob/main/img/GUI/help.png)
<br>

## Initial Setup
- open the settings menu by clicking the cogwheel icon on the menu-widget and go to the `act-decoder` section

- `PoE2`: to improve WASD-compatibility, it is recommended to bind the feature to an alternative hotkey, e.g. a thumb-button on the mouse

- after enabling the feature, enter a campaign zone outside of towns and hold down the `widget-key` to activate the overlay

- press `ALT` (while holding down the `widget-key`) to lock the overlay so it doesn't hide when you release the `widget-key`

- there are transparency and zoom options specifically for locked mode: adjust them to your liking

  - this lets you have a small, transparent version on screen permanently and a zoomed version while holding down the `widget-key`
<br>

## General Usage
- enter the first/next campaign zone that is not a town, hold down the `widget key` to activate the overlay, then press `ALT` to lock it

- when entering a new zone, the overlay will show one of three types of layouts: `decoded` (white borders), `sample` (orange borders), `divided`
***
- if the shown images have `white borders`, that means you have to find and match specific mini-map clues/indicators

  - compare the current mini-map with those images and find whichever layout matches your area

  - if there aren't any matches, `press 3` to show the next set of clues (process of elimination): only two picks will be displayed at a time, so make sure to discard in order to see all of them

  - click images that match (or press the corresponding number-key) in order to display the full layout image(s)

  | layout clues/indicators | full layouts |
  |---|---|
  | ![img](https://github.com/user-attachments/assets/ab27c4ca-bc3c-49f3-a20e-b96dba2ef9da) | ![img](https://github.com/user-attachments/assets/a2f4bc38-442e-403d-ba6e-0781e6888f0b) |
***
- if the shown images have `orange borders`, that means they are non-conclusive examples of what the zone may look like

  - these are mostly hand-picked to highlight different possible shapes, orientations, or quest-item placements

  - it's possible that one of these images matches the zone you're currently in, in which case you can follow it 1:1

  - otherwise, you'll have to deduce certain characteristics yourself, e.g. whether exits/quest-items always appear along the edge
***
- in certain zones, the info box might contain instructions to "(re)select the layout when you reach XYZ"

  - this means the zone is too large to be displayed properly and instead is `divided` into multiple parts

  - "(re)select the layout" means clicking the image or pressing the corresponding number-key when you reach a specific spot in the zone

  - this will then load the next part of the zone
<br>

## General Usage: Mirroring & Rotating
- layout clues/indicators in PoE2 are generally more difficult to recognize because many can spawn rotated and/or mirrored

- while holding down the `widget-key`, you have the option to mirror and rotate individual images to make it easier to recognize these