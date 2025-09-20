## Feature Overview
- overlays item-prices onto the grid of every fixed-structure stash tab

  - displays poe.ninja prices by default to help you find high/low-value items at a glance

  - (PoE1) lets you fetch current exchange-prices to help you list items at appropriate prices

- seamless switching between up to 5 customizable price-range filters

- optional: lets you bookmark specific (sets of) items that you frequently access

- (PoE1) optional: shows an item's price history

- (PoE1) optional: offers (bulk-)sale management to facilitate listing items

- press TAB while the overlay is active to toggle highlighting for currently-listed items
<br>

## GeForce Now Differences
- the omni-key can't access clipboard data, so the feature is activated via a dedicated hotkey (default: F2)

  - pressing the hotkey will open a selection menu of the supported stash tabs  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/09dafa0f-23eb-425c-8639-ff580e3d5970)

  - click an entry to open the overlay for a specific tab

- bulk-sale management can't read your stock, so it can't check if your listing is valid
<br>

## Requirements
- the ` inventory ` pixel-check has to be set up correctly in the screen-checks section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and pricing settings

| main UI-elements & **`user interaction`** | screenshot |
|---|---|
| **profile panel (bottom):**<br>- press `number-keys 1 to 5` to switch between the displayed profiles<br><br><br>**price-tags (across the grid):**<br>- `hover` over highlighted item-slots to see currency-equivalent prices | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7059bf9f-847a-455e-bbfb-af9e8763cb74) |
| **(bulk-)sale management:**<br>- `click a currency icon` to toggle the listings-table on the right<br>- `right-click an icon` to refresh the listings-table<br>- `click a price-point` in the table to load it into the panel<br>- `hover over` the confirm-button and scroll to adjust stack-size<br>- `click confirm` to paste the listing into the game | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/96cdb8cf-f954-41cd-8b11-c10d99152fe2) |
| **bookmarking:**<br>- `hover` over items and press `SPACE` to add 1x, or press `ALT` to remove 1x<br><br>- hold `CTRL` or `SHIFT`, then press `number-keys 1 to 5` to switch between bookmark-profiles<br><br>- click `copy regex` to copy a regex-string for the bookmarked items into the clipboard (in-game exchange) | ![image](https://github.com/user-attachments/assets/7d7f842c-1fb1-4133-9036-c885b76140c4) |
<br>

## Initial Setup
- **`(PoE1) make sure your in-game stash has at least one stash-folder`**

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
<br>

## (PoE1) Bulk-Sale Management
- if the `enable bulk-sale management` setting is enabled, right-clicking an item in a tab while Stash-Ninja is active will open the panel

- when first right-clicking an item, the right-most column will show the stack's market value according to poe.ninja prices

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/35a47310-6b57-4835-b472-f909f0a310cd)

- to list an item, you have to get live prices by clicking one of the icons:

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/1186cd08-b504-4f2b-998c-321cf18aa37f)
  
  - whenever you fetch live prices, a median will be calculated and pre-selected as the new global price for that item (which will also be the price displayed on price tags in the general overlay)

  - this will also unlock the `sell X for Y` columns on the left and enter the corresponding stack-size and price values

- **`as with splitting stacks, it is very important to press <ESC> when cancelling/discarding, instead of clicking the in-game cancel button`**

  - if you accidentally cancel it via the in-game buttons, you can click the ` x ` button in the top-right
***
- clicking a currency icon will toggle a table on the right, showing what kind of listings are currently open on the exchange

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8063a60b-a935-4f8b-9077-681a65c50036)

  - this table can be closed by clicking the icon again or pressing `ESC`

- the first column shows current `price-points` on the exchange, and the currently-selected one is highlighted in green, while the current median price-point is highlighted with a yellow border

  - it's important to note that every row corresponds with a `price-point`, not a listed item (i.e. each row is a summary of every item listed at that price-point)

  - you can click any price-point to select it as the new global price and also apply it to the pricing panel on the left

