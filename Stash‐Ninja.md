## Feature Overview
- fetches poe.ninja prices and overlays price-tags onto the grid of every fixed-structure stash tab in the game

- despite its focus on pricing, it is also somewhat relevant for SSF:

  - high prices can correlate with an item's relevance in the current meta (so better not use it without preparation/research)

  - low prices can tell you which items are safe to vendor (e.g. 3:1 scarab recipe)

- allows seamless switching between up to 5 customizable profiles with different price-limit ranges

- hovering over highlighted items will show the current conversion rates

- the overlay will (un)hide automatically according to mouse movement/actions and try to avoid blocking in-game text

- optional: offers bulk-sale suggestions/management when pricing items

- optional: lets you specify a minimum trade value (i.e. an "I don't want to do trades below X chaos" value)

  - bulk-sale suggestions will adapt to this value

  - there's also an option to automatically configure profiles in a way that facilitates finding (stacks of) items that meet/exceed this value

- pressing TAB while the overlay is on screen will toggle an in-game search using the  ` "note:" ` string in order to highlight items that have already been priced
<br>

## GeForce Now Differences
- the omni-key can't access clipboard data, so the feature is activated via a dedicated hotkey (default: F2)

  - pressing the hotkey will open a selection menu of the supported stash tabs  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/09dafa0f-23eb-425c-8639-ff580e3d5970)

  - click an entry to open the overlay for a specific tab

- bulk-sale management can't read your stock, so bulk-sizes will always be displayed using placeholder-values: type your actual stock into the first column and press ` ENTER `

  | before | after |
  |---|---|
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/5f4e8576-fbda-4801-a130-779da4e529fe) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8c81b948-da37-44b9-a31e-889a9db3754f) |
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and pricing settings

| main UI-elements & **`user interaction`** | screenshot |
|---|---|
| **profile panel (bottom):**<br>- press `number-keys 1 to 5` to switch between the displayed profiles<br><br><br>**price-tags (across the grid):**<br>- `hover` over tagged item-slots to see the currency conversion rates | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7059bf9f-847a-455e-bbfb-af9e8763cb74) |
| **bulk-sale suggestions when pricing items:**<br>- `select a target margin` at the top, then `click a price` in the table to paste it into the game's UI | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/79e83e94-dbaf-4463-9726-23681523965f) |
<br>

## Initial Setup
- **`make sure your in-game stash has at least one stash-folder`**

  - the whole stash UI shifts down a bit if a folder is present (and scaling calculations are based on this configuration)

  - the overlay's item-slot grid will be misaligned slightly if there aren't any folders

  - you can simply put a random tab (e.g. dump tab) into a folder

- open the settings menu by clicking the cogwheel-icon on the main toolbar

- select `stash-ninja` on the left, then click the enable-checkbox on the right

- within the game, open the tab you want to set up and long-press the omni-key (default: middle mouse-button) while hovering over an item in the tab

  - as soon as the overlay is active, the settings menu should detect which tab is active  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/693f53f7-9fd3-42b0-89f1-9e4ec0369196)

  - if you want to use this features for tabs within a stash folder, you'll have to check the box shown below (the overlay has to be offset in order to align correctly)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b389a1f6-4512-4f66-9451-7c98f85ec724)

  - fine-tune the ` gap ` value on the right until all the price-tags more or less align with the in-game stash
<br>

## Setting Up Price-Range Limits
- near the bottom of the settings window, there are five groups of text-boxes  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/50d90a51-3d12-4213-af8d-b1dce294b2fc)

- the top-left box shows the profile-number (and hence the number-hotkey)

- the bot-left box is used to set the measuring unit (` C `, ` E `, ` D `, ` % `)

  - specifying the measuring unit will set every price-tag to that specific unit

  - leaving this blank will disable the profile entirely

  - ` % ` refers to change in price compared to one week ago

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

- hovering over an item that is highlighted by the overlay will display a panel with current conversion rates  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/663b426c-7e00-469f-bb87-31bb44ebb552)

- shift/right-clicking stacks to split/price them will temporarily hide the overlay **`until you press ENTER or ESC`**

  - **`it is important to avoid using the in-game cancel/confirm buttons when splitting/pricing`**

  - if you accidentally use the cancel/confirm button, you can long-press the omni-key over a scarab to activate the overlay again
<br>

## Bulk-Sale Suggestions/Management
- there's an optional setting that displays an additional panel when pricing items  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/79e83e94-dbaf-4463-9726-23681523965f)

