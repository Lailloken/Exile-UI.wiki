
## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| quick-access calculator for custom ratios | ✔️ | ✔️ |
| minor UX improvements: type-free/mouse-only usage | ✔️ | ✔️ |
| optional trade logging | ✔️ | ✔️ |
| optional balance tracking | ✔️ | ✔️ |
<br>

## Requirements
- the `currency exchange` screen-check has to be set up correctly in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction` | screenshot |
|---|---|
| **quick-access calculator:**<br>- `type into` or `scroll on` the edit-fields to adjust the currency amounts<br><br>- `scroll on` the X : Y ratio to adjust both amounts accordingly<br><br>- `click` an in-game field to copy the amount into the calculator<br><br>- `right-click`  an in-game field to paste the amount from the calculator | ![image](https://github.com/user-attachments/assets/d7b32263-7ebb-4b40-b542-34d0dc2d0deb) |
<br>

## Setup & Usage:
- open the settings menu, go to the `vaal street` section, and enable the feature

- go to the `screen-checks` section and calibrate the new `currency exchange` screen-check

- in your hideout, hold down the ` omni-key ` while the currency exchange is on screen to activate the overlay

- the overlay will automatically track the position of the exchange window (it moves depending on whether the inventory is open or not)

  - this requires the `inventory` pixel-check to be set up correctly in the `screen-checks` settings

- hold `ALT` to temporarily hide the overlay so it doesn't block stuff (e.g. when selecting currencies)

  ![image](https://github.com/user-attachments/assets/146380a3-a6d9-4be4-ab20-52428184d991)
<br>

## Ratio Calculator & UX improvements
- the calculator is most useful when creating non-instant listings, i.e. at a different ratio than what the game suggests

- you can either type values into the edit-fields directly and TAB between them, or hover over them and scroll the mouse-wheel to adjust the values

- once values are set, you can hover over the ` x : y ` ratio and scroll the mouse-wheel to increase both values according to the ratio

- right-click into an in-game field to paste the corresponding value from the calculator

- clicking `place order` in game will automatically reset the calculator to 0 : 0

- minor UX improvements:

  - hover over in-game fields and press `SPACE` to clear/reset them

  - click into a field to copy the value into the calculator (this combined with scrolling makes it possible to use the exchange without typing)
<br>

## Trade Logging & Balance Tracking
- there are chaos and div icons next to the calculator that can be clicked to initiate logging and to specify whether the listing you're about to create leads to an inflow or outflow of main currency

  ![image](https://github.com/user-attachments/assets/a7887350-7b79-4385-9f2f-cafa09ddb4a1)

- the listing above will lead to an inflow of 1 div, so you'd click the left div-icon, and then the two in-game values (which copies them into the calculator)

- clicking `place order` in game will take a screenshot of the listing, and log it as +1 div to your balance

  ![image](https://github.com/user-attachments/assets/f593d9f4-dd60-4f13-a4cc-19c8ea051766)

- optionally, you can enable graphs (day + week) that visualize how your balance developed over the course of a day or the past week

  ![image](https://github.com/user-attachments/assets/7ce08937-7920-4043-8ece-b7e0374e598e)