- the second column shows the number of listings at each price-point (these are visualized by a bar underneath), and the header shows the total number of open listings

  - the idea is to visualize whether there are specific concentrations of listings around specific price-points

- `T+XX:YY` underneath the first two columns shows how much time has elapsed since fetching the price data

  - you can right-click the currency icons to fetch the latest price data
***
- the combined third/fourth columns are enabled by default but can be toggled by clicking the ` < / > ` button in the top-right

  - they show stock levels at a given price-point (both the overall stock and the highest stock held by a single seller), with bars underneath as visualization

  - the idea is to identify potential "price walls" where large amounts of stock have to be bought up first before the general market price can go any higher

  - the second stock-column can be used to identify how individuals with large stock are pricing their items and what kind of "bulk-tax" they take (if any)
***
- you can hover over the confirm-button or the X and Y values in the `sell X for Y` columns and scroll the mouse-wheel to adjust stack-size and final price according to the price-point
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0ce7254b-1516-410b-8b9b-3df6e9165b92) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f66ef543-1447-450d-9b55-8e1d60ae6763) |
  |---|---|

  - it will stop you from scrolling past your actual stock (except for unstackable edge-case items that don't show stack-size in the tooltip)

  - it will also stop you from scrolling past the point of a full inventory's worth of items in either the ` sell ` of ` for ` column

  - you can also press the middle mouse-button to reset the values to what they were at the beginning

- click `confirm` to paste the listing-string into the game's pricing UI
<br>

## (PoE1) Rate-Limiting
- as you are probably aware, there are set limits on how often/quick you can perform requests to the servers

- bulk-sale management will keep track of those limits and visualize them underneath, and it will also prevent you from performing request when near or over these limits

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/5bba0597-8982-49aa-9c21-6791816994a8)

  - there are usually multiple tiers of limits, one for specific time-frames (here: 15, 90, and 300 seconds)

  - you're only allowed to perform X requests per time-frame and will be timed out if you exceed that limit

  - each cell has a bar that visualizes the most recent status of those limits, and these bars change color at higher counts (green, orange, red)

- these bars also update in real-time, so you can keep the panel open to see when it's safe to perform server-requests again

- `note: these limits are account/IP-specific rather than app-specific, so you might run into them more quickly if you're using multiple apps simultaneously`

  - stash-ninja can only keep track based on `its own most recent server-request`, which means it might not be able to prevent you from running into a time-out if you're using multiple apps simultaneously

- if the most recent server-request returned that you're currently timed out, the `rate limits` cell will function as a bar that represents the duration of the time-out

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/240e2c65-f5ad-4f89-87d4-dc2426c0a0aa)

  - this is also the case if the most recent request was the Nth out of N requests allowed within a time-frame, i.e. it will prevent you from performing the final request that would trip the limiter
<br>

## Color-Coding in Specific Cases
- the bulk-sale panel uses color-coding to signal certain limitations or special cases

- if an item is already priced, the panel will read the listing on the item, calculate the price, and highlight the market value in teal

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c6e92ce9-7eeb-4ff6-ba83-c0727d67aa69)

- when scrolling to adjust bulk-size, the market value column might turn yellow to indicate that the final price will be rounded (if the chosen price multiplied by the bulk-size doesn't equal an even number)
  | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f24c0ad5-607d-4f04-915f-e31341b48ae8) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0e2f5aab-7bdc-4f50-96a6-bc51b12ec551) | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d5d65336-330c-476d-9938-fbce4bee912f) |
  |---|---|---|

- when configuring a listing that exceeds your stock, exceeds a price of 1200, or is otherwise not valid, the `confirm` button will turn red and unclickable

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d6e764eb-3789-4841-8cec-36740c5e31cf)

- when listing an item that doesn't show it's stack-size in the item-tooltip, the confirm button will turn yellow to highlight that bulk-limits are disabled for this item (i.e. it cannot check if you're trying to list more than you actually have)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/fdd719c6-52f1-4e34-9c1c-2a32896996ec)
<br>

## (PoE1) Optional setting: automatic profiles based on minimum trade value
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