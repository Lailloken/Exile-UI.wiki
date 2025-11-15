## Feature Overview
- overlays item-prices onto the grid of every fixed-structure stash tab

  - displays poe.ninja prices by default to help you find high/low-value items at a glance

  - (PoE1) lets you fetch current exchange-prices (trade site) to help you list items at appropriate prices

- seamless switching between up to 5 customizable price-range filters

- optional: lets you bookmark specific (sets of) items that you frequently access

- (PoE1) optional: shows an item's price history
<br>

## GeForce Now Differences
- the omni-key can't access clipboard data, so the feature is activated via a dedicated hotkey (default: F2)

  - pressing the hotkey will open a selection menu of the supported stash tabs

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/09dafa0f-23eb-425c-8639-ff580e3d5970)

  - click an entry to open the overlay for a specific tab

- bulk-sale management can't read your stock, so it can't check if your listing is valid
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and pricing settings

| main UI-elements & **`user interaction`** | screenshot |
|---|---|
| **profile panel (bottom):**<br>- press `number-keys 1 to 5` to switch between the displayed profiles<br><br><br>**price-tags (across the grid):**<br>- `hover` over highlighted item-slots to see currency-equivalent prices | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7059bf9f-847a-455e-bbfb-af9e8763cb74) |
| **bookmarking:**<br>- `hover` over items and press `SPACE` to add 1x, or press `ALT` to remove 1x<br><br>- hold `CTRL` or `SHIFT`, then press `number-keys 1 to 5` to switch between bookmark-profiles<br><br>- click `copy regex` to copy a regex-string for the bookmarked items into the clipboard (in-game exchange) | ![image](https://github.com/user-attachments/assets/7d7f842c-1fb1-4133-9036-c885b76140c4) |
<br>

## Initial Setup
- **`(PoE1) make sure your in-game stash has at least one stash-folder`**

  - the overlay's item-slot grid will be misaligned slightly if there aren't any folders

  - you can simply put a random tab (e.g. dump tab) into a folder

- open the settings menu by clicking the cogwheel-icon on the menu-widget

- select `stash-ninja` on the left, then click the enable-checkbox on the right

- within the game, open the tab you want to set up and long-press the omni-key over an item in the tab

  - as soon as the overlay is active, the settings menu should detect which tab is active

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/693f53f7-9fd3-42b0-89f1-9e4ec0369196)

  - if you want to use this features for tabs within a stash folder, you'll have to check the box shown below (the overlay has to be offset in order to align correctly)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b389a1f6-4512-4f66-9451-7c98f85ec724)

  - fine-tune the ` gap ` value on the right until all the price-tags more or less align with the in-game stash
<br>

## Setting Up Price-Range Limits
- near the bottom of the settings window, there are five groups of text-boxes

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/50d90a51-3d12-4213-af8d-b1dce294b2fc)

- the top-left box shows the profile-number (and hence the hotkey to activate the profile)

- the bot-left box specifies which values to show (` C `, ` E `, ` D `, ` % `), i.e. chaos, exalt, divine, or last week's price-change

  - leaving this blank will disable the profile entirely

- the top-right box is used to set the max value for the price-range

  - setting a value ` x ` will highlight items up to ` x ` and filter out anything above

  - leaving this blank treats the max value as unlimited (basically 999999)

- the bot-right box is used to set the min value for the price-range

  - setting a value ` x ` will highlight items starting from ` x ` and filter out anything below

  - leaving this blank treats the min value as unlimited (basically 0, or -999 for ` % `)
<br>

## General Usage
- open a stash tab in game and then long-press the omni-key (default: middle mouse-button) while hovering over an item inside the stash

- the overlay will open and display the profile panel below the stash

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8a951477-b0b0-43cc-ba6d-5124575560a9)

  - if the tab is divided into sub-tabs, their selection-boxes will be highlighted by additional overlay-buttons

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/52c4062c-ed96-4fec-964a-b21b39cdc6dc)

  - if you click a button to switch sub-tabs in game, the stash-ninja overlay will also switch accordingly

- it will automatically highlight items according to the most-recently selected profile (or #1 if opened for the first time in the current session)

- while the overlay is active, it will automatically adapt to mouse movement & actions (e.g. hide if it would otherwise block in-game text)

- while the overlay is active, press number-keys 1 to 5 to switch between profiles

- hovering over an item that is highlighted by the overlay will display a panel with currency-equivalent prices

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/663b426c-7e00-469f-bb87-31bb44ebb552)

- shift/right-clicking stacks to split/price them will temporarily hide the overlay **`until you press ENTER or ESC`**

  - **`it is important to avoid using the in-game cancel/confirm buttons when splitting/pricing`**
<br>

## Bookmarking
- if the `enable bookmarking` setting is enabled for a specific tab, an additional panel will be displayed next to the price-profile panel

  | ![image](https://github.com/user-attachments/assets/e4e0a7e9-6f8d-4a6c-b96b-bbea85988751) | ![image](https://github.com/user-attachments/assets/7d7f842c-1fb1-4133-9036-c885b76140c4) |
  |---|---|

  - bookmarking can be used to highlight sets of items that you need to access frequently

  - it can also be used to create personal vendor-lists if you're not satisfied with poe.ninja prices

- hover over an item and press SPACE to add 1x to the bookmark-list, or press ALT to remove 1x

  - bookmarked items will always be highlighted in the stash, regardless of which price-profile is currently active

  - bookmarked items have a distinct color-pattern that can be customized in the settings menu

- you can use up to 5 individual lists per stash-tab: hold CTRL or SHIFT, then press number-keys 1-5 to switch