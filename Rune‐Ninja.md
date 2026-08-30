## Feature Overview
| | PoE1 | PoE2 |
|---|---|---|
| quick-access poe.ninja check for runic remnants | ❌ | ✔️ |
| trouble-shooting features to find issues | ❌ | ✔️ |
| user-expandable "auto correct" feature | ❌ | ✔️ |
<br>

## Requirements
- this feature uses screen-reading built into Windows and requires English being installed as a (secondary) system language

- KB + mouse: the `runeshaping` screen-check has to be set up correctly in the `screen-checks` section of the settings menu

- controller: the `runeshaping (controller)` screen-check has to be set up correctly in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| - while the runic remnant rewards are on screen, `hold down the omni-key` to activate the feature<br><br>- the overlay will hide automatically once you release the key | ![img](https://github.com/user-attachments/assets/ecbb5c8e-70cf-47ec-8868-624f915eddf7) |
| - the overlay uses color highlighting that can be customized in the settings menu | |
<br>

## General Setup
- open the settings menu, go to the `rune-ninja` section, and enable the feature

- make sure the correct league is selected, and also select your input-method in the `game-client` tab of the settings menu

- go to the `screen-checks` section and calibrate the new `runeshaping` screen-check

- hold down the ` omni-key ` while the runic remnant rewards are on screen to activate the overlay

- release the key to hide the overlay
<br>

## Scan Issues: Trouble-Shooting
- if rewards show `???` instead of prices, it either means that specific item is not being tracked on poe.ninja or there was an issue with reading the screen

- to find scan issues, open the `rune-ninja` settings and enable the trouble-shooting option

- you can now hold down ALT before pressing the omni-key to open a window that shows what the feature screen-capped and what it read from it

- if you find patterns of misread text, you can them and the corrected version into the "auto-correct dictionary" in the settings

  - type the incorrect text-string into the left column and the correct version into the right column

  - press ENTER to confirm your edits, then price-check the rewards again
<br>