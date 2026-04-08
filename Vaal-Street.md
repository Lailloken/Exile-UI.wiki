## Feature Overview
| Features: Currency Exchange | PoE1 | PoE2 |
|---|---|---|
| quick-access calculator for custom ratios | ✔️ | ✔️ |
| minor UX improvements | ✔️ | ✔️ |
| optional trade logging | ✔️ | ✔️ |
| optional balance tracking | ✔️ | ✔️ |

| Features: Async Trading | PoE1 | PoE2 |
|---|---|---|
| customizable quick repricing panel | ✔️ | ✔️ |
| optional age/price tracking of sales | ✔️ | ✔️ |
| optional sales logging | ✔️ | ✔️ |
| optional purchase logging | ✔️ | ✔️ |
<br>

## Requirements
- exchange: the `currency exchange` screen-check has to be set up correctly in the `screen-checks` section of the settings menu

- async trading: the `async trade (sell)` and `async trade (buy)` screen-checks have to be set up correctly in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| **quick-access calculator:**<br>- `type into` or `scroll on` the edit-fields to adjust the currency amounts<br><br>- `scroll on` the X : Y ratio to adjust both amounts accordingly<br><br>- `click` an in-game field to copy the amount into the calculator<br><br>- `right-click`  an in-game field to paste the amount from the calculator<br><br>- `hover over` in-game fields and press `SPACE` to clear them | ![image](https://github.com/user-attachments/assets/d7b32263-7ebb-4b40-b542-34d0dc2d0deb) |
| **async trading:**<br>- `click` currency icons to sort by price (ascending or descending)<br><br>- `click` time-labels to sort by how much time has passed | ![img](https://github.com/user-attachments/assets/b40d5f99-3ac1-4821-ac61-8aef65f46c38) |
<br>

## Currency Exchange (Setup):
- open the settings menu, go to the `vaal street` section, and enable the feature

- go to the `screen-checks` section and calibrate the new `currency exchange` screen-check

- press the ` omni-key ` while the currency exchange is on screen to activate the overlay

- the overlay will automatically track the position of the exchange window (it moves depending on whether the inventory is open or not)

  - this requires the `inventory` pixel-check to be set up correctly in the `screen-checks` settings

- hold `ALT` to temporarily hide the overlay so it doesn't block stuff (e.g. when selecting currencies)

  ![image](https://github.com/user-attachments/assets/146380a3-a6d9-4be4-ab20-52428184d991)
<br>

## Currency Exchange: Ratio Calculator & UX improvements
- the calculator is most useful when creating non-instant listings, i.e. at a different ratio than what the game suggests

- you can either type values into the edit-fields directly and TAB between them, or hover over them and scroll the mouse-wheel to adjust the values

- once values are set, you can hover over the ` x : y ` ratio and scroll the mouse-wheel to increase both values according to the ratio

- right-click into an in-game field to paste the corresponding value from the calculator

- clicking `place order` in game will automatically reset the calculator to 0 : 0

- minor UX improvements:

  - hover over in-game fields and press `SPACE` to clear/reset them

  - click into a field to copy the value into the calculator (this combined with scrolling makes it possible to use the exchange without typing)
<br>

## Currency Exchange: Trade Logging & Balance Tracking
- there are chaos and div icons next to the calculator that can be clicked to initiate logging and to specify whether the listing you're about to create leads to an inflow or outflow of main currency

  ![image](https://github.com/user-attachments/assets/a7887350-7b79-4385-9f2f-cafa09ddb4a1)

- the listing above will lead to an inflow of 1 div, so you'd click the left div-icon, and then the two in-game values (which copies them into the calculator)

- clicking `place order` in game will take a screenshot of the listing, and log it as +1 div to your balance

  ![image](https://github.com/user-attachments/assets/f593d9f4-dd60-4f13-a4cc-19c8ea051766)

- optionally, you can enable graphs (day + week) that visualize how your balance developed over the course of a day or the past week

  ![image](https://github.com/user-attachments/assets/7ce08937-7920-4043-8ece-b7e0374e598e)
<br>

## Async Trading (Setup):
- open the settings menu, go to the `vaal street` section, and enable the feature

- go to the `screen-checks` section and calibrate the new `async trading (sell)` and `async trading (buy)` screen-checks

- press the ` omni-key ` while your or another player's merchant window is on screen to open this interface in the top-right corner:

  <img width="511" height="274" alt="image" src="https://github.com/user-attachments/assets/ec3c185f-7d21-4330-8e50-3cb8ad3dbfef" />
<br>

## Async Trading (Selling Items)
- omni-click items you have listed for sale to open the in-game pricing window, as well as an interface for "quick repricing":

  ![img](https://github.com/user-attachments/assets/11bce4d0-278a-4fc4-99ed-7b20a64a6786)

- the first price suggestion can be customized in the settings menu (5 - 50%), and the following suggestions are 5% apart from each other (or as close to that as possible)

- if the first suggestion is much higher than your preferred setting, the feature will try to convert the price to a different currency (PoE1: chaos orb, PoE2: exalted orb) based on poe.ninja

- the interface will open in a way that the first price suggestion is right below your cursor, which enables repricing multiple items in quick succession:

  - hover item -> omni-click -> click

  - hover next item -> omni-click -> click

- when you click a price suggestion, the value will be pasted into the in-game window and automatically confirmed (by sending ENTER)

  - if you select a price suggestion involving a smaller currency, the value will only pasted but not confirmed (you have to manually switch currencies and confirm the listing)
***
- optionally, you can "track" your current listings by holding down the omni-key over an item you're selling

- this will add them to the interface on the top-right of the merchant window:

  ![img](https://github.com/user-attachments/assets/b40d5f99-3ac1-4821-ac61-8aef65f46c38)

- the list shows the current price, how long it has been listed for that price, and how long it has been listed in total (if the current price is not the first price)

  - by default, listings are sorted by total age (descending), i.e. the oldest listing is at the top

  - you can click currency icons to sort by price (ascending or descending), or a time-label to sort by age

- if you use "quick repricing" on an item you're currently tracking, the panel will also show its price history

  ![img](https://github.com/user-attachments/assets/4c313ac7-b227-4e6d-87f5-b4a4cc27f920)

  - it shows how much the price has changed, how long the item has been listed, and how it was listed at specific prices

- click item-names on the list to highlight the corresponding item in game, long-click them to mark them as ` sold ` and hide them, long-right-click them to remove them (e.g. if you want to vendor it because it hasn't sold)

  - marking an item as "sold" removes it from the list and adds it to the permanent trade log

  - if there are any items in the trade log, an `open logs` button will appear in the top-right corner
<br>

## Vaal Street: Async Trade (Buying Items)
- omni-click items in another player's merchant window to add them to your log on the top-right of the marchant window

- by default, items are ordered by time of purchase, i.e. the most recently bought item is at the top:

  ![img](https://github.com/user-attachments/assets/907eb897-352b-4324-b121-29fea952c44d)

  - you can click currency items to sort by price (ascending or descending), or the time-label revert back to time-based sorting

- you can long-right-click items on the list to permanently remove them

- this list serves as a short overview of sold items -- for more detailed information, click the `open logs` button in the top-right corner