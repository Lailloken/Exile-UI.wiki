## Feature Overview
| | PoE1 | PoE2 |
|---|---|---|
| scans specific UIs and displays a summary in a customizable tooltip | ✔️ | ❌ |

| currently supported: | default | TLDR |
|---|---|---|
| eldritch altars | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/017c5c26-9ff4-46d9-8c1a-cf2d549742f5) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/14788f41-daab-4ac0-b7a5-d46f3641bc2e) |
| vaal side areas | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8f96bd2b-a476-4836-adfa-2bda453fd230) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b35ca366-046c-475e-bd1b-103c126a526d) |
<br>

## Requirements
- this feature uses screen-reading built into Windows and requires English being installed as a (secondary) language

- you have to specify which key `toggle highlighting` is bound to in game (default: Z)

- two different modes of activation (has to be set up in the settings):

  - ` shared `: hold down the in-game hotkey for `toggle highlighting`

  - ` separate `: press a separate hotkey
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| **scan area:**<br>- `hold the hotkey` to see a visualization of the screen-area that will be scanned<br><br>- `scroll the mouse-wheel` to resize it | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/a81778f7-3faa-4503-aef8-ae7ecfb5af27) |
| **main tooltip:**<br>- `hover over` individual lines and press `number-keys 1-5` or `SPACE` to apply customizable color patterns<br><br>- `hold shift` to hide the tooltip for the duration of the key-press<br><br>- `click` the tooltip, or press `ESC or the hotkey` to close it | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f1dfc0ac-69b6-4898-af69-54a6274dcb0d) |
<br>

## Initial Setup
- this is an OCR-based feature that requires a compatibility test first
  - OCR-features share this test, so if you have already completed it for a different feature, you can skip this section

- open the character-stats screen in game (default: C)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/302ae495-3476-43be-a1d9-a5bbb4d21e31)

- open the settings menu by clicking the cogwheel icon on the toolbar and go to the `TLDR-tooltips` section

- the checkbox to enable the feature will be highlighted in red because a compatibility test has to be done first

  - click the checkbox to open the snipping tool

  - use it to screen-cap 4 to 7 lines of text from the character-stats screen

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7ec22702-9bf9-45f2-acd5-ff795d937c3b)

  - a new window will open, asking you to transcribe a certain number of unique words on the image

  - if this compatibility test succeeds, the checkbox can be ticked to enable the feature

- if you have moved the in-game action `toggle highlighting` (default: Z) to a different key, you'll have specify it in the settings

- this feature requires its own hotkey that needs to be specified in the settings

  - there is an option to block the key's native function: pressing the hotkey will only activate this specific script feature and nothing else on the system

  - click `apply & restart` to set the hotkey and restart the script
<br>

## General Usage
- whenever you find a supported mechanic, move the cursor into the center of the text-box (altars: center of the circle) and tap the hotkey

  - **`first-time usage:`** instead of tapping the hotkey, hold it in order to check if the scan area is visible and correctly follows the cursor (the cursor should be right in the center of the square and rectangle)

  - try to position the camera in a way that puts the text-box near the center of the screen (in order to avoid scanning game-UI as well)

  - make sure the HP/Mana bars above your character don't block the text

- if the scan was successful and the text was clear, the tooltip will open near the cursor

  - hover over individual lines and press number-keys 1-5 or SPACE to apply customizable color patterns

  - hold shift to hide the tooltip for the duration of the key-press

  - click the tooltip, or press ESC or the hotkey to close it

- if the scan was not successful, an error message will appear `inside the tooltip`

  - this message will not disappear by itself, it has to be closed as if it was the TLDR-tooltip itself
<br>

## Finding out why Scans Fail
- there is a debug option in the settings menu which forces this feature to display the screen-cap and the text it was able to read from it

- if enabled, hold **`the right`** CTRL-key before tapping the hotkey to scan the screen

- use this to check if there is something wrong with screen-capping or text-recognition