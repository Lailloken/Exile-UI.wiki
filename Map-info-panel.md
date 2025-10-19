## Feature Overview
- streamlined presentation of map information for quicker scanning and better overview

- map mods can be individually ranked depending on perceived difficulty
- optional: the panel can be hotkey-toggled to quickly re-check map-mods while mapping
- optional: rolling maps/waystones by shift-clicking currency onto them will automatically refresh the tooltip
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with customization and sub-feature options

| main UI-elements & `user interaction` | screenshots |
|---|---|
| **categorized map mods, sorted by difficulty:**<br>- `hover` over a mod and `press 1-4` to apply highlighting,<br>`right-click` to remove highlighting, or `space` to strike it out| ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d7ddcbd4-0dca-4b6a-96d5-3673aa7350aa) |
| **general rolls: mod count \| quantity \| rarity \| packsize** | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/09c7c2c4-5f2b-4e58-8d52-4363e30af3c8) |
| **T17 drop-multipliers: maps \| scarabs \| currency** | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c2107d21-8572-4850-97ef-73ed4e1ccadc) |
| visual representation of the overall difficult | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/77e4390b-fce1-47ed-8787-3138d2ce1f73) |
<br>

## Setup
- navigate to the `map-info` section in the settings menu and enable the feature

- press the omni-key over a map to show the tooltip, then adjust the text-size to your liking

- font-colors can also be changed from here by clicking the number buttons

- you don't have to use all four tiers, you can decide for yourself how many you want to use
<br>

## General Use
- press the omni-key over a map to show the tooltip above the cursor

- hover over mods and press 1-4 to apply colors, right-click to reset to white, or space to strike out a mod

- pressing ESC or clicking into the game will close the tooltip

- optional `hold` setting: alternatively, the tooltip can be set to only show for the duration of the keypress (i.e. close automatically on key release)

- optional: holding down the widget-key will show the map-info panel on the right side of the screen
<br>

## Adjusting mod tiering/highlighting for different builds
- the settings menu has a dedicated section for "pinned" map mods, and five mods that are significant but usually build-specific are pinned by default

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d3aacfe3-bef8-4203-98ed-9c1521a57a1b)

- you can hover over these mods and press the hotkeys to change their highlighting on the fly (just like within the map-info panel itself)

- there is a mod search at the bottom that can be used to search for, customize, and pin additional mods that may affect your typical builds

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/94ad82eb-4a72-45da-add6-405f745ed1c7)
<br>

## Tooltip/Panel Structure
- the map-mods will be grouped according to their effect

  - currently implemented groups: player, monsters, bosses, area, heist, expedition

- the mods will be ordered by descending difficulty/rank (4 -> 1, the keys pressed to apply highlighting)

  - mods you struck out will always be listed at the bottom of each group, and they will also be ordered by descending difficulty/rank

- the bottom of the tooltip/panel shows a summary of a map's mod-count, quantity, rarity, pack-size and T17 drop-multipliers (maps, scarabs, currency), as well as a color spectrum to represent overall difficulty

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/fc6a429a-1db1-4812-98c5-094640529b02)

  - this can be used while re-rolling maps in order to determine a map's difficulty at a glance

  - ignored mods have an additional white border and are placed to the far right

- changes to ordering and the color spectrum will take effect immediately
<br>

## Expedition Logbooks
- the map-info feature also supports expedition logbooks

  - in addition to regular map mods, it will display the individual expedition choices and the associated mods and NPC

  - as soon as you enter the chosen encounter, the toggle-able overlay panel will remove the unpicked choices and only display the relevant one

- expedition-mods can also be ranked by hovering over them and pressing number-keys, but this highlighting uses a separate set of colors

  - this set of colors represents how desirable a mod is, rather than how difficult it is