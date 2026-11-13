## Update (Nov 12):
- GGG has updated their tool policies with regards to screen reading

- tools must not scan the screen more than once per manual keypress

- for this feature, this means:

  - you have to hover over a syndicate member, then hold down the omni-key (unchanged)

  - release the omni-key, hover over the next syndicate member, then hold down the omni-key again to see their rewards

- I will update this feature at some point in the near future (depends on how good the mechanic is after the changes)
<br>

## Feature Overview
- single-click overlay to quickly check syndicate rewards

- easy customization: adjust reward-rankings to your preferences or the trade-meta on the fly
- optional (setup required): show rewards by hovering over a syndicate member in game
- optional (setup required): tracks the whole board and highlights members who have to move and those who are in the optimal position
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and customization options

| main UI-elements & `user interaction` | example |
|---|---|
| **syndicate overview:**<br><br>- `hover` over a name to show the reward overview<br><br>- `hold right-click` over a name to kick them out<br><br>- `hold right-click` over a division-name to kick everyone out<br><br>- `hold right-click` over "unassigned" to set everyone to unassigned | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b84e6bc6-5571-4a82-b1f9-597ee2c2daf8) |
| **reward overview:**<br><br>- `hover` over a reward and press 1-3 to add highlighting, or space to reset to white<br><br>- `long-right-click` the name to set the member to unassigned | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c2b18fc8-0fb6-47ce-8246-8e4fa35d2e95) |
<br>

## Requirements
- the `betrayal` image-check has to be set up in the `screen-checks` section of the settings menu
<br>

## General Usage
- the syndicate overview is accessed by holding the omni-key when the syndicate board is on screen
<br>

## Usage with calibration
- if you have calibrated image-recognition for every member and each division, the rewards will show underneath the cursor while hovering over a members display-card:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0b133da9-fba9-4427-8e7d-9375dbb22b32)

  - the current division will be highlighted in gray

  - you can switch back and forth between syndicate members while holding the omni-key, you don't have to press it again every time

- additionally, that member and their position will be tracked in the overview at the top which shows whether current constellations are good or not  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b84e6bc6-5571-4a82-b1f9-597ee2c2daf8)
  - green: the member is in the optimal position and there is no spot with a better reward (only equal at best)

  - red: the member has better rewards elsewhere

  - white: the current position is as good as any

  - green highlighting on a `division-name` means that each desired T1 position is "occupied"

- NOTE: setting/leaving a reward on a member neutral (white) will leave it without weighting

  - if a member is currently in a red division and every other division is white, the overview will highlight that member white (i.e. position is as good as any)
<br>

## Image recognition: setup & calibration
- in order to use image recognition, you have to screen-cap an image for each individual syndicate member and one for each division (there is an example video at the end of this section)

- hold right-click and press the omni-key **`while hovering over a syndicate member`** to initiate screen-capping

- the snipping tool will open with which to screen-cap a specific part of the member's 'display card'  

  | rough guiding rules | example |
  |---|---|
  | 1. never go past the width of the division-name (blue)<br><br>2. if the name takes two lines, screen-cap the second line (yellow)<br><br>3. if the name only takes one line, avoid the picture and only<br>screen-cap the bottom part of the name (green)<br><br>4. each division-name has to be screen-capped once as well (orange) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/17e15ba7-90f9-465b-9ec6-424d328f649c) |

- a new window will open with a preview of the screen-cap and a dropdown-menu from which to select the corresponding member/division  
![image](https://user-images.githubusercontent.com/61888437/175093074-98625f3f-8b38-487f-bd4c-e6a3d5b198d1.png)  

  - upon clicking an item on the list, the screen-cap will be saved and that member/division should be detectable via image recognition

- [example video](https://www.youtube.com/watch?v=TtrOUQWSDkE) of this process `(NOTE: it's an older version that doesn't use the rules stated above, but the general process is still the same)`