- at the top, there are buttons to select a preferred target margin which are fully customizable (defaults: 0, 5, 10, 15, 20%)

- on the left, it shows the rough total market value of your stock, as well as rough unit prices

- the rest of the panel is a table divided into columns with different bulk-sizes

- **`as with splitting stacks, it is very important to press <ESC> when cancelling/discarding, instead of clicking the in-game cancel button`**

  - if you accidentally cancel it via the in-game buttons, you can click the ` x ` button in the top-left
***

**the bulk-sales table in more detail, and what it means:**

![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c511bfc3-98ca-425c-8833-3e50a0fa8387)

| sell all 7 for: | sell stacks of 3 (+1 unit left-over) for: | sell stacks of 2 (+1 unit left-over) for: | sell 1 unit for: |
|---|---|---|---|
| 301 chaos | 129 chaos | 86 chaos | 43 chaos |
| 2 divines | 1 divine | 1 divine ||  

  - the header-line shows different bulk-sizes you can use to sell your stock: ascending from left to right, it basically gives you the options to sell everything in a single trade, in two trades, in three trades, etc.

  - some options will leave you with left-over stock, represented by the values in parentheses

  - the lines underneath each bulk-size display its price at the chosen target margin ("target" because these are rounded to the closest "convenience price" that doesn't involve change) and the actual margin in parentheses underneath

  - you can click a price, and it will be pasted into the game and locked in  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/37a872f0-ba65-461f-b5e3-746dd3a2d9dd)
***
- when right-clicking an item that is already priced, a reminder will show telling you to switch to ` note ` first  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/17619cbe-2eba-4571-a2f4-5641eb4b355f)

  - it refers to this:  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/944c5f45-db8c-4559-be7c-36b0f0fd9c12)

  - the other pricing modes don't support pasting without having to click into the field first
***
- there are some items that don't stack outside of specific tabs, which means the feature cannot read the stack-size

- in that case, the suggested bulk-sizes will be highlighted in red and use placeholder-values ranging from 5 to 1

- the first bulk-size can be edited in order to set your available stock manually: type a number and press ` ENTER `

  | before | after |
  |---|---|
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/5f4e8576-fbda-4801-a130-779da4e529fe) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8c81b948-da37-44b9-a31e-889a9db3754f) |

***
- suggested bulk-sales will be grayed out if the price exceeds a full inventory of a specific currency

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/68d7e29d-6244-4414-a074-c9be6622d639)

- if your stock exceeds a full inventory, bulk-sizes will be adjusted accordingly and highlighted in blue

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/5d5e4bc0-78dd-440b-be30-c8fc6824ef13)
***
- there is an optional setting in the menu to set a `minimum trade value (chaos)`

  - basically, it lets you specify "I only want to do trades of at least X chaos", which limits the bulk-sale suggestions

  - example no minimum value vs 20 chaos: after setting the value, the table only shows `sell 30 scarabs for 41c` and `sell 15 scarabs for 21c`

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/202216f8-d8ff-4fd3-81af-7c08e5d685d3)
<br>

## Optional setting: automatic profiles based on minimum trade value
- there is an option to automatically configure profiles 1 to 4 based on the specified `minimum trade value (chaos),` i.e. the "I don't want to do trades under X chaos" value

  - the main goal is to make it easier to find (stacks of) items that meet that minimum trade value (i.e. that are worthwhile to sell)

  - how it works: activating profile ` X ` will highlight item-slots according to a specific price-range, and stacks of ` X ` (same number as the profile) or greater will meet the minimum trade value

  - rough rule of thumb: **`highlighted items meet the trade value if: stack-size >= profile #`** (more detailed example below)

- profile 5 will be left untouched, in case a vendor/trash tier profile is applicable

- price-range customization will be grayed out if this option is enabled  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/77021ae2-4852-476c-b062-2d193a09b8a4)

**example: 20c minimum trade value**

![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/a6385f6d-ee02-4b0b-94b1-539c80c8efae)

| explanation | screenshot |
|---|---|
| profile ` 1 `:<br>- every item-slot worth at least 20c will be highlighted<br><br>- any stack of at least ` 1 ` meets the minimum trade value | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0169473c-7af9-4938-9251-a03142c5b29f) |
| profile ` 2 `:<br>- every item-slot worth between 10 and 19.99c will be highlighted<br><br>- any stack of at least ` 2 ` meets the minimum trade value | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0e92004e-38a6-4955-a1d4-157bcbedc716) |
| etc. | |
<br>