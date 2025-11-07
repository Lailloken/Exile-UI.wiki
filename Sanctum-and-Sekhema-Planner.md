## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| **relic management:**<br>- lists, sorts, and sums up relic mods<br>- lets you highlight and search for specific mods on the altar and in the locker | ✔️ | ✔️ |
| **interactive floor planner:**<br>- scans the entire floor, creates a schematic, and overlays it onto the game client<br>- shows the number of potential connections for each room<br>- lets you highlight rooms, and will then check and highlight the required/available pathing<br>&nbsp;&nbsp;- "target": high-value room you want to reach<br>&nbsp;&nbsp;- "avoid": room with bad afflictions you want to avoid<br>&nbsp;&nbsp;- "preview": shows only those rooms that can be reached from here | ✔️ | ✔️ |
<br>

## Requirements
- this feature is based on finding and connecting specific pixels on screen

- you have to do two types of calibration: paths & rooms

- the feature's accuracy depends on your calibration, so do it properly and follow the instructions if you want the feature to work properly

- requires the `sanctum/sekhema floor map` screen-check to be set up properly in the `screen-checks` settings

- the optional relic management requires the `inventory` pixel-check to be set up correctly in the `screen-checks` settings
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| **relic-management overlay:**<br>- `long-press the omni-key` over relics to activate it<br><br>- `right-click` relics to load/copy them<br><br>- `click` up to 2 mods on the list to highlight corresponding relics<br><br>- `right-click` mods on the list to highlight them in the locker | ![image](https://github.com/user-attachments/assets/56e6a383-8e72-4a40-aa0c-1c86bdb39968) |
| **floor-schematic overlay:**<br>- `hold down the omni-key` to activate it (hides on release)<br><br>- `press SPACE` to "lock" it and make it stay until ESC is pressed<br><br>- `left-click` a room to mark it as "target" and highlight available pathing<br><br>- `right-click` a room to mark it as "avoid" and highlight potential funnels<br><br>- `middle-click` a room to only show those rooms that can be reached from there (can be held down to hover back and forth between rooms) | ![image](https://github.com/user-attachments/assets/8a5dee38-ce9e-4902-850a-3e2ae4e602d8) |
| **scan & calibrate buttons:**<br>- available once the overlay is "locked"<br><br>- `left-click scan` to scan the map<br><br>- `hold right-click on scan` to display how the tool analyzed the floor-map<br><br>- `left-click calibrate XYZ` to calibrate the pixel-checks<br><br>- `hold right-click on calibrate XYZ` to delete pixel-data and start over | ![image](https://github.com/user-attachments/assets/8eb08af0-827d-4d5d-bd56-c09fa42d8d20) |
| **optional cheat-sheet panel (PoE1):**<br>- shows room objectives on the current floor<br><br>- shows specific information for special fountains | ![image](https://github.com/user-attachments/assets/ef580105-6b53-4bee-98c7-3dde1b60d727) |
<br>

## General Usage: Relic Management
- whenever you start a new run and have the relic altar open, long-press the omni-key over relics to activate the overlay

- right-click relics to load/copy them into the overlay: **`the cursor needs to be in the top-/left-most square within the relic`**

  | correct | wrong | wrong |
  |---|---|---|
  | ![image](https://github.com/user-attachments/assets/989313dd-e5c0-4a28-a2ad-e7fd5c30aee8) | ![image](https://github.com/user-attachments/assets/bd26d0ba-86eb-403f-95fa-2c59a4817240) | ![image](https://github.com/user-attachments/assets/918de484-56c8-43e6-9faa-d5a9b52bef7c) |

- relics are stored locally and carry over to future runs

- if you replace individual relics, make sure to reload/rescan them

- if you want to replace several relics at once, you can clear the whole grid by long-pressing the x-icon underneath
***
- the mods on loaded relics will be listed, sorted, and added up underneath the grid

  - you can click up to 2 mods to highlight corresponding relics: single matches are highlighted green, full matches purple

  - right-click mods to search for corresponding relics in the locker

  ![image](https://github.com/user-attachments/assets/69c66cbd-2edf-4966-9ab9-9d5f531897bd)
***
- clicking the in-game toggle button (the one that switches between locker and inventory) will automatically move the overlay into the correct position

  - **`requires the "inventory" pixel-check to be set up correctly in the "screen-checks" settings`**

- clicking the in-game confirm button will automatically hide the overlay
<br>

## Initial Setup: Floor Planner
- **`NOTE`**: these instructions are very detailed because this feature's results are highly-dependent on how well you set it up

  - it may look like a lot of work at first glance, but it isn't really (if you read carefully and don't skip stuff)

  - this only has to be done once (unless the in-game UI receives updates in the future)
***

- this feature has to be enabled in the settings menu first: go to `Sanctum/Sekhema Planner` and tick the checkbox

- enter a **`fresh Sanctum/Trial floor`** (i.e. every single room is still accessible)

- the overlay is accessed by holding down the omni-key, and hides again on release

  - it only works within actual Sanctum/Trial content (the entrance with Divinia/Balbala, waypoint, and stash doesn't count)

- since there is no previous data to display, only the frame will be shown

  | PoE1 | PoE2 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/0119b8b1-ca66-42bc-a25d-12d571dc3ca9) | ![image](https://github.com/user-attachments/assets/e2e3293c-6140-458c-ab49-f41fd2466088) |
***

- the overlay can be "locked" by pressing SPACE, i.e. it won't hide when releasing the omni-key

  - pressing ESC will unlock and hide it again

  - locking it will also reveal calibration and scanning options in the top-left corner

    ![image](https://github.com/user-attachments/assets/e477d3bc-d4f9-4817-8699-657cb00de725)

  - if there is no calibration-data, the individual buttons will be highlighted red
***
- click `calibrate paths` to open the snipping tool

  - for increased precision, use the **`right mouse-button`** to snip a screen-area (so the snippet can be moved/resized with WASD afterwards)

  - you need to snip the middle part of a **`straight path`** that's leads to a room that's still available:

    | PoE1 | PoE 2|
    |---|---|
    | ![image](https://github.com/user-attachments/assets/6fb892d9-b7ee-4d59-97fe-63750a22038e) | ![image](https://github.com/user-attachments/assets/5b0b3603-e414-437d-a93a-1de217f1a18b) |

- confirm the snippet by pressing ` SPACE `

- if successful, the `calibrate paths` button should no longer be highlighted red
***

- click `calibrate rooms` to open the snipping tool: you can snip the screen-area with normal clicks (this calibration doesn't require much precision)

  | PoE1 | PoE2 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/159099dd-8f99-499d-8841-2d98a53f82f0) | ![image](https://github.com/user-attachments/assets/2449f1fd-f1fe-4654-98c7-843ae8cde7cc) |
  | snip the **`upper part`** of a room, avoiding any reward-icons inside | snip the **`center part`** of an empty room |

- if successful, the `calibrate rooms` button should no longer be highlighted red
***

- if both calibrations were successful, the ` scan ` button should become available:

  ![image](https://github.com/user-attachments/assets/3359a23a-382b-465e-a3a9-d92cab30c49d)

  - it will be highlighted red if there is no available floor data, or if the available data and the current floor don't match (e.g. if the previous scan was for floor 1 and you're now on floor 2)

- click the ` scan ` button to scan the floor-map

  - wait for the scan to complete (the button has a built-in progress bar)
***

- if the scan is successful, the overlay will be updated and shown on screen

- if the scan fails, the overlay will remain hidden and an error-message will appear

- **`in either case, it's good practice to do additional calibration passes to make scanning more accurate, so keep reading`**
***

- you can long-right-click the ` scan ` button to view how the tool analyzed the floor-map (from now on referred to as analysis-image):

  | PoE1 | PoE2 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/291bd77e-237a-489b-89e8-7532ab33a013) | ![image](https://github.com/user-attachments/assets/b0634a5e-5db7-4cb8-b676-2bbd1a544500) |
***

- (PoE1) ideally, you'd want paths to be colored as solidly as possible (NOTE: at higher resolutions, it needs to resemble a more or less uniform bar-code):

  | below 1440p | 1440p and above |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/cd07175f-6272-4afd-b496-bacbe82af65b) | ![image](https://github.com/user-attachments/assets/937bf329-5b13-4352-abff-f8dad41ea8ef) |

- (PoE2) it's nearly impossible to get solid coloring for every path, so just try to get "as many pixels as possible"
***

- look for paths that are "spotty" in comparison and do another calibration-pass by snipping **`that specific path`**:

  ![image](https://github.com/user-attachments/assets/b1649f05-1a3e-4c1f-8c15-d03fcdbb10a6)

- if the scan failed completely, the analysis-image will mark the problem-area with a cross, and you should do another calibration-pass **`on that specific path`**:

  ![image](https://github.com/user-attachments/assets/da63997a-fec3-47fd-be05-212dfe340cb3)

- **`do repeated calibration-passes, followed by re-scans, until the majority of paths is more or less "spotless" (PoE1) or "good enough" (PoE2)`**
<br>

## Trouble-Shooting
- if you accidentally screen-cap incorrectly (e.g. outside the area in the middle of the paths, or outside the boundaries of a room), scans may become inaccurate or fail repeatedly

  - you can clear calibration-data by holding right-click on a `calibrate XYZ` button, then start over

- the analysis-image (holding right-click on ` scan `) shows the recognized room-grid by placing red crosses

  - if these crosses are misplaced, you'll have to reset and recalibrate the room pixel-data

- pathing between rooms will be colored on the analysis-image, and the quality of the coloring represents the tool's accuracy

  - the paths need to be filled out as much as possible, and they need to be of **`a single color`** (multiple colors per path indicate incorrect connections)

- if there's a cross on the image, it means that at least one connection could not be traced correctly

  - in this case, you'll have to reset and recalibrate the room pixel-data

- the analysis-image is saved as `img\sanctum scan (2)` within the script-folder (in case you want to submit bug reports and include it)
<br>

## General Usage: Floor Planner
- whenever you look at the Sanctum floor-map in game, hold down the omni-key to activate the overlay

  - when entering a new floor, lock the overlay by pressing SPACE so that scanning is made available

- optionally, you can hold ALT to temporarily increase the overlay's transparency (to more easily read and check the rooms underneath when the overlay is locked)
***
- the following examples had all-seeing eye active, but usage without it is largely the same:

  - instead of marking rooms on the whole map, you can mark them as they are revealed when advancing room by room

  - you'll check the newly-revealed rooms in game first, then pull up the overlay to potentially mark them or check their connection-count
<br>

- check the visible rooms ahead for rewards you want to get or afflictions you want to avoid

  - left-click "target" rooms to highlight them and the possible paths green:

    | random example 1 | random example 2 |
    |---|---|
    | ![image](https://github.com/user-attachments/assets/e7b4cc9d-9bfa-46fc-a0d1-9e91081e4ddc) | ![image](https://github.com/user-attachments/assets/2938b519-916b-4586-87ae-4e1930bf70f4) |

  - right-click "avoid" rooms to highlight them and possible "funnels" purple ("funnel" refers to room-constellations where, once entered, you'll not be able to avoid the clicked room):

    | random example 1 | random example 2 |
    |---|---|
    | ![image](https://github.com/user-attachments/assets/2e16953b-c13e-4742-a0ec-e1da2f523a67) | ![image](https://github.com/user-attachments/assets/06464e67-b62d-4eed-ba65-5e1443bbe23e) |

  - if rooms become completely inaccessible due to having to avoid prior rooms, they'll be highlighted black

  - rooms you click always have a thin white border, but paths they create do not

  - you can mark multiple rooms purple (some may be blacked out due to being inaccesible in the final configuration, so check for white borders in case you want to de-select them again):

    | random example 1 | random example 2 |
    |---|---|
    | ![image](https://github.com/user-attachments/assets/4ed8effb-45b4-49bc-aa22-9d0cdd52b2f3) | ![image](https://github.com/user-attachments/assets/a81ba690-a232-41de-bb90-18300aff42b8) |

  - when both markers are used, you'll be able to tell from the highlighting if the "target" room can be reached without issues:

    | merchant reachable | benevolent fountain unreachable |
    |---|---|
    | ![image](https://github.com/user-attachments/assets/3bc68ded-5562-4e0b-9c8b-dc0f578cf3a1) |  ![image](https://github.com/user-attachments/assets/8394ad7c-9067-46ab-b73d-12d9228d68e7) |
***

- if there aren't any special rooms to target or avoid, you can simply use the number-tags on each room to find paths with the most potential connections
<br>

- to improve readability and make the information more digestible, you can middle-click a room to treat it as the "most-recently completed room" and remove old/irrelevant data, for example:

  | room 1 | room 2 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/920a958f-decf-4c9b-814c-310116f7cdc9) | ![image](https://github.com/user-attachments/assets/b8ca5c49-1c80-4093-a7dc-e4c8941e9891) |

  |room 3 | room 4 |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/99647e5c-2a30-4cb3-a7ad-7694beeec80b) | ![image](https://github.com/user-attachments/assets/d08873f6-7f51-4b9b-8fce-e8e14d419d5b) |

  - optimally, you'd "pre-mark" the room you're about to enter so that old/irrelevant data is already removed from the overlay the next time you access it

- you can hold middle-click and hover from one room to another to compare their reach

  https://github.com/user-attachments/assets/0ab728e7-0390-4497-ba0b-7c8fbb1c2505

  - this is for situations where the next choice is more or less a coin-flip

  - this can be used to see if anything ahead tips the scale for one choice over the other