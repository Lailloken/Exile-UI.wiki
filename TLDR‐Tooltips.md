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
- this feature uses screen-reading built into Windows and requires English as a (secondary) system language

- you have to specify which key `toggle highlighting` is bound to in game (default: Z)

- two different modes of activation (has to be set up in the settings):

  - ` shared `: hold down the in-game hotkey for `toggle highlighting`

  - ` separate `: press a separate hotkey
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| **scan area:**<br>- `hold the hotkey` to see a visualization of the screen-area that will be scanned<br><br>- optional: `scroll the mouse-wheel` to resize it<br><br>- `release the hotkey` to start the scan | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/a81778f7-3faa-4503-aef8-ae7ecfb5af27) |
| **main tooltip:**<br>- `hover over` individual lines and press `number-keys 1-5` or `SPACE` to apply customizable color patterns<br><br>- `hold shift` to hide the tooltip for the duration of the key-press<br><br>- press `ESC or the hotkey` to close it | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f1dfc0ac-69b6-4898-af69-54a6274dcb0d) |
<br>

## Initial Setup
- open the settings menu and go to the `TLDR-Tooltips` section

- enable the feature

- decide how you want to activate the feature, and enter the required hotkey(s) into the edit-field(s)

  - ` shared `: hold down the in-game hotkey for ` toggle highlighting ` (default: Z)

  - ` separate `: specify a separate hotkey
<br>

## General Usage
- whenever you find a supported mechanic...

  - ... position your character so the text-box(es) is/are near the center of the screen

  - ... make sure the HP/Mana bars above your character don't block the text

  - ... move the cursor into the center of the text-box(es), then activate the feature
***
- "shared" hotkey activation:

  - after holding down the hotkey, a white rectangle will appear underneath the cursor

  - **`first-time usage`**: double-check whether the rectangle is centered underneath the cursor and whether it's large enough for the text-box(es). If not, scroll the mouse-wheel to adjust its size (it will keep the size until the tool is restarted)

  - as soon as you see the white rectangle, you can release the hotkey to start the scan

- "separate" hotkey activation:

  - **`first-time usage:`** hold down the hotkey in order to check whether the white rectangle is centered underneath the cursor and whether it's large enough for the text-box(es). If not, scroll the mouse-wheel to adjust its size (it will keep the size until the tool is restarted)

  - tap the hotkey to start the scan
***
- if the scan was successful and the text was clear, the tooltip will open near the cursor

  - hover over individual lines and press number-keys 1-5 or SPACE to apply customizable color patterns

  - hold shift to hide the tooltip for the duration of the key-press

  - press ESC or the activation-hotkey to close it

- if the scan was not successful, an error message will appear `inside the tooltip`

  - this message will not disappear by itself, it has to be closed as if it was the TLDR-tooltip itself
<br>

## Finding out why Scans Fail
- there is a `trouble-shoot` option in the settings menu that can be used to display the screen-cap and the text that was read from it

- if enabled, hold down the ALT-key before activating the feature

- use this to check if there is something wrong with screen-capping or text-recognition